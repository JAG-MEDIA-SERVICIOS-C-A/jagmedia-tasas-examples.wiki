# JAG-Media · API de Tasas de Cambio de Venezuela

**Por qué existe:** conseguir la tasa del día en Venezuela significa revisar
el BCV, varios exchanges P2P y grupos de Telegram — datos dispersos, en
formatos distintos, sin garantía de verdad. Esta API nació para resolver
eso: **una sola fuente calculada, auditada y entregada por endpoint**.

## Qué es

Una API REST que consolida en tiempo real:

- **BCV oficial** — USD, EUR, CNY, TRY, RUB + tasas bancarias
- **Binance Spot** — BTC, ETH, BNB
- **Binance/OKX/Bybit P2P** — referencia USDT/VES con filtros anti-spoofing
- **Paralelo** — referencias externas del mercado informal
- **P2P consolidado** — mediana de puntos medios (metodología pública)

## Lo que NO es

- No es un exchange — no compras ni vendes divisas aquí
- No es una app móvil — es una API para integrar en sistemas
- No promete SLA ni uptime formal — es honesto sobre lo que entrega
- No cobra en dólares hoy — solo C2P BDV en bolívares

## El diferenciador

La mayoría de referencias P2P en Venezuela son screenshots de grupos.
Nosotros publicamos la **metodología completa**:
`jagmedia.com.ve/metodologia.php` — filtros anti-spoofing por anuncio,
mediana de 5 anuncios válidos por exchange, mediana entre exchanges.

## Empezar

- **Crear cuenta gratis:** `jagmedia.com.ve/registro.php`
- **Documentación:** `jagmedia.com.ve/api-docs.php`
- **Precios:** `jagmedia.com.ve/precios.php`
- **Ejemplos:** este repo (`python/`, `javascript/`, `php/`, `curl/`, `webhooks/`)
- **Colección Postman:** `postman/JAG-Media-Tasas.postman_collection.json` — importable
- **Respuestas reales:** `samples/` — JSON capturados en vivo sin registrarse
- **Códigos de error:** `ERRORS.md` — 401/403/422/429/503 documentados

## Contacto

`jagmediaserviciosca@gmail.com` · `+58 412 8980409` · `jagmedia.com.ve`
