# Ziel
Den Chatbot auf deutsch umstellen.
Ein besseres ollama model finden das spezialisierter ist für Mathematik

# Was habe ich gemacht
Wir habe schon am sonntag den chatbot erstellt, also das er nicht mehr nur lokal läuft, sondern auch auf google.

## Promt im Code
Der promt der im Code ist ist sehr wichtig damit der Chatbot auch wirklich deutsch redet
```
WICHTIG: Antworte immer auf Deutsch, unabhängig von der Spracheingabe des Nutzers, es sei denn, die Konfiguration fordert ausdrücklich eine andere Sprache.
```
Es gibt noch weitere promts im code die sind auch sehr wichtig, weil mit diesen promts kann man einstellen wie 

## Promt um auf deutsch umzustellen
Starte meine Gradiio app immer auf deutsch. Der Chatverlauf soll auch auf deutsch geführt werden.

## Ollama models spezialiesiert für mathemmatik
1. wizard-math:latest
2. wizard-math:7b
3. wizard-math:13b

## Chatbot mit Web Frontend erstellen

1. Plan generieren lassen

```
Create the best chatbot ever. The technical stack would be Python 3.12 and Gradio
```

Folgefragen beantworten:

```
the primary audience are math tutors
for the backend we would like to use Ollama
```

Der generierte plan findest du [hier](/home/crusso/sources/solvo/math_solver.wiki/Tag-24.11.2025/math-tutor-chatbot-python-3-12-gradio-ollama-mcp-version-3-baee4c3f.plan.md)

2. Verbesseren

Der generierte Code hält sich nicht an Design Prinzipien und Best Practices

``` 
the code in @Version_3/chatbot.py is to complex and the design is not following best practies. refactor the code, such that code and architecturall best practies are respected.
``` 

Der generierte plan findest du [hier](/home/crusso/sources/solvo/math_solver.wiki/Tag-24.11.2025/simplify-math-solver-99b08378.plan.md)


# Was habe ich gelernt

Für jede Aufgabe einen neuen Chat erstellen. Sonst ist es schwierig im Nachhinein nachzuvollziehen was, wann und wo implementiert wurde. 
