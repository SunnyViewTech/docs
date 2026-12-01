---
sidebar_position: 90
title: FAQ
slug: /mono-faq

---	

# FAQ

import TOCInline from '@theme/TOCInline';

<TOCInline toc={toc} />

## Program Crashes on Startup

**Reason 1: Missing Required Redistributable**

**Solution:**

1. Visit the following page and download the latest Visual C++ redistributable:

[Microsoft Official Download Page](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)

Download: [vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe)

2. Install the redistributable and restart your computer, then try launching MONO again.

**Reason 2: Camera Initialization Failure**

**Solution:**
1. Download the latest version of OBS from here. https://obsproject.com

2. Open OBS and add a **Video Capture Device**.

![](../img/2024_12_12_11_25_04-OBS.png)

3. In the **Device** list, locate **OBS Virtual Camera** and note its position in the list.

![](../img/2024_12_12_11_25_30.png)

4. Open the **settings.json** file located in the MONO directory (if this file does not exist, you can find it at: `C:\Users\{Your Username}\AppData\LocalLow\SunnyView\Dollars_MONO`)

![](../img/2024_12_12_11_30_09.png)

5. In the **settings.json** file, change the value of **camID** to the position of **OBS Virtual Camera** in the list minus 1.

For example, if **OBS Virtual Camera** is in the 3rd position, set **camID** to 2.

![](../img/2024_12_12_11_33_49.png)

6. Launch MONO and check if it starts correctly.

If MONO starts normally after these changes, it suggests that one of the cameras in your list may be causing the crash. You can try each camera one by one and observe which one causes the program to crash.

If you identify a camera causing the issue, please send the list of cameras in MONO to hi@sunnyview.tech, and specify which camera is causing the crash. We will further investigate the issue. Thank you for your cooperation and support!

:::danger Known Issue

The **screen-capture-recorder** camera from ShareX may cause MONO to crash. We recommend avoiding the selection of this camera using the steps outlined above.

:::

## The Camera Won't Turn On

Please check [this](/Dollars-MONO/mono-errors#camera-error) out.

## Characters Float or Sink into the Ground

If you're using the camera for real-time capture, performing a [calibration](/Dollars-MONO/calibration) and selecting the appropriate [Motion Capture Mode](/Dollars-MONO/mode) before starting will help prevent characters from floating or sinking into the ground.

If you are experiencing this problem when motion capture is performed via video, you can try to play the video via an external player, capture the playback with OBS, adjust the position as needed, and then feed the video into Dollars MONO through the virtual camera.

For more information on using the OBS virtual camera, refer to the section [Using Virtual Camera as Input](/Dollars-MONO/virtualcam).

## Video Stuttering and Other Issues

You can try to lower the video resolution or frame rate.

Or you can play the video in an external player and send it to Dollars MONO through OBS Virtual Camera. An external player also gives you more control over playback.

You can refer to [Using Virtual Camera as Input](/Dollars-MONO/virtualcam) for more information about how to use the OBS virtual camera.

## Low Frame Rate{#low-fps}

On a computer with more than one graphics card, MONO uses the card with the most video memory by default for inference such as enhanced hands and NVIS face capture. If the frame rate is noticeably low, the selected card may be the slower one, and you can choose the graphics card yourself with a launch argument.

1. Open cmd in the MONO installation folder and run the following command to list the graphics cards and their numbers.

   ```bat
   Dollars_MONO.exe -gpulist
   ```

2. Start MONO with `-gpu` followed by the number. For example, to use card 1:

   ```bat
   Dollars_MONO.exe -gpu 1
   ```

## How to Use Your Cell Phone Camera as Input

To use your cell phone camera, first, find appropriate software to stream the image from your phone to your computer. Then, use the OBS virtual camera to send the video feed to Dollars MONO.

You can refer to [Using Virtual Camera as Input](/Dollars-MONO/virtualcam) for more information about how to use the OBS virtual camera.
