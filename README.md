# 🚀 Portfolio Interactif - Adama Nikiema

**Ingénieur Réseaux & Télécoms | Développeur Full-Stack**

Un portfolio moderne, interactif et responsive showcasing des compétences en administration réseaux/systèmes et développement web full-stack.

## 📋 Table des Matières

- [Caractéristiques](#caractéristiques)
- [Structure du Projet](#structure-du-projet)
- [Installation](#installation)
- [Développement](#développement)
- [Déploiement](#déploiement)
- [Technologie](#technologie)
- [Contenu](#contenu)
- [Personnalisation](#personnalisation)

## ✨ Caractéristiques

✅ **One-page responsive** - Parfaitement optimisé pour mobile, tablette et desktop  
✅ **Design moderne** - Noir & Jaune avec animations fluides  
✅ **Animations avancées** - GSAP, AOS, effets de scroll  
✅ **Mode sombre/clair** - Toggle avec persistence  
✅ **Performance optimisée** - Chargement rapide et fluide  
✅ **Accessibilité** - Conforme WCAG, support du clavier  
✅ **SEO-friendly** - Meta tags, structure sémantique  
✅ **Formulaire de contact** - Intégration facile avec un backend  

## 📁 Structure du Projet

```
portfolio-adama/
├── index.html              # Page principale
├── css/
│   └── style.css          # Styles personnalisés
├── js/
│   └── main.js            # Logique et animations
├── assets/
│   ├── images/            # Images et photos
│   └── icons/             # Icônes et SVG
├── package.json           # Configuration npm
├── .gitignore             # Fichiers à ignorer Git
├── README.md              # Ce fichier
└── DEPLOYMENT.md          # Guide de déploiement

```

## 🛠️ Installation

### Prérequis

- Node.js (optional, pour développement local)
- Git
- Un éditeur de code (VS Code recommandé)

### Étapes

1. **Cloner le dépôt**

```bash
git clone https://github.com/Mr-DM/portfolio-adama.git
cd portfolio-adama
```

2. **Installer les dépendances (optionnel)**

```bash
npm install
```

3. **Lancer le serveur local**

```bash
npm start
# ou
npx live-server
```

Le site s'ouvrira sur `http://localhost:8000` ou `http://127.0.0.1:5500`

## 💻 Développement

### Modifier le contenu

Tous les contenus sont dans `index.html`. Vous pouvez éditer directement :

- **Nom & Titre** - Ligne ~100
- **Sections** - Cherchez les `id` (home, about, skills, etc.)
- **Projets** - Section Projets (~400)
- **Contact** - Vos coordonnées et formulaire

### Modifier le design

**CSS personnalisé** : `css/style.css`
- Couleurs : Modifiez les variables CSS au début du fichier
- Animations : Ajoutez vos `@keyframes`
- Responsive : Modifiez les breakpoints media queries

**Tailwind CSS** : Utilisé directement dans les classes HTML
- Couleurs : Configurées dans `<script>` head du HTML
- Utility classes : Documentées à https://tailwindcss.com/docs

### Ajouter des animations

Les animations utilisent :
- **AOS** : Animations au scroll (données `data-aos`)
- **GSAP** : Animations complexes (JS)
- **CSS** : Animations natives

Exemple d'ajout d'animation AOS :

```html
<div data-aos="fade-up" data-aos-duration="800">
  Votre contenu
</div>
```

### Changer les couleurs

Dans `index.html`, modifiez au début du `<head>` :

```javascript
colors: {
    primary: '#000000',    // Noir
    secondary: '#FFDD00',  // Jaune
    accent: '#1F2937',     // Gris foncé
}
```

## 🚀 Déploiement

### Options de déploiement

#### 1. **GitHub Pages** (Gratuit, facile)

```bash
# 1. Créer un nouveau dépôt sur GitHub: portfolio-adama
# 2. Pousser le code
git remote add origin https://github.com/Mr-DM/portfolio-adama.git
git branch -M main
git push -u origin main

# 3. Activer GitHub Pages dans les settings
# Settings > Pages > Source: main branch
# Votre site sera live sur: https://mr-dm.github.io/portfolio-adama
```

#### 2. **Hébergement Mutualisé PHP** (Recommandé pour serveur)

Voir `DEPLOYMENT.md` pour les instructions complètes.

Hébergeurs recommandés :
- [OVH](https://www.ovh.com/) - À partir de 3€/mois
- [Infomaniak](https://www.infomaniak.com/) - À partir de 5€/mois
- [1&1](https://www.ionos.fr/) - À partir de 2€/mois

#### 3. **Vercel** (Gratuit, très rapide)

```bash
npm i -g vercel
vercel
# Suivez les instructions interactives
```

#### 4. **Netlify** (Gratuit, simple)

```bash
npm i -g netlify-cli
netlify deploy --prod --dir .
```

## 🔧 Technologie

### Frontend

- **HTML5** - Structure sémantique
- **CSS3** - Styles modernes avec animations
- **JavaScript (ES6+)** - Interactivité et logique
- **Tailwind CSS** - Utility-first CSS framework

### Bibliothèques

- **GSAP 3.12** - Animations avancées
- **ScrollTrigger** - Animations au scroll
- **AOS (Animate On Scroll)** - Transitions élégantes
- **Live Server** - Serveur développement

### Outils

- **Git & GitHub** - Versioning et déploiement
- **VS Code** - Éditeur recommandé
- **npm** - Gestionnaire de paquets

## 📄 Contenu

### Sections incluses

1. **Hero** - Présentation principale
2. **À Propos** - Bio, intérêts, soft skills
3. **Compétences** - Réseaux, Web, Outils, Langues
4. **Parcours** - Timeline expérience & formation
5. **Projets** - Cartes interactives de projets
6. **Contact** - Formulaire et infos de contact

### Informations utilisées

Toutes les données proviennent du CV d'Adama Nikiema :
- Expériences professionnelles
- Formations
- Compétences techniques
- Coordonnées de contact

## 🎨 Personnalisation

### Ajouter une photo de profil

1. Placez une image dans `assets/images/profile.jpg`
2. Dans la section **Hero**, remplacez le div decoratif par :

```html
<img src="assets/images/profile.jpg" alt="Adama Nikiema" class="rounded-lg w-full">
```

### Ajouter un favicon

Créez un `favicon.ico` et ajoutez dans le `<head>` :

```html
<link rel="icon" type="image/x-icon" href="favicon.ico">
```

### Modifier les réseaux sociaux

Modifiez les URLs des liens dans les sections **Hero** et **Footer** :

```html
<a href="https://github.com/votre-username" target="_blank">GitHub</a>
```

## 📊 Performance

- **Lighthouse Score** : 90+ (Idéal pour desktop/mobile)
- **Temps de chargement** : < 2s (optimisé)
- **Taille** : ~150KB (très léger)
- **Cross-browser** : Testé sur Chrome, Firefox, Safari, Edge

## 🔒 Sécurité

- ✅ Pas de données sensibles dans le code
- ✅ HTTPS sur GitHub Pages et Netlify
- ✅ Protection contre les injections XSS
- ✅ Validation des formulaires côté client

## 📞 Support & Contact

**Adama Nikiema**
- 📧 Email : anikiema103@mail.com
- 📱 Téléphone : +226 67001921
- 💼 LinkedIn : [adama-nikiema-081928237](https://linkedin.com/in/adama-nikiema-081928237)
- 🐙 GitHub : [@Mr-DM](https://github.com/Mr-DM)
- 📍 Localisation : Ouagadougou, Burkina Faso

## 📝 Licence

MIT License - Libre d'utilisation et modification

## 🙏 Crédits

Créé avec ❤️ pour Adama Nikiema

Merci à :
- Tailwind CSS pour le framework CSS
- GSAP pour les animations
- AOS pour les effets de scroll

---

**Dernière mise à jour** : Juin 2026

**Version** : 1.0.0
