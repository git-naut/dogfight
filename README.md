# dogfight

ブラウザで動くアーケード空戦ゲーム。Ace Combat 系の操作感と絵作りを目標にした、オリジナルのオマージュ作。three.js の WebGPU レンダラと TSL で描き、ゲームエンジンは使っていない。

遊べるページは https://git-naut.github.io/dogfight/ 。PC の Chrome か Edge で開く（WebGPU が要る。スマホでは操作できない）。

空母 Gerald R. Ford の甲板からカタパルトで射出され、敵 5 機と戦って制限時間内に決着する。描画の重さは、Intel Arc 140V（ノート PC の内蔵 GPU）の high・1920×1080 で GPU の 1 コマが中央値 7.0〜8.9 ms。60 fps で、品質の降格は起きない（`docs/measuring.md` の段 S5）。

海は FFT（Tessendorf の方式、JONSWAP のスペクトル、3 カスケード）で、CDLOD の海面に LEAN のきらめきと泡が乗る。空と霞は Hillaire 2020 の大気の LUT、雲は高さ 1.5 km の積雲と 4.5 km の高層雲の 2 層。この 3 つは [Noniv/web-ocean](https://github.com/Noniv/web-ocean)（Maksymilian Dendura、MIT）の WGSL を TSL へ移したもの。空は球の大気のモンテカルロ法の正解と、海と雲は CPU で同じ式を計算した参照と突き合わせて確かめてある。数式と実装の対応は `docs/ocean.md`・`docs/sky.md`・`docs/cloud-layers.md` に書いた。全体の地図は `docs/decisions/0054-phase11-sky-ocean-clouds.md`。

自機は F/A-18E Super Hornet（Sketchfab の KOG_THORNS 版、CC BY 4.0）。飛行モデルは揚力・抗力・推力・重力の 4 力に、アーケード向けの補正を重ねてある。舵面は入力どおりに動き、高 G で翼端から渦を引き、遷音速で水蒸気の輪が出る。詳細は `docs/flight-model.md` と `docs/aircraft.md`。

武装は M61A1 相当の機銃と赤外線ミサイル。弾道は重力と空気抵抗を積分し、ミサイルは比例航法で追う。敵はフレアで逸らしてくる。原理と実装の対応は `docs/weapons.md`、敵の挙動は `docs/enemy.md`。

空母は Sketchfab の Gerald R. Ford（CVN-78、作者 waelXcm、CC BY 4.0）。甲板でスロットルを開けると、cat-4 から EMALS の値で射出される。終端速度 150 kt、行程 300 ft（91.44 m）。拘束索での着艦もできる。詳細は `docs/carrier.md`。

効果音は Web Audio で合成している。詳細は `docs/audio.md`。

設計上の判断は `docs/decisions/` に 54 本の ADR として残してある。

## 動かす

```bash
npm install
npm run dev        # http://localhost:5173
```

`?debug=1` を付けると速度、高度、対地高度、迎角、G、バンク角、太陽高度、GPU フレーム時間、地形の三角形数の計器が出る。`?hour=18` で時刻を、`?coverage=0.8` で雲量を、`?preset=low` で品質を切り替えられる。

操作は S と下矢印で機首上げ、W と上矢印で機首下げ。A と D でロール、Q と E でヨー。Shift でスロットル増、Ctrl で減。Space で機銃、F でミサイル、C でフレア。T でターゲット切替、Q と E の同時押しでオートパイロット、Shift と Ctrl を押して引くとハイGターン。右ドラッグで視点、R でやり直し、Escape でポーズ。

キー割り当ての正本は `src/input/keyboard.ts` の `CONTROL_HELP`。タイトル画面にも同じ一覧が出る。

## 検証する

```bash
npm test           # vitest。シムの数値検証とレイヤ規約の検査
npm run typecheck  # tsc --noEmit
npm run test:e2e   # Playwright。SwiftShader 固定でスクリーンショット回帰
```

E2E は初回に `npx playwright install chromium` が要る。

## 設計の骨格

`src/sim/` は three.js に依存しない純粋な TypeScript で書く。飛行物理、ミサイル誘導、敵 AI、当たり判定がここに入る。`src/render/` は sim の状態を読むだけで、書き戻さない。この一方向の依存は `tests/sim/layering.test.ts` が機械的に検査する。

シムは 1/120 秒の固定ステップで進む。経過秒は `frame * FIXED_DT` で毎回計算し直し、`time += dt` の積算はしない。10 分走らせると浮動小数点の誤差が乗るため。

`?capture=1&script=level&frame=240&hour=16` を付けて開くと決定論キャプチャモードになる。実時間を使わず指定フレームまで進めて 1 枚描き、止まる。太陽の位置も雲の流れも時刻とフレーム番号から固定される。Playwright はこれを撮って基準画像と比べる。

## この先

Phase 11（2026-11-05）で空・海・雲を web-ocean の技法へ置き換え、描画を WebGPU だけにした。島は消したので、地面は海面だけ。次はミッションを数本に増やす。直していない差の一覧は ADR 0054 の末尾。


## ライセンス

GNU General Public License version 2 またはそれ以降（`LICENSE`）。

機体モデルに FlightGear FGAddon の F/A-18C Hornet（作者 Fabrice Kauffmann、GPLv2+）と F-16 を使っている。そのためリポジトリ全体を GPLv2+ にしてある。自機の F/A-18E と空母の Ford は CC BY 4.0 で、GPLv3 と一方向に互換なので取り込める（`docs/decisions/0012-super-hornet.md`）。改変前の原本は `assets/upstream/` にコミットしてある。GPLv2 が改変に適した形式の提供を求めるので、生成した glb と WebP だけでは足りない。

アセットの出典は `assets/CREDITS.md`。判断の経緯は `docs/decisions/0005-aircraft.md`。
