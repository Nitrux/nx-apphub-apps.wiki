# Overview

This FAQ digs into naming, usage quirks, and common confusion points. 

## 1. Do the YAML files in this repository prioritize Nitrux?

Yes. The curated YAML files in this repository are designed to create AppImages that work reliably in Nitrux, i.e., AppBoxes.

These AppImages are guaranteed to work in Nitrux but are not guaranteed to work in other Linux distributions.

While we may test these AppImages in other environments (e.g., via Distrobox containers), doing so is optional and purely for formality.

## 2. Is the goal of NX AppHub Apps to provide AppImages for all Linux users?

No. NX AppHub Apps is not a universal AppImage distribution service.

This project aims to provide AppBoxes—AppImages tailored for Nitrux—using curated YAML definitions. Compatibility with other distributions is incidental, not intentional.

Supporting every Linux distribution is not within this project's scope, even if AppImages themselves are broadly compatible.

## 3. Can I contribute a YAML file for an AppImage that also targets other distributions?

Yes, as long as the resulting AppImage also works in Nitrux.

NX AppHub Apps accepts contributions that may support other Linux distributions, but Nitrux compatibility is a requirement. AppImages that fail to run properly in Nitrux, even if they work elsewhere, will not be included.
