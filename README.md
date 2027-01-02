# AK Reverb

トラックの楽器をプリセットから選んで、つまみを回すだけの、**無料のリバーブ**（響きを付けるエフェクト）です。
DAW で使うプラグイン（VST3 / Audio Units）です。歌はもちろん、ピアノ、ギター、ドラム、弦、管、和楽器など、107 種類のプリセットが入っています。

![AK Reverb の画面](images/ak-reverb.png)

## ダウンロード

| | 入っているもの | 対応 |
|---|---|---|
| **[Windows 版](https://github.com/r-akasako/ak-reverb/releases/latest/download/AK-Reverb-Windows.zip)**（約 4.5 MB） | VST3 | Windows 10 / 11（64 ビット） |
| **[Mac 版](https://github.com/r-akasako/ak-reverb/releases/latest/download/AK-Reverb-Mac.zip)**（約 17 MB） | VST3・Audio Units | macOS 11 以降（Intel / Apple シリコン） |

単体で動くアプリはありません。
Mac 版は、自動検査で動作を確かめていますが、実際の Mac の DAW ではまだ確認できていません。
うまく動かないときは、[Issues](https://github.com/r-akasako/ak-reverb/issues) から教えていただけると助かります。

## 使い方

1. 響かせたいトラックに AK Reverb を入れます
2. 上の欄から、楽器に合うプリセットを選びます。歌で迷ったら **Pop Vocal** です
3. 好みに合わせて、つまみを回します

| つまみとボタン | できること |
|---|---|
| **SIZE**（部屋の大きさ） | 右に回すほど広い部屋になり、響きも長くなります |
| **REVERB**（残響感） | 響きの量です。目安は 20～45 % です |
| **LENGTH**（余韻） | 量はそのままで、響きが消えるまでの長さだけを変えます |
| **Vocal Care** | 歌のときにオンにします。響きの中の「サシスセソ」の刺さりを抑え、歌っている間だけ響きを少し下げて、言葉を聞き取りやすくします |
| **Wet Only** | 響きだけを出します。いくつものトラックから音を送って使うとき（センド、AUX）にオンにします |

| 種類 | 響き方 |
|---|---|
| **Room** | 部屋。短く自然です。ドラムやギターに |
| **Chamber** | 石の小部屋。あたたかく、もとの音になじみます |
| **Plate** | 鉄の板。明るくなめらかで、歌やスネアの定番です |
| **Hall** | コンサートホール。ゆったり広がります。ピアノや弦、バラードに |
| **Church** | 教会。とても長く、深く響きます。合唱やオルガンに |
| **Shimmer** | 1 オクターブ上の音が重なる、きらきらした響きです |

- **プリセットは 107 種類**：歌、コーラス、ピアノ、鍵盤、シンセ、アコギ、エレキギター、ベース、ドラム、打楽器、弦楽器、管楽器、和楽器、曲全体、効果など。< と > で順番に聴き比べられます
- **自分のプリセットを保存できます**：Save を押して名前を付けると、ほかの曲でも選べます
- **もとの音は遅れません**：演奏や録音をしながらでも使えます
- つまみは、ダブルクリックでプリセットの値に戻ります。マウスを合わせると、画面の下に説明が出ます
- 響きを足した分だけ、音は少し大きくなります。大きすぎるときは、トラックの音量を下げてください
- 響きが左右に広がらないときは、ステレオのトラックに入れてください

## インストール

### Windows

1. DAW を閉じます
2. ダウンロードした ZIP を右クリックして「すべて展開」を選びます
3. **AK-Reverb-Setup.exe** を実行します
4. 「Windows によって PC が保護されました」と出たら、**「詳細情報」→「実行」** を押します
5. 画面の案内に沿って進めます。場所は、通常はそのままで大丈夫です
6. DAW を開き、エフェクトの一覧から AK Reverb を選びます。ブランド名は AK Soft と表示されます。出てこないときは、プラグインを再スキャンしてください

### Mac

1. DAW を閉じます
2. ダウンロードした ZIP を開き、**AK-Reverb.pkg** をダブルクリックします
3. 開けないという表示が出たら、その表示を閉じます
4. **「システム設定」→「プライバシーとセキュリティ」** を開き、下のほうにある **「このまま開く」** を押します
5. 画面の案内に沿って進めます
6. DAW を開き、エフェクトの一覧から AK Reverb を選びます。出てこないときは、プラグインを再スキャンするか、Mac を再起動してください

### 警告が出る理由

個人制作の無料ソフトなので、有料の「発行元の署名」や「Apple の公証」をつけていません。そのため、Windows と Mac は「発行元を確認できないソフト」として警告を出します。
安全のため、必ずこのページからダウンロードしてください。ファイルが本物かどうかは、[配布ページ](https://github.com/r-akasako/ak-reverb/releases/latest)に載せている SHA-256 の値でも確かめられます。

## 動作環境

- Windows：Windows 10（バージョン 1607 以降）または Windows 11 の 64 ビット版と、VST3 に対応した 64 ビットの DAW
- Mac：macOS 11 以降（Intel / Apple シリコン）と、VST3 または Audio Units に対応した DAW

## ほかのソフト

[AK Soft のホームページ](https://r-akasako.github.io/)で、全部のソフトをまとめて見られます。

- [AK Piano](https://github.com/r-akasako/ak-piano)：無料のピアノ音源
- [AK Comp](https://github.com/r-akasako/ak-comp)：つまみを 1 つ回すだけの、無料のコンプレッサー
- [AK Master](https://github.com/r-akasako/ak-master)：曲全体に入れるだけで、音を整えてちょうどいい音量にする、無料のマスタリング用エフェクト
- [AK Crazy FX](https://github.com/r-akasako/ak-crazy-fx)：音をめちゃくちゃに変える飛び道具を 15 個集めた、無料のエフェクト集
- [AK Pump](https://github.com/r-akasako/ak-pump)：曲のテンポに合わせて音量を動かし、ダンス曲のような「うねり」を付ける、無料のエフェクト
- [AK Sound Position](https://github.com/r-akasako/ak-sound-position)：楽器が部屋のどこで鳴っているかを、絵を見ながら決める、無料のエフェクト
- [AK Noise Editor](https://github.com/r-akasako/ak-noise-editor)：録音に入ったノイズを、絵で見つけて取る、無料のアプリ（DAW はいりません）

## 権利について

AK Reverb は R.Akasako が制作した無料のソフトです。
組み込んでいるソフトウェア部品のライセンスは [LICENSES.txt](LICENSES.txt) に書いてあります。
ロゴの文字は、書体 Outfit（Copyright 2021 The Outfit Project Authors、SIL Open Font License 1.1）をもとに作りました。

このソフトは現状のまま提供します。使用したことで生じた損害について、制作者は責任を負いません。

VST は Steinberg Media Technologies GmbH の登録商標です。
