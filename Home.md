# 基本的な使い方
### UE4 の使い方
1. UE4 のプロジェクトを用意します。

※開発は UE4.21 で行っております。

2. uproject と同じディレクトリの Plugins に「 VMC4UE 」「 VRM4U 」「 ueOSC 」プラグインをコピーします。

|プラグイン名|説明|
----|----
| VMC4UE | このリポジトリ |
| VRM4U | https://github.com/ruyo/VRM4U |
| ueOSC | https://github.com/HAL9HARUKU/ueOSC |

3. UE4 のプロジェクトを起動します。

4. VRM を ContentBrowser にドラッグ＆ドロップします。

5. [VRMMapExporter](https://github.com/HAL9HARUKU/VRMMapExporter) を使用しボーンマップを生成します。

![2019_1124_001](https://user-images.githubusercontent.com/33665775/69484563-77d4b500-0e2c-11ea-82ac-8a87006ee5b4.PNG)

6. 下記のような Animation Blueprint を作成します。

![001](https://user-images.githubusercontent.com/33665775/71102998-46dc6b80-21b1-11ea-9e30-ccfb8896bbe5.PNG)

VMC の Modify VMC4UE Bones ノードと Modify VMC4UE Morph を追加し「 VRMMapping 」と「 Port 」を設定します。

7. 下記のような Blueprint を作成します。

![002](https://user-images.githubusercontent.com/33665775/71103017-4f34a680-21b1-11ea-980e-fca37839e1b1.PNG)

8. Blueprint をビューポートにドラッグ＆ドロップします。

### VirtualMotionCapture の使い方

UE4 で使用したものと同じ VRM を使って VirtualMotionCapture を動かし、OSC モーション送信を有効にします。

詳しくは VirtualMotionCapture(https://github.com/sh-akira/VirtualMotionCapture/)の Wiki を確認してください。

# データを長時間受信できないソケットを再接続させる

VMC4UE Content > Blueprints にある BP_RefreshConnection をレベルにドラッグ＆ドロップしてください。

![VMC4UE_2021_0920](https://user-images.githubusercontent.com/33665775/133957234-1e6e09a7-2f43-4cae-8e21-8aa853585136.PNG)

# その他

モデルはこちらのものをお借りしています。

* ニコニ立体ちゃん (VRM)

https://3d.nicovideo.jp/works/td32797
