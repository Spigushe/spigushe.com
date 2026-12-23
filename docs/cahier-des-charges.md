# Cahier des charges fonctionnel et technique
## Spigushe.com — Portail personnel et hub applicatif

**Version :** 0.1 — Décembre 2026  
**Statut :** Cadrage fonctionnel consolidé  
**Périmètre :** MVP et évolutions futures

---

# 1. Présentation du projet

## 1.1. Contexte

Le domaine `spigushe.com` dispose de plusieurs sous-domaines hébergeant ou destinés à héberger des applications indépendantes.

L'objectif est de créer un portail central permettant de présenter l'univers Spigushe, de centraliser les projets, de documenter les applications et de faciliter leur découverte.

Le portail doit également permettre de présenter différents parcours professionnels, de publier des articles et de proposer un point de contact.

## 1.2. Objectifs

- Créer une landing page personnelle.
- Centraliser les projets et applications.
- Présenter les projets avec leurs architectures et documentations.
- Proposer plusieurs CV adaptés à différents domaines professionnels.
- Disposer d'un blog personnel.
- Permettre l'administration autonome des contenus.
- Automatiser la récupération de certaines informations GitHub.
- Faciliter les évolutions futures sans dépendance technique excessive.

## 1.3. Principes directeurs

1. Simplicité et légèreté.
2. Architecture modulaire.
3. Faible dépendance aux services externes.
4. Administration sans redéploiement.
5. Séparation entre données éditoriales et code applicatif.
6. Sécurité et sauvegardes intégrées dès le MVP.
7. Indépendance des applications référencées.

# 2. Identité visuelle et expérience utilisateur

## 2.1. Direction artistique

Le portail adoptera une identité éditoriale minimaliste, principalement claire, avec quelques éléments graphiques inspirés des interfaces technologiques.

La direction artistique devra rester propre au portail. Les applications référencées conservent leurs identités visuelles respectives.

### Typographie

- Typographie principale : à définir.
- Atkinson Hyperlegible : utilisée pour les contenus longs afin de favoriser le confort de lecture.
- Hiérarchie typographique claire.
- Bonne lisibilité sur mobile et desktop.

## 2.2. Navigation

Navigation principale envisagée :

- Accueil
- Projets
- CV / Profil
- Blog
- Contact

Les rubriques et leur organisation devront être administrables.

## 2.3. Page d'accueil

La page d'accueil devra combiner :

- Une introduction à l'univers Spigushe.
- Une présentation personnelle.
- Une sélection de projets.
- Une sélection d'applications.
- Les derniers articles.
- Des accès rapides aux différentes rubriques.

La composition devra rester configurable.

## 2.4. Responsive design

L'interface devra être utilisable sur :
- Desktop.
- Tablette.
- Smartphone.

Une attention particulière sera portée à la lisibilité et à la navigation tactile.

# 3. Gestion des projets et applications

## 3.1. Organisation

Trois niveaux de contenu :

1. Portail : Spigushe.
2. Projet : regroupement thématique ou fonctionnel.
3. Application : produit ou service appartenant à un projet.

Un projet pourra regrouper plusieurs applications, services et documentations.

## 3.2. Fiches applications

Chaque application disposera d'une fiche comprenant :

- Nom.
- Logo ou capture d'écran.
- Description courte.
- Description détaillée.
- Fonctionnalités principales.
- Statut du projet.
- URL d'accès.
- Documentation.
- Dépôts GitHub associés.
- Dernière version publiée.
- Dernier commit.
- Statut des workflows GitHub Actions.
- Relations avec les autres applications et services.

La présentation sous forme de carte comprendra une image, un titre et un accès aux informations détaillées.

## 3.3. Statuts

Les statuts devront être administrables.

Valeurs initiales proposées :

- Concept.
- En développement.
- Alpha.
- Bêta.
- En production.
- En maintenance.
- Archivé.

## 3.4. Relations entre applications

Le modèle devra permettre de documenter :

- Les dépendances fonctionnelles.
- Les dépendances techniques.
- Les services partagés.
- Les systèmes d'identité et d'authentification.
- Les relations entre projets.

Une représentation graphique des relations devra être possible.

## 3.5. Documentation technique

Les documentations seront basées sur Markdown.

Prise en charge de Mermaid pour les diagrammes :

- Architecture applicative.
- Architecture infrastructure.
- Flux de données.
- Dépendances.
- Séquences d'interactions.

