# NEUROtchi

Aplikacja do neurofeedbacku alfa na konsumenckim czepku EEG (BrainAccess MAXI, MIDI, MINI).
Flutter na macOS i Androida, jeden potok DSP w Dart, BrainAccess SDK (biblioteka C na macOS,
Kotlin SDK na Androidzie). Powstała jako projekt inżynierski.

## Struktura

```
app/                        aplikacja Flutter (macOS, Android)
  lib/core/eeg/               EegSource, StreamItem, Mock, Replay, BrainAccess
  lib/core/dsp/               filtr, Welch, potok alfa, kalibracja, mapowanie, nagroda
  lib/core/session/           sesja: kontakt, kalibracja, bloki, przerwy, ponowne łączenie
  lib/core/db/                SQLite, zapis sesji i surowego EEG
  lib/core/update/            sprawdzanie nowych wydań na GitHubie
  lib/ui/                     ekrany, motyw, maskotka
  test/                       testy jednostkowe, golden, benchmarki (test/benchmark)
  tool/                       narzędzia CLI do czepka
docs/diagrams/              architektura, przypadki użycia, stany sesji, DSP, model danych
scripts/                    release.sh, pomiary.sh, sonda SDK BrainAccess
third_party/                BrainAccessKit 2.2.0 (Android); licencja: tylko jako część aplikacji
vendor/                     BrainAccess SDK dla macOS (poza gitem)
```

## Wymagania

- Flutter z Dart >= 3.13.5.
- macOS: pełny Xcode z App Store (`flutter build macos` nie działa na samych Command Line Tools).
- Android: Android SDK.
- BrainAccess Core SDK 4.0.0 dla macOS (od producenta czepka), rozpakowany tak, żeby istniał plik
  `vendor/mac_os_testing/BrainAccessCore-4.0.0-macos/lib/libbacore.dylib`. Potrzebny do buildu macOS
  i testów czepka; bez niego testy `libbacore` są pomijane. Po pobraniu zdejmij kwarantannę (Gatekeeper).

```
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -runFirstLaunch
flutter doctor
```

## Uruchomienie

```
cd app && flutter run -d macos
cd app && flutter run -d <telefon>
```

Konfiguracja czepka jest w aplikacji, na ekranie Ustawienia (ikona koła zębatego):

- Źródło: Demo (sygnał symulowany) albo Czepek BrainAccess.
- Szukaj czepka: skanuje Bluetooth i zapamiętuje urządzenie (jedno znalezione wybiera się samo).
- Biblioteka `libbacore` (tylko macOS): szukana automatycznie (`vendor/`, pakiet aplikacji), ścieżkę można wpisać ręcznie.
- Nazwy kanałów: wg tabeli producenta albo numery ch1..ch32.
- Kanały treningowe: wybór kanałów z kontaktem dla każdego protokołu; BIAS ustawiany jest automatycznie.

Na macOS `libbacore.dylib` jest dołączana do pakietu przy każdym buildzie (faza „Embed libbacore”),
więc gotowy `.app` działa samodzielnie. Na Androidzie czepek obsługuje most `BrainAccessBridge.kt`;
Gradle sam rozpakowuje bibliotekę z `third_party/` do `vendor/android/libs`.

## Testy

```
cd app && flutter analyze
cd app && flutter test
```

Fixtures DSP odtwarzają `app/test/fixtures/generate_fixtures*.py` (SciPy).
Pomiary jakości i wydajności: `scripts/pomiary.sh` (bez argumentu wypisuje listę).

## Wydanie

1. Podnieś `version` w `app/pubspec.yaml`, zacommituj i wypchnij.
2. `scripts/release.sh` (wymaga zalogowanego `gh`): buduje macOS i APK i tworzy wydanie `v<wersja>`.

## Do przejęcia przez maintainera

- APK release jest podpisany kluczem debug (`app/android/app/build.gradle.kts`). Debug key jest inny na
  każdym komputerze, więc APK zbudowany gdzie indziej nie zaktualizuje zainstalowanej aplikacji.
  Do przekazania `~/.android/debug.keystore` albo do skonfigurowania własny klucz.
- Aplikacja macOS nie jest podpisana Developer ID ani notaryzowana (pierwsze otwarcie: prawy klik, Otwórz).
- Sprawdzanie aktualizacji ma wpisane repozytorium `GrzegorzSzczepanek/Neurotchi`
  (`app/lib/core/update/update_checker.dart`); zmień po przeniesieniu repo. Repo prywatne wymaga tokenu.

## Narzędzia czepka (macOS)

Z Terminal.app (uprawnienie Bluetooth), w `app/`:

```
dart run tool/brainaccess_check.dart "BA MAXI 012" 15
dart run tool/brainaccess_record.dart "BA MAXI 012" 60 nagrania/sesja1
dart run tool/channel_activity.dart nagrania/sesja1 5
```

Sonda SDK (Python, ctypes), wyniki opisane w `scripts/brainaccess_probe/fakty_brainaccess.md`:

```
python3 -u scripts/brainaccess_probe/probe.py --device "BA MAXI 012" --seconds 60 --accel --tag _head
python3 scripts/brainaccess_probe/analyze.py --tag _head
python3 -u scripts/brainaccess_probe/disconnect_test.py --device "BA MAXI 012"
```
