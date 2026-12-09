# Double Drop – wersja testowa dla DJ-ów

Aplikacja szuka w Twojej bibliotece **Rekordboxa** par kawałków drum and bass do double dropu
(zgodna tonacja, tempo, rytm i klimat) i uczy się z Twoich ocen, co Ci pasuje.
Działa tylko na Twoim komputerze. Rekordboxa tylko czyta, nic w nim nie zmienia.

## ⬇️ Pobierz

**[DoubleDrop-test.zip](https://github.com/PawmelMeller/doubledrop-paczka/raw/main/DoubleDrop-test.zip)** (ok. 50 KB, resztę aplikacja pobierze sama)

## Czego potrzebujesz
- Windows 10 lub 11 albo Mac (macOS 12+, wersja na Maca jest świeża i dopiero testowana)
- Rekordbox 6 lub 7 z przeanalizowaną biblioteką (najlepiej z analizą fraz)
- internet przy pierwszym uruchomieniu i ok. 2 GB wolnego miejsca

## Instalacja (raz)
1. Kliknij prawym na pobrany ZIP → **Wyodrębnij wszystko** → np. na Pulpit. Nie uruchamiaj niczego z wnętrza ZIP-a.
2. W wypakowanym folderze kliknij dwa razy **start.bat**.
3. Jeśli Windows pokaże „System Windows ochronił ten komputer”: **Więcej informacji** → **Uruchom mimo to**.
4. Za pierwszym razem czarne okno samo pobiera ok. 1,5 GB (Python, biblioteki, model rozpoznawania klimatu)
   i instaluje. Zwykle 5–20 minut, zależnie od internetu. Potem otworzy się przeglądarka z aplikacją.
   **Po pobraniu modelu (100%) okno przez 1–2 minuty nic nie pisze – to normalne, nie zamykaj go.**
   Koniec instalacji widać po napisie „Instalacja zakonczona”.
   Jeśli coś przerwie instalację, uruchom start.bat jeszcze raz.

## Uruchamianie
Aplikacja **sama się aktualizuje**: przy każdym uruchomieniu start.bat sprawdza, czy na tej stronie jest nowa wersja, i ją pobiera (Twoje oceny zostają). Kto ma paczkę sprzed 8.12.2026 wieczorem, musi raz pobrać ją ręcznie.

Dwa razy **start.bat**. Czarnego okna nie zamykaj, dopóki korzystasz z aplikacji – zamknięcie okna wyłącza aplikację.

## Pierwsze kroki
1. Kliknij **Import z Rekordboxa** (przy pierwszym uruchomieniu ten przycisk na górze świeci i pulsuje). Aplikacja sama znajdzie bazę Rekordboxa,
   wczyta bibliotekę i przeanalizuje kawałki: drop, tonację, 4x4 i klimat.
   **To trwa ok. 20–30 s na kawałek** (500 kawałków ≈ 3–4 godziny), ale tylko raz. Można w tym czasie
   korzystać z komputera; postęp widać na przycisku. Po przerwaniu analiza wznowi się od miejsca, w którym stanęła.
2. Zakładka **Graj**: słuchasz pary i oceniasz. Aplikacja zaczyna od zera i uczy się Twojego gustu.
3. Kawałki bez pliku na dysku albo z niepewnym dropem są pomijane. Nic nie trzeba poprawiać ręcznie.

## Klimat
Po analizie aplikacja sama rozpoznaje klimat kawałków z dźwięku (mroczne / melodyjne / bez wyraźnego).
Filtr **Klimat** w prawym górnym rogu wybiera, co miksujesz. Klimat liczy się względem całej biblioteki,
więc potrzeba min. 20 przeanalizowanych kawałków. Jeśli się nie zgadzasz – popraw tagiem w zakładce Tagi.

## Gdzie są moje dane
Oceny i analiza: `C:\Users\<Ty>\DoubleDrop`. Żeby wszystko usunąć, skasuj ten folder i wypakowany folder aplikacji.

## Coś nie działa?
Zrób zdjęcie czarnego okna (albo ekranu) i wyślij mi. Napisz też, jaką masz wersję Rekordboxa.

## Mac
Po rozpakowaniu kliknij **prawym** na `start.command` → **Otwórz** → **Otwórz**. Reszta jak wyżej (instrukcja: `INSTRUKCJA-mac.txt`). Jeśli coś pójdzie nie tak, zrób zrzut okna Terminala i wyślij.
