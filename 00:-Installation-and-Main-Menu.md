# Installation

The supported way to install the GTFS2 integration is via [Home Assistant Community Store (HACS)](https://www.hacs.xyz/). You need to have HACS working first, then use it to install the GTFS2 integration.

# Installing GTFS2 using HACS

> [!NOTE]
> Installing GTFS2 does *not* add it as an integration or configure it. Those are steps taken *after* installing GTFS2 with HACS.

## Option 1: Find it in your installed HACS

> [!NOTE]
> This is the preferred and easiest option.

Log into your Home Assistant web interface, and click on the HACS option in the left menu. In the HACS search bar enter "GTFS2". You should see "GTFS2 for HomeAssistant" listed. Click `Download` and follow the instructions. You will need to restart Home Assistant.

## Option 2: Click the big link

[![Link to install GTFS2](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=vingerha&repository=gtfs2&category=integration)

## Option 3: Manually add this repo to HACS

If you can't find the GTFS2 integration, You can add this github repository to HACS using the "Custom repositories" feature. Click the three-vertical-dots in the upper right of HACS and choose `Custom repositories`. Paste `https://github.com/vingerha/gtfs2` into the `Repository` field, Set `Type` to `Integration`, and click `Add`. Then you can find the GTFS Integration in your HACS, so continue with option 1.

# Adding the installed GTFS2 integration

In the HA menu click: `Settings` > `Devices & Services` > `Integrations`

Search for GTFS:
![image](https://github.com/vingerha/gtfs2/assets/44190435/d3be6161-5340-492c-98fb-ec8dbf61ac6e)

When you click on GTFS, you will be prompted with the `Main Menu`:

![image](https://github.com/vingerha/gtfs2/assets/44190435/5665cf88-a009-4075-8668-fa1f8641d126)

## First setup

When you first set up this HA integration, you begin by [adding a data source](https://github.com/vingerha/gtfs2/wiki/01:-Initial-Setup-of-the-Static-GTFS-Data-Source). It's the `Setup a new data source` choice in the `Main Menu`.