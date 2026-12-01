---
sidebar_position: 30
title: OSC Mode
slug: /vrchat-osc
---

import FbtCalibration from './_fbt-calibration.md';

# OSC Mode

In OSC mode, Dollars MoCap sends the positions of your hip and feet directly to VRChat over OSC. Together with your physical headset and controllers, this gives you full-body tracking without installing the SteamVR plugin.

:::warning
OSC mode and hybrid mode are similar, as both use motion capture data to complement your physical devices. In hybrid mode, however, Bridge can process and optimize the tracking data more extensively, resulting in more stable and accurate full-body tracking.

So when VRChat runs on a PC, we recommend [hybrid mode](/vrchat-hybrid). Use OSC mode when VRChat runs standalone on a headset.
:::

## Preparations

### VRChat Side

1. Press and hold the menu button on your controller to open the Action Menu.

   ![](../../img/vrchat-osc-1-action-menu.jpg)

2. Select **Options**.

   ![](../../img/vrchat-osc-2-options.jpg)

3. Select **OSC**.

   ![](../../img/vrchat-osc-3-osc.jpg)

4. Select **Enabled** to turn on OSC.

   ![](../../img/vrchat-osc-4-enabled.jpg)

### Dollars MoCap Side

On the **Stream** tab, enable **VRChat OSC**, keep the default port 9000, and enter your height in **Real Height**. Tracker positions are scaled to this height so that they line up with your body in VRChat.

![](../../img/mono-stream-vrchat-osc.png)

Then, in **Target IP** at the top of the same tab, enter the IP address of the device running VRChat.

![](../../img/mono-stream-target-ip.png)

| Target IP | How VRChat runs |
| --- | --- |
| PC IP | On a PC, including streaming to a headset with Steam Link or similar |
| Headset IP | Standalone on the headset |

## Full-Body Calibration

<FbtCalibration />
