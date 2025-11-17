# Was habe ich gemacht?

## was bedeutet LLM?
LLM bedeutet large language Model also grosses sprachmodel

## Was ist der unterschied zwischen einem Chatbot mit KI und ohne?
Der unterschied ist, dass ohne KI der Chatbot gezielten antworten folgt aber mit KI kann der Chatbot auch andere fragen beantworten kann. Ohne KI beantwortet der Chatbot nur fragen die man auch einprogrammiert hat.
![alt text](image-2.png)

## Anforderungen

### Python

Ein extrem schneller Paket- und Projektmanager für Python, geschrieben in Rust.

https://docs.astral.sh/uv/#__tabbed_1_2

1. uv installieren
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

2. Python installieren
```powershell
uv python install 3.12.12
```

### Projekt Umgebung

Virtuelle Python Umgebung einrichten:

```powershell
# 1. Projekt initialisieren
uv init

# 2. Venv erstellen
uv venv

# 3. Venv aktivieren
.\.venv\Scripts\activate.ps1

# 4. Packages installieren
uv add python-dotenv
uv add openai
```

## Promt
Ich möchte in Python in Version_2 einen einfachen Chatbot bauen, der mit einem LLM (z. B. GPT-5) arbeitet.
Erstelle mir Schritt für Schritt:
1. Eine kurze Beschreibung, wie das Programm funktioniert.
2. Erklär mir, wie ich meine API-Keys sicher verwalte (.env).
Nutze dafür am besten die Bibliothek openai und halte den Code minimal, aber sauber strukturiert.

## Fehler meldung
Es gab ein fehler, denn ich wollte eigentlich Openai verwenden aber man braucht dazu so ein schlüssen, der aber kostet, deswegen musste ich mir eine andere KI aussuchen.
Ich wählte Ollama.

