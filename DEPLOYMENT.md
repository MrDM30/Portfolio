# 🚀 Guide de Déploiement - Portfolio Adama Nikiema

## Options de Déploiement

### 1. GitHub Pages (Gratuit & Recommandé pour commencer)

**Avantages** :
- ✅ Gratuit
- ✅ HTTPS automatique
- ✅ Déploiement facile via Git
- ✅ Domaine personnalisé possible

**Inconvénients** :
- ❌ Pas de backend (PHP, Node.js)
- ❌ Stockage limité (1GB)

**Instructions** :

```bash
# 1. Créer un dépôt GitHub
# Nom : portfolio-adama (ou portfolio)

# 2. Initialiser Git dans le projet
cd portfolio-adama
git init
git add .
git commit -m "Initial commit: Portfolio setup"

# 3. Ajouter la remote
git remote add origin https://github.com/Mr-DM/portfolio-adama.git
git branch -M main
git push -u origin main

# 4. Activer GitHub Pages
# - Aller sur GitHub > Settings > Pages
# - Source : main branch
# - Enregistrer

# 5. Votre site sera accessible à :
# https://mr-dm.github.io/portfolio-adama
```

**Domaine personnalisé** :

Pour utiliser un domaine personnel (ex: adama.com) :

1. Achetez un domaine (Namecheap, GoDaddy, OVH, etc.)
2. Dans GitHub Settings > Pages > Custom Domain, entrez : `adama.com`
3. Configurez les DNS du domaine vers GitHub Pages
4. GitHub créera automatiquement un certificat SSL

---

### 2. Netlify (Gratuit & Simple)

**Avantages** :
- ✅ Gratuit
- ✅ Déploiement en 1 clic
- ✅ HTTPS automatique
- ✅ Prévisualisations de branches

**Instructions** :

```bash
# 1. Installer Netlify CLI
npm install -g netlify-cli

# 2. Se connecter
netlify login

# 3. Déployer
netlify deploy --prod --dir .

# 4. Suivez les instructions interactives

# Votre site sera sur : https://[nom-aleatoire].netlify.app
```

