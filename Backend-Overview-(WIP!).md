> [!WARNING]
> This article is still being written. It is therefore not complete and has a good chance to contain incorrect information.


# Loading of official tricks

An overview of the data flow from the Google sheet can be seen in the following graphic. A detailed description can be found below.

![dataflow drawio](https://github.com/bastislack/highline-freestyle/assets/33333283/455e0d33-5932-4b39-af3c-9482757e017f)


## 1. From the Google Sheet to the App

The source of truth for the official tricks and combos is the [Google Sheet](https://docs.google.com/spreadsheets/d/1amLK2b6BQkJ10I3LcbUe-D-wgQpHkcgoIrL10TPkHPo). It can be edited only by @bastislack, while every other person can only make comments to recommend changes.

Both tricks and combos are fetched from the Google Sheet via a GitHub Action, which converts them into yaml-files. It then stores them at `/src/data/tricks` and `/src/data/combos` and automatically opens a pull request, asking for approval of the update. This PR can then be merged by anyone with "Collaborator" rights or higher.
> [!IMPORTANT]
> At the time of writing the GitHub action has not been written. The location of the Google Sheet will probably change and it is not clear yet whether the Action is executed at regular intervals or manually.

Once the tricks are in the project as yaml-files, they are then managed by a custom virtual module. This module exposes the content of the yaml-files to the rest of the App as js objects. It exposes all tricks, all combos and a hash based on all tricks and combos.


## 2. Internal handling of official tricks

> [!IMPORTANT]
> To be continued...