---
sidebar_position: 30
title: OSC モード
slug: /vrchat-osc
className: translation-complete
---

import FbtCalibration from './_fbt-calibration.md';

# OSC モード

OSC モードでは、Dollars MoCap が OSC で腰と両足の位置を直接 VRChat に送信します。実機のヘッドセットとコントローラーと組み合わせることで、SteamVR Plugin をインストールせずにフルボディトラッキングを実現できます。

:::warning ご注意
OSC モードとハイブリッドモードは似ており、どちらもモーションキャプチャデータで実機のデバイスのトラッキングを補います。ただしハイブリッドモードでは、トラッキングデータをより包括的に処理・最適化できるため、フルボディトラッキングがより安定して正確になります。

そのため、PC で VRChat を実行する場合は [ハイブリッドモード](/vrchat-hybrid) をおすすめします。スタンドアロンのヘッドセットで VRChat を単体で実行する場合は、OSC モードを使用してください。
:::

## 準備

### VRChat 側

1. コントローラーのメニューボタンを長押しして、アクションメニュー（Action Menu）を開きます。

   ![](../../img/vrchat-osc-1-action-menu.jpg)

2. **Options** を選択します。

   ![](../../img/vrchat-osc-2-options.jpg)

3. **OSC** を選択します。

   ![](../../img/vrchat-osc-3-osc.jpg)

4. **Enabled** を選択して、OSC をオンにします。

   ![](../../img/vrchat-osc-4-enabled.jpg)

### Dollars MoCap 側

**送信** タブで **VRChat OSC** を有効にし、ポートはデフォルトの 9000 のまま、**実際の身長** にご自身の身長を入力してください。トラッカーの位置はこの身長をもとに、VRChat 上の体の位置に合うようにスケーリングされます。

![](../../img/mono-stream-vrchat-osc.png)

続いて、同じタブの上部にある **接続先 IP** に、VRChat を実行しているデバイスの IP アドレスを入力します。

![](../../img/mono-stream-target-ip.png)

| 接続先 IP | VRChat の実行方法 |
| --- | --- |
| PC の IP | PC で実行する場合（Steam Link などでヘッドセットにストリーミングする場合を含む） |
| ヘッドセットの IP | スタンドアロンのヘッドセットで単体実行する場合 |

## フルボディキャリブレーション

<FbtCalibration />
