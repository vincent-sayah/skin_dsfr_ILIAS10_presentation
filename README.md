# Skin DSFR pour ILIAS 10

**Version stable 1.0.0 — DSFR 1.15.4 · Thème clair**

Ce skin adapte l’interface de la plateforme de formation ILIAS 10 aux principes graphiques du Système de Design de l’État (DSFR). Il s’appuie sur Delos, le thème natif d’ILIAS, et conserve les structures, les fonctionnalités et les règles métier de la plateforme.

Ce dépôt public présente le projet. **Le code source, les archives d’installation et les ressources de distribution sont conservés dans un dépôt privé. Leur accès nécessite l’autorisation préalable du responsable du projet.**

## Demander un accès

**[Déposer une demande d’accès au skin](https://github.com/vincent-sayah/skin_dsfr_presentation/issues/new?template=demande-acces.yml)**

1. Se connecter à GitHub ou créer un compte.
2. Renseigner le formulaire de demande d’accès avec une description générale de l’usage envisagé.
3. Attendre la décision du responsable du projet.
4. En cas d’accord, suivre les instructions de mise à disposition transmises par le responsable.

Les demandes sont publiques. Il convient de ne communiquer aucune donnée personnelle, information confidentielle, adresse interne, identifiant technique ou secret. Une demande, même complète, ne vaut pas autorisation ; aucun accès ni téléchargement n’est accordé automatiquement.

## Identité visuelle

![Palette du thème clair : Bleu France, Rouge Marianne, gris clair, focus et couleurs sémantiques](images/palette.png)

La palette DSFR, la typographie Marianne (lorsque les fontes autorisées sont installées localement) et les espacements harmonisés contribuent à la cohérence graphique. Les états de survol, de sélection, de désactivation et de focus sont adaptés aux composants natifs.

### Boutons et interactions

![Représentation du bouton primaire dans ses états repos, survol, actif, désactivé et focus](images/boutons.png)

### Tuiles et pictogrammes

![Tuiles d’un cours au repos et au survol, et d’une évaluation, avec pictogrammes bleu et rouge](images/tuiles.png)

*Illustrations simplifiées réalisées à partir de la palette et des pictogrammes du skin 1.0.0. Elles ne constituent pas des captures d’une instance ILIAS en production.*

### Exemple DEMO

![Visuel cours DEMO](images/portail_demo.png)

*Exemple objet cours DEMO*

## Principales fonctionnalités

| Domaine | Adaptation proposée |
| --- | --- |
| En-tête | Logo configurable, champ de recherche visible sur écran large, options de recherche natives |
| Navigation | Icônes latérales visibles, menus, fil d’Ariane et onglets harmonisés |
| Typographie | Marianne, avec police de substitution lorsque les fontes ne sont pas installées |
| Formulaires | Champs, listes, cases à cocher, boutons radio, validations et messages d’aide |
| Actions | Boutons primaires, secondaires et tertiaires, états et tailles adaptés |
| Tuiles | Pictogrammes bleu et rouge, titres centrés, survol gris, conservation des miniatures personnalisées |
| Composants | Tableaux, pagination, badges, alertes, modales, accordéons, progression et calendrier |
| Accessibilité | Focus visible, contrastes et adaptation aux modes de contraste forcé |
| Déploiement | Ressources locales, sans CDN, sans modification du PHP ni migration de base de données |

## Compatibilité et qualification

- Plateforme cible : **ILIAS 10**, contrôles statiques réalisés sur les versions 10.2 et 10.12.
- Référentiel graphique : **DSFR 1.15.4**, thème clair.
- Version du skin : **1.0.0**, première version stable.
- Installation et mise à jour documentées ; sauvegarde préalable du skin existant et retour arrière prévus.
- Aucun accès externe requis par le skin en fonctionnement.

Le skin constitue une adaptation graphique des composants ILIAS. Il ne s’agit pas d’une certification DSFR ni d’une déclaration de conformité RGAA. Une recette fonctionnelle et d’accessibilité demeure nécessaire pour chaque environnement, notamment en présence de plugins ou de contenus pédagogiques personnalisés. Le thème sombre n’est pas inclus dans la version 1.0.0.

## Versions

Consulter l’[historique public des versions](CHANGELOG.md). Les packages d’installation et les instructions techniques détaillées sont réservés aux bénéficiaires autorisés.

## Références et conditions d’utilisation

- [Système de Design de l’État (DSFR)](https://www.systeme-de-design.gouv.fr/)
- [Sources officielles du DSFR](https://github.com/GouvernementFR/dsfr)
- [ILIAS](https://www.ilias.de/)

Le projet est indépendant et ne constitue pas un produit officiel du DSFR. L’utilisation des ressources, marques et polices officielles demeure soumise aux conditions et licences applicables. L’ouverture d’une demande ne constitue pas une autorisation d’utilisation de ces ressources.
