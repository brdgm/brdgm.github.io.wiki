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

## Preview your changes

If you want to preview the changes, enter the following command in the "Terminal" window at the bottom of the screen:
```
npm run serve
```
This can take a bit of time to start up.

![github-codespace-edit-run-serve](https://user-images.githubusercontent.com/5614031/235187141-aa17ede3-3261-4c8f-8ee2-b281f0e6b19d.png)

A message will be displayed asking you to open the application from port 8080 in a browser, confirm by clicking the "Open in Browser" button. It may take a bit until it shows the application in the new browser window. You may have to reload it.

![github-codespace-open-browser](https://user-images.githubusercontent.com/5614031/235187492-22c89cbf-1823-43db-8903-065e4e82c73c.png)

Then you can update the translation and verify them inside of the application at the same time. Changes in the JSON files are saved automatically. You need to refresh the browser window to see the changes in effect.

![github-codespace-preview](https://user-images.githubusercontent.com/5614031/235187818-c9a8a569-920c-4a15-a311-33834b43bf32.png)

## Submit your Translation as Pull Request

Once you are happy with your translation, follow these steps to create a pull request.

On the bottom of the screen, click on the "develop" branch name, and choose "+ Create new branch..." from the list that pops up.

![github-codespace-create-branch](https://user-images.githubusercontent.com/5614031/235188201-a0bd3628-db55-455c-b80f-7bc46e06d460.png)

On the left side, click on the "Source Control" button, and provide a commit message in the text box, then click the "Commit" button.

![github-codespace-commit](https://user-images.githubusercontent.com/5614031/235188458-c11dbfc6-74cc-4e82-992c-07ec4b2c2a68.png)

You may get a message that there are now stages changes to commit. Click on "yes" or "always" to include the new translated file you created.

![github-codespace-commit-stage](https://user-images.githubusercontent.com/5614031/235188824-0c9b0fce-abf6-4fef-9b08-5ebe03ff6ad5.png)

Then, click on the "Publish Branch" button (this uploads you changes to your copy of the GitHub repository).

![githug-codespace-publish-branch](https://user-images.githubusercontent.com/5614031/235189039-559db3c4-fbd6-4d21-8e96-e8bf8fa4b894.png)

Finally, create a pull request with your changes and click on the "Create" button.

![github-codespace-create-pr](https://user-images.githubusercontent.com/5614031/235189229-de3a5d3c-91f3-4bda-81fc-9ba0a0485e47.png)
