# Ejemplos de consumo

El repo tiene un ejemplo ejecutable por lenguaje:

| Lenguaje | Archivo | Librería |
|----------|---------|----------|
| Python | `python/tasas.py` | `requests` |
| JavaScript | `javascript/tasas.js` | `fetch` nativo (Node 18+) |
| PHP | `php/tasas.php` | `cURL` nativo |
| cURL | `curl/ejemplos.sh` | terminal |
| Webhooks | `webhooks/receptor.py` | HMAC `X-Signature-256` |

## Quickstart (Python)

```bash
pip install requests
export JAGMEDIA_API_KEY="jmg_tu_api_key"
python python/tasas.py
```

## Ver respuestas sin registrarse

La carpeta `samples/` tiene JSON reales capturados de la API — así
se ve exactamente lo que devuelve cada endpoint antes de integrar.
