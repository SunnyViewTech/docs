---
sidebar_position: 10
title: Getting Started
slug: /steamvr-getstarted
---

# SteamVR

:::info
Supported by Dollars MONO and Dollars SAYA since v.261110.
:::

Before you begin, install the [Dollars MoCap SteamVR Plugin](https://www.dollarsmocap.com/download#plugins) (DollarsMoCapSteamVRBridge, Bridge for short).

## Choosing a Mode

| Mode | Description |
| --- | --- |
| [Virtual Mode](/steamvr-virtual) | For use without a physical headset. Simulates a headset, controllers and trackers. |
| [Hybrid Mode](/steamvr-hybrid) | For use with a physical headset. Simulates trackers only. |

## Install the Driver

1. Place the Bridge folder in a permanent location. If you move the folder, you will need to install the driver again.
2. Close SteamVR.
3. Run DollarsMoCapSteamVRBridge.exe, then click **Driver Setup** in the upper right corner.
4. Change the settings as needed, then click **Install**.

![](../../img/steamvr-driver-settings.png)

| Setting | Description |
| --- | --- |
| Port | Port used to receive motion capture data. The default is 40439, and it must match the SteamVR port in MONO or SAYA. |
| Mode | Virtual or hybrid. See [Choosing a Mode](#choosing-a-mode) above. |
| FOV | Vertical field of view of the virtual headset. The default is 90°. Shown in virtual mode only. |
| Tracking | In virtual mode, head and hands are always on and other parts are optional, with 6 points by default (head, hands, hip, feet).<br/>In hybrid mode, tracking is fixed to 3 points (hip, feet). |

After installation, start SteamVR. The Dollars MoCap virtual headset and tracker icons appear in the SteamVR window. Until motion capture data is received, the icons are shown as outlines only.

![](../../img/2026-11-08_21-02-32-961.jpg)

## Dollars MoCap Settings

On the **Stream** tab, enable **SteamVR** and make sure the port and **SteamVR Mode** match Bridge's driver setup. For hybrid mode, also enter your **Real Height**.

![](../../img/2026_11_25_19_56_17-Dollars_MONO.png)

Once streaming starts, the headset, controller and tracker icons in SteamVR become solid, indicating that motion capture data is being received.

![](../../img/2026-11-08_21-02-49-560.jpg)

- If Dollars MoCap and SteamVR run on different computers, set the target IP in Dollars MoCap to the IP address of the computer running SteamVR. Bridge must run on the same computer as SteamVR.
- When Bridge receives motion capture data, **Receiving** is shown at the bottom of the window.
- SteamVR always receives the actual left and right hand data, regardless of the mirror setting.

## Preview

Click **Preview** in the upper right corner to see the positions of all devices in real time and check that everything is connected correctly. Physical devices are shown normally, and Dollars MoCap devices are shown semi-transparent.

![](../../img/2026-11-25_19-50-52-152.jpg)

## Uninstall

Close SteamVR, run Bridge, then click **Uninstall** on the driver setup page. Bridge removes the driver's registration, along with the room and tracker settings written by this driver. Other drivers and settings are not affected.
