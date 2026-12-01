---
sidebar_position: 20
title: ハイブリッドモード
slug: /vrchat-hybrid
className: translation-complete
---

import FbtCalibration from './_fbt-calibration.md';

# ハイブリッドモード

ハイブリッドモードでは、実機のヘッドセットとコントローラーを使用し、Dollars MoCap SteamVR Plugin がトラッカーを提供して、VRChat でフルボディトラッキングを実現します。

## 準備

### SteamVR 側

[はじめに](/steamvr-getstarted) に従って Bridge のドライバーをインストールし、モードは **ハイブリッド** を選択します。

### Dollars MoCap 側

**送信** タブで **SteamVR** を有効にし、**SteamVR モード** を **ハイブリッド** に設定して、**実際の身長** にご自身の身長を入力してください。トラッカーの位置はこの身長をもとに、VRChat 上の体の位置に合うようにスケーリングされます。

![](../../img/mono-stream-steamvr-hybrid.png)

## 位置合わせ

SteamVR ハイブリッドモードの [位置合わせ](/steamvr-hybrid#位置合わせ) の手順に従って、トラッカーとヘッドセットの位置を合わせます。

## フルボディキャリブレーション

<FbtCalibration />
