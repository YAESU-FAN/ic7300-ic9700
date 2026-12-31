# IC-7300 / IC-9700 Controller for Windows

**IC-9700でC4FMを送受信。IC-7300でFreeDVの同期を確認。**  
無線機とWindows PCをUSBケーブル1本でつなぎ、音声や信号をPCで処理するコントロールアプリです。無線機の改造やファームウェアの書き換えは不要です。

**[実機の操作画面と動画を見る](https://ic7300-ic9700.billiken.workers.dev/#features)** ・ [配布状況](https://ic7300-ic9700.billiken.workers.dev/#status) ・ [質問する](https://ic7300-ic9700.billiken.workers.dev/#contact)

> **開発中・アプリ未配布**  
> C4FM送信について総合通信局に照会文書を提出し、回答を待っています。問題がない旨の回答を得てから公開準備に入ります。このリポジトリでは紹介ページと実演資料を公開しています。

## 実機で見るデジタル音声通信

| IC-9700 · C4FM受信 | IC-7300 · FreeDV受信 |
| --- | --- |
| [![430.860 MHzでC4FMを受信する操作画面](9700.jpg)](9700.jpg) | [![7.190 MHzでFreeDVが同期した操作画面](7300.jpg)](7300.jpg) |
| [C4FMの運用を見る](https://yaesu-fan.github.io/ic7300-ic9700/c4fm.mp4) | [FreeDVの同期を見る](https://yaesu-fan.github.io/ic7300-ic9700/freedv.mp4) |

### IC-9700から送った声は、どう聞こえる？

**[C4FMの近距離受信試験を見る](https://yaesu-fan.github.io/ic7300-ic9700/c4fmsend.mp4)**

マイクの音声から、PCがC4FMのフレームと変調波形を生成します。その波形をUSB音声経由でIC-9700に送り、DN（V/D2）で送信します。

IC-9700のアンテナ端子にダミーロードを接続し、C4FMで送信しました。受信には、開発者所有のFT5DとMYクラブノード用のFTM-300Dを使用。どちらもIC-9700から30 cm以内に置き、漏れ電波を受信しました。

### IC-7300でFreeDVの同期を追う

7.190 MHzの受信画面で、周波数表示の下にある「SYNC」に注目してください。同期した場面ではSNRが9.8 dB。周波数のずれとウォーターフォールも同じ画面で確認できます。

## 機種別の対応状況

| 機能 | IC-7300 | IC-9700 |
| --- | --- | --- |
| C4FM | **送受信を予定** | 送受信 |
| DMR | **受信を予定** | 受信専用（MAIN） |
| WEFAX | 受信 | — |
| FreeDV・F2A・SSTV | 送受信 | 送受信 |
| FT8・FT4 | 送受信 | 送受信 |
| RTTY | 実機の送受信をPCから制御 | 実機の送受信をPCから制御 |
| CW（和文・欧文） | デコード | デコード |
| CWキーボード送信 | 対応 | 対応 |

IC-7300のC4FM送受信とDMR受信は開発予定で、提供時期は未定です。「—」は今回の紹介対象外です。

両機種とも、FT8・FT4ではJTGETS経由でHAMLOGと連携し、受信情報をPSK Reporterへ、交信記録をeQSLへ送れます。FreeDVではFreeDV Reporterへのアップロードに対応しています。

## 操作別の実演動画

各リンクからMP4を開けます。動画をページ内で再生するには[紹介ページ](https://ic7300-ic9700.billiken.workers.dev/)をご覧ください。

| 動画 | 見どころ |
| --- | --- |
| [実機とPCの連動](https://yaesu-fan.github.io/ic7300-ic9700/intro.mp4) | 無線機とPCを並べた運用風景 |
| [DMR受信](https://yaesu-fan.github.io/ic7300-ic9700/dmr.mp4) | IC-9700でタイムスロット、カラーコード、送信元と宛先のIDを確認 |
| [WIRES-X](https://yaesu-fan.github.io/ic7300-ic9700/wires.mp4) | ノードに接続先を問い合わせてルーム情報を確認。[接続・切断試験の条件（PDF）](IC9700_Node_Test.pdf) |
| [FT8交信](https://yaesu-fan.github.io/ic7300-ic9700/ft8.mp4) | 15秒ごとの受信メッセージと送信履歴を左右に表示 |
| [CWデコード](https://yaesu-fan.github.io/ic7300-ic9700/cw.mp4) | 受信したモールス信号を文字で読む |
| [CW送信](https://yaesu-fan.github.io/ic7300-ic9700/cwsend.mp4) | PCのキーボードから電文を送信 |
| [F2A](https://yaesu-fan.github.io/ic7300-ic9700/f2a.mp4) | FMでモールス信号を扱う操作画面 |
| [WEFAX受信](https://yaesu-fan.github.io/ic7300-ic9700/wefax.mp4) | IC-7300で気象ファクシミリを受信 |

## C4FMの技術解説と実測データ

### [IC-9700のC4FM送信波形をどう整えたか（PDF・6ページ）](IC9700_C4FM送信_実測図付き技術解説.pdf)

USB音声入力からRF出力までの特性をSDRで測定し、その結果に合わせてPC側で送信波形を事前補正する方法を実測図で解説します。

### [IC-9700とFT5Dの占有周波数帯幅を比較（PDF・5ページ）](IC9700-FT5D-OBW.pdf)

今回の簡易測定では、測定区間の平均が **IC-9700（FM-D）で5.837 kHz、FT5D（DN）で9.696 kHz** でした。未校正の空間受信による参考値です。IC-9700の方が狭くなった原因がFMの帯域制限にあるかどうかは未確認です。

## ご質問・ご感想

「このモードを使ってみたい」「この操作を詳しく見たい」など、[質問フォームまたはメール](https://ic7300-ic9700.billiken.workers.dev/#contact)でお聞かせください。お使いの機種と気になるモードを添えていただけると助かります。

[紹介ページ](https://ic7300-ic9700.billiken.workers.dev/) ・ [GitHub Pages版](https://yaesu-fan.github.io/ic7300-ic9700/)

**作成者**　すっきやねん大阪びりけんあべのハルカス  
**制作協力＆技術支援**　昆布とその一味、せとやまだくんたち、南区の呑兵衛なかま、ペントハウスの住人達
