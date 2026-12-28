# Ask Calvin

A small static website: an AI chatbot that roleplays **John Calvin**, answering
questions from his theological perspective — grounded in the *Institutes of the
Christian Religion* (1559), his commentaries, sermons, and letters.

## How it works

- **No backend, no accounts, no database.** One static `index.html`.
- **Bring your own key:** visitors paste their own OpenAI API key. It is stored
  only in their browser's `localStorage` and sent only to `api.openai.com`
  directly from the browser.
- Model: `gpt-4o-mini` via the Chat Completions API, with streaming responses.
- Deployed as a Render Static Site, auto-deploying from `main`.

## Disclaimer

An AI portrayal for study and edification — not Calvin's actual words.
For those, read the *Institutes* themselves. Soli Deo Gloria.
