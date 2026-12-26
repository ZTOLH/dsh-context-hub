[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Centrum kontekstu

Jedna wtyczka łącząca kompresję kontekstu, pamięć i analizy w jednym pakiecie dla DeepSeek Harness (DSH): jednorazowa instalacja, czysty JavaScript ESM po stronie hosta bez budowania, dane w lokalnym SQLite.

## Główne funkcje

- Pamięć: przy turn/end bieżący model wydobywa ustrukturyzowane wspomnienia, które przechodzą 5 kryteriów jakości przed zapisem do SQLite
- Odzyskiwanie: hybrydowe punktowanie słowa kluczowe + FTS5 trigram z rozszerzeniem synonimów, wagami zakresu i zanikiem czasowym, opcjonalnie z podobieństwem wektorowym; wstrzykiwane w kolejnym stepie jako 'wyłącznie do odniesienia'
- Kompresja: wykorzystuje natywną kompaktyzację DSH; przy compactor: hub owija summarize() i zapisuje streszczenia jako wspomnienia możliwe do przeszukania
- Przywracanie: przeszukiwanie pełnego dziennika wraz ze zwiniętymi fragmentami, przywracanie po zakresie seq, po streszczeniu lub odwracalne unfold na N kroków
- Analizy i audyt: zużycie tokenów, znacznik watermark, skład pamięci, miękkie usuwanie, łańcuch audytu, eksport JSON, graf relacji i indeks wiadomości
- Ścisły budżet: limit 1200 tokenów i 4000 ms na odzyskiwanie; panel w 7 językach z natychmiastową zmianą

## Szybki start

Instalacja (npm, pakiet slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Lub przez Marketplace → Add Index → Context Hub; obsługiwany jest też katalog lokalny lub .tgz z zależnościami.
Przeładowanie po edycji kodu bez reinstalacji: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Polecenia: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Wymagania systemowe

DeepSeek Harness z obsługą pakietów; Node.js/npm do instalacji; lokalne wektory wymagają `cd embed && npm install --ignore-scripts`.

## Uwagi

- `parameters` / `output.schema` w ctx.tools.register muszą być standardowym JSON Schema (tablica `required: [...]`).
- Pełna dokumentacja i specyfikacje są po chińsku i angielsku w docs/ i docs/i18n/.

## Licencja i autorstwo

Zob. LICENSE w repozytorium; opublikowano na npm jako dsh-context-hub.

---

Szczegóły, zrzuty ekranu i uwagi techniczne znajdziesz w [Pełna dokumentacja po chińsku](../../../README.md)

