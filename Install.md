# インストール・初期設定
## 忙しい人のための
詳細は以降の項目を確認してください。
### インストール
1. zip をダウンロード
1. zip のプロパティを開き、「セキュリティ」の「許可する」にチェックを入れて OK
1. zip を適当な場所に展開
1. `ElectronicObserver.exe`を起動
1. `表示`メニューから、好きなウィンドウを配置する
1. [ブラウザ](https://github.com/yosxpeee/ElectronicObserver/wiki/Browser)から艦これに接続
1. _**楽しくプレイする**_
### アップデート
1. zip をダウンロード、許可チェック、展開（上と同様）
1. 既存のフォルダに上書きコピー
1. 起動して、ヘルプ ⇒ バージョン情報 にてバージョンが変わっていることを確認
1. _**楽しくプレイする**_
### アンインストール
1. `ElectronicObserver`フォルダを削除
1. _おわり(´・ω・`)_

***
## 動作環境
このプログラムの動作には、以下の環境が必要です。
* Windows 7 以降のOS
* [.NET Framework 4.5.2](https://www.microsoft.com/ja-JP/download/details.aspx?id=42643) 以上のインストール
    * 後方互換性があるため、 4.7 などが導入されている場合でも動作可能です。
* [Microsoft Visual C++ 再頒布可能な最新のサポートされているダウンロード](https://docs.microsoft.com/ja-JP/cpp/windows/latest-supported-vc-redist?view=msvc-170) のインストール
    * 先頭のほうにある Visual Studio 2015、2017、2019、および 2022 の表よりX64のものを選択ください
* インターネット環境
* 艦これが十分に動作するスペックのメモリ・ストレージ・CPU その他
* Windows Media Player 
    * [通知音](https://github.com/yosxpeee/ElectronicObserver/wiki/Notification)や[BGMプレイヤー](https://github.com/yosxpeee/ElectronicObserver/wiki/Config#bgm)での再生に利用しています。
なくても他の機能は利用できますが、再生はできなくなります。
推奨環境(テスト環境)は以下の通りです。
* Windows 10以降のOS
    * なるべく最新の状態でお使いください。
    * 本リポジトリ管理者は Windows 11 の環境下で動作確認をしています。
* メモリ 8GB 以上 
    * 2GB 等極端に小さい環境の場合、艦これ本体・ブラウザの消費メモリの問題で動作が不安定になることがあります。
    * 本リポジトリ管理者は 16GB の環境下で動作確認をしています。
* ストレージ空き容量 2GB 以上

なお、本ヘルプの操作説明は Windows 11 環境でのものです。  
その他の OS をご利用の場合は適宜読み替えてください。
### インストール
1. 最新の zip ファイルをダウンロードします。
1. zip ファイルを右クリックして「プロパティ」を開きます。
1. 「全般」タブの下部「セキュリティ:」にある「許可する」にチェックを入れます。
* ![image](https://user-images.githubusercontent.com/29325179/179264995-9fe6e8d9-90ac-4861-8b0d-1d214fe337e6.png)
* この操作を省略すると、ブラウザが正しく起動しないことがあります。
4. zip ファイルを展開します。
* エクスプローラを使用する場合、zip を開いた後に上部の「圧縮フォルダー ツール | 展開」メニューから「すべて展開」をクリックすると展開できます。
* ファイル操作権限のある場所に展開してください。C:\Program Files\ 以下などに展開した場合、正常に動作しない可能性があります。
* 展開せずに zip 内から直接起動しないでください。動作しません。
5. ElectronicObserver.exe を起動し、動作するか確認します。

起動しなかった場合は、上述した「動作環境」にあるプログラムがインストールされているか確認してみてください。  
また、[FAQ](https://github.com/andanteyk/ElectronicObserver/wiki/FAQ) により詳しい対処法を掲載しています。ご確認ください。