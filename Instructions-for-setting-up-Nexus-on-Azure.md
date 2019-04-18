## What's needed:

- Run a Nexus server on Azure
- It should have a dedicated repo for Dex
- HTTPS support is required else Leiningen refuses to download artifacts over HTTP.

## Why:

- To publish artifacts (starfish-*)
- to use artifacts in local and docker tests.

## Steps:

- Install [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-apt?view=azure-cli-latest)
