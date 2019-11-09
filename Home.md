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

※ボーンの確認には Unity と uniVRM を使います

6. 下記のような Animation Blueprint を作成します。
変数に VMC4UEStreamingSkeletalMeshTransform を追加し Public にする
VMC の Transform(Modify) Bones ノードを追加し「 Bone Mapping 」と「 Streaming Skeletal Mesh Transform 」を設定する

7. 下記のような Blueprint を作成します。
Skeletal Mesh Component を追加し Skeletal Mesh の Anim Class に Animation Blueprint、Mesh にインポートした VRM を設定します。
VMC の Create Object で VMC4UEStreamingSkeletalMeshTransform を作成し、Animation Blueprint に設定します。
OscReceiver Component を追加し OnOscReceived イベントに VMC の On Received VMC をつなぎます。

8. Blueprint をビューポートにドラッグ＆ドロップします。

9. Edit > Project Settings の Plugins > OSC にある Receive > Receive From に VirtualMotionCapture で指定するポート番号を設定します。

### VirtualMotionCapture の使い方
UE4 で使用したものと同じ VMC を使って VirtualMotionCapture を動かし、OSC モーション送信を有効にします。

詳しくは VirtualMotionCapture(https://github.com/sh-akira/VirtualMotionCapture/)の Wiki を確認してください。

# その他
モデルはこちらのものをお借りしています。

* ニコニ立体ちゃん (VRM)

https://3d.nicovideo.jp/works/td32797