Ou directement via interface web :
1. Connectez-vous à [netlify.com](https://netlify.com)
2. "Add new site" > "Deploy manually"
3. Glissez-déposez le dossier du projet

---

### 3. Vercel (Gratuit & Très Rapide)

**Avantages** :
- ✅ Gratuit
- ✅ Performance optimale
- ✅ Déploiement instantané

**Instructions** :

```bash
# 1. Installer Vercel CLI
npm i -g vercel

# 2. Déployer
vercel

# 3. Suivez les instructions
# - Select project scope
# - Confirm deployment
```

---

### 4. Hébergement Mutualisé PHP (Recommandé à long terme)

**Pour un vrai serveur PHP/MySQL avec backend à l'avenir**

**Hébergeurs recommandés** :
- **OVH** : ~3-5€/mois
- **Infomaniak** : ~5-8€/mois  
- **1&1 IONOS** : ~2-3€/mois
- **Hostinger** : ~2.99-6€/mois

**Spécifications minimales** :
- PHP 8.0+
- MySQL 5.7+
- SSL/HTTPS inclus
- Domaine gratuit la 1ère année

**Installation via FTP** :

1. Achetez un plan d'hébergement
2. Récupérez les identifiants FTP
3. Utilisez un client FTP (FileZilla, Cyberduck)
4. Uploadez les fichiers dans `/public_html`
5. Accédez via votre domaine

**Déploiement via Git (SSH)** :

```bash
# Sur le serveur
cd public_html
git clone https://github.com/Mr-DM/portfolio-adama.git

# Ou pour mises à jour :
git pull origin main
```

---

### 5. VPS (Pour contrôle complet)

**Recommandé si** :
- Vous voulez un contrôle total
- Vous apprenez l'administration serveur
- Budget : ~5-15€/mois

**Providers** :
- Vultr
- DigitalOcean
- Linode
- AWS Lightsail

**Configuration basique** :

```bash
# Sur le serveur
sudo apt update && sudo apt upgrade

# Installer dependencies
sudo apt install nginx php-fpm mysql-server git

# Cloner le projet
cd /var/www
git clone https://github.com/Mr-DM/portfolio-adama.git

# Configurer Nginx (voir fichier nginx.conf)
```

---

## Domaine Personnalisé

### Acheter un domaine

Sites recommandés :
- **Namecheap** : Bon marché, interfcace simple
- **OVH** : Français, bon support
- **GoDaddy** : International, populaire

**Prix typiques** :
- `.com` : 7-12€/an
- `.fr` : 3-8€/an
- `.me` : 5-10€/an

### Configurer DNS

**Pour GitHub Pages** :

```
A       185.199.108.153
A       185.199.109.153
A       185.199.110.153
A       185.199.111.153
CNAME   www  mr-dm.github.io
```

**Pour Netlify** :

```
CNAME   www  portfolio-adama.netlify.app
```

**Pour Vercel** :

```
CNAME   www  portfolio-adama.vercel.app
```

### Email personnalisé

Avec votre domaine `adama.com` :

Options :
- **Gmail** : Gmail Custom Domain (option Google Workspace)
- **Protonmail** : Email + domaine personnalisé
- **Heroku + Mailgun** : Pour envoi automatique

---

## Checklist de Déploiement

Avant de déployer, vérifiez :

- [ ] Tous les links fonctionnent
- [ ] Pas de console errors (F12)
- [ ] Mobile-friendly (testez sur téléphone)
- [ ] Images optimisées (< 100KB chacune)
- [ ] Formulaire de contact fonctionne
- [ ] Meta tags corrects (OG images, description)
- [ ] Favicon présent
- [ ] Page 404 personnalisée (optionnel)

## Performance & SEO

### Optimisations à faire

```bash
# 1. Compresser images
# Utilisez : TinyPNG, Squoosh, ImageMagick

# 2. Minifier CSS/JS
# Utilisez : UglifyJS, CSSNano

# 3. Tester performance
# Lighthouse (Chrome DevTools)
# PageSpeed Insights (Google)
```

### Checklist SEO

- [ ] Meta description (< 160 characters)
- [ ] Open Graph tags (pour réseaux sociaux)
- [ ] Sitemap.xml (optionnel)
- [ ] robots.txt (optionnel)
- [ ] Schema.org markup

### Fichier robots.txt

```
User-agent: *
Allow: /
Sitemap: https://votre-domaine.com/sitemap.xml
```

---

## Mise en Production

### Variables d'environnement

Si vous ajoutez un backend (PHP/Laravel) :

Créez un fichier `.env` (ne pas commiter) :

```
APP_NAME="Portfolio Adama"
MAIL_FROM_ADDRESS=anikiema103@mail.com
MAIL_FROM_NAME="Adama Nikiema"
```

### SSL/HTTPS

✅ GitHub Pages : Automatique
✅ Netlify : Automatique  
✅ Vercel : Automatique
✅ Hébergement mutualisé : Généralement inclus (Let's Encrypt)
✅ VPS : Utilisez Certbot pour Let's Encrypt

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d votre-domaine.com
```

---

## Maintenance & Mises à jour

### Mettre à jour le contenu

1. Modifiez `index.html` ou fichiers CSS/JS localement
2. Testez en local (`npm start`)
3. Committez : `git add . && git commit -m "Update content"`
4. Poussez : `git push origin main`
5. Déploiement automatique ! 🎉

### Sauvegardes

```bash
# Sauvegarde locale
cp -r portfolio-adama portfolio-adama-backup-$(date +%Y%m%d)

# Archivage
tar -czf portfolio-backup.tar.gz portfolio-adama/
```

---

## Dépannage

### Site n'apparaît pas après déploiement

1. Vérifiez l'URL correcte (Settings > Pages sur GitHub)
2. Attendez 5-10 minutes (DNS propagation)
3. Vider le cache navigateur (Ctrl+Shift+Delete)
4. Testez dans un autre navigateur/appareil

### Performances lentes

1. Compressez les images
2. Utilisez un CDN (Cloudflare gratuit)
3. Minifiez CSS/JS
4. Testez avec Lighthouse

### Formulaire ne fonctionne pas

Sans backend, le formulaire affiche juste une alerte. Pour recevoir les emails :

**Option 1 : Formspree**

```html
<form action="https://formspree.io/f/xyzabc" method="POST">
  <!-- champs -->
</form>
```

**Option 2 : Netlify Forms**

Ajoutez `netlify` à votre formulaire :

```html
<form name="contact" method="POST" netlify>
```

**Option 3 : Backend PHP custom**

Voir section "Laravel Backend" pour plus d'infos.

---

## Prochaines Étapes

### Phase 1 : Production (Actuel)
- Déployer sur GitHub Pages ou Netlify
- Configurer domaine personnalisé
- Tester complètement

### Phase 2 : Backend (Futur)
- Ajouter Laravel/PHP pour backend
- Intégrer base de données MySQL
- Créer panel d'administration

### Phase 3 : Avancé (Plus tard)
- Analytics (Google Analytics)
- Blog ou portfolio dynamique
- Système de contact email
- Cache et optimisations

---

## Ressources

- [GitHub Pages Docs](https://pages.github.com/)
- [Netlify Docs](https://docs.netlify.com/)
- [Vercel Docs](https://vercel.com/docs)
- [SSL Let's Encrypt](https://letsencrypt.org/)
- [Google PageSpeed](https://pagespeed.web.dev/)

---

**Besoin d'aide ?** Contactez-moi : anikiema103@mail.com

Bon déploiement ! 🚀
