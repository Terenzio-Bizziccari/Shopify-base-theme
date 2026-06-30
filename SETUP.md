# Setup

Questo tema e pensato come base Shopify riutilizzabile. La localizzazione usa il sistema nativo di Shopify, senza redirect forzati e senza logiche custom aggressive basate sul browser.

## Installazione su un nuovo shop

1. Carica o collega il tema allo store Shopify.
2. Usa la preview prima della pubblicazione.
3. Configura menu, impostazioni tema, template e contenuti dal Theme Editor.
4. Pubblica solo dopo aver completato la checklist di lancio dello shop.

## Localizzazione e Markets

Il tema usa:

- `localization.available_languages`
- `localization.available_countries`
- `localization.language`
- `localization.country`
- `{% form 'localization' %}`
- gli oggetti Shopify `routes` per URL localizzate quando abilitate nello store

Il selettore manuale di lingua e paese/area geografica viene renderizzato in header e footer. Il selettore appare solo quando Shopify restituisce piu di una lingua disponibile o piu di un paese/area geografica disponibile.

## File lingua predisposti

Il tema include file locale storefront per:

- Inglese: `locales/en.default.json`
- Italiano: `locales/it.json`
- Francese: `locales/fr.json`
- Tedesco: `locales/de.json`
- Spagnolo: `locales/es.json`

La presenza dei file non pubblica automaticamente le lingue nello shop. Abilita ogni lingua da Shopify admin e configura contenuti tradotti o un flusso di traduzione compatibile.

## Shopify Markets

Paesi, aree geografiche, valute e mercati disponibili sono controllati da Shopify Markets. Configura Markets in Shopify admin prima di fare affidamento sul selettore paese/area geografica.

Il selettore paese/area geografica invia `country_code` tramite il form nativo di localizzazione Shopify. Shopify determina mercato attivo, valuta e comportamento delle URL in base alla configurazione Markets dello store.

## URL localizzate

Abilita lingue e URL localizzate da Shopify admin. Il tema usa oggetti route nativi come `routes.root_url`, `routes.search_url`, `routes.cart_url` e `routes.account_url`, quindi puo seguire il comportamento di localizzazione gestito da Shopify quando e attivo.

Gestisci i link menu dalla navigazione Shopify. Shopify gestisce il comportamento URL dello storefront in base a lingue pubblicate, domini e configurazione Markets.

## Autodetect paese o mercato

Questo tema non forza redirect paese e non promette geolocalizzazione automatica.

Il rilevamento automatico di paese o mercato dipende dal piano Shopify, dalla configurazione Shopify Markets, dai domini configurati e dalle feature di localizzazione disponibili per lo store. Mantieni sempre disponibile il selettore manuale, cosi i clienti possono scegliere lingua e paese/area geografica autonomamente.
