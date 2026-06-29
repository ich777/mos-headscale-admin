# Headscale Admin Plugin for MOS

Manage your [Headscale](https://github.com/juanfont/headscale) instance that runs inside a Docker
container, directly from the MOS WebUI.

---

## Overview

This plugin talks to Headscale through the **Docker exec API** that MOS exopses.
That means:

- **No Headscale API key** is required.
- **No additional script** is required.

---

## Features

- **Users**: list, create, rename, delete
- **Nodes**: list, register, rename, tag, move, expire, delete
- **Routes**: enable, disable, delete
- **Policy**: read only view of the current policy

---

## Setup

1. Install the plugin from the MOS Hub.
2. Open the plugin. On first run the plugin tries to auto-detect the Headscale container.
(If detection fails, go to **Settings** within the plugin and select your container, then Save)

---

## Licensing

The contents of this repository (plugin code, build scripts, configuration,
and automation) are licensed under **GPL-3.0**.
