# 基本的な使い方
### UE4 の使い方
1. UE4 のプロジェクトを用意します。

※開発は UE4.21 で行っております。

2. uproject と同じディレクトリの Plugins に「 VMC4UE 」「 VRM4U 」「 UE4-OSC 」プラグインをコピーします。

|プラグイン名|説明|
----|----
| VMC4UE | このリポジトリ |
| VRM4U | https://github.com/ruyo/VRM4U |
| UE4-OSC | https://github.com/monsieurgustav/UE4-OSC |

3. UE4 のプロジェクトを起動します。

4. VRM を ContentBrowser にドラッグ＆ドロップします。

5. ContentBrowser を右クリック > Miscellaneous > VMC4UEBone Mapping を生成した後、Unity の Humanoid に対応するボーン名を入力します。

![001](https://user-images.githubusercontent.com/33665775/68530244-b29ffe80-02fe-11ea-965a-23d6836ad5e3.png)
![009](https://user-images.githubusercontent.com/33665775/68530374-96e92800-02ff-11ea-9c66-3055938a683f.PNG)

※ボーンの確認には Unity と uniVRM を使います

![002](https://user-images.githubusercontent.com/33665775/68530266-d6fbdb00-02fe-11ea-92c1-a0282b713828.png)

6. 下記のような Animation Blueprint を作成します。

![003](https://user-images.githubusercontent.com/33665775/68530267-d95e3500-02fe-11ea-9c5e-28e770cf5b82.png)

変数に VMC4UEStreamingSkeletalMeshTransform を追加し Public にする

VMC の Transform(Modify) Bones ノードを追加し「 Bone Mapping 」と「 Streaming Skeletal Mesh Transform 」を設定する

7. 下記のような Blueprint を作成します。

![004](https://user-images.githubusercontent.com/33665775/68530268-d95e3500-02fe-11ea-9cbe-224e7bdc5dd0.png)
![005](https://user-images.githubusercontent.com/33665775/68530269-d9f6cb80-02fe-11ea-8757-31fa387c80b3.png)
![006](https://user-images.githubusercontent.com/33665775/68530270-d9f6cb80-02fe-11ea-96e7-51177e370f7d.png)

Skeletal Mesh Component を追加し Skeletal Mesh の Anim Class に Animation Blueprint、Mesh にインポートした VRM を設定します。

VMC の Create Object で VMC4UEStreamingSkeletalMeshTransform を作成し、Animation Blueprint に設定します。

OscReceiver Component を追加し OnOscReceived イベントに VMC の On Received VMC をつなぎます。

8. Blueprint をビューポートにドラッグ＆ドロップします。

9. Edit > Project Settings の Plugins > OSC にある Receive > Receive From に VirtualMotionCapture で指定するポート番号を設定します。

![007](https://user-images.githubusercontent.com/33665775/68530273-d9f6cb80-02fe-11ea-9135-0b5d5749047d.png)
![008](https://user-images.githubusercontent.com/33665775/68530274-d9f6cb80-02fe-11ea-9a26-5fa307e409af.png)

### VirtualMotionCapture の使い方

UE4 で使用したものと同じ VMC を使って VirtualMotionCapture を動かし、OSC モーション送信を有効にします。

詳しくは VirtualMotionCapture(https://github.com/sh-akira/VirtualMotionCapture/)の Wiki を確認してください。

# その他

モデルはこちらのものをお借りしています。

* ニコニ立体ちゃん (VRM)

https://3d.nicovideo.jp/works/td32797

* このキャラクター向けに作成した Bone Mapping ファイルはこちら

[BM_AliciaSolid.zip](https://github.com/HAL9HARUKU/VMC4UE/files/3827395/BM_AliciaSolid.zip)
