# 🎨 Image → GIF Converter

Une application web légère pour convertir n'importe quelle image en GIF, directement dans le navigateur — sans installation, sans serveur.

---

## ✨ Fonctionnalités

- **Glisser-déposer** ou sélection de fichier via clic
- **Aperçu instantané** de l'image chargée
- **Conversion en GIF** côté client (aucun upload serveur)
- **Téléchargement direct** du GIF dans les téléchargements
- **Barre de progression** pendant la conversion
- **Fallback automatique** si la librairie principale échoue

---

## 📁 Formats d'entrée supportés

| Format | Extension |
|--------|-----------|
| JPEG | `.jpg`, `.jpeg` |
| PNG | `.png` |
| WebP | `.webp` |
| BMP | `.bmp` |
| GIF | `.gif` |
| TIFF | `.tiff` |
| HEIC | `.heic` (selon navigateur) |
| Et tout autre format reconnu par le navigateur (`image/*`) |

---

## 🚀 Utilisation

1. Ouvrir le fichier `index.html` dans un navigateur
2. Glisser une image dans la zone centrale **ou** cliquer dessus pour choisir un fichier
3. Cliquer sur **"Convertir en GIF"**
4. Une fois la conversion terminée, cliquer sur **"Télécharger le GIF"**

Le fichier GIF est sauvegardé dans le dossier Téléchargements du navigateur, avec le même nom que l'image source.

---

## 🛠️ Stack technique

- **HTML / CSS / JavaScript** — pur frontend, aucun framework
- **[gif.js](https://jnordberg.github.io/gif.js/)** `v0.2.0` — encodage GIF côté client via Web Workers
- Chargé depuis CDN : `cdnjs.cloudflare.com`

---

## 🎨 Design

- Palette : violet (`#7c3aed`), bleu clair (`#3b82f6`), violet très foncé (`#1a0a2e`)
- Fond dégradé sombre : `#1a0a2e → #16213e → #0f0c29`
- Interface minimaliste centrée sur l'action principale

---

## 📦 Installation

Aucune installation requise. L'application fonctionne entièrement dans le navigateur.

```bash
# Cloner ou télécharger le projet
git clone https://github.com/votre-utilisateur/image-to-gif.git

# Ouvrir directement dans le navigateur
open index.html
```

Ou héberger sur n'importe quel service statique (Netlify, GitHub Pages, Vercel…).

---

## ⚠️ Limitations

- La conversion produit un GIF statique (une seule frame) — idéal pour convertir le format, pas pour créer des animations
- Les très grandes images peuvent ralentir la conversion selon les performances du navigateur
- Le format HEIC dépend du support natif du navigateur (Safari sur macOS/iOS uniquement)

---

## 📄 Licence

MIT — libre d'utilisation, de modification et de distribution.
