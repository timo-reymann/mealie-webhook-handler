mealie-webhook-handler
===

<p align="center">
	<img width="300" src="./.github/images/logo.png">
    <br />
</p>

[![Standard Readme Style](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)
[![GitHub Release](https://img.shields.io/github/v/tag/timo-reymann/mealie-webhook-handler?label=version)](https://github.com/timo-reymann/mealie-webhook-handler/releases)
[![Docker Pulls](https://img.shields.io/docker/pulls/timoreymann/mealie-webhook-handler?style=flat)](https://hub.docker.com/r/timoreymann/mealie-webhook-handler)
[![GitHub all releases download count](https://img.shields.io/github/downloads/timo-reymann/mealie-webhook-handler/total)](https://github.com/timo-reymann/mealie-webhook-handler/releases)
[![LICENSE](https://img.shields.io/github/license/timo-reymann/mealie-webhook-handler)](https://github.com/timo-reymann/mealie-webhook-handler/blob/main/LICENSE)
[![CircleCI](https://circleci.com/gh/timo-reymann/mealie-webhook-handler.svg?style=shield)](https://app.circleci.com/pipelines/github/timo-reymann/mealie-webhook-handler)
[![Renovate](https://img.shields.io/badge/renovate-enabled-green?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAzNjkgMzY5Ij48Y2lyY2xlIGN4PSIxODkuOSIgY3k9IjE5MC4yIiByPSIxODQuNSIgZmlsbD0iI2ZmZTQyZSIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoLTUgLTYpIi8+PHBhdGggZmlsbD0iIzhiYjViNSIgZD0iTTI1MSAyNTZsLTM4LTM4YTE3IDE3IDAgMDEwLTI0bDU2LTU2YzItMiAyLTYgMC03bC0yMC0yMWE1IDUgMCAwMC03IDBsLTEzIDEyLTktOCAxMy0xM2ExNyAxNyAwIDAxMjQgMGwyMSAyMWM3IDcgNyAxNyAwIDI0bC01NiA1N2E1IDUgMCAwMDAgN2wzOCAzOHoiLz48cGF0aCBmaWxsPSIjZDk1NjEyIiBkPSJNMzAwIDI4OGwtOCA4Yy00IDQtMTEgNC0xNiAwbC00Ni00NmMtNS01LTUtMTIgMC0xNmw4LThjNC00IDExLTQgMTUgMGw0NyA0N2M0IDQgNCAxMSAwIDE1eiIvPjxwYXRoIGZpbGw9IiMyNGJmYmUiIGQ9Ik04MSAxODVsMTgtMTggMTggMTgtMTggMTh6Ii8+PHBhdGggZmlsbD0iIzI1YzRjMyIgZD0iTTIyMCAxMDBsMjMgMjNjNCA0IDQgMTEgMCAxNkwxNDIgMjQwYy00IDQtMTEgNC0xNSAwbC0yNC0yNGMtNC00LTQtMTEgMC0xNWwxMDEtMTAxYzUtNSAxMi01IDE2IDB6Ii8+PHBhdGggZmlsbD0iIzFkZGVkZCIgZD0iTTk5IDE2N2wxOC0xOCAxOCAxOC0xOCAxOHoiLz48cGF0aCBmaWxsPSIjMDBhZmIzIiBkPSJNMjMwIDExMGwxMyAxM2M0IDQgNCAxMSAwIDE2TDE0MiAyNDBjLTQgNC0xMSA0LTE1IDBsLTEzLTEzYzQgNCAxMSA0IDE1IDBsMTAxLTEwMWM1LTUgNS0xMSAwLTE2eiIvPjxwYXRoIGZpbGw9IiMyNGJmYmUiIGQ9Ik0xMTYgMTQ5bDE4LTE4IDE4IDE4LTE4IDE4eiIvPjxwYXRoIGZpbGw9IiMxZGRlZGQiIGQ9Ik0xMzQgMTMxbDE4LTE4IDE4IDE4LTE4IDE4eiIvPjxwYXRoIGZpbGw9IiMxYmNmY2UiIGQ9Ik0xNTIgMTEzbDE4LTE4IDE4IDE4LTE4IDE4eiIvPjxwYXRoIGZpbGw9IiMyNGJmYmUiIGQ9Ik0xNzAgOTVsMTgtMTggMTggMTgtMTggMTh6Ii8+PHBhdGggZmlsbD0iIzFiY2ZjZSIgZD0iTTYzIDE2N2wxOC0xOCAxOCAxOC0xOCAxOHpNOTggMTMxbDE4LTE4IDE4IDE4LTE4IDE4eiIvPjxwYXRoIGZpbGw9IiMzNGVkZWIiIGQ9Ik0xMzQgOTVsMTgtMTggMTggMTgtMTggMTh6Ii8+PHBhdGggZmlsbD0iIzFiY2ZjZSIgZD0iTTE1MyA3OGwxOC0xOCAxOCAxOC0xOCAxOHoiLz48cGF0aCBmaWxsPSIjMzRlZGViIiBkPSJNODAgMTEzbDE4LTE3IDE4IDE3LTE4IDE4ek0xMzUgNjBsMTgtMTggMTggMTgtMTggMTh6Ii8+PHBhdGggZmlsbD0iIzk4ZWRlYiIgZD0iTTI3IDEzMWwxOC0xOCAxOCAxOC0xOCAxOHoiLz48cGF0aCBmaWxsPSIjYjUzZTAyIiBkPSJNMjg1IDI1OGw3IDdjNCA0IDQgMTEgMCAxNWwtOCA4Yy00IDQtMTEgNC0xNiAwbC02LTdjNCA1IDExIDUgMTUgMGw4LTdjNC01IDQtMTIgMC0xNnoiLz48cGF0aCBmaWxsPSIjOThlZGViIiBkPSJNODEgNzhsMTgtMTggMTggMTgtMTggMTh6Ii8+PHBhdGggZmlsbD0iIzAwYTNhMiIgZD0iTTIzNSAxMTVsOCA4YzQgNCA0IDExIDAgMTZMMTQyIDI0MGMtNCA0LTExIDQtMTUgMGwtOS05YzUgNSAxMiA1IDE2IDBsMTAxLTEwMWM0LTQgNC0xMSAwLTE1eiIvPjxwYXRoIGZpbGw9IiMzOWQ5ZDgiIGQ9Ik0yMjggMTA4bC04LThjLTQtNS0xMS01LTE2IDBMMTAzIDIwMWMtNCA0LTQgMTEgMCAxNWw4IDhjLTQtNC00LTExIDAtMTVsMTAxLTEwMWM1LTQgMTItNCAxNiAweiIvPjxwYXRoIGZpbGw9IiNhMzM5MDQiIGQ9Ik0yOTEgMjY0bDggOGM0IDQgNCAxMSAwIDE2bC04IDdjLTQgNS0xMSA1LTE1IDBsLTktOGM1IDUgMTIgNSAxNiAwbDgtOGM0LTQgNC0xMSAwLTE1eiIvPjxwYXRoIGZpbGw9IiNlYjZlMmQiIGQ9Ik0yNjAgMjMzbC00LTRjLTYtNi0xNy02LTIzIDAtNyA3LTcgMTcgMCAyNGw0IDRjLTQtNS00LTExIDAtMTZsOC04YzQtNCAxMS00IDE1IDB6Ii8+PHBhdGggZmlsbD0iIzEzYWNiZCIgZD0iTTEzNCAyNDhjLTQgMC04LTItMTEtNWwtMjMtMjNhMTYgMTYgMCAwMTAtMjNMMjAxIDk2YTE2IDE2IDAgMDEyMiAwbDI0IDI0YzYgNiA2IDE2IDAgMjJMMTQ2IDI0M2MtMyAzLTcgNS0xMiA1em03OC0xNDdsLTQgMi0xMDEgMTAxYTYgNiAwIDAwMCA5bDIzIDIzYTYgNiAwIDAwOSAwbDEwMS0xMDFhNiA2IDAgMDAwLTlsLTI0LTIzLTQtMnoiLz48cGF0aCBmaWxsPSIjYmY0NDA0IiBkPSJNMjg0IDMwNGMtNCAwLTgtMS0xMS00bC00Ny00N2MtNi02LTYtMTYgMC0yMmw4LThjNi02IDE2LTYgMjIgMGw0NyA0NmM2IDcgNiAxNyAwIDIzbC04IDhjLTMgMy03IDQtMTEgNHptLTM5LTc2Yy0xIDAtMyAwLTQgMmwtOCA3Yy0yIDMtMiA3IDAgOWw0NyA0N2E2IDYgMCAwMDkgMGw3LThjMy0yIDMtNiAwLTlsLTQ2LTQ2Yy0yLTItMy0yLTUtMnoiLz48L3N2Zz4=)](https://renovatebot.com)
[![codecov](https://codecov.io/gh/timo-reymann/mealie-webhook-handler/graph/badge.svg?token=lTQRwxnxYl)](https://codecov.io/gh/timo-reymann/mealie-webhook-handler)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=timo-reymann_mealie-webhook-handler&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=timo-reymann_mealie-webhook-handler)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=timo-reymann_mealie-webhook-handler&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=timo-reymann_mealie-webhook-handler)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=timo-reymann_mealie-webhook-handler&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=timo-reymann_mealie-webhook-handler)

<p align="center">
    Webhook handler for recipes hosted on a mealie.io instance
</p>

## Background

<!-- Add bit of context why the project has been created -->

## Install

It's recommended to install it next to your mealie instance using docker-compose.

1. Create `webhook-templates/chowdown-template.gotpl`
   ```gotemplate
   ---
   layout: recipe
   title: {{ .Recipe.Name }}
   {{- if .HasImage }}
   image: {{ .Recipe.Slug }}.webp
   {{- end }}
   tags: {{- range $index, $tag := .Recipe.Tags }} {{- if $index }},{{ end }} {{ $tag.Name }} {{- end }}
   
   ingredients:
   {{- range $val := .Recipe.RecipeIngredient }}
     - {{ if $val.Quantity }} {{ $val.Quantity }}{{- end -}}{{- if $val.Unit }} {{ or $val.Unit.Abbreviation $val.Unit.Name }}{{- end }} {{ if or $val.Quantity $val.Unit }} {{- end }}{{ $val.Food.Name }}{{- if $val.Note }} {{ $val.Note }}{{- end }}
   {{- end }}

   directions:
   {{- range $val := .Recipe.RecipeInstructions }}
     - {{ $val.Text }}
   {{- end }}
   ---
   
   {{ .Recipe.Description }}
   ```
2. Create a `webhook-config.toml`
   ```toml
   # chowdown is a sample GitHub webhook to sync recipes to chowdown github repos
   [webhook.chowdown_github_sync]
   template_path = "/etc/mealie-webhook-handler/templates/chowdown-template.gotpl"
   output = "github_pr"
    
   [webhook.chowdown_github_sync.output_options]
   title = "chore: Sync recipe {{ .Recipe.Name }} from mealie"
   body = """
   Update recipe {{ .Recipe.Name }}
   """
   slug = "your-user/recipes"
   source_branch = "sync/recipe/{{ .Recipe.Slug }}"
   target_branch = "gh-pages"
   recipe_path = "_recipes/{{ .Recipe.Slug }}.md"
   image_path = "images/{{ .Recipe.Slug }}.webp"
   commit_message = "chore: Sync {{ .Recipe.Name }} from mealie"
    
   [mealie]
   api_url = "http://mealie:9000/api"
   ```
3. Configure the webhook handler next to mealie
   ```yaml
   services:
     mealie:
       # Mealie 3.26.0+ requires the internal handler hostname to be allowed
       # for Recipe Actions.
       image: ghcr.io/mealie-recipes/mealie:latest
       environment:
         HTTP_ALLOW_LIST: mealie-webhook-handler
     mealie-webhook-handler:
       image: timoreymann/mealie-webhook-handler
       restart: always
       environment:
         GITHUB_TOKEN: <personal access token>
       command:
         - mealie-webhook-handler
         - --config-file
         - /etc/mealie-webhook-handler/config.toml
       volumes:
         - ./webhook-config.toml:/etc/mealie-webhook-handler/config.toml
         - ./webhook-templates:/etc/mealie-webhook-handler/templates
    ```

   For Mealie 3.26.0 and newer, add the webhook handler's exact Docker DNS
   hostname to Mealie's `HTTP_ALLOW_LIST`. The hostname must match the host
   used in the Recipe Action URL, for example
   `http://mealie-webhook-handler:2025/webhook/chowdown_github_sync`. If your
   service has a different name, use that name instead. Multiple allowed
   hosts can be provided as a comma-separated list. See Mealie's [HTTP
   allow-list security configuration](https://mealie.io/documentation/getting-started/installation/backend-config/#security).

## Usage

1. Navigate to your Mealie instance
2. Go to `Settings > Data Management`
3. Select `Recipe Actions`
4. Click `Create`
5. Fill out the form
    - `Title`: *Sync to Chowdown*
    - `URL`: *http://mealie-webhook-handler:2025/webhook/chowdown_github_sync*
    - `Action Type`: *post*
6. On your recipe page open the actions and click on `Sync to Chowdown`
7. A PR will be created in your chowdown repo

### Creating the template

Creating templates can sometimes be tricky, to make it easier there is
the [playground](https://timo-reymann.github.io/mealie-webhook-handler/playground/) that can be used.

Simply put your template in, pick one of the predefined webhook payloads or paste a custom one and get immediate
feedback.

## Features

<!-- List features as bullet points -->

- Customizable templates
- Generic output support

## **Purpose**

This small service bridges [Mealie](https://mealie.io/) (self-hosted recipe manager) with external systems by:

1. **Listening for webhooks** triggered by the user in the UI.
2. **Rendering recipes** using customizable Go templates (e.g., for [Chowdown](https://chowdown.io/)).
3. **Pushing output** to destinations like GitHub repos (via PR)

**Key Use Case**:
Automate syncing Mealie recipes to a Chowdown-compatible GitHub repo (or other targets) with minimal manual effort.

## Want to contribute a new output?

Right now the only supported output is GitHub via PR. If you have any other destinations feel free to either create an
issue or contribute directly:

1. Fork this repository
2. Add a new output in `outputs/<your name>/main.go` (see `github_pr` for reference)
3. Create a PR

## Contributing

I love your input! I want to make contributing to this project as easy and transparent as possible, whether it's:

- Reporting a bug
- Discussing the current state of the configuration
- Submitting a fix
- Proposing new features
- Becoming a maintainer

To get started please read the [Contribution Guidelines](./CONTRIBUTING.md).

## Development

### Requirements

<!-- Delete the ones not required -->

- [GNU make](https://www.gnu.org/software/make/)
- [Docker](https://docs.docker.com/get-docker/)
- [Go](https://go.dev/doc/install)

### Test

<!-- Add testing instructions -->

```sh
make test-coverage-report
```

### Build

<!-- Add building instructions -->

```sh
make build
```

## License

This project is licensed under the terms of the [LICENSE](./LICENSE) file.
