<h1 align="center">ラプあんボドゲ</h1>

<p align="center">
  <a href="https://laplaciannin102.github.io/board-game-room/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/hero-dark.png">
      <img src="images/hero-light.png" width="100%" alt="ラプあんボドゲ。AIと気軽に対戦。将棋の対局画面と、リバーシ、囲碁、五目並べ、○×ゲームの盤。">
    </picture>
  </a>
</p>

<p align="center">リバーシ、将棋、囲碁、五目並べ、○×ゲームでAIと対戦できるブラウザゲームです。スマホでもPCでもインストールなしで遊べます。</p>

<p align="center">
  <b><a href="https://laplaciannin102.github.io/board-game-room/">▶ ブラウザで遊ぶ</a></b><br>
  無料で、登録もいりません
</p>

## 遊べるゲーム

| ゲーム | 盤の大きさ・ルール | AIの手の決め方 |
|---|---|---|
| リバーシ | 8×8 | ミニマックス法 |
| 将棋 | 9×9 | ミニマックス法 |
| 囲碁 | 9路（9×9）、13路（13×13） | モンテカルロ木探索 |
| 五目並べ | 13路（13×13）、15路（15×15）。禁じ手のありなしを選べます。 | 石の並びを評価して先読み |
| ○×ゲーム | 3×3 | 終局まで先読み |

## できること

- AIの強さは「とてもよわい」から「最強」までの6段階です。○×ゲームだけは「よわい」「ふつう」「最強」の3段階です。
- 「人とAI」のほか、1つの画面で交代して遊ぶ「人と人」やAI同士の対局を見る「AIとAI」も選べます
- 「人とAI」と「人と人」では、「アドバイス」をオンにすると人の番におすすめの手が出ます
- 「1手戻す」は対局が終わったあとでも使えます。「人とAI」で手を戻すと自分が最後に打つ前の局面になります。
- メインメニューの「設定」にある「オフライン」で「ダウンロード」を押し、ボタンが「削除」に変わったら、インターネットにつながらない場所でも全部のゲームで遊べます。「オフライン」が出ないブラウザでは使えません。
- 途中の対局はゲームごとに1局だけブラウザに保存され、「続きから」で再開できます。同じゲームで新しい対局を始めると上書きされます。五目並べと○×ゲームは合わせて1局なので、片方を始めるともう片方の途中の対局も消えます。

## 2つのデザイン

メインメニューの「設定」で、「ロボと一局」と「山あいの棋室」を切り替えられます。効果音の大きさや、囲碁と五目並べの石の打ち方も同じ画面で変えられます。対局中は画面の下の「メニュー」にある「アプリの設定」から開けます。PCなどの広い画面では右上の「設定」から開けます。

<img src="images/designs.png" width="100%" alt="同じ将棋の対局を2つのデザインで並べた画面。左が濃紺の「ロボと一局」、右が生成りの「山あいの棋室」。">

## AIのしくみ

AIの計算は端末のブラウザの中で行います。

リバーシと将棋は、相手がAIにとっていちばん不利な手を打つと想定して先を読み、盤面の有利さを点数にして比べます（ミニマックス法）。将棋の「最強」だけは、公開されている学習済みの評価データ「つようら王11mini」で点数を付けます。囲碁はランダムに終局まで進める試し打ちを何度もくり返し、結果のよい手を探します（モンテカルロ木探索）。五目並べは石の並び方に点を付けて先を読み、相手が受けるしかない手を続けて勝つ手順も探します。○×ゲームは終わりまで全部読みます。

強さを変えると先を読む手数や試す回数が変わります。弱い設定ほど、いちばんよいと考えた手をわざと外すことも増えます。

| 強さ | リバーシで読む手数 | 囲碁（9路）で1手に試す回数の目安 |
|---|---:|---:|
| とてもよわい | 1手 | 24回 |
| よわい | 1手 | 32回 |
| ふつう | 2手 | 128回 |
| つよい | 3手 | 360回 |
| とてもつよい | 5手 | 2,400回 |
| 最強 | 9手 | 18,000回 |

リバーシの「とてもつよい」は空き11マス以下、「最強」は空き15マス以下になると終局まで読み切ります。

## 使っている技術

TypeScript と React で作り、Vite でビルドしています。AIの計算は Web Worker で行い、画面の処理と分けています。

このリポジトリにあるのは公開用にビルドしたファイルです。元のソースコードは入っていません。

## 制作者

ラプラシ杏仁豆腐（[laplaciannin102](https://github.com/laplaciannin102)）

プログラムも絵も、AI（Claude Code・Codex・Gemini）と一緒に作りました。

## ライセンス

遊ぶのは自由です。プログラム、絵、ロゴの転載や再配布はご遠慮ください。

アプリで使っているライブラリと将棋の評価データには、それぞれのライセンスが適用されます。内容は [docs/licenses.txt](docs/licenses.txt) にあります。

## English

ラプあんボドゲ is a free browser game where you can play Reversi, Shogi, Go (9×9 and 13×13), Gomoku, and Tic-Tac-Toe against an AI. It runs on phones and PCs with no installation or sign-up. You can change the design, sound volume, and how you place stones in Go and Gomoku from the settings, even during a game. On supported browsers, you can also download it from the settings screen and play offline once the download finishes. The interface is in Japanese only.

**[Play in your browser](https://laplaciannin102.github.io/board-game-room/)**
