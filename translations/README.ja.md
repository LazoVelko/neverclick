<div align="center">

<sup>[English](../README.md) ｜ [Deutsch](README.de.md) ｜ [Español](README.es-419.md) ｜ [Français](README.fr.md) ｜ **日本語** ｜ [한국어](README.ko.md) ｜ [Português (Brasil)](README.pt-BR.md) ｜ [Русский](README.ru.md) ｜ [简体中文](README.zh-Hans.md)</sup>

<br/>

<div align="center">
  <a href="https://neverclick.com">
    <img width="100" alt="Neverclick のロゴ" src="https://github.com/user-attachments/assets/bcfc6210-e8ae-4d14-880f-025a15c2abbd" />
  </a>
</div>

# Neverclick

<strong>Neverclick は、キーボードでマウス操作を行うためのデスクトップアプリケーションです。</strong>

[ダウンロード](https://www.neverclick.com/) ｜ [ドキュメント](https://www.neverclick.com/docs) ｜ [Discord](https://discord.gg/mJQ3KpsqP9) ｜ [Twitter/X](https://x.com/LazoVelko) ｜ [Reddit](https://www.reddit.com/r/neverclick/)

</div>

https://github.com/user-attachments/assets/2ba988e9-3faf-4423-a2dd-1f1e60e53cb2

### どのアプリケーションでも使えます。

Neverclick はコンピュータービジョンで画面上の UI 要素を検出します。

https://github.com/user-attachments/assets/5ae876be-0f65-40cd-8355-5e26ee2f0faa

### ウィンドウモードとフルスクリーンモード

<kbd>Tab</kbd> を押すと、ウィンドウモードとフルスクリーンモードが切り替わります。

https://github.com/user-attachments/assets/3e36e752-6b12-40b6-bc3a-bfdb928aecdc

### ウィンドウを簡単に切り替えられます。

ウィンドウモードでは、<kbd>Shift</kbd> + <kbd>W</kbd>/<kbd>A</kbd>/<kbd>S</kbd>/<kbd>D</kbd> でウィンドウを切り替えます。

https://github.com/user-attachments/assets/0d8f1f6d-286b-4d5e-95c0-f869d306cff4

### ウィンドウを切り替えるその他の方法:

- <kbd>Shift</kbd> + <kbd>Q</kbd> と <kbd>Shift</kbd> + <kbd>E</kbd> で、重なっているウィンドウを順に切り替えます。
- <kbd>Shift</kbd> + <kbd>Z</kbd> で、アクティブなウィンドウの後ろにあるウィンドウに切り替えます。

### 単語の先頭や末尾に移動できます。

矢印キー (または <kbd>Shift</kbd> + <kbd>J</kbd> <kbd>I</kbd> <kbd>L</kbd> <kbd>K</kbd>) で、ターゲットをバウンディングボックスの端にスナップします。

https://github.com/user-attachments/assets/5c8559fe-598c-4c3f-89a5-22b54eb4a132

### その間のどこでもクリックできます。

数字キー (<kbd>1</kbd>、<kbd>2</kbd>、<kbd>3</kbd>、<kbd>4</kbd>、<kbd>5</kbd>、<kbd>6</kbd>、<kbd>7</kbd>、<kbd>8</kbd>、<kbd>9</kbd>) を押して、ターゲットの位置を決めます。

https://github.com/user-attachments/assets/e0d03e62-65cf-4a60-9720-07225389f57f

### 好きな場所をクリックできます。

ターゲットは既定では中央にありますが、好きな場所に移動できます。

https://github.com/user-attachments/assets/e33928f0-ca8a-486e-a02f-10b82e8c3a08

### 複数のラベルを一度に選択できます。

<kbd>Ctrl</kbd> + <kbd>D</kbd> を押すと 2 点選択モードになり、ラベルを 2 つ選択できます。

<kbd>Ctrl</kbd> + <kbd>M</kbd> を押すと複数選択モードになり、複数のラベルを選択できます。<kbd>Enter</kbd> を押して完了します。

https://github.com/user-attachments/assets/4c1843ac-636d-4a00-a9be-3ead30fca65f

### 経路に沿ってラベルを選択できます。

<kbd>Ctrl</kbd> + <kbd>P</kbd> を押すと経路選択モードになります。ラベルを 2 つ以上選択してください。その間にあるラベルはすべて自動的に選択されます。<kbd>Enter</kbd> を押して完了します。

https://github.com/user-attachments/assets/d325c2aa-931a-4977-bdd5-2686000cd399

### マウスなしでテキストを選択できます。

テキスト選択ツールを起動し、ラベルを 2 つ選ぶと、その間のテキストが選択されます。

https://github.com/user-attachments/assets/c022bad1-5e6d-4b81-a52c-ef85bd764dba

### マウスなしで簡単にドラッグできます。

ドラッグツールを起動し、つかむ場所と離す場所を選びます。フォルダー間でファイルをドラッグしたり、ブラウザーのタブを並べ替えたりするのに便利です。

https://github.com/user-attachments/assets/f7999510-e911-43dd-9c4c-60a468d9bfb3

### ラベルの構成

- **バウンディングボックス**は、検出された UI 要素を囲む長方形の枠です。
- **ラベル**は、文字が書かれた札です。
- **ターゲット**は、マウス操作が実行される位置です。

ターゲットは既定ではバウンディングボックスの中央に置かれますが、移動できます。

![Neverclick のラベルを構成する 3 つの部分 (バウンディングボックス、ラベル、ターゲット) を示す図](https://github.com/user-attachments/assets/0ef4ef29-d6af-4877-a6e1-5ead6a22cf0d)

### Neverclick はキーボード中央の文字を優先します。

ただし、キーの優先順位マップはインタラクティブで、自由にカスタマイズできます。

![Neverclick のラベルに使う文字の優先順位を示すキーボードマップ。中央のキーほど優先されます](https://github.com/user-attachments/assets/171e931e-2d9f-407b-94ab-9ba88a40fa32)

### 設定ファイルは不要です。

ホットキーは GUI で設定します。

![GUI でホットキーを設定する Neverclick の設定ウィンドウ](https://github.com/user-attachments/assets/1643b4db-1ff0-417a-b111-e2217609a28d)

**ホットキー**は、ツールまたはアクションを実行します。

- **Neverclick のツール**は、インタラクティブなオーバーレイです (左クリックツール、固定ラベルツールなど)。
- **Neverclick のアクション**は、すぐに実行される 1 回限りのコマンドです (スクロール、ウィンドウを移動など)。

**キー割り当て**は、ツールの起動中にできる操作です。インタラクティブな仮想キーボード上で視覚的に設定できます。

![キー割り当てを視覚的に設定する Neverclick のインタラクティブな仮想キーボード](https://github.com/user-attachments/assets/32ebf1d6-462d-4abb-9024-f662912e4f18)

# ビジョンモード

**Neverclick ビジョン**は、ピクセルデータそのものから UI 要素を見つけるコンピュータービジョンシステムです。

- 非常に高速です (古いハードウェアでも瞬時に動作します)
- テキストをよく検出できるので、テキストの編集やコーディングに最適です
- フルスクリーンモードに対応しています
- 検出の設定を調整できます

Neverclick ビジョンは既定のビジョンモードです。

![ピクセルから UI 要素を検出し、画面にラベルを重ねて表示する Neverclick ビジョン](https://github.com/user-attachments/assets/0a714951-813a-4a63-b5ca-33a81a1feee3)

**クレアボヤンス**は、オペレーティングシステムのアクセシビリティ API を使って UI 要素を見つけます。

- Neverclick ビジョンよりかなり低速です
- 動作が予測しにくいことがあります
- 前面のウィンドウでのみ動作します (フルスクリーンモードには対応していません)
- テキストエディター内のテキストは検出しません
- 検出の設定は調整できません
- ただし、一部のアプリではボタンのバウンディングボックスがよりきれいになることがあります

クレアボヤンスは、Neverclick ビジョンの予備として役立ちます。

ラベルの表示中に <kbd>[</kbd> を押すと、クレアボヤンスモードに切り替わります。

![オペレーティングシステムのアクセシビリティ API で UI 要素を検出するクレアボヤンスモード](https://github.com/user-attachments/assets/4e951f3d-8bf8-4a4e-9b23-83a5e6be7e85)

**グリッドモード**は、ラベルを画面全体に等間隔で並べます。デスクトップの右クリックなど、何もない場所をクリックするのに便利です。

ラベルの表示中に <kbd>;</kbd> を押すと、グリッドモードに切り替わります。

![何もない場所をクリックできるよう、ラベルを画面全体に等間隔で並べるグリッドモード](https://github.com/user-attachments/assets/e4e3349e-60d5-4aeb-857e-f7727b690f32)

# インストール方法

#### 1. [neverclick.com](https://www.neverclick.com/) からダウンロードします。

#### 2. インストーラーを実行し、指示に従います。

![Windows で実行中の Neverclick インストーラー](https://github.com/user-attachments/assets/9a4b6992-48b6-44b5-a7a1-70c880409afa)

#### 3. <kbd>Ctrl</kbd> + <kbd>Enter</kbd> を押して左クリックツールを起動し、動作を確認します。

#### 4. システムトレイアイコンから設定ウィンドウを開きます。

![クリックすると設定ウィンドウが開く Neverclick のシステムトレイアイコン](https://github.com/user-attachments/assets/fc872643-1525-4c9a-b331-88d2ec17c40c)

# ほかにもあります...

- マウスなしでスクロールできます。
- モニター間や仮想デスクトップ間でウィンドウを移動できます。
- 固定ラベルツールでラベルを保存し、繰り返しクリックできます。
- さらに多くの機能を近日追加予定です...

https://github.com/user-attachments/assets/698ead2e-8dca-4443-a61b-1352a9e0c492

<div align="center">
  <a href="https://discord.gg/mJQ3KpsqP9">
    <img src="https://img.shields.io/badge/Discord%20%20%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%AB%E5%8F%82%E5%8A%A0-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord サーバーに参加" width="315"/>
  </a>
</div>

# よくある質問

### Neverclick は無料ですか？

はい。無料でダウンロードして使えます。アカウントもサブスクリプションも試用期間もありません。

### Windows 専用ですか？

今のところはそうです。Linux と macOS にはまだ対応していません。

### マルチモニターに対応していますか？

はい。

### 4K モニターでも動作しますか？8K ではどうですか？

はい、どちらも動作します。

### ほかの言語でも使えますか？

はい。Neverclick は英語、ドイツ語、スペイン語、フランス語、日本語、韓国語、ポルトガル語、ロシア語、簡体字中国語で利用できます。ラベルにはキーボードレイアウトの文字が使われるので、どの言語でも入力できます。

### Dvorak に対応していますか？

はい。Dvorak、Colemak、その他の代替キーボードレイアウトは、Windows で設定している場合もキーボードのファームウェアで設定している場合も、そのまま使えます。

### ポータブル版はありますか？

いいえ。Neverclick は Program Files にインストールされます。アクセシビリティツールとして登録するために Windows がそれを求めるからです。これにより、管理者として実行されているアプリでもマウス操作を行えます。

### コンピュータービジョンシステムはどのくらい速いですか？

瞬時に動作します。10 年前のハードウェアでも、起動時に体感できる遅れはないはずです。

### コンピュータービジョンシステムはどのくらい正確ですか？

とても優秀ですが、たまにハルシネーションを起こします。今後も改善を続けます。

### Neverclick を動かすのに高性能な GPU は必要ですか？

いいえ。

### Neverclick に必要なディスク容量はどのくらいですか？

約 40 MB です。

### Neverclick はどのくらいメモリを使いますか？

環境によって変わります。モニターの数、解像度、ディスプレイの拡大率によります。一般的な 1080p モニターでは約 200 MB です。モニターが多いほど、また解像度が高いほど多く使います。

### 使っていないときも CPU を消費しますか？

いいえ。Neverclick は常時ループで動作しているわけではありません。待機しているだけで、起動したときにだけ動作します。実際に使っているとき以外、CPU 使用率は常に 0 % のはずです。

### Neverclick は ChatGPT などの AI サービスを利用していますか？

いいえ。Neverclick のコンピュータービジョンシステムは、すべてお使いのマシン上で動作します。ChatGPT、Claude、その他のオンライン AI サービスの上に作られたものではありません。

### データはどこかに送信されますか？

いいえ。すべてお使いのマシン上でローカルに動作します。操作の内容がコンピューターの外に出ることはありません。

### Neverclick の動作にインターネット接続は必要ですか？

いいえ。インストールにはインターネット接続が必要ですが、インストール後は接続なしで動作します。100 % オフラインです。

### コードはどこにありますか？

ソースコードは現在ここでは公開していません。このリポジトリは Issue とリリースのためのものです。

### 今もメンテナンスされていますか？

はい。私自身が毎日使っているので、改善を続け、見つけたバグを直していく理由が十分にあります。

### どのくらいが AI で作られていますか？

約 95 % が人の手 (私) によるもので、5 % が AI によるものです。私は AI の時代より前から、長年 Neverclick に取り組んできました。AI を使い始めたのは 2026 年 3 月です。AI が書く割合は今後増えていきますが、コードベースがスパゲッティ化しないよう注意しています。また、アートワークの大部分は私が Blender で作り、ロゴはベクターグラフィックエディターで作りました。

### Neverclick が生まれた背景はありますか？

はい。RSI (反復運動過多損傷) に苦しんでいたときに Neverclick を作りました。

### 今も RSI に苦しんでいますか？

いいえ。何年も前に回復しました。このソフトウェアのおかげです。

### ロゴは何を表していますか？

抽象的なマウスカーソルですが、点をつなぐと「N」の文字にもなります。

<img src="https://github.com/user-attachments/assets/bcfc6210-e8ae-4d14-880f-025a15c2abbd" alt="Neverclick のロゴ" width="100"/>

<div align="center">
<a href="https://www.neverclick.com/">
  <img src="https://img.shields.io/badge/Windows%20%E7%89%88%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 版をダウンロード" width="307" />
</a>
</div>

<div align="center">
<a href="https://buy.stripe.com/dRmdR98CBamu3z46xweME00">
  <img src="https://img.shields.io/badge/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%82%92%E6%94%AF%E6%8F%B4-8957E5?style=for-the-badge&logoColor=white" alt="プロジェクトを支援" width="208"/>
</a>
</div>

<div align="center">

https://github.com/user-attachments/assets/0025bed8-e6e4-4689-bf07-aa8a412e294f

</div>
