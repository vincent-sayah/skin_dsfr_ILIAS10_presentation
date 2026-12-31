# Skin DSFR pour ILIAS 10

**Version stable 1.1.2 — DSFR 1.15.4 · Thèmes clair, sombre et système**

Validée le 31 décembre 2026. Les versions stables 1.0.0 (thème clair uniquement) et 1.1.0 (révision 3) restent conservées.

Ce skin adapte l’interface de la plateforme de formation ILIAS 10 aux principes graphiques du Système de Design de l’État (DSFR). Il s’appuie sur Delos, le thème natif d’ILIAS, et conserve les structures, les fonctionnalités et les règles métier de la plateforme.

Ce dépôt public présente le projet. **Le code source, les archives d’installation et les ressources de distribution sont conservés dans un dépôt privé. Leur accès nécessite l’autorisation préalable du responsable du projet.**

## Demander un accès

**[Déposer une demande d’accès au skin](https://github.com/vincent-sayah/skin_dsfr_ILIAS10_presentation/issues/new?template=demande-acces.yml)**

1. Se connecter à GitHub ou créer un compte.
2. Renseigner le formulaire de demande d’accès avec une description générale de l’usage envisagé.
3. Attendre la décision du responsable du projet.
4. En cas d’accord, suivre les instructions de mise à disposition transmises par le responsable.


## Nouveautés de la version 1.1.0

Le composant officiel DSFR « Paramètres d’affichage », accessible dans le pied de page, propose trois réglages :

| Réglage | Comportement |
| --- | --- |
| Clair | Palette claire de la version 1.0.0, par défaut |
| Sombre | Palette sombre DSFR, y compris les pictogrammes de tuiles livrés avec le skin |
| Système | Suit le mode d’affichage du système d’exploitation, y compris ses changements |

Le choix s’applique sans rechargement et est conservé localement dans le navigateur. Les corrections des révisions 2 et 3 améliorent la lisibilité en mode sombre des menus, tableaux, formulaires, filtres, groupes de tuiles, questionnaires et calendriers. Les contenus pédagogiques personnalisés et les images importées ne sont pas inversés automatiquement.

## Correctifs de la version 1.1.2

Cette version consolide les correctifs 1.1.1 et 1.1.2 du thème sombre :

- Visibilité de la commande de repli du volet latéral.
- Contrastes des catégories, des objets et des états de sélection de la fenêtre « Ajouter un nouvel objet ».
- Lisibilité des commandes, repères et zones de saisie de l’éditeur de page.
- Adaptation des tableaux pédagogiques standard, en édition et après enregistrement.
- Conservation du thème clair et des styles de contenus personnalisés.

## Identité visuelle

![Palette du thème clair : Bleu France, Rouge Marianne, gris clair, focus et couleurs sémantiques](images/palette.png)

La palette DSFR, la typographie Marianne (lorsque les fontes autorisées sont installées localement) et les espacements harmonisés contribuent à la cohérence graphique. Les états de survol, de sélection, de désactivation et de focus sont adaptés aux composants natifs.

### Palette sombre

Les couleurs de référence du thème sombre sont adaptées aux surfaces, actions et contrastes de l’interface :

| Usage | Couleur |
| --- | --- |
| Fond principal | `#161616` |
| Fond alternatif | `#1E1E1E` |
| Fond contrasté | `#242424` |
| Texte courant | `#CECECE` |
| Titres | `#FFFFFF` |
| Actions principales | `#8585F6` |
| Accent rouge des pictogrammes | `#F95C5E` |

### Boutons et interactions

![Représentation du bouton primaire dans ses états repos, survol, actif, désactivé et focus](images/boutons.png)

### Tuiles et pictogrammes

![Tuiles d’un cours au repos et au survol, et d’une évaluation, avec pictogrammes bleu et rouge](images/tuiles.png)

*Illustrations simplifiées réalisées à partir de la palette et des pictogrammes du skin 1.0.0. Elles ne constituent pas des captures d’une instance ILIAS en production.*

### Exemple DEMO thème clair

![Visuel cours DEMO](images/portail_demo.png)

*Exemple d’un objet cours en thème clair.*

### Exemple DEMO thème sombre

![Visuel cours DEMO](images/theme_sombre.png)

*Exemple d’un objet cours en thème sombre.*

## Principales fonctionnalités

| Domaine | Adaptation proposée |
| --- | --- |
| En-tête | Logo configurable, champ de recherche visible sur écran large, options de recherche natives |
| Navigation | Icônes latérales visibles, menus, fil d’Ariane et onglets harmonisés |
| Modes d’affichage | Clair, sombre et système ; composant officiel DSFR dans le pied de page, préférence locale |
| Typographie | Marianne, avec police de substitution lorsque les fontes ne sont pas installées |
| Formulaires | Champs, listes, cases à cocher, boutons radio, validations et messages d’aide |
| Actions | Boutons primaires, secondaires et tertiaires, états et tailles adaptés |
| Tuiles | Pictogrammes bleu et rouge adaptés aux deux palettes, titres centrés, survol, conservation des miniatures personnalisées |
| Composants | Tableaux, pagination, badges, alertes, modales, accordéons, progression et calendrier |
| Accessibilité | Focus visible, contrastes et adaptation aux modes de contraste forcé |
| Déploiement | Ressources locales, sans CDN, sans modification du PHP ni migration de base de données |

## Compatibilité et qualification

- Plateforme cible : **ILIAS 10**, contrôles statiques réalisés sur les versions 10.2 et 10.12.
- Référentiel graphique : **DSFR 1.15.4**, palettes claire et sombre.
- Version du skin : **1.1.2**, version stable validée le 31 décembre 2026.
- Installation et mise à jour documentées ; sauvegarde préalable du skin existant et retour arrière prévus.
- Aucun accès externe requis par le skin en fonctionnement.

Le skin constitue une adaptation graphique des composants ILIAS. Il ne s’agit pas d’une certification DSFR ni d’une déclaration de conformité RGAA. Une recette fonctionnelle et d’accessibilité demeure nécessaire pour chaque environnement, notamment en présence de plugins ou de contenus pédagogiques personnalisés. Les scénarios automatisés de rendu navigateur sont documentés mais leur exécution complète n’a pas été réalisée lors de la qualification de la version 1.1.2. Le statut stable repose sur la validation du mainteneur et les contrôles techniques documentés.

## Versions

| Version | Statut | Modes disponibles |
| --- | --- | --- |
| 1.1.2 | Stable, version courante | Clair, sombre, système |
| 1.1.0 (révision 3) | Stable, conservée | Clair, sombre, système |
| 1.0.0 | Stable, conservée | Clair |

Consulter l’[historique public des versions](CHANGELOG.md). Les packages d’installation et les instructions techniques détaillées sont réservés aux bénéficiaires autorisés.

## Références et conditions d’utilisation

- [Système de Design de l’État (DSFR)](https://www.systeme-de-design.gouv.fr/)
- [Sources officielles du DSFR](https://github.com/GouvernementFR/dsfr)
- [ILIAS](https://www.ilias.de/)

Le projet est indépendant et ne constitue pas un produit officiel du DSFR. L’utilisation des ressources, marques et polices officielles demeure soumise aux conditions et licences applicables. L’ouverture d’une demande ne constitue pas une autorisation d’utilisation de ces ressources.
