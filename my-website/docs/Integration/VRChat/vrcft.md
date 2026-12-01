---
sidebar_position: 40
title: Face Tracking (VRCFaceTracking)
slug: /vrchat-vrcft
---

# Face Tracking (VRCFaceTracking)

With [VRCFaceTracking](https://docs.vrcft.io/) (VRCFT for short), you can drive your VRChat avatar's facial expressions with face capture data from Dollars MONO or SAYA. Dollars MoCap sends face capture data over Live Link for Face, and VRCFT receives it and passes it on to VRChat over OSC.

## Preparations

### VRCFaceTracking Side

1. Install VRCFT v5.0 or later.
2. Open the **Module Registry** page in VRCFT, select the **Live Link** module, and click **Install**.

![](../../img/2026_11_25_20_10_03-D.png)

### Dollars MoCap Side

Enable **Live Link for Face** in Settings, set the IP to the IP address of the computer running VRCFT, and keep the default port 11111.

### VRChat Side

Enable OSC as described in [OSC Mode](/vrchat-osc#vrchat-side).

## Getting Started

1. Start VRCFT.
2. Start face capture in your Dollars MoCap product. After VRCFT starts, the module must receive data within 180 seconds; otherwise, it stops waiting.
3. In VRChat, switch to an avatar that supports face tracking, and its expressions will follow your face.
