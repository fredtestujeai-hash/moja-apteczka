# Moja Apteczka

Domowa apteczka w przeglądarce — dla Ciebie i Twoich bliskich.
Przypomina o kończącej się ważności i malejącym zapasie, prowadzi listę zakupów.

**Demo:** <https://fredtestujeai-hash.github.io/moja-apteczka/>

## Pliki

| Plik | Opis |
|---|---|
| `index.html` | cała aplikacja — jeden plik, bez zależności zewnętrznych |
| `leki.json` | baza leków z Rejestru Produktów Leczniczych (19 003 produkty, 64 267 kodów EAN) |
| `.nojekyll` | wyłącza przetwarzanie przez Jekylla na GitHub Pages |

## Baza leków

Nazwy leków bez recepty (2 448 pozycji) są wbudowane w `index.html` i działają
od razu, także bez internetu. Pełny indeks — leki na receptę i kody kreskowe —
siedzi w `leki.json` i doczytuje się dopiero przy pierwszym skanie kodu lub
nieznanej nazwie, a potem zostaje w pamięci przeglądarki (IndexedDB).

Źródło: [Rejestr Produktów Leczniczych](https://rejestry.ezdrowie.gov.pl/rpl/),
publikowany przez Centrum e-Zdrowia. Stan bazy: **16 sierpnia 2026**.

## Dane

Wersja na GitHub Pages działa **wyłącznie lokalnie** — dane trzyma w pamięci
przeglądarki na Twoim urządzeniu i nigdzie ich nie wysyła. Synchronizacja między
urządzeniami włącza się sama tylko wtedy, gdy aplikacja jest serwowana z
`serve.ps1` w sieci domowej.

## Zastrzeżenie

Aplikacja pomaga pilnować terminów i zapasów. **Nie jest poradą medyczną**
ani narzędziem diagnostycznym. Informacje o substancjach czynnych pochodzą
z rejestru urzędowego, ale zawsze sprawdzaj ulotkę dołączoną do opakowania.
