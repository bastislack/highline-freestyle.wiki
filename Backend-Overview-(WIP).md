> [!WARNING]
> This article is still being written. It is therefore not complete and has a good chance to contain incorrect information.


# Data Schema

## Database level

On a technical level all of the following elements are defined. Practically, on a business level, all classes, tables and enums serve the purpose of properly storing Tricks and Combos.
![img](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/db-schema.drawio.png)


## Practical usage (abstract)

When dealing with tricks and combos, all database transactions are hidden away behind Database Access Objects (DAOs) and the `[DbObject](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/daos/dbObject.ts) "interface". There are two DAOs in the project at the moment: the [TricksDao](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/daos/tricksDao.ts) and the [CombosDao](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/daos/combosDao.ts). Accordingly there are two classes implementing the [DbObject](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/daos/dbObject.ts) "interface": [Trick](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/daos/trick.ts) and [Combo](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/daos/combo.ts).

![dbobjectAndDbObjectDao drawio](https://github.com/bastislack/highline-freestyle/assets/33333283/ffebd916-590c-4812-96a8-c0c80a3c4e03)


Fetching and the creation of tricks is done through the DAOs. When creating or fetching a trick / combo they return a `Trick` or `Combo` object. As these implement the DbObject-"interface", they have to provide a `persist`. This is used for persisting the object to the database, i.e. saving / updating. They further have to provide a `delete`-method for deleting the trick or combo. In short: Create and Read through the DAOs, Updates and Deletes through the objects themselves.

Neither the DAOs nor the DbObjects protect against the deletion of official tricks. 

# Practical usage (code)


# Loading of official tricks

An overview of the data flow from the Google sheet can be seen in the following graphic. A detailed description can be found below.

![dataflow drawio](https://github.com/bastislack/highline-freestyle/assets/33333283/455e0d33-5932-4b39-af3c-9482757e017f)


## 1. From the Google Sheet to the App

The source of truth for the official tricks and combos is the [Google Sheet](https://docs.google.com/spreadsheets/d/1amLK2b6BQkJ10I3LcbUe-D-wgQpHkcgoIrL10TPkHPo). It can be edited only by @bastislack, while every other person can only make comments to recommend changes.

Both tricks and combos are fetched from the Google Sheet via a GitHub Action, which converts them into yaml-files. It then stores them at `/src/data/tricks` and `/src/data/combos` and automatically opens a pull request, asking for approval of the update. This PR can then be merged by anyone with "Collaborator" rights or higher.
> [!IMPORTANT]
> At the time of writing the GitHub action has not been written. The location of the Google Sheet will probably change and it is not clear yet whether the Action is executed at regular intervals or manually.

Once the tricks are in the project as yaml-files, they are then managed by a [custom virtual module](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/data/viteDataPlugin.ts#L10-L29). This module exposes the content of the yaml-files to the rest of the App as js objects. It exposes all tricks, all combos and a hash based on all tricks and combos.


## 2. Internal handling of official tricks

On startup the App checks if the hash stored in the user's local database is different from the one exposed by the virtual module. A difference in the hash indicates that the data in the database is not current and needs to be updated. Therefore, if the hash are different from each other, the official tricks and combos in the local database are updated. This procedure is implemented [here](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/official/index.ts) and more information on how updating works can be found in [here](#updating-of-official-tricks) in this article.

From there on out the App works as usual by making use of the local database.


# Updating of official tricks