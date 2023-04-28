## Overview

This page describes how to contribute a translation to a [brdgm.me](https://brdgm.me/) Solo Helper Application. It uses the [Ark Nova Solo Helper](https://github.com/brdgm/ark-nova-solo-helper) as example, but works for all applications found in [GitHub](https://github.com/brdgm).

This page describes the simplest approach by sending the translation via email.

## Identify the English master file

Each Solo Helper Application has an English master file located inside the code repository at `src/locales/en.json`. You find all GitHub repositories of the applications at https://github.com/brdgm.

The English Master file for Ark Nova is located at https://github.com/brdgm/ark-nova-solo-helper/blob/develop/src/locales/en.json

## Download the master file

Download the master file via the "Raw" button. Save it with the 2-letter [ISO 639-1 language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) of the target language (e.g. "fr.json" for french).

![github-download-raw-file](https://user-images.githubusercontent.com/5614031/235171083-ea0211d8-5dea-46a7-b654-a3da6bb02d15.png)

## Translate the file

Translate all strings in the JSON file into the target language.

See [JSON Translation File Semantics](https://github.com/brdgm/brdgm.github.io/wiki/JSON-Translation-File-Semantics) for details on the conventions used in the file.

## Send translation via Email

Send the completed translation to the email address provided here: https://brdgm.me/imprint.html
