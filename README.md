# pingMastodon

[![Release](https://img.shields.io/github/v/release/franck-paul/pingMastodon)](https://github.com/franck-paul/pingMastodon/releases)
[![Date](https://img.shields.io/github/release-date/franck-paul/pingMastodon)](https://github.com/franck-paul/pingMastodon/releases)
[![Issues](https://img.shields.io/github/issues/franck-paul/pingMastodon)](https://github.com/franck-paul/pingMastodon/issues)
[![License](https://img.shields.io/github/license/franck-paul/pingMastodon)](https://github.com/franck-paul/pingMastodon/blob/main/LICENSE)

## Présentation

Publie une notification sur Mastodon lorsqu’un billet est publié, à l’aide d’une clé d'application créée sur l’instance choisie.

## Réglages

### Instance Mastodon

Dans les réglages de votre profil, créez une application depuis la rubrique **Développement** :

Par exemple :

* Nom de l’application : **pingMastodon** (ou le nom de votre choix).
* Site web de l’application : **<https://open-time.net>** (URL de votre blog).
* URI de redirection : conservez la valeur par défaut.

Cochez **uniquement** l’option `write:statuses` ; les autres autorisations ne sont pas nécessaires.

Validez pour obtenir trois informations :

1. Identifiant de l’application.
1. Secret..
1. **Votre jeton d’accès** ← c’est celui dont vous aurez besoin ci-dessous.

### Dotclear

Ensuite, dans la page principale des réglages du plugin pingMastodon :

1. Saisissez le nom d’hôte de votre **instance** (avec ou sans `https://`), par exemple : `mastodon.social`.
1. Saisissez votre **jeton d’accès** (voir le point 3 ci-dessus).
1. Saisissez éventuellement un **préfixe** qui sera ajouté au début de chaque publication.

Activez ensuite le plugin et enregistrez les réglages.
