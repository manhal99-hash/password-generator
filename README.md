# Password Generator (Python)

Ein kleines Lernprojekt in Python, das zufällige sichere Passwörter erzeugt.

## Features
- Wähle die Länge des Passworts (Standard: 12 Zeichen)
- Optional: Zahlen und Sonderzeichen
- Zufällige Ausgabe bei jedem Run
- Einfach zu verstehen und anzupassen

## Nutzung

### In Colab oder Python:
```python
from password_gen import generate_password

# Passwort mit 16 Zeichen, inklusive Zahlen und Sonderzeichen
generate_password(16, True, True)

# Der Benutzer kann selbst Länge, Zahlen und Sonderzeichen wählen
length = int(input("Wie lang soll dein Passwort sein? "))
use_digits = input("Zahlen verwenden? (j/n): ").lower() == "j"
use_specials = input("Sonderzeichen verwenden? (j/n): ").lower() == "j"

print("Dein Passwort:", generate_password(length, use_digits, use_specials))

#Beispielausgabe :
Dein Passwort: A7f@kG3hLp!9Zx

Hinweis :
- Dieses Projekt dient zu Lernzwecken
- Der Code zeigt grundlegende Python-Funktionen, Zufalssgenerierung und einfache Security-Konzepte.
