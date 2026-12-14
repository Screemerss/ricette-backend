# ricette-backend

**API che genera ricette italiane con l'intelligenza artificiale.**
Di **screemerssoftware**.

È un piccolo server FastAPI che chiede le ricette a un modello Llama 3.1 tramite [Groq](https://groq.com). Ha queste protezioni:
- tiene in cache le ricette già generate;
- limita le richieste a una ogni 10 secondi e a 3 al giorno per utente.

## Endpoint

| Metodo | Percorso | Cosa fa |
|---|---|---|
| `POST` | `/generate` | `{"prompt": "pasta alla norma", "user_id": "abc"}` → ricetta |
| `GET` | `/status` | controlla che il server sia acceso |

La documentazione interattiva è su `/docs`.

## Avvio

```powershell
pip install -r requirements.txt
$env:GROQ_API_KEY = "la-tua-chiave"
uvicorn main:app --reload
```

Su Railway o Heroku il `Procfile` è già pronto: imposta `GROQ_API_KEY` nelle variabili d'ambiente e non scriverla mai nel codice.

## ☕ Sostieni il progetto

[![Sostienimi su Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/screemerss)

## Licenza

[MIT](LICENSE)
