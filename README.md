# CloudCode Studio

Tworzymy narzędzia Veyrelo do sprawdzania katalogów przed importem do sklepu. Własne pliki CSV można przeanalizować lokalnie w przeglądarce.

- [Porównaj ceny po SKU lub EAN](https://soliddigitalpolska-create.github.io/solid-digital-probki250-13/veyrelo/porownanie-cen/). Sprawdź, co zmieniło się między eksportem sklepu a cennikiem dostawcy. Jeśli dostawca używa własnych SKU, wypróbuj przykład po EAN.
- [Sprawdź katalog CSV](https://soliddigitalpolska-create.github.io/solid-digital-probki250-13/veyrelo/csv/). Znajdź duplikaty SKU, błędne ceny i powiązania wariantów. Z wyniku możesz przygotować szkic zapytania.
- [Zobacz próbę importu WooCommerce](https://soliddigitalpolska-create.github.io/solid-digital-probki250-13/veyrelo/maly-import-woocommerce/#proba). Pobierz fikcyjne dane wejściowe i wynik próby pięciu produktów.
- [Sprawdź promocje i ceny bazowe Shopera](https://soliddigitalpolska-create.github.io/solid-digital-probki250-13/veyrelo/proba-xml-ceny-shoper/). Porównaj dwa XML i eksport CSV sklepu. [Pobierz pliki i raport](https://github.com/soliddigitalpolska-create/solid-digital-probki250-13/releases/tag/veyrelo-shoper-proba-2026-12-03).

- [Sprawdź duplikaty przed importem do Base](https://soliddigitalpolska-create.github.io/solid-digital-probki250-13/veyrelo/kontrola-identyfikatorow/). Porównaj SKU i EAN z arkusza oraz katalogu.

[Pobierz 15 fikcyjnych prób i przykładowe karty ustaleń](https://github.com/soliddigitalpolska-create/solid-digital-probki250-13/releases/tag/veyrelo-karta-ustalen-2026-12-04). Zestaw obejmuje WooCommerce, Shoper i Base. Każda próba ma dane wejściowe, raport i listę pytań do rozstrzygnięcia.

**English** · [Compare CSV prices by SKU or GTIN](https://soliddigitalpolska-create.github.io/solid-digital-probki250-13/veyrelo/porownanie-cen/en/). Runs locally in your browser and supports prices in PLN.

**Próba WooCommerce** · Dwie ceny pod jednym EAN wstrzymały aktualizację wariantu. Po potwierdzeniu opakowania testowy import zapisał 24,90 zł i zachował SKU. [Zobacz próbę i pobierz pliki](https://soliddigitalpolska-create.github.io/solid-digital-probki250-13/veyrelo/aktualizacja-cen-po-ean/#duplikat-ean) · [English guide](https://soliddigitalpolska-create.github.io/solid-digital-probki250-13/veyrelo/aktualizacja-cen-po-ean/en/) · [CLI z raportem HTML i JSON](https://github.com/soliddigitalpolska-create/solid-digital-probki250-13/releases/tag/veyrelo-cli-1.2.3-2026-12-03).

**Próba dopasowania po SKU** · Ten sam kod magazynowy oznaczał sztukę i karton. Raport odnalazł różne EAN, wskazał linie w obu plikach i wstrzymał zmianę ceny. [Raport i dwa pliki CSV](https://soliddigitalpolska-create.github.io/solid-digital-probki250-13/veyrelo/aktualizacja-cen-po-ean/#konflikt-sku).

**Kontrola po imporcie** · Porównaj eksport przed aktualizacją, plan zmian i świeży eksport z WooCommerce. [Sprawdź trzy pliki lokalnie](https://soliddigitalpolska-create.github.io/solid-digital-probki250-13/veyrelo/kontrola-importu/) · [Import check in English](https://soliddigitalpolska-create.github.io/solid-digital-probki250-13/veyrelo/kontrola-importu/en/) · [Zobacz, kiedy zmiana regularnej ceny usuwa cenę promocyjną](https://soliddigitalpolska-create.github.io/solid-digital-probki250-13/veyrelo/aktualizacja-cen-woocommerce/#promocja-a-cena-regularna).

[Pobierz paczkę z testu cen WooCommerce](https://github.com/soliddigitalpolska-create/solid-digital-probki250-13/releases/tag/veyrelo-ceny-przyklad-2026-12-03). Wydanie zawiera dwa przykładowe cenniki, raport i wynik importu w sklepie testowym.

[Repozytorium i dokumentacja](https://github.com/soliddigitalpolska-create/solid-digital-probki250-13/tree/main/veyrelo) · [Diagnoza przykładowych plików katalogu](https://soliddigitalpolska-create.github.io/solid-digital-probki250-13/cloudcode-pilots/#diagnoza-katalogu)

[Zadaj publiczne pytanie techniczne / Ask a public technical question](https://github.com/soliddigitalpolska-create/soliddigitalpolska-create/issues/new/choose). Pytania o wycenę i pliki sklepu kieruj przez link do diagnozy.
