# Introduction

This page documents the directory layout and organization of the official NX AppHub Apps repository. This structure ensures consistency, scalability, and architecture-specific packaging for all curated AppBoxes.

## 1. Directory Layout

```
nx-apphub-apps/
└── apps/
    ├── aarch64/
    │   ├── <app_name>/
    │   │   ├── app.yml
    │   │   ├── scripts/
    │   │   │   └── <wrapper_script> (optional)
    │   │   └── metadata/
    │   │       ├── app_description.md
    │   │       └── screenshots/
    │   │           └── screenshot_1.png
    │   └── ...
    └── x86_64/
        ├── <app_name>/
        │   ├── app.yml
        │   ├── scripts/
        │   │   └── <wrapper_script> (optional)
        │   └── metadata/
        │       ├── app_description.md
        │       └── screenshots/
        │           └── screenshot_1.png
        └── ...

```

### 1.1 Design Overview

The `apps/` directory is the root of all application entries.

Inside `apps/`, there are the architecture-specific directories:

* `x86_64/`
* `aarch64/`

We organize applications in their own subdirectory.

Each app folder contains:

* An `app.yml`: the application specification
* A `metadata/` directory with:
    * `app_description.md`: written description in Markdown
    * `screenshots/`: one or more PNG images
* A `scripts/` directory with:
    * (Optional) Custom startup scripts to handle complex initialization.

#### 1.1.1 app.yml

This YAML file defines how to build the application into an AppBox using `nx-apphub-cli`.
It includes:

* App name and version
* Target Nitrux version (`buildinfo.os-target`)
* Binary path
* Dependency list
* Repository source(s)
* Runtime configuration (`exec`, `envvars`, etc.)

For curated entries, `app.yml` must follow the canonical AppBox policy defined in [NX AppHub FAQ → 1. Why are the files called AppBoxes?](https://github.com/Nitrux/nx-apphub/wiki/FAQ#1-why-are-the-files-called-appboxes), including Nitrux baseline alignment and no PPAs.
Curated entries must define `buildinfo.os-target`, and it must match the host Nitrux `VERSION_ID` for `nx-apphub-cli install`/`update` to proceed.

See [NX AppHub → Generating a template YAML](https://github.com/Nitrux/nx-apphub/wiki/YAML-Configuration-Syntax#13-generating-a-template-yaml).

#### 1.1.2 metadata/app_description.md

A Markdown file containing an app description. This file is required to provide metadata to a software center.

> [!TIP]
> Use the option `--description-output` in `nx-apphub-cli` when using the command `generate` to create a template file.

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

#### 1.1.3 metadata/screenshots/

A directory containing one or more screenshots of the application (`screenshot_1.png`, `screenshot_2.png`, etc.).

> [!NOTE]
> These are required for visual previews in a software center.

#### 1.1.4 scripts/

Some use cases require initializing background services or performing pre-launch setup before executing the main binary. For these workflows NX AppHub CLI supports using custom scripts.

> [!NOTE]
> The use of custom scripts is entirely optional. We recommend only using them for complex process initialization.

These are common use-cases:

* **Desktop Environments**: DEs require complex environment setup or configuration generation at runtime or need background services initialized first.

NX AppHub CLI will copy the script(s) in the directory `scripts/` to the AppDir during the build process.

* When using a wrapper, the `exec` field should point to the wrapper instead of the main binary.
* The wrapper must calculate `$APPDIR` dynamically at runtime since the AppBox mount point varies.
* All paths within the wrapper should use `$APPDIR` to reference bundled executables.
* The wrapper must have a proper shebang ( i.e., `#!/usr/bin/env bash`)
* Use `exec` for the final command to replace the wrapper process with the main application
* Background services should use `&` and be given initialization time with `sleep`

## 2. Naming Convention & Rules

* Application folder names must match the `name:` field in the corresponding `app.yml`.
* The architecture (`x86_64`, `aarch64`, etc.) must match the system's target environment.
* `metadata/` is required for curated submissions.
* `scripts/` is optional.
