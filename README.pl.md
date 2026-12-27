# MidiDAL

[![en](https://img.shields.io/badge/lang-en-red.svg)](./README.md)
[![pl](https://img.shields.io/badge/lang-pl-green.svg)](./README.pl.md)

MidiDAL to projekt płytki drukowanej do samodzielnego montażu, inspirowany MIDIpalem firmy Mutable Instruments.
MIDIpal to niewielkie urządzenie, które przetwarza komunikaty MIDI.
Może na przykład działać jako arpeggiator, dzielić klawiaturę na strefy albo filtrować komunikaty z wybranych kanałów MIDI.

Jeśli chcecie poznać pozostałe możliwości urządzenia, zajrzyjcie do [instrukcji MIDIpal](https://pichenettes.github.io/mutable-instruments-diy-archive/midipal/manual/).
Na przestrzeni lat powstało kilka podobnych urządzeń, na przykład [MidiGAL](https://midisizer.com/midigal/) czy [Midibro](https://www.audiothingies.com/midibro/).

## Dlaczego powstał MidiDAL?

Kilka lat temu zapragnąłem zbudować urządzenie tego typu.
Zamówiłem płytkę oryginalnego MIDIpala, po czym okazało się, że ciężko o niektóre elementy do niej, w szczególności o ekran LCD 1×8.
Lutowanie mikrokontrolera w wersji SMD też może być wyzwaniem dla początkujących.

MidiGAL wykorzystuje mikrokontroler w wersji przewlekanej.
Na stronie projektu znalazłem schemat, ale zabrakło mi plików do wykonania płytki w formacie Eagle, KiCad lub Gerber.
Natomiast Midibro wygląda na projekt z założenia komercyjny.

Ostatecznie złożyłem MIDIpala z ekranem 2×8.
Udało mi się go jakoś osadzić dzięki kątowym listwom goldpin.

<!-- Tu dodam zdjęcie MIDIpala z ekranem 2×8. -->

Postanowiłem jednak narysować schemat od nowa i zaprojektować płytkę, którą łatwiej będzie złożyć początkującym.
Wszystkie elementy są przewlekane, a ekran jest łatwo dostępny.
Mikrokontroler ATmega jest zasilany napięciem 5 V, odpowiednim do pracy z kwarcem 20 MHz.
Z MidiGALa zaczerpnąłem pomysł dodania zewnętrznej pamięci EEPROM.

## Wersja 0.1

W tej chwili znajdziecie tu wersję 0.1 płytki, na której przetestowałem oryginalny wsad MIDIpala, jednak jeszcze nie wlutowałem EEPROMu i nie przetestowałem innych wsadów wykorzystujących go.

## Licencja

Sławomir "Dalton" Krysztowiak ([daltonlabs.pl](https://daltonlabs.pl/))
udostępnia schemat i projekt płytki drukowanej MidiDAL na licencji
[Creative Commons Uznanie autorstwa – Na tych samych warunkach 4.0 Międzynarodowe](https://creativecommons.org/licenses/by-sa/4.0/deed.pl)
(CC BY-SA 4.0). Pełny tekst licencji w języku angielskim znajduje się w pliku [LICENSE](LICENSE).

Definicje elementów z zewnętrznych bibliotek osadzone w plikach Eagle zachowują
własne warunki licencyjne. Biblioteka [SparkFun-Switches](https://github.com/sparkfun/SparkFun-Eagle-Libraries)
użyta dla przycisku S2 jest również dostępna na licencji CC BY-SA 4.0.

Robert Wołgajew (prowadzi bardzo ciekawą stronę [Synth Restorer](https://synthrestorer.com/pl/)),
autor biblioteki wyświetlacza `RW_Artronic_2x8`, wyraził zgodę
na udostępnienie projektu MidiDAL wraz z jego biblioteką osadzoną w plikach Eagle.

## Autorstwo

Schemat i płytkę MidiDAL zaprojektowałem bez udziału AI.
Codex od OpenAI pomógł mi w redakcji tego README i tłumaczeniu go na język angielski.
