# Blockchain dans la logistique — Le cas Walmart / IBM Food Trust

Présentation universitaire **interactive** (année 2026–2027) by me  qui remplace un PowerPoint classique :
12 diapositives, narration au défilement, mode présentation plein écran, simulations pédagogiques.

**Stack :** HTML5 · CSS3 · JavaScript natif. Aucun framework, aucun back-end, aucune étape de build.
Seule dépendance externe : Google Fonts (Space Grotesk, Inter, JetBrains Mono) ; sans connexion, des polices système prennent le relais.

---

## 1. Structure du projet

```
blockchain-logistics/
├── index.html          ← site complet (HTML + CSS dans <style> + JS dans <script>)
├── README.md
└── assets/
    ├── images/
    │   ├── conclusion-placeholder.jpg        ← VOTRE image (diapositive 11)  [à ajouter]
    │   └── personal-photo-placeholder.jpg    ← VOTRE photo (diapositive 12)  [à ajouter]
    └── icons/
```


## 2. Lancer en local

- **Méthode simple :** double-cliquez sur `index.html` (aucun serveur nécessaire).
- **Avec un petit serveur (facultatif)**, depuis le dossier du projet :
  ```bash
  python3 -m http.server 8080      # puis ouvrir http://localhost:8080
  # ou : npx serve .
  ```