Plusieurs documents pourront être associés à un projet ou à une application.

Chaque document disposera d'un titre, d'une description et d'une langue.

# 4. Projets initialement référencés

## 4.1. Gurchon Hall

**Domaine :** gurchon.spigushe.com  
**Statut :** Existant.

Application consacrée à l'écosystème Vampire: The Eternal Struggle.

Fonctionnalités principales :
- Gestion de collection.
- Construction de decks.
- Suivi des résultats individuels.

## 4.2. Etheria

**Domaine :** etheria.spigushe.com  
**Statut :** À développer.

Projet Etheria Cite Concepts.

Lié à un hub JDR :
- jdr.spigushe.com

Objectif : centraliser les différents jeux et contenus utilisés, créés ou produits.

## 4.3. Barrins Project

**Domaine :** *.barrins-codex.org  
**Statut :** Existant, à intégrer au portail.

Projet monolithique regroupant plusieurs applications et services :

- Tamiyo Scroll.
- Tolaria News.
- Goblin Guide.
- Karn Tablets.

Le projet comporte notamment des services mutualisés d'identification, de SSO et de machine learning.

Le portail devra permettre de présenter l'ensemble comme un projet cohérent, tout en conservant des fiches indépendantes pour ses applications.

Aucune migration des applications vers les sous-domaines Spigushe n'est prévue.

# 5. CV et profil personnel

## 5.1. Gestion des profils

Le portail devra permettre de gérer plusieurs orientations professionnelles.

Les différentes versions de CV devront partager une base d'informations commune tout en permettant des personnalisations.

## 5.2. Données communes

- Expériences professionnelles.
- Formations.
- Compétences.
- Certifications.
- Langues.
- Réalisations.
- Projets.

## 5.3. Personnalisation

Chaque CV pourra sélectionner et ordonner les expériences et compétences pertinentes.

Possibilité de modifier :
- Le titre professionnel.
- L'accroche.
- Les compétences mises en avant.
- Les expériences affichées.
- L'ordre des sections.
- La langue.

## 5.4. Export

Génération de PDF directement depuis le portail.

Les CV devront pouvoir être consultés en ligne et téléchargés.

# 6. Blog personnel

## 6.1. Fonctionnalités

- Création d'articles Markdown.
- Catégories.
- Tags.
- Images.
- Dates de publication.
- Gestion des brouillons.
- Prévisualisation.
- Publication et dépublication.
- Versions françaises et anglaises indépendantes.

Le MVP privilégiera une expérience éditoriale simple.

Les commentaires, fonctions sociales et autres fonctionnalités avancées ne sont pas prioritaires.

## 6.2. Évolutivité

Prévoir une architecture permettant d'ajouter ultérieurement :
- Recherche.
- Archives.
- Flux RSS enrichi.
- Commentaires.

# 7. Gestion des pages et contenus

## 7.1. Pages dynamiques

L'administration devra permettre de :

- Créer des pages.
- Modifier des pages.
- Supprimer des pages.
- Modifier leurs URLs.
- Réorganiser les rubriques.
- Modifier les menus.
- Définir leur visibilité.

## 7.2. Édition

Markdown sera le format de contenu principal du MVP.

L'interface proposera :
- Un éditeur de texte.
- Une prévisualisation.
- La prise en charge des images.
- Le rendu des diagrammes Mermaid.
- La gestion des langues.

## 7.3. Visibilité

Trois niveaux de visibilité :

- Public : accessible à tous.
- Administration : visible uniquement par l'administrateur.
- Restreint : accessible aux utilisateurs authentifiés autorisés.

La simple possession d'une URL ne devra pas être considérée comme une protection suffisante pour les contenus confidentiels.

# 8. Intégration GitHub

## 8.1. Objectifs

Récupérer automatiquement les informations utiles aux fiches projets et applications.

Les dépôts publics et privés devront être pris en charge.

## 8.2. Synchronisation

MVP :
- Utilisation de l'API GitHub.
- Synchronisation quotidienne.
- Stockage des données récupérées dans SQLite.
- Gestion des erreurs de synchronisation.

Évolution :
- Webhooks GitHub.
- Synchronisation événementielle.
- Synchronisation périodique de contrôle.

## 8.3. Informations récupérées

