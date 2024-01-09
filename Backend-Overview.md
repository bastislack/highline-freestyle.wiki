> [!WARNING]
> This article is still being written. It is therefore not complete and has a good chance to contain incorrect information.

This page should give an overview over the data structure and backend of the app. This is not a full description of all details and it never will be. It is more of a collection of important pieces of information and graphics and can be used to point to when talking about the system or as a reference when working on the app. If you are only looking for how to programmatically interact with the backend, refer to sections [Database level](#database-level) and [Practical usage (code)](#practical-usage-(code)).

The most relevant thread on why we ended up on this design can be found in Issue [#239](https://github.com/bastislack/highline-freestyle/issues/239).


# Data Schema

## Database level

On a technical level all of the following elements are defined. Practically, on a business level, all classes, tables and enums serve the purpose of properly storing Tricks and Combos.

![img](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/db-schema.drawio.png)

### StickableStatus: Official, Custom or Archived

It is important to understand that the primary key of both tricks and combos is always a composition of their id _and_ their "status". This status can be "official", "custom" or "archived". This means, that official and custom (and archived) tricks do not share the same id space. Two tricks can have the same id and only differ in being and official and a custom trick.

The meaning of Official and Custom should be clear: Official tricks are provided with the app, are defined by the developers and can not be altered or deleted by the user (except for the metadata). Custom tricks are created by the user and can be altered arbitrarily or be deleted by the user.

Archived is less obvious and exists for one special case: If an official trick or combo gets deleted and has previously existed in the users database it is not simply deleted. After all, the user might still want to have the trick / combo in his or her list even though it is not an official one anymore. Therefore, when an official trick is deleted by the developers, the status of the trick on the users devices is changed to "Archived". Then the user is prompted on whether the trick should be deleted or converted into a custom trick.


## Practical usage (abstract)

When dealing with tricks and combos, all database transactions are hidden away behind Database Access Objects (DAOs) and the `[DbObject](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/daos/dbObject.ts) "interface". There are two DAOs in the project at the moment: the [TricksDao](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/daos/tricksDao.ts) and the [CombosDao](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/daos/combosDao.ts). Accordingly there are two classes implementing the [DbObject](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/daos/dbObject.ts) "interface": [Trick](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/daos/trick.ts) and [Combo](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/daos/combo.ts).

![dbobjectAndDbObjectDao drawio](https://github.com/bastislack/highline-freestyle/assets/33333283/ffebd916-590c-4812-96a8-c0c80a3c4e03)


Fetching and the creation of tricks is done through the DAOs. When creating or fetching a trick / combo they return a `Trick` or `Combo` object. As these implement the DbObject-"interface", they have to provide a `persist`. This is used for persisting the object to the database, i.e. saving / updating. They further have to provide a `delete`-method for deleting the trick or combo. In short: Create and Read through the DAOs, Updates and Deletes through the objects themselves.

Neither the DAOs nor the DbObjects protect against the deletion of official tricks. 



## Practical usage (code)

How data is handles on a code level shall be explained with an example. We want to load the official trick with the id 42, update the `isFavourite` attribute of the trick and then persist the change to the database. The `changed` attribute will be demonstrated along the way.

### Loading the trick
First we use the `tricksDao` to fetch the trick we want from the database.
```js
import { tricksDao } from '../lib/database';

const entry = await tricksDao.getById(42, "official");
```

Since the `getById`-function simply returns `undefined` if the trick is not in the database, we can do a simple check if the trick existed: 
```js
if(!entry) {
  throw new Error("Doesn't exist!")
}
```

### Updating attributes
Updating the `isFavourite` attibute as storing it is as simple as executing the following two lines:
```js
entry.isFavourite = true;
await entry.persist()
```
Attibutes can simple be manipulated on the js object and then, once the changes should be stored, the `persist`-function is called.

In order to check whether the objects attributes have been changed relative to the values in the database, the `changed` attribute can be used. To demonstrate this, consider the outputs of the console logs that were added to the previous code snippet. The outputs are based on the assumption that `isFavourite` is `false` in the database.
```js
console.log(entry.changed) // -> false

entry.isFavourite = true;
console.log(entry.changed) // -> true

await entry.persist()
console.log(entry.changed) // -> false
```



# Official tricks / combos

## Loading of official tricks / combos

An overview of the data flow from the Google sheet can be seen in the following graphic. A detailed description can be found below.

![dataflow drawio](https://github.com/bastislack/highline-freestyle/assets/33333283/455e0d33-5932-4b39-af3c-9482757e017f)


### 1. From the Google Sheet to the App

The source of truth for the official tricks and combos is the [Google Sheet](https://docs.google.com/spreadsheets/d/1amLK2b6BQkJ10I3LcbUe-D-wgQpHkcgoIrL10TPkHPo). It can be edited only by @bastislack, while every other person can only make comments to recommend changes.

Both tricks and combos are fetched from the Google Sheet via a GitHub Action, which converts them into YAML files. It then stores them at `/src/data/tricks` and `/src/data/combos` and automatically opens a pull request, asking for approval of the update. This PR can then be merged by anyone with "Collaborator" rights or higher.

You can find the Action at `.github/workflows/syncsheet.yml`. The Action basically consists of two scripts:
- `scripts/fetchFromSheet.ts` - can be seen as the "mapper" which converts data in the Google Sheet into YAML files. It takes a Sheet ID and 3 Sheet GIDs (=Table ids), downloads the Tables as TSV *(like CSV, just using Tabs instead of Commas)*, validates the input, and then builds YAML Files for the entries in the Google Sheet.
- `scripts/createPrForSheetsIfNeeded.ts` - This is expected to run after `fetchFromSheet.ts`. If any changes are detected, this script will create or update a Pull Request with the changed YAML files. A maintainer can then review the changes and approve them. If any errors are spotted they have to be changed in the Google Sheet.

Once the tricks are in the project as YAML files, they are then managed by a [custom virtual module](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/data/viteDataPlugin.ts#L10-L29). This module exposes the content of the YAML files to the rest of the App as JS objects. It exposes all tricks, all combos and a hash based on all tricks and combos.


### 2. Internal handling of official tricks

On startup the App checks if the hash stored in the user's local database is different from the one exposed by the virtual module. A difference in the hash indicates that the data in the database is not current and needs to be updated. Therefore, if the hash are different from each other, the official tricks and combos in the local database are updated. This procedure is implemented [here](https://github.com/bastislack/highline-freestyle/blob/rewrite/src/lib/database/official/index.ts) and more information on how updating works can be found in [here](#updating-of-official-tricks) in this article.

From there on out the App works as usual by making use of the local database.


## Updating of official tricks

Official tricks are updated in the Google Sheet and only there. When the developers decide that the changes should be added to the app, the GitHub action is triggered and the updates of the sheet are applied to the app in the form of updating the YAML files.

When the user updates the app, they receive the new official stickables via the YAML files. This means that they still need to be updated in the user's database. This is fairly straight forward, except for when official stickables get removed from the app. Then these tricks get converted into "archived" stickables on the user side and the user gets promped whether the stickables should be converted to custom ones or whether they should be deleted. The process can be seen in the following flowchart:

![update_process drawio](https://github.com/bastislack/highline-freestyle/assets/33333283/09394957-7462-4bc3-a173-d65bdcbfa3b0)

The flowchart displays the functional level but not necessarily the implementation on the technical level. 
