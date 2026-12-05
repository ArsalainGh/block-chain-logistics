# BLOCKCHAIN DANS LA LOGISTIQUE

**Étude de cas : Walmart × IBM Food Trust**

ChainLab est un documentaire universitaire interactif en français. Il présente la circulation des produits et des informations, puis examine l'expérience de traçabilité menée par Walmart et IBM. Il ne s'agit ni d'un produit commercial ni d'un service officiel de ces entreprises.

## Démarrage

Ouvrez `index.html` dans une version récente de Chrome, Firefox, Edge ou Safari. Aucun serveur, compte, gestionnaire de paquets, outil de compilation ou clé API n'est nécessaire.

Le fichier principal contient le récit, les styles, le JavaScript, les icônes et toutes les illustrations vectorielles. Aucune requête à une base de données ou à un réseau blockchain n'est effectuée.

Les photographies d'ambiance, les polices Google Fonts et le script Tailwind CDN se chargent en ligne. La mise en page et les interactions ne dépendent pas de ces services : des illustrations SVG originales et des polices système prennent le relais hors connexion. Les liens bibliographiques nécessitent Internet.

## Dossier De Livraison

La version principale tient dans `index.html` pour pouvoir être présentée sans installation. Pour obtenir les sources séparées, ouvrez **Sommaire**, choisissez **Les références**, puis **Télécharger le projet**. Le navigateur crée localement l'archive `blockchain-logistics.zip`.

Après extraction :

```text
blockchain-logistics/
  index.html
  README.md
  .nojekyll
  css/
    style.css
  js/
    script.js
  assets/
    images/
      farm.svg
      factory.svg
      truck.svg
      warehouse.svg
      store.svg
      consumer.svg
      terminal-illustre.svg
      mangue-illustree.svg
    icons/
      symboles.svg
```

L'archive utilise les fichiers CSS et JS séparés. Elle embarque également les photographies lorsqu'elles sont téléchargeables, sinon leurs illustrations de remplacement. Cette édition ne charge ni CDN ni police distante : elle est destinée aux salles de cours sans connexion fiable. Ouvrez le fichier extrait, et non sa prévisualisation dans le logiciel d'archives.

## Présentation

1. **Introduction.** Le terminal portuaire et les arcs animés illustrent la circulation de l'information, sans représenter des données de transport réelles.
2. **La chaîne logistique.** Sélectionnez l'un des six dioramas pour lire le rôle de l'acteur et les informations transmises.
3. **Les limites traditionnelles.** Dépliez les cinq difficultés pour en expliquer les conséquences concrètes.
4. **La blockchain expliquée.** Inspectez les quatre blocs et comparez les références successives. « Vérifier les liens » contrôle effectivement les relations du modèle local.
5. **Walmart × IBM Food Trust.** Distinguez le test américain sur les mangues du test chinois sur le porc.
6. **Le voyage d'une mangue.** Les cinq événements présentent les lieux, dates UTC, identifiants, opérations et informations enregistrées pour un lot fictif.
7. **Les résultats.** Rejouez la comparaison des durées de recherche d'origine.
8. **Bénéfices et limites.** Comparez les avantages opérationnels aux conditions techniques et humaines.
9. **Conclusion.** Discutez des circonstances dans lesquelles un registre distribué apporte davantage qu'une base partagée classique.
10. **Références.** Consultez les sources et exportez le dossier de présentation.

**Mode présentation** affiche des commandes de chapitre et demande le plein écran si le navigateur l'autorise. Le parcours guidé reste utilisable si cette demande est refusée par une page intégrée ou par le navigateur.

| Commande | Action |
| --- | --- |
| Flèche droite / Page suivante | Séquence suivante en mode présentation |
| Flèche gauche / Page précédente | Séquence précédente en mode présentation |
| Échap | Fermer le sommaire ou quitter la présentation |
| Tabulation / Maj + Tabulation | Naviguer entre les commandes |
| Flèches gauche et droite dans des onglets | Changer d'acteur, de bloc ou d'étape |
| Début / Fin dans des onglets | Première / dernière entrée du groupe |
| Entrée / Espace sur un bouton | Activer la commande |

Le sommaire permet de désactiver les animations. Ce choix est conservé localement lorsque le stockage est disponible. La préférence système `prefers-reduced-motion` est prioritaire. Le réseau animé est suspendu lorsqu'il sort de l'écran ou lorsque l'onglet est masqué.

## Exactitude Académique

- Le **Global Responsibility Report 2018** de Walmart rapporte une recherche d'origine ramenée d'environ sept jours à **2,2 secondes**, dans l'expérience sur les mangues tranchées. Il ne s'agit pas d'un délai universel garanti.
- Le temps détaillé de **6 jours, 18 heures et 26 minutes** est documenté séparément. Le site ne présente pas cette précision comme une citation du résumé du rapport.
- La durée mesurée n'inclut ni le transport, ni toute la saisie initiale des données, ni le déroulement complet d'un rappel.
- Les deux expérimentations annoncées en 2016, le rôle d'IBM et le choix d'Hyperledger Fabric sont documentés par la Linux Foundation.
- Les dates de 2025, parcelles, quantités, identifiants et trajets détaillés sont des **exemples inventés**. Ils ne reconstituent pas le véritable lot historique.
- Le registre simulé contient un événement par bloc pour faciliter la lecture. Les empreintes abrégées sont illustratives : ce modèle n'implémente ni consensus Fabric ni signature numérique réelle.
- Une chaîne cohérente ne démontre pas que la donnée initiale est exacte. Les accès de Food Trust dépendent des permissions du partenaire.

