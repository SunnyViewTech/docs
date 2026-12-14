---
sidebar_position: 52
title: ヘッドレス実行
className: translation-complete
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# ヘッドレス実行

MONO はウィンドウを表示せずに実行でき、起動引数で指定したタスクを完了すると自動的に終了します。スクリプトや他のツールに組み込むのに便利です。

現時点で対応しているのは、動画ファイルのバッチ処理のみです。処理の流れは [動画バッチ処理](/Dollars-MONO/batch) と同じです。

## 起動方法

### 非同期実行

コマンドを実行すると、すぐにプロンプトへ戻ります。MONO はバックグラウンドでタスクを処理して、完了後に自動的に終了します。進捗と処理結果は、それぞれ `-progress` と `-report` で指定したファイルに書き込まれます。

<Tabs groupId="launcher">
<TabItem value="cmd" label="cmd">

MONO のインストールフォルダーでコマンドプロンプト（cmd）を開き、次のコマンドを実行します。

```bat
Dollars_MONO.exe -batchmode -input "D:\videos\a.mp4" "D:\videos\more" -out "D:\output" -report "D:\output\report.json" -progress "D:\output\progress.txt"
```

</TabItem>
<TabItem value="mac" label="macOS ターミナル">

ターミナルで次のコマンドを実行します。末尾の `&` によりコマンドはすぐに戻り、MONO はバックグラウンドで処理を続けます。

```bash
/Applications/Dollars_MONO.app/Contents/MacOS/Dollars_MONO -batchmode -input ~/Movies/a.mp4 -out ~/Documents/out -report ~/Documents/out/report.json -progress ~/Documents/out/progress.txt &
```

</TabItem>
<TabItem value="python" label="Python">

```python
import os
import subprocess
import time

exe = r"C:\Program Files\Dollars MONO\Dollars_MONO.exe"  # 実際のインストールパスに置き換えてください
progress = r"D:\output\progress.txt"
p = subprocess.Popen([
    exe, "-batchmode",
    "-input", r"D:\videos\a.mp4", r"D:\videos\more",
    "-out", r"D:\output",
    "-report", r"D:\output\report.json",
    "-progress", progress,
])
while p.poll() is None:  # 実行中
    if os.path.exists(progress):
        print(open(progress).read())
    time.sleep(1)
print(p.returncode)  # 終了コード
```

</TabItem>
</Tabs>

### 同期実行

コマンドは MONO が終了するまで待ってから戻るため、[終了コード](#終了コード) を直接取得できます。0 はすべて成功したことを示します。実行中も、`-progress` で指定したファイルで進捗を確認できます。

<Tabs groupId="launcher">
<TabItem value="cmd" label="cmd">

MONO のインストールフォルダーでコマンドプロンプト（cmd）を開き、次の 2 行を順に実行します。`start /wait` は cmd に MONO の終了を待たせ、`echo %errorlevel%` は終了コードを表示します。

```bat
start /wait "" Dollars_MONO.exe -batchmode -input "D:\videos\a.mp4" "D:\videos\more" -out "D:\output" -report "D:\output\report.json"
echo %errorlevel%
```

</TabItem>
<TabItem value="mac" label="macOS ターミナル">

ターミナルで次の 2 行を順に実行します。ターミナルは MONO の終了を待ち、`echo $?` は終了コードを表示します。

```bash
/Applications/Dollars_MONO.app/Contents/MacOS/Dollars_MONO -batchmode -input ~/Movies/a.mp4 -out ~/Documents/out
echo $?
```

</TabItem>
<TabItem value="python" label="Python">

```python
import subprocess

exe = r"C:\Program Files\Dollars MONO\Dollars_MONO.exe"  # 実際のインストールパスに置き換えてください
result = subprocess.run([
    exe, "-batchmode",
    "-input", r"D:\videos\a.mp4", r"D:\videos\more",
    "-out", r"D:\output",
    "-report", r"D:\output\report.json",
])
print(result.returncode)  # 終了コード
```

</TabItem>
</Tabs>

## 使用条件

- 正式ライセンスのユーザーのみご利用いただけます。
- MONO で **ログイン情報を保存** にチェックを入れ、少なくとも一度ログインしてください。

## 引数

| 引数 | 省略 | 説明 |
| --- | --- | --- |
| `-batchmode` | 不可 | ヘッドレスモードで実行します。 |
| `-input パス...` | 不可 | 1 つ以上の動画ファイルまたはフォルダー。フォルダーの場合は、その直下にある mp4、avi、mov、mkv、webm ファイルのみを読み込みます。 |
| `-out フォルダー` | 可 | エクスポート先フォルダー。 |
| `-face none\|egao\|nvis` | 可 | フェイスキャプチャモジュール。 |
| `-hands on\|off` | 可 | 手の強化。 |
| `-format fbx\|bvh\|bvh_cascadeur\|bvh_vam\|vam_timeline` | 可 | エクスポート形式。 |
| `-report ファイル` | 可 | 結果ファイル（JSON）。 |
| `-progress ファイル` | 可 | 進捗ファイル。1 秒ごとに更新されます。 |

`-out`、`-face`、`-hands`、`-format` を指定しない場合は、MONO の画面で設定した値が使用されます。`-report` や `-progress` を指定しない場合、そのファイルは作成されません。

引数で指定したオプションは今回の実行にのみ適用され、設定には保存されません。

## 処理結果

`-report` ファイルの例は次のとおりです。

```json
{
  "exit_code": 0,
  "error": null,
  "videos": [
    {"input": "D:\\videos\\a.mp4", "status": "completed", "output": "D:\\output\\a.fbx", "face_output": null, "error": null}
  ]
}
```

各動画の `status` は `completed`（完了）、`failed`（失敗）、`skipped`（スキップ）のいずれかです。

`-progress` ファイルの例は次のとおりです。

```
progress=0.420
videos_done=1
video_count=3
```

`progress` はバッチ全体の進捗で、0 から 1 の値をとります。処理が終わると、ファイルに `exit_code` の行が追加されます。

## 終了コード

| 終了コード | 説明 |
| --- | --- |
| 0 | すべて成功 |
| 1 | 引数のエラー、または処理できる動画がない |
| 2 | ライセンスが不足している |
| 3 | 処理に失敗した動画がある |
