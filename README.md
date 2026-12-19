# Kolektor danych GTFS-RT - komunikacja miejska w Krakowie

Kolektor danych w czasie rzeczywistym z **sieci autobusowej i tramwajowej w Krakowie**.
Odpytuje publiczne feedy GTFS-RT z ZTP co **15 sekund**, **parsuje** je i zapisuje jako
skompresowany i partycjonowany plik **Parquet**. Buduje **archiwum z danymi**, których ZTP
nie udostępnia jako dane historyczne, a jedynie dane rzeczywiste Real Time.

Kolektor działa jako **usługa produkcyjna 24/7 na maszynie
wirtualnej w chmurze** (Azure).

## Zbierane dane

Źródłem danych jest **serwer GTFS-RT ZTP Kraków** 
(https://gtfs.ztp.krakow.pl) z danymi w standardzie 
**GTFS-Realtime** (`protobuf`).

W źródle danych znajdują się **3 strumienie czasu rzeczywistego,
każdy z nich w 3 feedach** (**A** - autobusy miejskie, 
**M** - autobusy aglomeracyjne, **T** - tramwaje), czyli 9 kombinacji
odpytywanych w każdym cyklu:

- **TripUpdates** - prognozowane opóźnienie dla każdego kursu na każdym przystanku
- **VehiclePositions** - pozycje GPS pojazdów
- **ServiceAlerts** - objazdy i awarie

Dodatkowo zbierany jest też **rozkład statyczny** (GTFS zip). Bez niego
nie byłoby możliwe **powiązanie miejsca na mapie z opóźnieniem**. Rozkład może zmieniać
się co kilka dni, więc jest wersjonowany. Każda nowa wersja jest **archiwizowana
wraz z datą pojawienia się**.

## Pipeline

```
ZTP Kraków (odpytywanie serwera co 15 sekund)
                      |
     Kolektor jako usługa systemd na Azure
                      |
Parquet z partycjonowaniem Hive (na dysku serwera)
                      |
                    Backup
                      |
                Dysk zewnętrzny
```

## Użyte technologie

| **Element**       | **Technologia**        |
|-------------------|------------------------|
| Język             | Python 3.12            |
| Pobieranie        | requests               |
| Parsowanie        | gtfs-realtime-bindings |
| Zapis             | Parquet (pyarrow)      |
| Testy             | pytest                 |
| Wdrożenie         | systemd (Ubuntu 24.04) |
| Maszyna wirtualna | Azure VM B1s           |

## Decyzje dotyczące zapisu

- **Odpytywanie serwera co 15 sekund**
  
  Taki odstęp czasowy został wybrany pod tempo aktualizacji feedu po stronie ZTP.
  Rzadsze odpytywanie (np. ok. minuty) gubiłoby zmiany, a częstsze (np. co sekundę)
  marnowałoby niepotrzebnie pamięć na dysku.


- **Parquet i partycjonowanie Hive** (`date=.../hour=.../feed=...`)
  
  Format ten daje kompresję i pozwala późniejszym zapytaniom czytać
  tylko potrzebne w danym zapytaniu kolumny i partycje, bez ładowania
  całości do RAMu. Układ katalogów pozwala na pominięcie całych plików
  na podstawie filtra po dacie albo godzinie.


- **Czas w UTC**

  Zastosowano taki czas, żeby uniknąć niejednoznaczoności w przypadku
  zmiany czasu (25.10). Konwersja na czas lokalny nastąpi dopiero na potrzeby analizy.


## Automatyzacja i wdrożenia produkcyjne

Kolektor został zaprojektowany w taki sposób, aby mógł działać
miesiącami bez nadzoru i poradzić sobie z awariami.

- **Usługa systemd**
  
  Program jest ustawiony na maszynie wirtualnej jako taka usługa,
  jest uruchamiana po restarcie serwera w przypadku wystąpienia jakiegoś wyjątku.


- **Odporność na błędy**

  Błąd sieci lub uszkodzony plik nie zatrzymuje zbierania danych.
  Kolektor jest tak zaprojektowany, że notuje zdarzenie jako log i działa dalej.
  Próby udane też trafiają do loga. Logi pozwalają później policzyć odsetek błędów
  i luki w danych.


- **Monitorowanie dysku**
  
  Jest to system odpowiedzialny za alerty dotyczące miejsca zajętego na dysku
  w chmurze (Azure - B1s). Monitor włącza się na dysku raz dziennie. W tym przebiegu: 
  liczy, jaka część pamięci dysku jest zajęta i zwraca procent, wczytuje plik zawierający
  poprzednią procentową wartością, porównuje poprzedni i aktualny procent z listą progów,
  dla każdego nowo przekroczonego progu wysyła osobnego maila z alertem oraz zapisuje
  obecny procent do pliku. Progi alarmowe, po których przekroczeniu system wysyła
  maila to: 75%, 85% i 92%. Po przekroczeniu każdego z progów mail wysyła się jednorazowo,
  aby uniknąć spamu.


- **Bezpieczne czyszczenie dysku po backupie**

  Przez to, że dysk zapełnia się systematycznie, niezbędna była funkcjonalność,
  która usuwa dane z dysku w Azure po poprawnie przeprowadzonym backupie.
  Czyszczenie nigdy nie odbywa się w pełni automatycznie, bo użytkownik zawsze
  musi uruchomić te narzędzie za pomocą PowerShell'a lub Git Bash. 
  Najpierw należy uruchomić **dry-run**, który wypisuje jakie dni zostałyby
  usunięte z serwera i informuje o potencjalnych problemach. Ponadto narzędzie 
  odmawia usunięcia dnia, którego nie ma w zweryfikowanym backupie oraz zawsze
  zostawia na serwerze ostatnie N dni jako bufor (domyślnie 7 dni). Po sprawdzeniu 
  tego procesu trybem próbnym można wykonać faktyczne usunięcie danych z dysku
  w Azure używając polecenia z flagą **--execute**. Cała instrukcja wykonania
  backupu oraz czyszczenia dysku znajduje się w **deploy/BACKUP.md**.
  

## Skala

Przetestowano cykl pobierania na pojedynczej dobie, którą wybrano losowo (20.10.2026r.).
Otrzymano poniższe liczby dotyczące pobranych danych:

- 34 mln wierszy TripUpdates
- 1,19 mln pozycji GPS, 584 pojazdy
- 0,7-0,8GB danych po deduplikacji i kompresji

Zbieranie danych trwa od 29.09.2026r. (stan na dzień 19.12.2026r.).