## Sources

1. [Walmart, Global Responsibility Report 2018, rapport complet](https://stock.walmart.com/_assets/_5626a6ac33b6bc771a4a9e521fea7c96/walmart/db/951/9697/file/WAL-071_2018_GRR_Full_Book%5B1%5D.pdf).
2. [Linux Foundation Decentralized Trust, étude de cas Walmart](https://www.lfdecentralizedtrust.org/case-studies/walmart-case-study).
3. [Walmart, annonce sur la traçabilité des légumes-feuilles, 24 septembre 2018](https://corporate.walmart.com/news/2018/09/24/in-wake-of-romaine-e-coli-scare-walmart-deploys-blockchain-to-track-leafy-greens).
4. [IBM Food Trust, documentation du module Trace](https://www.ibm.com/support/pages/ibm-food-trust-trace-products).
5. [Barry Render, OM in the News: Walmart Tries Out Blockchain, 14 février 2018](https://operationsmanagementblog.com/2018/02/14/om-in-the-news-walmart-tries-out-blockchain/). Source secondaire pour la durée traditionnelle détaillée.

## GitHub Pages

1. Créez un dépôt GitHub, par exemple `blockchain-logistics`.
2. Placez `index.html` et `README.md` à la racine du dépôt. Pour l'édition exportée, copiez aussi `css/`, `js/`, `assets/` et `.nojekyll`.
3. Publiez les fichiers sur la branche `main`.
4. Dans **Settings > Pages > Build and deployment**, choisissez **Deploy from a branch**.
5. Sélectionnez **main**, puis **/(root)** et cliquez sur **Save**.
6. Une fois le déploiement terminé, ouvrez l'adresse indiquée dans Pages, généralement `https://VOTRE-COMPTE.github.io/blockchain-logistics/`.

Les chemins des ressources locales sont relatifs : le projet peut être hébergé dans un sous-dossier.

[Documentation officielle GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Vercel

1. Dans Vercel, choisissez **Add New > Project** et importez votre dépôt.
2. Sélectionnez **Other** comme préréglage de framework.
3. Choisissez le dossier contenant `index.html` comme **Root Directory**.
4. Activez le remplacement de **Build Command** et laissez la valeur vide. Aucune commande d'installation n'est requise.
5. Utilisez `.` comme **Output Directory**, ou conservez la détection de la racine en l'absence de dossier `public/`.
6. Cliquez sur **Deploy**, puis ouvrez l'URL fournie. Les mises à jour du dépôt peuvent déclencher les déploiements suivants.

[Documentation officielle des projets statiques Vercel](https://vercel.com/docs/deployments/configure-a-build)

## Vérification Locale

Un diagnostic facultatif est inclus dans la page. Dans la console du navigateur, exécutez `ChainLab.verifier()`. Il utilise les mêmes gestionnaires de clic que le public, vérifie les résultats puis rétablit les sélections précédentes. Le résultat est un tableau de contrôles explicites, pas un statut prédéfini.

Vous pouvez aussi ajouter `?verification=1` à l'URL. Une notification résume les contrôles et la console en affiche le détail.

Contrôles couverts : dix séquences, cibles des ancres, unicité des identifiants, six acteurs, quatre blocs, trois liens de chaînage, cinq étapes du lot, navigation aux bornes, valeurs finales des compteurs, sélection accessible et préférence de mouvement.

**Répétition conseillée avant la soutenance :**

1. Parcourir les dix séquences au clavier et vérifier le sommaire sur un écran étroit.
2. Tester les interactions à 360, 768, 1024 et 1440 pixels de largeur, ainsi qu'avec un zoom de 200 %.
3. Activer les mouvements réduits du système et vérifier que les résultats restent immédiatement lisibles.
4. Essayer le plein écran sur l'ordinateur relié au projecteur. Certains navigateurs intégrés le refusent ; le mode guidé reste disponible.
5. Décompresser l'archive exportée, couper la connexion et ouvrir son `index.html`.
6. Ouvrir les références en ligne avant la séance : les éditeurs externes peuvent déplacer leurs documents.

## Maintenance

Dans l'édition autonome, `presentation-styles` regroupe les styles et `presentation-script` contient le code. Dans le dossier exporté, modifiez directement `css/style.css` et `js/script.js`.

Les tableaux `supply`, `blocks` et `journey` contiennent les données pédagogiques. Chaque section porte un identifiant stable et un attribut `data-chapter` ; le sommaire, les repères latéraux et le mode présentation en sont dérivés. Les simulations n'envoient aucune donnée saisie à un service distant.

## Crédits Visuels

- [Terminal portuaire de Hambourg, Felix Rottmann, Pexels](https://www.pexels.com/photo/aerial-shot-of-a-harbor-center-10027239/).
- [Mangue au verger, Tanbirul Islam, Pexels](https://www.pexels.com/photo/fruits-hanging-on-a-tree-9219974/).
- [Licence des photographies Pexels](https://www.pexels.com/license/). Ces photographies illustrent le propos et ne documentent pas directement les pilotes Walmart.
- Dioramas isométriques, illustration portuaire de remplacement, réseau animé, icônes et identité ChainLab : créations vectorielles intégrées au projet.
- Typographies en ligne : Space Grotesk, DM Sans et IBM Plex Mono, via Google Fonts.