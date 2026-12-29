<h1 align="center">ラプあんボドゲ</h1>

<p align="center">
  <a href="https://laplaciannin102.github.io/board-game-room/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/hero-dark.png">
      <img src="images/hero-light.png" width="100%" alt="ラプあんボドゲ。AIと気軽に対戦。リバーシ、将棋、囲碁の対局の画面">
    </picture>
  </a>
</p>

<p align="center">リバーシ、将棋、囲碁でAIと対戦できるブラウザゲームです。スマホでもPCでもインストールなしで遊べます。</p>

<p align="center">
  <b><a href="https://laplaciannin102.github.io/board-game-room/">▶ ブラウザで遊ぶ</a></b><br>
  無料で、登録もいりません
</p>

## 遊べるゲーム

| ゲーム | 盤の大きさ | AIの手の決め方 |
|---|---|---|
| リバーシ | 8×8 | ミニマックス法 |
| 将棋 | 9×9 | ミニマックス法 |
| 囲碁 | 9路（9×9）、13路（13×13） | モンテカルロ木探索 |

## できること

- AIの強さは「とてもよわい」から「最強」までの6段階です
- 「人とAI」のほか、1つの画面で交代して遊ぶ「人と人」や、AI同士の対局を見る「AIとAI」も選べます
- 「人とAI」と「人と人」では、「アドバイス」をオンにすると、人の番におすすめの手が出ます
- 「1手戻す」は、対局が終わったあとでも使えます。「人とAI」で手を戻すと、自分が最後に打つ前の局面になります
- 途中の対局は、ゲームごとに1局だけブラウザに保存されます。「続きから」で再開でき、同じゲームで新しい対局を始めると上書きされます

## 2つのデザイン

メインメニューの「設定」で、「ロボと一局」と「山あいの棋室」を切り替えられます。効果音の大きさも同じ画面で変えられます。

<img src="images/designs.png" width="100%" alt="同じ将棋の対局を2つのデザインで並べた画面。左が濃紺の「ロボと一局」、右が生成りの「山あいの棋室」">

## AIのしくみ

AIの計算は、端末のブラウザの中で行います。

リバーシと将棋は、相手がAIにとっていちばん不利な手を打つと想定して先を読み、盤面の有利さを点数にして比べます（ミニマックス法）。囲碁は、ランダムに終局まで進める試し打ちを何度もくり返し、結果のよい手を探します（モンテカルロ木探索）。

強さを変えると、先を読む手数や試す回数が変わります。弱い設定ほど、いちばんよいと考えた手をわざと外すことも増えます。

| 強さ | リバーシで読む手数 | 囲碁（9路）で1手に試す回数の目安 |
|---|---:|---:|
| とてもよわい | 1手 | 24回 |
| よわい | 1手 | 32回 |
| ふつう | 2手 | 128回 |
| つよい | 3手 | 1,500回 |
| とてもつよい | 5手 | 5,500回 |
| 最強 | 7手 | 18,000回 |

リバーシの「とてもつよい」は空き11マス以下、「最強」は空き13マス以下になると終局まで読み切ります。

## 使っている技術

TypeScript と React で作り、Vite でビルドしています。AIの計算は Web Worker で行い、画面の処理と分けています。

このリポジトリにあるのは公開用にビルドしたファイルです。元のソースコードは入っていません。

## 制作者

ラプラシ杏仁豆腐（[laplaciannin102](https://github.com/laplaciannin102)）

プログラムも絵も、AI（Claude Code・Codex・Gemini）と一緒に作りました。

## ライセンス

遊ぶのは自由です。プログラム、絵、ロゴの転載や再配布はご遠慮ください。

アプリで使っているライブラリには、それぞれのライセンスが適用されます。内容は [docs/licenses.txt](docs/licenses.txt) にあります。

## English

ラプあんボドゲ is a free browser game where you can play Reversi, Shogi, and Go (9×9 and 13×13) against an AI. It runs on phones and PCs with no installation or sign-up. The interface is in Japanese only.

**[Play in your browser](https://laplaciannin102.github.io/board-game-room/)**
