# flatpak

The Flatpak repository for the apps of endigma: <https://flatpak.endigma.dev>.

An app repository attaches a `.flatpak` file to a GitHub release, then starts the `publish`
workflow here. The workflow adds the app to the Flatpak repository, signs it and replaces the
`gh-pages` branch. The signing key is only in this repository.

To publish a release again, run this command:

    gh workflow run publish.yml -R endigma/flatpak -f repo=endigma/wildfire -f tag=v0.1.1

## Add an app

1. Add its repository to the list in `.github/workflows/publish.yml`.
2. Add its `.flatpakref` file to `site/` and its command to `site/index.html`.
3. Give `APPS_TOKEN` read access to the repository, if it is private.
