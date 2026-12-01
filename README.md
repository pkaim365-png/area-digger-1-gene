# AreaDigger (Fabric 1.21.11)

Mod kliencki, ktory kopie prostopadloscian np. 13x13x5. Dziala w fazach:
  Faza 0 - USTAWIENIE: postac centruje sie na srodku bloku, na ktorym stoi, plynnie ustawia kat patrzenia
           yaw = kierunek kopania (np. 90.0 przy patrzeniu na zachod) / pitch 33.0 i idzie w PRAWO do ostatniej kolumny
           obszaru, kopiac blok pod celownikiem.
  Faza 1 - PIERWSZY RZAD: 1 blok do przodu, centrowanie na srodku bloku, kat yaw = kierunek kopania / pitch 16.0,
           przejscie w LEWO do kolumny 0 z kopaniem pod celownikiem. Na koncu staje i dokopuje.
  Faza 2 - KOLEJNE RZEDY: 2 bloki do przodu, centrowanie, ten sam kat (pitch 16.0), przejscie w druga strone
           (prawo, lewo, prawo...) z kopaniem - az do ostatniego rzedu. Mod NIE sprawdza, czy na poziomie nog i glowy sa
           jeszcze bloki - zawsze robi caly przelot (bez pomijania i bez powtorzen).
  Faza 3 - DALEKI ROG: idzie do dalekiego prawego rogu, centruje sie na srodku bloku i plynnie patrzy idealnie w gore.
  Faza 4 - GORNE WARSTWY: glowa zablokowana prosto w gore, postac chodzi wezykiem po calym obszarze i kopie tylko bloki nad soba.
  Faza 5 - POWROT: postac wraca w miejsce, z ktorego zaczela (gdzie wpisano /dig start).
  Faza 6 - CZEKANIE (petla): czeka az obszar sie odnowi i zaczyna od fazy 0.
Mod kopie JEDEN generator: /dig start 13 13 5 od razu startuje (bez okna ustawien).
Dla wysokosci <= 2 nie ma gornych warstw - po fazie 2 od razu powrot.
Stale w Digger.java: PH0_PITCH (33), SWEEP_PITCH (16), ROW_STEP (2), REPAIR_MINUTES (15),
AREA_AHEAD (1 = stoisz tuz PRZED obszarem; 0 = stoisz juz w pierwszym rzedzie).

## Budowanie JAR-a
### Sposob A - lokalnie (Windows)
1. Zainstaluj JDK 21 lub nowszy (np. Temurin: adoptium.net).
2. Otworz CMD w tym folderze i wpisz:  gradlew.bat build
3. Gotowy plik: build\libs\areadigger-1.0.0.jar  (NIE ten z "-sources")

### Sposob B - bez instalowania czegokolwiek (GitHub Actions)
1. Zaloz darmowe konto na github.com i nowe repozytorium.
2. Wgraj do niego CALA zawartosc tego folderu (razem z ukrytym folderem .github).
3. Zakladka Actions -> workflow "build" -> po zakonczeniu pobierz "Artifacts" -> w srodku areadigger-1.0.0.jar

## Instalacja
Minecraft 1.21.11 + Fabric Loader + Fabric API (1.21.11). JAR wrzuc do .minecraft/mods

## Uzycie
Praca w tle: mod dziala tez, gdy okno Minecrafta jest w tle (przelaczone na inne okno). W grze wylacz pauze po utracie fokusu: F3+P (inaczej w grze jednoosobowej swiat sie zatrzyma).
Stan w LEWYM rogu obszaru (domyslnie jeden blok przed nim), twarza w kierunku kopania (podloga pod toba i pod obszarem ma istniec). Dalej mod robi wszystko sam (fazy 0-7 powyzej):
  /dig start 13 13 5     dlugosc (przed siebie) x szerokosc (w prawo) x wysokosc (w gore, max 6)
  /dig start             to samo co 25 25 5
  /dig stop              stop
  (po skonczeniu kopania postac sama wraca w miejsce, z ktorego zaczela)
  /dig status            postep
  /dig config            aktualne ustawienia

Ustawienia (zapisuja sie same w config/areadigger.json):
  /dig eat true|false          Auto Eat (jedzenie z hotbara)
  /dig eatlevel 14             jedz gdy glod <= 14 (0-20)
  (Auto Repair: mod zawsze wpisuje /repair - od razu po starcie i potem co 15 minut; nie ma ustawien)
  /dig repairpct 20            prog wytrzymalosci w % (dla Auto Replace)
  /dig loop true|false         petla (domyslnie WLACZONA): po skonczeniu wraca, czeka az obszar sie odnowi i kopie od nowa
  /dig looppct 75              nowy cykl startuje gdy tyle % obszaru znow jest wypelnione (domyslnie 75)
  /dig replace true|false      Auto Replace (zamiana kilofa na lepszy z hotbara)
  /dig timer 1 5 /sell all     timer 1: komenda co 5 minut
  /dig timer 1 off             wylacz timer (sa 3 timery)
