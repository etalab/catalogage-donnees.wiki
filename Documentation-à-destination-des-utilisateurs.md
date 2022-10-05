# Qu'est-ce que catalogue.data.gouv.fr ?

catalogue.data.gouv.fr est un service en ligne qui permet à des organisations de créer, gérer et ouvrir leurs catalogues de jeux de données.

Il est porté par le pôle Recensement des données publiques et accompagnement de l’ouverture au sein d'[Etalab](https://etalab.gouv.fr/).

### Qu'est-ce qu'un catalogue ?

Dans le contexte de catalogue.data.gouv.fr, un "catalogue" est une liste de jeux de données et leurs métadonnées, c'est à dire des informations qui les décrivent (titre, description, mots-clés, date de publication, etc.).

Les "jeux de données" catalogués sont le plus souvent des fichiers tabulaires (XLS, XLSX, CSV...) mais peuvent aussi prendre la forme de bases de données ou d'API, voire, dans certains cas, de sites web.

Le contenu des jeux de données lui-même, qui n'est pas stocké ni diffusé par catalogue.data.gouv.fr, a vocation, s'il s'agit d'un [document administratif communicable](https://guides.etalab.gouv.fr/juridique/opendata/), à être ouvert sur [data.gouv.fr](https://www.data.gouv.fr/).

# Comment se connecter à catalogue.data.gouv.fr ?

Vous pouvez utiliser catalogue.data.gouv.fr si vous faites partie d'une [organisation déjà présente sur le service](#quelles-sont-les-organisations-d%C3%A9j%C3%A0-pr%C3%A9sentes-sur-cataloguedatagouvfr-). Sinon, vous pouvez [demander qu'elle soit ajoutée](#comment-inscrire-mon-organisation-sur-cataloguedatagouvfr-).

Si votre organisation est enregistrée, vous devez d'abord créer un compte utilisateur sur Mon Compte Pro afin de vous connecter et d'utiliser catalogue.data.gouv.fr, en cliquant sur le bouton "S'identifier avec Mon Compte Pro" sur la page d'accueil.

Le numéro SIRET de votre organisation vous sera demandé par Mon Compte Pro. Si vous ne connaissez pas le numéro SIRET de votre organisation, vous pouvez l'obtenir en faisant une recherche sur [l'Annuaire des entreprises](https://annuaire-entreprises.data.gouv.fr/) (y compris s'il s'agit d'un ministère, d'un opérateur ou d'un autre établissement public).

Une fois connecté, vous pourrez parcourir les catalogues des organisations présentes sur catalogue.data.gouv.fr et contribuer au catalogue de votre organisation.

<img width="624" src="https://user-images.githubusercontent.com/25462034/190984223-1dfb287e-ae73-469d-801f-bc2169508e2e.png">

### Mon compte pro

[Mon Compte Pro](https://moncomptepro.beta.gouv.fr/) est un service de l'Etat qui vous authentifie de façon sécurisée et qui vérifie que vous faites bien partie de l'organisation que vous avez déclarée, sans nous partager vos informations personnelles. Ainsi, grâce à Mon Compte Pro, vous pourrez très rapidement commencer à utiliser catalogue.data.gouv.fr sans passer par une étape supplémentaire de validation ou être invité par un autre membre de votre organisation.

# Comment inscrire mon organisation sur catalogue.data.gouv.fr ?

Pour l'instant, les organisations éligibles à rejoindre catalogue.data.gouv.fr sont toutes les administrations centrales (ministères, services déconcentrés...) ainsi que les opérateurs sous leur tutelle, au service notamment de [leur stratégie en matière de politique de la donnée](https://www.etalab.gouv.fr/politique-de-la-donnee-des-algorithmes-et-des-codes-sources-15-strategies-ministerielles-et-500-actions-pour-accelerer/).

Si souhaitez que votre organisation (par exemple un ministère ou un opérateur sous tutelle d'un ministère) soit présente sur catalogue.data.gouv.fr, vous pouvez demander son ajout en suivant [ce guide](https://github.com/etalab/catalogage-donnees-config#ajouter-une-organisation) ou en [contactant l'équipe](mailto:catalogue@data.gouv.fr).

# Quelles sont les organisations déjà présentes sur catalogue.data.gouv.fr ?

* Ministère de la Culture

# Comment créer un catalogue sur catalogue.data.gouv.fr ?

Sur catalogue.data.gouv.fr, chaque catalogue appartient à une organisation et une organisation ne peut avoir qu'un seul catalogue.

[La création d'un catalogue](https://github.com/etalab/catalogage-donnees-config#activer-le-catalogue-dune-organisation) peut se faire au même moment que [l'ajout de son organisation sur catalogue.data.gouv.fr](#quelles-organisations-peuvent-%C3%AAtre-pr%C3%A9sentes-sur-cataloguedatagouvfr-), mais peut également avoir lieu dans un second temps. En effet, une organisation peut dans un premier temps ne pas avoir de catalogue, par exemple afin de permettre à ses agents d'accéder au service tout en prenant le temps de préparer la création de son catalogue.

A sa création, un catalogue ne contient aucune entrée (fiche décrivant un jeu de données). Les fiches doivent être créées par les contributeurs dans l'outil.

Si votre organisation a déjà créé un catalogue en dehors de catalogue.data.gouv.fr, notre équipe technique peut procéder à son import, dans certaines conditions.

# Comment sont décrits les jeux de données sur catalogue.data.gouv.fr ?

Un catalogue de jeux de données contient la description des jeux de données, également appelée "métadonnées". Il est composé de différents champs qui contiennent des informations sur les jeux de données telles que leur titre, description, mots-clés, date de publication, etc.

Un [schéma de données](https://github.com/etalab/schema-catalogue-donnees) a été créé pour spécifier la structure et le contenu d'un catalogue sur catalogue.data.gouv.fr. Ce schéma a vocation à permettre aux organisations de produire, mettre à jour et publier un catalogue de données dans un format commun et conforme à leurs pratiques respectives.

Certains champs du schéma commun sont obligatoires, d'autres facultatifs.

### Enrichissement du schéma commun

 il est possible d'ajouter des "champs complémentaires" définis dans un schéma qui vous est propre. Votre schéma doit être enregistré au moment de [la création de votre catalogue](#comment-cr%C3%A9er-un-catalogue-sur-cataloguedatagouvfr-). Il doit par ailleurs respecter les conditions techniques de catalogue.data.gouv.fr.

# Comment importer un catalogue préexistant sur catalogue.data.gouv.fr ?

Processus en cours de définition cf. [#343](https://github.com/etalab/catalogage-donnees/issues/343).

# Comment contacter l'équipe de catalogue.data.gouv.fr ?



Pour toute demande, [vous pouvez contacter l'équipe par email](mailto:catalogue@data.gouv.fr).

 Vous pouvez contacter [Mario Restuccia](mailto:mario.restuccia@data.gouv.fr) ou [Johan Richer](mailto:johan.richer@etalab.club) pour toutes autres questions.