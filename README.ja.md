# Tonight Only

[English](README.md) | 日本語

劇場のマーキーサイン（入口の看板）をブラウザでデザインできる Web アプリです。スマホや PC の画面いっぱいに光らせたり、リンクにして誰かに送ったりできます。

**[Tonight Only を開く](https://hugesesame.github.io/tonight-only/)**

![Movie Palace の編集画面](screenshots/editor.png)

## 機能

- **外枠 5 種**：Movie Palace、Art Deco、Streamline、Drive-In、Art House。劇場名は、それぞれの時代に合う書体で装飾部分に入ります。
- **Reader Board 3 種**：Changeable（差し替え文字）、Black Felt、LED Dot。最大 6 行で、行ごとに赤文字にできます。
- **電飾 6 種**：Off、Steady、Chase、Alternate、Twinkle、Wave。速さ、明るさ、電球の色を調整でき、電球は枠ごとに非表示にもできます。
- **Night / Day モード**：操作画面だけでなく、看板と背景も昼夜で変わります。
- **出力用ウィンドウ**：看板だけを表示し、編集内容をすぐに反映します。

![Art Deco、Streamline、Drive-In、Art House の外枠](screenshots/frames.png)

## 2 台目のディスプレイに映す

1. **Open Output Window** をクリックします。開かない場合は、このページのポップアップを許可してください。
2. 開いたウィンドウを 2 台目のディスプレイへ移します。
3. ダブルクリックするとフルスクリーンになります。Esc キーで戻ります。

編集は元のウィンドウで続けられます。入力した内容はそのまま出力側に反映されます。

## 看板をリンクで送る

**Copy Link**（スマホでは **Share Link**）をクリックし、メッセージに貼って送ります。相手がリンクを開くと、電球が順に点いて看板が浮かび上がります。タップすると飛ばせます。

文言と設定はリンク自体に入っているため、リンクを持っている人は誰でも内容を見られます。後から編集しても、送ったリンクの内容は変わりません。

## クリスマスの見本

設定の一番下にある **Load Christmas Sample** をクリックし、文言をパーティーに合わせて書き換えます。同じデザインのファイルもあります（[xmas-party.json](samples/xmas-party.json)）。

## スマホで使う

**Full Screen** をタップして、スマホを横に向けます。戻る時は、看板をタップしてから **Exit Full Screen** をタップします。

## 使い方のヒント

- どちらのウィンドウも、看板をダブルクリックするとフルスクリーンになります。
- 看板の文字をクリックすると、その行を編集できます。
- 行の左端の **+** をクリックすると、その行の上に新しい行が入ります。Shift+Enter なら、すぐ下に入ります。
- **Full Screen** にした時も、看板が暗い状態から順に点灯します。出力ウィンドウと、「視差効果を減らす」を設定した端末では再生しません。
- **Help** をクリックすると、英語と日本語の説明を見られます。
- Enter キーで次の行へ移ります。最後の行では新しい行を追加します。
- 行の横の **A** をクリックすると、赤文字に切り替わります。
- デザインはお使いのブラウザに保存されます。外部には送信されません。
- **Save Design** で、文言と設定を JSON ファイルに保存できます。Chrome と Edge では保存場所を選べます。ほかのブラウザでは、ダウンロード設定に従います。
- **Load Design** で、保存したファイルを読み込めます。現在のデザインは置き換わるため、先に確認画面が出ます。

## ローカルで使う

`index.html` をダウンロードして開くだけです。インストールやビルドは不要で、オフラインでも動きます。PC とスマホのブラウザで使えます。

## フォント

次のフォントを `index.html` に埋め込んでいます。

- SIL Open Font License 1.1：Limelight、Berkshire Swash、Bebas Neue、Jost、Barlow Semi Condensed
- Apache License 2.0：Yellowtail、Fontdiner Swanky

## ライセンス

[MIT](LICENSE) です。埋め込んだフォントには、上記それぞれのライセンスが適用されます。
