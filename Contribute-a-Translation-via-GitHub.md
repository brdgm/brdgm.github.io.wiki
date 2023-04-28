## Overview

This page describes how to contribute a translation to a [brdgm.me](https://brdgm.me/) Solo Helper Application. It uses the [Ark Nova Solo Helper](https://github.com/brdgm/ark-nova-solo-helper) as example, but works for all applications found in [GitHub](https://github.com/brdgm).

This page describes a simple approach which allows you to provide a translation via GitHub without further testing. If you are adventurous, you can also try the [advanced approach via Codespaces](https://github.com/brdgm/brdgm.github.io/wiki/Contribute-a-Translation-via-GitHub-Codespaces).

## Create GitHub Account

If you do not have a GitHub account, go to https://github.com and create one via "Sign up" - it's free!

![github-signup](https://user-images.githubusercontent.com/5614031/235095196-aeb14948-a736-4a44-9096-24c032babd41.png)

## Identify the English master file

Each Solo Helper Application has an English master file located inside the code repository at `src/locales/en.json`. You find all GitHub repositories of the applications at https://github.com/brdgm.

The English Master file for Ark Nova is located at https://github.com/brdgm/ark-nova-solo-helper/blob/develop/src/locales/en.json

## Download the master file

Download the master file via the "Raw" button. Save it with the 2-letter [ISO 639-1 language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) of the target language (e.g. "fr.json" for french).

![github-download-raw-file](https://user-images.githubusercontent.com/5614031/235171083-ea0211d8-5dea-46a7-b654-a3da6bb02d15.png)

## Translate the file

Translate all strings in the JSON file into the target language.

See [JSON Translation File Semantics](https://github.com/brdgm/brdgm.github.io/wiki/JSON-Translation-File-Semantics) for details on the conventions used in the file.

## Upload the file to GitHub

Go back to the master file in GitHub, e.g. The English Master file for Ark Nova is located at https://github.com/brdgm/ark-nova-solo-helper/blob/develop/src/locales/en.json

Click on the edit button and **paste the content** of your translated file into the text field, overwriting the English content.

Overwrite the file name and put in the new file name with the 2-letter language code.

![github-edit-file-name](https://user-images.githubusercontent.com/5614031/235178389-6450d0f0-c554-4f9e-9909-d2c17186813c.png)

Complete the pull request by providing a message in the "Propose changes" text box at the bottom of the screen, and click on the "Propose changes" button:

![github-edit-file-finish](https://user-images.githubusercontent.com/5614031/235179023-dbd9a785-6dcd-4c92-b1a3-3f5a60873817.png)

That's all.

*Sidenote: Technically this creates a pull request that renames and overwrites the English master file. But we will sort this out before merging it in the main code base.*