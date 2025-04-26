# Introduction

This page documents the directory layout and organization of the official NX AppHub CLI apps repository. This structure ensures consistency, scalability, and architecture-specific packaging for all curated AppBoxes.

## 1.  Directory Layout

```
nx-apphub-apps/
└── apps/
    ├── arm64/
    │   ├── <app_name>/
    │   │   ├── app.yml
    │   │   └── metadata/
    │   │       ├── app_description.md
    │   │       └── screenshots/
    │   │           └── screenshot_1.png
    │   └── ...
    └── x86_64/
        ├── <app_name>/
        │   ├── app.yml
        │   └── metadata/
        │       ├── app_description.md
        │       └── screenshots/
        │           └── screenshot_1.png
        └── ...
```

### 1.1 Design Overview

The `apps/` directory is the root of all application entries.

Inside `apps/`, are the architecture-specific directories:

* `x86_64/`
* `arm64/`

Each application is organized in its own subdirectory named after the application.

Each app folder contains:

* An `app.yml`: the application specification
* An `metadata/` directory with:
    * `app_description.md`: written description in Markdown
    * `screenshots/`: one or more PNG images

#### 1.1.1 app.yml

This YAML file defines how to build the application into an AppBox using `nx-apphub-cli`.
It includes:

* App name and version
* Binary path
* Dependency list
* Repository source(s)
* Runtime configuration (`exec`, `envvars`, etc.)

> _See [1.2 Generating a template YAML to build an AppImage → Nitrux/nx-apphub/wiki](https://github.com/Nitrux/nx-apphub/wiki/YAML-Configuration-Syntax#12-generating-a-template-yaml-to-build-an-appimage)._

#### 1.1.2 metadata/app_description.md

A Markdown file containing a description of the app.

```
# <app name>

## Summary

<One-liner that describes the app>

## Description

<Full description with paragraphs>

## Category

<Categorization for software store; see table below>

## Homepage

[https://example.com](https://example.com)

## License

<License>
```

The following table provides the appropriate category selection for the metadata file.

| App Category    | Naming Convention  |
|-------------|--------------------|
| Development | AppHub.Development |
| Graphics    | AppHub.Graphics    |
| Internet    | AppHub.Internet    |
| Games       | AppHub.Games       |
| Multimedia  | AppHub.Multimedia  |
| Office      | AppHub.Office      |
| System      | AppHub.System      |
| Utilities   | AppHub.Utilities   |

- _This file is required to provide descriptions in a software center._

> _Use the option `--description-output` in `nx-apphub-cli` when using the command `generate` to create a template file._

#### 1.1.3 metadata/screenshots/

A directory containing one or more screenshots of the application (`screenshot_1.png`, `screenshot_2.png`, etc.). 

- _These are required for visual previews in a software center._

## 2. Naming Convention & Rules

* Application folder names must match the `name:` field in the corresponding `app.yml`.
* The architecture (`x86_64`, `arm64`, etc.) must match the system’s target environment.
* `metadata/` is optional but encouraged for curated apps.