- Nom du dépôt.
- Description.
- URL.
- Dernier commit.
- Dernière release.
- Historique des releases.
- Workflows GitHub Actions.
- Dernier statut d'exécution de chaque workflow.

Les releases et les workflows seront les informations prioritaires.

## 8.4. Sécurité GitHub

Utiliser des accès API limités aux dépôts nécessaires.

Les secrets et tokens devront être conservés côté serveur et ne jamais être exposés au frontend.

Les informations récupérées depuis les dépôts privés ne devront pas être publiées automatiquement.

La visibilité de chaque information sera contrôlée par l'administration.

# 9. Administration

## 9.1. Accès

Administration réservée à un administrateur initial.

Authentification locale :
- Identifiant et mot de passe.
- Possibilité d'activer une authentification TOTP.

Les sessions devront être sécurisées.

## 9.2. Modules d'administration

- Tableau de bord.
- Gestion des pages.
- Gestion des projets.
- Gestion des applications.
- Gestion des relations.
- Gestion des documentations.
- Gestion du blog.
- Gestion des CV.
- Gestion des médias.
- Gestion des intégrations GitHub.
- Gestion des sauvegardes.

## 9.3. Publication

Chaque contenu éditorial devra pouvoir être :
- En brouillon.
- Prévisualisé.
- Publié.
- Dépublié.

La publication ne devra nécessiter aucun redéploiement.

# 10. Contact

Une page de contact devra proposer :

- Un formulaire.
- Des liens externes vers les profils et plateformes pertinentes.

Le formulaire devra prévoir :
- Nom.
- Adresse email.
- Objet.
- Message.
- Protection anti-spam.
- Validation des données côté serveur.

L'envoi devra être réalisé par un service email configurable.

Prévoir une gestion raisonnable de la conservation des messages et des données personnelles.

# 11. Internationalisation

Le portail sera bilingue français / anglais.

Chaque contenu pourra disposer de ses propres traductions.

Les langues seront indépendantes en matière de publication.

Une page pourra être publiée en français sans que sa version anglaise soit nécessairement disponible.

Prévoir :
- Navigation par langue.
- URLs cohérentes.
- Métadonnées SEO localisées.
- Gestion des traductions manquantes.

# 12. Référencement et statistiques

## 12.1. SEO

À intégrer dès le MVP :

- URLs lisibles.
- Métadonnées personnalisables.
- Balises Open Graph.
- Sitemap XML.
- Robots.txt.
- Titres et descriptions.
- Gestion des langues.
- URLs canoniques.

## 12.2. Flux RSS

Un flux RSS devra être proposé pour les publications du blog.

## 12.3. Statistiques

Prévoir une possibilité d'intégrer ultérieurement un outil de mesure d'audience respectueux de la vie privée.

# 13. Architecture technique

## 13.1. Hébergement

VPS existant.

Le portail devra fonctionner indépendamment des applications référencées.

## 13.2. Base de données

SQLite3.

Les données éditoriales, projets, applications, traductions, relations et informations de synchronisation seront conservées en base.

Prévoir :
- Migrations versionnées.
- Contraintes d'intégrité.
- Index adaptés.
- Transactions.
- Gestion des erreurs.

## 13.3. Backend

Backend léger, limité aux fonctionnalités nécessaires :

- API pour les opérations d'administration.
- Authentification.
- Gestion des contenus.
- Génération des CV.
- Synchronisation GitHub.
- Gestion des médias.
- Sauvegardes et restaurations.
- Traitement des formulaires.

Éviter la multiplication des services et dépendances.

## 13.4. Frontend

Interface publique et administration.

Le choix du framework et de la stack précise reste à effectuer lors de la conception technique.

Exigences :
- Responsive.
- Performances.
- Accessibilité.
- Séparation des espaces publics et privés.
- Maintenance simple.

## 13.5. Stockage

Les médias seront stockés sur disque dans un espace persistant indépendant du code applicatif.

Les données devront survivre aux redéploiements.

# 14. Sécurité

Exigences minimales :

- HTTPS obligatoire.
- Authentification sécurisée.
- Hashage robuste des mots de passe.
- Protection contre les attaques CSRF.
- Protection contre les injections SQL.
- Validation des entrées.
- Protection des sessions.
- Limitation des tentatives de connexion.
- Protection anti-spam du formulaire.
- Contrôle des droits d'accès aux contenus.
- Protection des tokens GitHub.
- Journalisation des événements administratifs importants.

