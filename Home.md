# Inteligentna taksówka
===========

## Język projektu:
- HTML5
- JavaScript

## Pakiety:
- Web Speech Api
- Node.js
- Thesaurus API

## Działanie:
Po uruchomieniu aplikacji losowo generowany jest graf, który zostaje przenoszony do tablicy tworząc mapę ulic.
Po podaniu (głosowo) ciągu działań w języku angielskim (ciąg ulic, zakrętów lub ulicy docelowej) zdanie jest parsowane (rozbijane na częsci zdania) i interpretowane przy pomocy słownika synonimów.
Przetworzony rozkaz zostaje wykonywany dodawany jest do kolejki rozkazów lub zostaje zwrócony (głosowo) komunikat błędu. Rozkazy zgodnie z kolejnością są wykonywane przez agenta, który porusza się po wsześniej wygenerowanej mapie.  