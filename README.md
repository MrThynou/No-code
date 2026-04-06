print("Hello World")

import re

with open("votre_fichier.txt", "r") as f:
    texte = f.read()

# Compte les occurrences du mot "world" (entier seulement)
nombre = len(re.findall(r'\bworld\b', texte, re.IGNORECASE))
print(f"Le mot 'world' apparaît {nombre} fois")