Le rendu Markdown devra être protégé contre les injections HTML et JavaScript.

# 15. Sauvegardes et restauration

## 15.1. Sauvegarde automatique

Prévoir une sauvegarde quotidienne comprenant :

- Base SQLite.
- Médias.
- Données nécessaires à la reconstruction du portail.

Les secrets d'exploitation ne devront pas être exportés en clair.

## 15.2. Export manuel

L'administration permettra de générer une archive ZIP complète.

## 15.3. Restauration

L'administration devra permettre :
- De sélectionner une sauvegarde.
- De vérifier son intégrité.
- De restaurer la base.
- De restaurer les médias.
- De restaurer l'ensemble du portail.

Une procédure de sécurité devra protéger contre une restauration accidentelle et permettre un retour arrière en cas d'échec.

## 15.4. Portabilité

Les données devront pouvoir être récupérées et réutilisées indépendamment de l'application.

# 16. Identité et authentification interprojets

Le portail disposera initialement de son propre système d'authentification.

Aucune dépendance au SSO de Barrins Project ou à un autre service externe n'est requise.

Une réflexion sur une éventuelle mutualisation de l'identité pourra être menée après :
- La mise en production du portail.
- Une période d'exploitation raisonnable.
- L'évaluation des besoins réels.
- La stabilisation des systèmes existants.

# 17. Exigences non fonctionnelles

- Faible consommation de ressources.
- Temps de chargement réduit.
- Accessibilité et lisibilité.
- Compatibilité avec les navigateurs modernes.
- Maintenance simplifiée.
- Absence de dépendance obligatoire à un service SaaS.
- Sauvegarde et restauration fiables.
- Séparation entre code, données et médias.
- Fonctionnement dégradé raisonnable si GitHub est indisponible.
- Absence de nécessité de redéployer pour modifier les contenus.

# 18. Roadmap prévisionnelle

## MVP — Version 1.0

- Socle applicatif.
- Page d'accueil.
- Navigation.
- Gestion des pages Markdown.
- Gestion des projets et applications.
- Fiches détaillées.
- Documentation Markdown et Mermaid.
- CV multiples et génération PDF.
- Blog.
- Multilingue.
- Administration.
- Authentification.
- Synchronisation GitHub quotidienne.
- Formulaire de contact.
- SEO et RSS.
- Sauvegarde et restauration.

## Version 1.x

- Webhooks GitHub.
- Visualisation avancée des relations entre applications.
- Amélioration de l'administration.
- Historique des synchronisations.
- Amélioration des exports CV.
- Statistiques de fréquentation.

## Version 2.x

- Éditeur de pages plus avancé.
- Composants éditoriaux configurables.
- Éventuelle mutualisation de l'identité.
- Intégrations complémentaires.
- Évolutions du blog.

# 19. Critères d'acceptation du MVP

Le MVP sera considéré comme exploitable lorsque :

1. Le portail sera accessible sur `spigushe.com`.
2. Un visiteur pourra découvrir les projets et leurs applications.
3. Les fiches applications pourront présenter leurs documentations et relations.
4. Plusieurs CV pourront être gérés et exportés en PDF.
5. Le blog permettra de publier des articles en français et en anglais.
6. Les contenus pourront être modifiés sans redéploiement.
7. Les dépôts GitHub publics et privés pourront être synchronisés.
8. Les releases et workflows seront consultables.
9. L'administration sera protégée.
10. Le formulaire de contact fonctionnera.
11. Une sauvegarde complète pourra être exportée.
12. Une restauration complète pourra être effectuée depuis l'administration.
13. Les pages seront correctement référencées par les moteurs de recherche.

---

# 20. Points restant à définir lors de la conception technique

Les décisions suivantes ne sont pas encore figées :

- Framework frontend et backend.
- Stratégie de rendu : SSR, SSG ou hybride.
- Moteur de génération PDF.
- Politique de rétention des sauvegardes.
- Fournisseur d'envoi des emails.
- Outil éventuel de statistiques.
- Fréquence et stratégie de conservation des historiques GitHub.
- Structure précise des tables SQLite.
- Gestion des médias et formats acceptés.
- Politique de gestion des URLs et redirections.

Ces éléments devront être arbitrés avant l'implémentation correspondante, sans remettre en cause les orientations fonctionnelles validées.
