# GLOBAL BIPOCA AI ALLIANCES — site web

Site vitrine dont la langue d’origine est l’anglais. Il détecte automatiquement la langue préférée du navigateur et adapte le contenu si elle est l’une des six langues officielles de l’ONU ou le swahili : arabe, chinois, anglais, français, russe, espagnol et swahili. Pour les langues autres que l’anglais et le français, la traduction s’effectue dans la page avec le service intégré à Apps Script.

## Google Apps Script

1. Dans votre projet Apps Script, remplacez le contenu de `Code.gs` par celui du fichier `Code.gs` fourni.
2. Dans le fichier HTML nommé `index`, remplacez tout le contenu par celui de `index.html` fourni. Dans Apps Script, le nom du fichier est `index` (sans `.html`).
3. Dans les réglages du déploiement, choisissez **Exécuter en tant que : Moi** afin que le service de traduction soit appelé par le propriétaire du script.
4. Cliquez **Déployer → Gérer les déploiements**, modifiez le déploiement existant, choisissez **Nouvelle version**, puis cliquez **Déployer**.
5. Ouvrez l’URL de votre application Web. Le site choisit automatiquement la langue du navigateur ; si celle-ci n’est pas prise en charge, il reste en anglais.

Les traductions sont automatiques. Apps Script peut demander au propriétaire d’autoriser le service de traduction lors de sa première utilisation. Le site conserve chaque traduction pendant six heures afin de réduire les appels répétés. Pour des traductions relues et entièrement maîtrisées, faites relire les textes par des locuteurs natifs.

## Publier gratuitement avec GitHub Pages

1. Créez un compte GitHub si vous n’en avez pas encore.
2. Créez un dépôt public, par exemple `global-bipoca-ai-alliances`.
3. Téléversez `index.html` et `README.md` à la racine du dépôt, puis validez les changements.
4. Dans le dépôt, ouvrez **Settings → Pages**.
5. Sous **Build and deployment**, choisissez **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`. Enregistrez.
6. Après le déploiement, GitHub affichera l’adresse publique du site dans cette même section. Elle sera de la forme `https://VOTRE-NOM.github.io/global-bipoca-ai-alliances/`.

Pour un dépôt nommé exactement `VOTRE-NOM.github.io`, l’adresse sera `https://VOTRE-NOM.github.io/`.

## Modifier le site

Ouvrez `index.html` et modifiez les textes ou les adresses e-mail. Le bouton **EN/FR** permet de changer la langue. Le site est conçu pour les téléphones et les ordinateurs.

Le visuel fourni est utilisé depuis son adresse d’origine. Pour une disponibilité durable, remplacez plus tard cette adresse par le chemin d’un fichier image que vous aurez ajouté au dépôt, par exemple `assets/logo.jpg`, à deux endroits dans `index.html`.

## Passer à un hébergement payant

Le site étant constitué de fichiers statiques standards, vous pourrez téléverser `index.html` et ses images chez un autre hébergeur. Vous pourrez également associer un nom de domaine auprès du fournisseur choisi et mettre à jour les réglages DNS. Aucun élément du site ne dépend d’une fonctionnalité propre à GitHub Pages.

## Informations à compléter éventuellement

- Nom de la directrice générale, si vous souhaitez l’afficher publiquement.
- Nom de la personne responsable du bureau central, de la communication et de l’informatique.
- Logo officiel local à ajouter au dépôt, si l’image fournie doit être remplacée.
