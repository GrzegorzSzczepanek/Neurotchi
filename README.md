<div align="center">

# NEUROtchi

**Neurofeedback alfa na konsumenckim czepku EEG, z neuronkiem, który rośnie razem z treningiem.**

Flutter · macOS i Android · BrainAccess MAXI, MIDI, MINI · wszystkie dane zostają na urządzeniu

<img src="docs/images/macos_dom.png" alt="Ekran główny aplikacji na macOS" width="720">

</div>

> Prototyp edukacyjny, który powstał jako projekt inżynierski. To nie jest wyrób medyczny, terapia ani diagnoza.
> Poprawność techniczną toru sprawdzono, skuteczności treningu nie badano.

## Spis treści

- [Co to robi](#co-to-robi)
- [Ekrany](#ekrany)
- [Jak przebiega sesja](#jak-przebiega-sesja)
- [Przetwarzanie sygnału](#przetwarzanie-sygnału)
- [Architektura](#architektura)
- [Dane i prywatność](#dane-i-prywatność)
- [Uruchomienie](#uruchomienie)
- [Testy i pomiary](#testy-i-pomiary)
- [Wydanie](#wydanie)
- [Ograniczenia](#ograniczenia)
- [Dla maintainera](#dla-maintainera)

## Co to robi

Czepek EEG mierzy aktywność mózgu z elektrod potylicznych (domyślnie O1 i O2). Aplikacja liczy moc pasma alfa
(8 do 12 Hz), porównuje ją z Twoją kalibracją i pokazuje wynik na żywo. Gdy wskaźnik utrzyma się nad osobistym
progiem przez 1,5 s, neuronek dostaje nagrodę. Z łącznym czasem treningu rozwija się przez sześć stadiów.

- **Bez czepka też działa.** Tryb Demo generuje sygnał symulowany i pozwala przejść całą sesję.
- **Jeden potok w czystym Dart** dla obu platform, bez natywnych bibliotek DSP.
- **Kontrola jakości każdego okna.** Przy artefakcie trening się wstrzymuje i aplikacja mówi dlaczego.
- **Odtwarzalność.** Surowy sygnał i pełna konfiguracja przetwarzania są zapisane z każdą sesją.
- **Tryb badacza** z sygnałem na żywo, osią artefaktów, pomiarem opóźnień i eksportem.

## Ekrany

### macOS

| Trening | Artefakt wstrzymuje feedback |
|---|---|
| <img src="docs/images/macos_trening.png" alt="Trening alfa" width="420"> | <img src="docs/images/macos_trening_artefakt.png" alt="Artefakt ruchowy" width="420"> |
| **Wynik kalibracji** | **Podsumowanie sesji** |
| <img src="docs/images/macos_kalibracja_wynik.png" alt="Wynik kalibracji" width="420"> | <img src="docs/images/macos_podsumowanie.png" alt="Podsumowanie sesji" width="420"> |
| **Postęp** | **Tryb badacza** |
| <img src="docs/images/macos_postep.png" alt="Postęp i stadia neuronka" width="420"> | <img src="docs/images/macos_badacz.png" alt="Tryb badacza" width="420"> |

### Android

| Ekran główny | Kontakt elektrod | Kalibracja |
|:---:|:---:|:---:|
| <img src="docs/images/telefon_dom.png" alt="Ekran główny" width="250"> | <img src="docs/images/telefon_polaczenie.png" alt="Kontrola kontaktu" width="250"> | <img src="docs/images/telefon_kalibracja.png" alt="Ostatnia kalibracja" width="250"> |
| **Postęp** | **Tryb badacza** | **Ustawienia** |
| <img src="docs/images/telefon_postep.png" alt="Postęp" width="250"> | <img src="docs/images/telefon_badacz.png" alt="Tryb badacza" width="250"> | <img src="docs/images/telefon_ustawienia.png" alt="Ustawienia" width="250"> |

Poniżej ok. 900 dp szerokości obowiązuje układ telefonu, powyżej układ dwukolumnowy.

## Jak przebiega sesja

```mermaid
flowchart LR
    A[Instrukcja<br/>opcjonalna] --> B[Połączenie]
    B --> C[Kontakt elektrod<br/>stabilny 2 s]
    C --> D[Kalibracja<br/>oczy otwarte, 60 do 150 s]
    D --> E[Oczy zamknięte<br/>30 s]
    E --> F[Trening<br/>3 bloki po 3 min, przerwy 30 s]
    F --> G[Podsumowanie]
    F -. utrata połączenia, 3 próby co 15 s .-> B
```

1. **Kalibracja z oczami otwartymi** wyznacza linię bazową (medianę i MAD cechy) oraz próg sesji. Pierwsze 5 s
   jest pomijane, a krok trwa, aż zbierze się 47,7 s ważnego sygnału. Po 150 s bez tego trzeba ją powtórzyć.
2. **Oczy zamknięte** sprawdzają, czy moc alfa rośnie (stosunek co najmniej 1,2, najwyżej dwie powtórki).
3. **Trening.** W przerwie można ocenić poczucie kontroli w skali od 1 do 5. Niepełny blok nie wlicza się do wyniku.
4. **Po rozłączeniu** aplikacja łączy się ponownie, kalibruje od nowa i kontynuuje od kolejnego bloku.

W Ustawieniach jest **krótki tryb testowy** (2 bloki po 30 s), który służy do demonstracji, nie do treningu.

Stadia neuronka wg łącznego czasu ważnego sygnału:

| Stadium | soma | neuron | dwa neurony | mała sieć | większa sieć | sieć w zarysie mózgu |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| od minuty | 0 | 10 | 30 | 60 | 100 | 150 |

## Przetwarzanie sygnału

```mermaid
flowchart TD
    S[EEG 250 Hz] --> G{Surowe próbki:<br/>nasycenie, płaska linia, luka}
    G --> F[Butterworth 3 do 40 Hz, rząd 4, przyczynowy<br/>+ notch 50 Hz]
    F --> W[Okno 2 s co 64 próbki]
    W --> Q{Okno ważne?<br/>amplituda, skoki, mięśnie}
    Q -- nie --> N[Wynik neutralny<br/>i przyczyna na ekranie]
    Q -- tak --> P[Welch: moc alfa 8 do 12 Hz]
    P --> X["x = średnia ln((Pα + ε) / P0)"]
    X --> Z["z = (x − mediana) / max(1,4826·MAD, 0,05)"]
    Z --> Y["u = clip((z + 2) / 4), y = 0,1·u + 0,9·y"]
    Y --> R[Nagroda: y nad progiem przez 1,5 s]
```

| Kontrola | Warunek odrzucenia okna |
|---|---|
| Nasycenie | \|próbka\| ≥ 562 000 µV (pełna skala przy wzmocnieniu 8) |
| Płaska linia | rozstęp w oknie < 0,5 µV |
| Luka | brak próbek w numeracji (filtry są zerowane) |
| Amplituda | > 100 µV po filtrze |
| Skok | > 100 µV między kolejnymi próbkami |
| Mięśnie | udział 30 do 40 Hz > 25% mocy |

Próg sesji to 60. percentyl wygładzonego wskaźnika `y` z kalibracji. Po nagrodzie kolejna jest możliwa dopiero,
gdy `y` spadnie poniżej progu. Wartości progów to decyzje projektowe prototypu i wymagają walidacji na danych.
Wszystkie parametry są w [`processing_config.dart`](app/lib/core/dsp/processing_config.dart).

Podstawy metody: widmo Welcha ([Welch 1967](https://doi.org/10.1109/TAU.1967.1161901)), normalizacja przez MAD
([Leys i in. 2013](https://doi.org/10.1016/j.jesp.2013.03.013)), próg z pomiaru bazowego
([Enriquez-Geppert i in. 2017](https://doi.org/10.3389/fnhum.2017.00051)), reaktywność alfa
([Barry i in. 2007](https://doi.org/10.1016/j.clinph.2007.07.028)), raportowanie
([CRED-nf, Ros i in. 2020](https://doi.org/10.1093/brain/awaa009)).

## Architektura

```mermaid
flowchart LR
    H((Czepek EEG)) -- Bluetooth --> SDK
    subgraph SDK[SDK producenta]
        M[libbacore<br/>macOS, dart:ffi]
        K[BrainAccessKit<br/>Android, platform channel]
    end
    SDK --> SRC[EegSource]
    MOCK[Demo / Replay] --> SRC
    SRC --> DSP[core/dsp] --> CTRL[SessionController] --> UI[ui]
    CTRL --> DB[(SQLite)]
    SRC --> RAW[(surowe EEG<br/>CSV + JSON)]
```

Wszystkie źródła sygnału implementują [`EegSource`](app/lib/core/eeg/eeg_source.dart), więc nowe urządzenie
dodaje się bez zmian w reszcie aplikacji. Przebiegiem sesji steruje jeden automat stanów, a interfejs tylko
reaguje na zmiany fazy.

```
app/
  lib/core/eeg/       źródła: BrainAccess (macOS, Android), Mock, Replay
  lib/core/dsp/       filtry, Welch, potok alfa, kalibracja
  lib/core/session/   przebieg sesji, kontakt, ponowne łączenie
  lib/core/db/        SQLite, zapis surowego EEG, eksport
  lib/core/research/  pomiary dla trybu badacza
  lib/core/update/    sprawdzanie wydań na GitHubie
  lib/ui/             ekrany, motyw, neuronek
  test/               testy jednostkowe, golden, benchmarki
  tool/               narzędzia CLI do czepka
docs/diagrams/        diagramy (draw.io + PNG) i schemat bazy
scripts/              wydanie, pomiary, sonda SDK
third_party/          BrainAccessKit 2.2.0 (tylko jako część aplikacji)
vendor/               SDK dla macOS (poza gitem)
```

Szczegóły: [kontekst](docs/diagrams/kontekst.drawio.png), [komponenty](docs/diagrams/komponenty.drawio.png),
[przypadki użycia](docs/diagrams/przypadki_uzycia.drawio.png), [mapa ekranów](docs/diagrams/mapa_ekranow.drawio.png),
[stany sesji](docs/diagrams/stany_sesji_1_przebieg.drawio.png) i
[połączenia](docs/diagrams/stany_sesji_2_polaczony.drawio.png).

## Dane i prywatność

- Brak backendu, kont i danych identyfikujących użytkownika. Jedyne połączenie z internetem to opcjonalne
  sprawdzenie nowych wydań na GitHubie.
- SQLite przechowuje sesje, kalibracje, bloki, zdarzenia i statystyki. Schemat:
  [`schema.dbml`](docs/diagrams/schema.dbml) i [diagram](docs/diagrams/schema.png).
- Konfiguracje przetwarzania są niezmienne (wymuszają to wyzwalacze w bazie).
- Surowy EEG trafia do plików `raw/session{id}_seg{n}.csv` z opisem w JSON, zawsze, także dla odrzuconych okien.
- Eksport z trybu badacza: zdarzenia w TSV i surowy sygnał.

## Uruchomienie

### Wymagania

- Flutter 3.47.7 (Dart 3.13.5) lub nowszy zgodny.
- **macOS:** 12.0 lub nowszy, Apple Silicon, pełny Xcode.
- **Android:** 7.0 (API 24) lub nowszy, Android SDK.
- **SDK czepka** nie jest publicznie dostępne, trzeba je uzyskać od producenta:
  - macOS: BrainAccess Core 4.0.0 rozpakowany tak, żeby istniał plik
    `vendor/mac_os_testing/BrainAccessCore-4.0.0-macos/lib/libbacore.dylib`; zdejmij z niego kwarantannę (Gatekeeper),
  - Android: paczka jest w `third_party/`, Gradle sam ją rozpakowuje.

Bez czepka działa tryb Demo.

### macOS

```bash
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
```

```bash
sudo xcodebuild -runFirstLaunch
```

```bash
cd app && flutter run -d macos
```

### Android

```bash
cd app && flutter run -d <telefon>
```

Na czas treningu wyłącz wygaszanie ekranu w telefonie: przy wygaszonym ekranie przetwarzanie mocno zwalnia.

### Konfiguracja czepka

Ekran **Ustawienia** (z ekranu głównego):

- **Źródło:** Demo albo Czepek BrainAccess.
- **Szukaj czepka:** skan Bluetooth, jedno znalezione urządzenie wybiera się samo.
- **Biblioteka `libbacore`** (macOS): szukana automatycznie, ścieżkę można wpisać ręcznie.
- **Nazwy kanałów:** wg tabeli producenta albo ch1 do ch32.
- **Kanały treningowe:** domyślnie O1 i O2; BIAS ustawia się automatycznie.

## Testy i pomiary

```bash
cd app && flutter analyze
```

```bash
cd app && flutter test
```

`scripts/pomiary.sh` bez argumentu wypisuje dostępne pomiary. Dane referencyjne SciPy odtwarzają
`app/test/fixtures/generate_fixtures*.py`.

Wyniki z pracy inżynierskiej (listopad 2026, MacBook Air M3 i Pixel 9a, źródło symulowane, jeden przebieg):

| Pomiar | Wynik |
|---|---|
| Obliczenia na okno, 2 kanały (mediana / p95) | macOS 0,38 / 0,46 ms; Pixel 0,62 / 0,93 ms |
| Paczka do końca klatki interfejsu, Pixel (mediana / p95) | 20,8 / 29,9 ms |
| Próbka do werdyktu okna (mediana / p95) | 0,18 / 0,30 s |
| Różnica mocy alfa względem tej samej kaskady filtrów w SciPy | błąd względny 5,5·10⁻¹⁶ |
| Replay zapisanej sesji | identyczne okna i cechy |
| Zapis 60 min, 32 kanały (przyspieszony) | 900 000 z 900 000 próbek |
| Wykrycie artefaktów amplitudy, nasycenia i luk | poniżej 0,4 s |

Z czepkiem wykonano tylko krótkie sesje w skróconym protokole na jednej osobie. Na macOS alfa rosła po zamknięciu
oczu (stosunek 1,48 i 3,75), na Androidzie rytmu alfa nie potwierdzono jednoznacznie.

### Narzędzia czepka (macOS)

Z Terminal.app (potrzebne uprawnienie Bluetooth), w `app/`:

```bash
dart run tool/brainaccess_check.dart "BA MAXI 012" 15
```

```bash
dart run tool/brainaccess_record.dart "BA MAXI 012" 60 nagrania/sesja1
```

```bash
dart run tool/channel_activity.dart nagrania/sesja1 5
```

Sonda SDK w Pythonie, wyniki w [`fakty_brainaccess.md`](scripts/brainaccess_probe/fakty_brainaccess.md):

```bash
python3 -u scripts/brainaccess_probe/probe.py --device "BA MAXI 012" --seconds 60 --accel --tag _head
```

## Wydanie

1. Podnieś `version` w `app/pubspec.yaml`, zacommituj i wypchnij.
2. Uruchom `scripts/release.sh` (wymaga zalogowanego `gh`): buduje macOS i APK i tworzy wydanie `v<wersja>`.

Instalacja z wydania: na macOS rozpakuj, prawy klik, **Otwórz** (aplikacja nie jest podpisana). Na Androidzie zainstaluj APK.

## Ograniczenia

- Skuteczności treningu i użyteczności nie badano na użytkownikach.
- Wykrywany jest jeden stan (podwyższona alfa), bez klasyfikacji stanów mentalnych.
- Krótki impuls o amplitudzie ok. 300 µV nie jest wykrywany, bo progi działają po filtrze.
- Strażnik ciszy (3 s bez próbek) jest tylko na macOS; Android polega na stanie z SDK.
- Aplikacja nie blokuje wygaszania ekranu.
- Brak wykresów trendu, sortowania historii, usuwania danych, kopii zapasowej, dźwięku i tłumaczeń.
- Opóźnienia Bluetooth nie zmierzono.

Możliwe kierunki: walidacja progów na nagraniach z celowymi artefaktami, indywidualne pasmo alfa, filtry o niższym
opóźnieniu ([Smetanin i in. 2020](https://doi.org/10.1088/1741-2552/ab890f)), badanie z grupą kontrolną.

## Dla maintainera

- **Podpis Androida:** APK release jest podpisany kluczem debug (`app/android/app/build.gradle.kts`). Klucz jest inny
  na każdym komputerze, więc do aktualizacji zainstalowanej aplikacji potrzebny jest ten sam `debug.keystore`
  albo własny klucz.
- **macOS:** brak podpisu Developer ID i notaryzacji.
- **Aktualizacje:** repozytorium jest wpisane w [`update_checker.dart`](app/lib/core/update/update_checker.dart).
  Repo prywatne wymaga tokenu z prawem odczytu (pole w Ustawieniach).
- **Badania z ludźmi** wymagają zgody komisji bioetycznej i świadomej zgody uczestników.

## Licencja

[MIT](LICENSE). SDK BrainAccess i BrainAccessKit mają własne warunki producenta. Czcionka Press Start 2P: SIL OFL.
