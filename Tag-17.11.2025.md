# Ziel
- LLM lokal ausführen
- Dafür verwenden wir Ollama.
- Den bestehenden Chatbot muss von Openai zu Ollama umgeschrieben werden.

# Was habe ich gemacht?

## Ollama einrichten

1. Download https://ollama.com/download
2. Setup ausgeführt

Zum Testen Ollama im Terminal ausführen:

```
ollama
```

## Chat in der Console
Der folgende Befehl, lädt das Model gemma3:1b herunter und started einen Chat.

```
ollama run gemma3:1b
```

## Ollama starten
Um Ollama starten können mussten wir im terminal Ollama serve eingeben

```powershell
Ollama serve
```
Dann ist aber diese fehler meldung gekommen:
![alt text](image-4.png)

Um den fehler zu beheben haben wir im task Manager nachgeschaut ob Ollama noch im hintergrung lauft

![alt text](image-5.png)

Dann haben wir den task beendet. Beim zweiten mal hat's dann aber wieder funktioniert und gab mir einen link
```
http://127.0.0.1:11434
```
## Promt
Verwende anstatt Openai, Ollama mit dieser adresse: http://127.0.0.1:11434

# End ergebnis des heutigen tag
Der Chatbot läuft jetzt lokal auf meinem PC.
![alt text](image-6.png)