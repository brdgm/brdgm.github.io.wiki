## Overview

This page describes how to contribute a translation to a [brdgm.me](https://brdgm.me/) Solo Helper Application. It uses the [Ark Nova Solo Helper](https://github.com/brdgm/ark-nova-solo-helper) as example, but works for all applications found in [GitHub](https://github.com/brdgm).

This page describes an advanced approach using GitHub Codespaces, which allows you to prepare a translation, test it in the running applications and then provide a pull request to contribute it back to the main code base. All this works in your browser.

## Create GitHub Account

If you do not have a GitHub account, go to https://github.com and create one via "Sign up" - it's free!

![github-signup](https://user-images.githubusercontent.com/5614031/235095196-aeb14948-a736-4a44-9096-24c032babd41.png)

## Fork the GitHub Repository

Go to the code repository of the brdgm.me application, e.g. https://github.com/brdgm/ark-nova-solo-helper and click the "Fork" button and confirm to create the fork in the next screen. You now have a copy of the repository in your personal GitHub profile and can work on it.

![github-fork-repository](https://user-images.githubusercontent.com/5614031/235182703-ef984d00-4380-40bd-ad2d-f41116af587a.png)

## Create Codespace

On your fork of the repository, create a new codespace via "Code -> Codespaces -> Create codespace on develop". It make take a bit when you open it the first time.

![github-codespace-create](https://user-images.githubusercontent.com/5614031/235183721-683cd7ca-e077-48e3-9b0a-d0080d327e2d.png)

## Identify the English master file

Each Solo Helper Application has an English master file located inside the code repository at `src/locales/en.json`. Open it in the tree browser.

![github-codespace-open-file](https://user-images.githubusercontent.com/5614031/235183928-26d685fd-9cc7-4f9e-9d52-8bb33c387128.png)

## Save the file under a new file name

Via "File -> Save As..." save the file in the same directory using a new name. Save it with the 2-letter [ISO 639-1 language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) of the target language (e.g. "fr.json" for french).

![github-codespace-file-save-as](https://user-images.githubusercontent.com/5614031/235186263-f96b51b1-e567-483c-92b2-3acb998e5125.png)


## Translate the file

Translate all strings in the JSON file into the target language. Changes are saved automatically.

See [JSON Translation File Semantics](https://github.com/brdgm/brdgm.github.io/wiki/JSON-Translation-File-Semantics) for details on the conventions used in the file.

