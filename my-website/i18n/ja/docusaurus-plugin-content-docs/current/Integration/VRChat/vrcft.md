---
sidebar_position: 40
title: フェイストラッキング（VRCFaceTracking）
slug: /vrchat-vrcft
className: translation-complete
---

# フェイストラッキング（VRCFaceTracking）

[VRCFaceTracking](https://docs.vrcft.io/)（以下 VRCFT）を使うと、Dollars MONO または SAYA のフェイスキャプチャデータで VRChat の Avatar の表情を動かすことができます。Dollars MoCap は Live Link for Face でフェイスキャプチャデータを送信し、VRCFT がそれを受信して OSC で VRChat に渡します。

## 準備

### VRCFaceTracking 側

1. VRCFT v5.0 以降をインストールします。
2. VRCFT の **Module Registry** ページを開き、**Live Link** モジュールを選択して **Install** をクリックします。

![](../../img/2026_11_25_20_10_03-D.png)

### Dollars MoCap 側

設定で **Live Link for Face** を有効にし、IP には VRCFT を実行しているコンピュータの IP アドレスを入力して、ポートはデフォルトの 11111 のままにします。

### VRChat 側

[OSC モード](/vrchat-osc#vrchat-側) の手順に従って OSC を有効にします。

## 使い方

1. VRCFT を起動します。
2. Dollars MoCap 製品でフェイスキャプチャを開始します。VRCFT の起動後、モジュールは 180 秒以内にデータを受信する必要があり、受信しない場合は待機を停止します。
3. VRChat でフェイストラッキング対応の Avatar に切り替えると、表情が顔の動きに合わせて変化します。
