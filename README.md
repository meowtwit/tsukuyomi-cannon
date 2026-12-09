# ツクヨミ砲 — 総当たりで探した TST → TSD → PC 開幕(同じミノ順で比べて迷走砲・はちみつ砲より少ないフレーム)

こんにちは、meowtwit です。
テトリス AI「月詠」を作っています。

今回は、開幕テンプレを総当たりで探した話をします。
人が形を考えるのではなく、条件を満たす 1 巡目の置き方を計算機ですべて並べて、1 つずつ測りました。
見つかった開幕テンプレを「ツクヨミ砲」と呼びます。
ツクヨミ砲は、meowtwit と月詠(テトリス AI)が考案した開幕テンプレです。

> **対象読者**
> - 開幕テンプレ(○○砲)を使う人、作る人
> - テトリス AI や、組み合わせの総当たりに興味がある人

## 本日の問題

今回解きたい問題は、次のとおりです。

```
ぷよぷよテトリス 2 の開幕で、20 ミノ・8 ラインの TST → TSD → パーフェクトクリアを、
迷走砲・はちみつ砲より少ないフレームで完走できる 1 巡目の置き方を、総当たりで探す。
```

## 前提

### 砲とは

この記事では、**砲 = 1 巡目の置き方**とします。
1 巡目の 7 個をすべて置く形と、6 個を置いて残りの 1 個をホールドに入れる形があります。
2 巡目以降が同じ形に合流しても、1 巡目が違えば別の砲です。
左右反転は同じ砲として扱います。

### 比べる相手

比べる相手は、TST → TSD → PC の開幕として知られている迷走砲とはちみつ砲です。

- 迷走砲: [テトリステンプレ集@ウィキ風](https://tetristemplate.info/post-1069/)
- はちみつ砲: [テトリステンプレ集@ウィキ風](https://tetristemplate.info/post-835/)

迷走砲は 1 巡目の形が 2 通り(Z をホールドに残す形と、7 個を置く形)あるので、基準は「迷走 Z」「迷走 7」「はちみつ」の 3 つです。

### ルール

- ぷよぷよテトリス 2 のルール: SRS、ホールドあり、Next 5、7 種 1 巡のツモ。
- 読めるのは、今のミノと Next 5、ホールド、袋の残り(まだ出ていない種類)までです。先の並びは読みません。
- 20 ミノで TST(3 ライン)→ TSD(2 ライン)→ パーフェクトクリア(3 ライン)の 8 ラインを完結させます。
- T は 2 個(TST と TSD)だけを使います。発火に T を 3 つ使う形は入れません。

### フレームの数え方

完走までのフレームは、1 手ずつ次の表で足し合わせます。
根拠は実機での計測です。
最後の 1 手(パーフェクトクリアを取る手)は数えません。

| 項目 | フレーム |
|---|---|
| 1 手の基本(出現から最初の入力まで + ハードドロップから次の出現まで) | 9 |
| 横移動と回転(同時に入れられる) | max(2 × 横のマス数 − 1, 回転数 − 1, 0) |
| ソフトドロップ | 1 段につき 2 |
| ホールド | 2 |
| 消去の演出(1 / 2 / 3 / 4 ライン) | 35 / 40 / 40 / 45 |
| パーフェクトクリアの消去 | 1 |

各置き場所には、このフレームが最も少ない操作の道筋を使います(最短経路探索)。
T スピンは「最後の操作が回転 + 3 コーナー」の道筋の中で最も少ないものを使います。
重力と固定猶予の回数は数えていません。

### 方策 c と方策 f

同じ砲でも、2 巡目以降の置き方の選び方で結果が変わります。
そこで、選び方を 2 つ用意しました。

- **方策 c**: 完走率が最大になる置き方を選ぶ。
- **方策 f**: 完走できる置き方の中で、フレームが最小になる置き方を選ぶ。

どちらも、見えている情報(今 + Next 5 + ホールド + 袋の残り)だけで選びます。
完走率と平均フレームは、1 巡目の並び 5040 通りすべてについて、2・3 巡目の並びの確率を含めた全数の期待値です。

## 探索の方法

全体像は次のとおりです。

1. 最終形の骨格を決める
2. TST の前の盤面を列挙し、ミノで敷き詰める
3. 1 巡目の置き方で束ねて、砲の一覧を作る
4. 並びだけの速い判定でふるう
5. Next 5 での本評価をする
6. 同じ並びどうしの差で、基準より速いかを判定する
7. 1 巡目を固定して、2 巡目を自由にした列挙で確かめる

### 1. 最終形の骨格

【例: 1 号の流れ(1 巡目 → 2 巡目 → TST の後 → TSD)】

<img src="img/c1_flow.png" alt="1 号の流れ" width="640">

8 ラインで完結するので、TST の位置と TSD の穴の形はかなり限られます。
TST を先に撃つ型 4 つ(d5〜d8)と、TSD を先に撃つ型 9 つ(t1〜t9)、計 13 の骨格を作りました。

TSD を先に撃つ型は、3 巡目(TSD の後の TST → PC)のフレームの最小値が 165.5 で、TST を先に撃つ型の 153.0 より 12f 以上重くなりました。
前半で取り返せる幅(ソフトドロップ数段 = 数 f)を超えるので、今回は TST を先に撃つ型だけを探しました。

8 ラインで完結する条件から、高さの上限も自動で決まります。
ある時点で y 段目にブロックがあれば、それより下の行はすべて最後までにちょうど 1 回消えるからです。
TST の前は 8 段、TST の後は 5 段、TSD の後は 3 段までです。

### 2. TST の前の盤面と敷き詰め

TST を先に撃つ骨格から、TST を撃つ直前の盤面(52 マス)を列挙すると 3,103 個ありました。
そのうち、1・2 巡目のミノの数(S・Z・J・L・O・I が 2 個ずつ、T が 1 個)でちょうど敷き詰められるのは 221 個でした。
これに迷走砲の 4 盤面とはちみつ砲の 2 盤面を足した 227 盤面について、敷き詰め方をすべて数えると 4,230 通り(重複を除く)になりました。

TST の前に使うミノは、1・2 巡目の 14 個ちょうどに決まります。
TST は 2 巡目の T で撃つので、2 巡目の T より前に 3 巡目のミノを置くには T をホールドに入れておく必要があり、そのとき別のミノを持ち越せないからです。

### 3. 1 巡目で束ねる

敷き詰め 1 つには、1 巡目に置ける部分(7 種 1 個ずつ、または 6 種 + ホールド)がいくつかあります。
1 巡目の置き方が同じ敷き詰めを 1 つの砲に束ね、左右反転をそろえると、**71,334 砲**になりました。
1 つの砲は、合流先の盤面や 2 巡目の置き方を複数持てます(1 号は 1 通り、4 号は 12 通り)。

### 4. 並びだけの判定でふるう

本評価は 1 砲あたり数十秒かかるので、先に軽い判定でふるいました。

- 1 巡目の両側セットアップ率(左右どちらかで組める 1 巡目の並びの割合)が 5% 未満の 11,842 砲は除きました。完走率はセットアップ率を超えないからです。
- 残りの 59,492 砲に、「並びを全部知っている」と仮定した楽観的な判定をかけました。1 砲 1〜2 秒で、49,637 砲は並列 12 本で約 20 分でした(残りの 9,855 砲はその前に測定)。
- TST まで行ける率が 0 より大きいのは 23,321 砲、5% 以上は 16,755 砲でした。

### 5. Next 5 での本評価

【例: 4 号の 1 巡目と 2 巡目の置き方(上が元の形、下が左右反転)】

<img src="img/c4_routes.png" alt="4 号の置き方" width="900">

ふるいで 5% 以上だった 16,755 砲はすべて、Next 5 での本評価をしました。
5% 未満からも 16 砲、ほかに 2 砲を測ったので、本評価は計 16,773 砲です。
そのうち完走できる並びがあるのは 13,735 砲でした。

本評価では、見えている情報だけで置き方を選ぶ全数の期待値探索をします。
状態は「盤面、ホールド、見えている 6 個、袋の残り、手数、段階(TST 前 / TST 後 / TSD 後)」で、同じ状態はまとめて 1 回だけ計算します。
最初の 7 手(6 個 + ホールドの砲は 6 手)は、その砲の 1 巡目の形の中にしか置きません(砲の定義どおり)。
3 巡目のパーフェクトクリアは、置き方の全探索で解きます。

1 砲あたり数秒〜数分、合計約 96 コア時間でした(並列 8 本で約 11 時間 + その他)。

### 6. 同じ並びどうしの差で判定する

完走率と完走時の平均フレームは、砲ごとに完走できる並びが違うので、平均どうしをそのまま比べられません。
そこで、同じミノの並び(1 巡目 5040 通り × 2・3 巡目 4 通り = 20,160 並び)で両方の砲が完走したときのフレームの差を取りました。
判定は「基準 3 つそれぞれとの差のうち一番悪いもの + 標準誤差の 2 倍 < 0」です。
通った砲は、別の乱数で作った 20,160 並び(標本 2)で測り直しました。

### 7. 2 巡目を自由にした列挙

手順 1〜3 では、2 巡目の形を骨格から作った盤面に限っています。
そこで、見つかった砲の 1 巡目を固定して、2 巡目を「8 段以内・途中の消去なし」で置ける所すべてに置く列挙もしました。
1 号では 2,580 万盤面を調べて(1 コアで 56 分)、TST の後の盤面 4,870 個のうち 3 巡目に TSD → PC が残るものは 11 個でした。
そのうち 1 個は 1 号の元の置き方で、残りの 10 個を足すと、2 巡目の並びで TST まで行ける割合は 27.62% から 90.40% に増えます。
ただし、増えた分は遅い完走でした(後述)。

## 結果

### 比較表

各欄は「完走率 / 完走時の平均フレーム(最後の 1 手を除く)」です。
「TSD だけ」は、TST の後に TSD を撃ってからパーフェクトクリアで終える形だけを完走と数えた値です。
「PC なら何でも」は、TST の後に TSD・TSS・T スピンなしのどれでもパーフェクトクリアで終われば完走と数えた値です。

| 砲 | 1 巡目 | 両側セットアップ(SD あり) | TSD だけ: 方策 f | TSD だけ: 方策 c | PC なら何でも: 方策 f | PC なら何でも: 方策 c |
|---|---|---|---|---|---|---|
| ツクヨミ砲 1 号 | 7 個 | 56.67% | 5.84% / 423.7 | 5.84% / 423.7 | 7.15% / 413.6 | 7.15% / 413.6 |
| ツクヨミ砲 2 号 | 6 個 + ホールド | 26.67% | 14.38% / 429.2 | 15.31% / 433.4 | 20.20% / 415.4 | 20.96% / 419.3 |
| ツクヨミ砲 3 号 | 6 個 + ホールド | 22.86% | 7.23% / 421.9 | 7.57% / 427.6 | 11.79% / 405.5 | 12.78% / 424.1 |
| ツクヨミ砲 4 号 | 6 個 + ホールド | 63.33% | 35.46% / 429.5 | 41.05% / 448.7 | 53.69% / 417.3 | 58.71% / 436.7 |
| ツクヨミ砲 5 号 | 7 個 | 76.67% | 6.07% / 418.8 | 6.07% / 418.8 | 10.04% / 415.9 | 10.04% / 415.9 |
| 迷走砲(Z ホールドの形) | 6 個 + ホールド | 90.00% | 50.33% / 436.6 | 58.09% / 442.5 | 79.51% / 422.4 | 83.69% / 428.3 |
| 迷走砲(公表の 7 個の形) | 7 個 | 91.43% | 45.74% / 434.6 | 50.16% / 438.4 | 75.72% / 422.8 | 78.26% / 427.1 |
| はちみつ砲 | 7 個 | 65.56% | 28.95% / 430.3 | 43.81% / 450.3 | 55.50% / 420.2 | 62.74% / 432.3 |

### ツクヨミ砲 1〜5 号

図の見方: 上の段がそのままの形、下の段が左右反転です。
見出しの「X>Y」は X が Y より先に来る並びで組めること、「○ / 5040 並び」はその置き方で TST まで組める 2 巡目の並びの数です。
紫の丸は T スピンの T の位置、灰色は前の巡のミノです。
各置き方の下の 4 つの率は、TST の後の盤面から 3 巡目の 7 個(全部見えている、ホールドは空)でパーフェクトクリアを取れる並びの割合です。

#### ツクヨミ砲 1 号(g_0_10858)

<img src="img/c1_routes.png" alt="ツクヨミ砲 1 号の 1 巡目と 2 巡目の置き方" width="520">

【1 巡目(7 個)】

```
..........
..........
..........
..........
.IIII.ZZ..
.SST..JZZ.
SSLTT.JOO.
LLLT.JJOO.
```

- テト譜: [1 巡目](https://fumen.zui.jp/?v115@+gzhAeBtCeR4wwBeg0BtAeR4glxwAeg0RpAeilwwAe?h0RpKeAgH)、[2 巡目](https://fumen.zui.jp/?v115@ggQ4CeilCeR4BeglRpAeAth0Q4CeRpBtg0zhAeCtwh?g0R4wwBeg0BtwhR4glxwAeg0RpwhilwwAeh0RpwhJeAgH)
- 2 巡目の置き方: 1 通り。2 巡目の並び 5040 通りのうち、それぞれの置き方で TST まで組める数: 1392。
- 両側セットアップ 56.67%、完走率 5.84%(TSD だけ・方策 f)/ 7.15%(PC なら何でも・方策 f)、完走時の平均フレーム 423.7 / 413.6。

#### ツクヨミ砲 2 号(h_42_149)

<img src="img/c2_routes.png" alt="ツクヨミ砲 2 号の 1 巡目と 2 巡目の置き方" width="900">

【1 巡目(6 個 + L をホールド)】

```
..........
..........
......ZZ..
.......ZZ.
I......OO.
I...T..OOJ
I...TT.SSJ
I...T.SSJJ
```

- テト譜: [1 巡目](https://fumen.zui.jp/?v115@vgBtIeBtAewhFeRpAewhCewwBeRpg0whCexwAeR4g0?whCewwAeR4h0JeAgH)、[2 巡目 A](https://fumen.zui.jp/?v115@bgRpEeg0BeRpAewhCeg0BeBtAewhBth0CeBtxhBtil?AeRpxhglQ4glwwBeRpg0whglR4xwAeR4g0whhlQ4wwAeR4h?0JeAgH)、[2 巡目 B](https://fumen.zui.jp/?v115@dgh0Heg0whBeRpBeBtg0whBtRpCeBtxhBtilAeRpxh?glQ4glwwBeRpg0whglR4xwAeR4g0whhlQ4wwAeR4h0JeAgH)、[2 巡目 C](https://fumen.zui.jp/?v115@lgi0whBeRpBeBtg0whBtRpCeBtxhBtilAeRpxhglQ4?glwwBeRpg0whglR4xwAeR4g0whhlQ4wwAeR4h0JeAgH)、[2 巡目 D](https://fumen.zui.jp/?v115@dgh0Heg0whQ4BeAtBeBtg0whR4BtCeBtxhQ4AtilAe?RpxhRpglwwBeRpg0whRpglxwAeR4g0whilwwAeR4h0JeAgH)、[2 巡目 E](https://fumen.zui.jp/?v115@lgzhQ4BeAtBeBthlR4BtCeBtglwhQ4AtilAeRpglwh?h0glwwBeRpg0whg0RpxwAeR4g0whg0RpwwAeR4h0JeAgH)、[2 巡目 F](https://fumen.zui.jp/?v115@lgi0whQ4BeAtBeBtg0whR4BtCeBtxhQ4AtilAeRpxh?RpglwwBeRpg0whRpglxwAeR4g0whilwwAeR4h0JeAgH)、[2 巡目 G](https://fumen.zui.jp/?v115@XgglIeglFewhRphlBeBtAewhRpR4CeBtxhR4ilAeRp?xhBtglwwBeRpg0whg0BtxwAeR4g0whi0wwAeR4h0JeAgH)、[2 巡目 H](https://fumen.zui.jp/?v115@XgglIeglFewhRphlBeBtAewhRpAtg0CeBtxhBti0Ae?RpxhAtR4wwBeRpg0whR4glxwAeR4g0whilwwAeR4h0JeAgH)、[2 巡目 I](https://fumen.zui.jp/?v115@Xgg0Ieg0FewhQ4h0AtBeBtAewhR4BtCeBtxhQ4Atil?AeRpxhRpglwwBeRpg0whRpglxwAeR4g0whilwwAeR4h0JeA?gH)、[2 巡目 J](https://fumen.zui.jp/?v115@ggR4GeR4RpBeBtjlRpCeBtglwhglzhAeRpglwhglAt?g0wwBeRpg0whBtg0xwAeR4g0whAth0wwAeR4h0JeAgH)、[2 巡目 K](https://fumen.zui.jp/?v115@ggAtQ4GeBtR4BeBthlAth0Q4CeBtglwhg0zhAeRpgl?whg0hlwwBeRpg0whRpglxwAeR4g0whRpglwwAeR4h0JeAgH)、[2 巡目 L](https://fumen.zui.jp/?v115@VgwhIewhAeQ4GewhAeR4BeBthlwhRpQ4CeBtglwhRp?ilAeRpglwhBtglwwBeRpg0whg0BtxwAeR4g0whi0wwAeR4h?0JeAgH)
- 2 巡目の置き方: 12 通り。2 巡目の並び 5040 通りのうち、それぞれの置き方で TST まで組める数: A 1680、B 1064、C 1680、D 1624、E 1008、F 2520、G 336、H 1288、I 1064、J 236、K 736、L 672。
- 両側セットアップ 26.67%、完走率 14.38%(TSD だけ・方策 f)/ 20.20%(PC なら何でも・方策 f)、完走時の平均フレーム 429.2 / 415.4。

#### ツクヨミ砲 3 号(h_29_337)

<img src="img/c3_routes.png" alt="ツクヨミ砲 3 号の 1 巡目と 2 巡目の置き方" width="520">

【1 巡目(6 個 + J をホールド)】

```
..........
..........
..........
......Z...
.....ZZSS.
...T.ZSSL.
..TTOOLLL.
...TOOIIII
```

- テト譜: [1 巡目](https://fumen.zui.jp/?v115@5gAtHeBtR4DewwAeAtR4glCexwRpilDewwRpzhJeAg?H)、[2 巡目 A](https://fumen.zui.jp/?v115@cgQ4IeR4Aeh0BeRpBtQ4Aeg0CeRpCtwhg0Aei0BtR4?whglBewwg0AtR4glwhglAexwRpilwhhlAewwRpzhJeAgH)、[2 巡目 B](https://fumen.zui.jp/?v115@kgBtCeh0BeRpBtR4g0CeRpAtR4whg0Aei0BtR4whgl?Bewwg0AtR4glwhglAexwRpilwhhlAewwRpzhJeAgH)、[2 巡目 C](https://fumen.zui.jp/?v115@lgQ4BeAth0BeRpR4Btg0CeRpAtQ4Atwhg0Aei0BtR4?whglBewwg0AtR4glwhglAexwRpilwhhlAewwRpzhJeAgH)
- 2 巡目の置き方: 3 通り。2 巡目の並び 5040 通りのうち、それぞれの置き方で TST まで組める数: A 2184、B 2184、C 2184。
- 両側セットアップ 22.86%、完走率 7.23%(TSD だけ・方策 f)/ 11.79%(PC なら何でも・方策 f)、完走時の平均フレーム 421.9 / 405.5。

#### ツクヨミ砲 4 号(g_0_11278)

<img src="img/c4_routes.png" alt="ツクヨミ砲 4 号の 1 巡目と 2 巡目の置き方" width="900">

【1 巡目(6 個 + L をホールド)】

```
..........
..........
..........
..........
..........
.ZOOS.T..J
ZZOOSSTT.J
ZIIIIST.JJ
```

- テト譜: [1 巡目](https://fumen.zui.jp/?v115@IhAtRpQ4AewwBeg0BtRpR4xwAeg0AtzhQ4wwAeh0Je?AgH)、[2 巡目 A](https://fumen.zui.jp/?v115@dgh0Heg0whAeR4AeRpBeg0whR4BtRpCewhilBtilAe?whglAtRpQ4glwwBeg0BtRpR4xwAeg0AtzhQ4wwAeh0JeAgH)、[2 巡目 B](https://fumen.zui.jp/?v115@dgRpHeRpwhBeR4AtBehlwhg0R4BtCeglwhi0AtilAe?glwhAtRpQ4glwwBeg0BtRpR4xwAeg0AtzhQ4wwAeh0JeAgH)、[2 巡目 C](https://fumen.zui.jp/?v115@YgRpHeRpEewhBeR4AtBehlwhg0R4BtCeglwhi0Atil?AeglwhAtRpQ4glwwBeg0BtRpR4xwAeg0AtzhQ4wwAeh0JeA?gH)、[2 巡目 D](https://fumen.zui.jp/?v115@dgh0Heg0whRpQ4BeAtBeg0whRpR4BtCewhilQ4Atil?AewhglAtRpQ4glwwBeg0BtRpR4xwAeg0AtzhQ4wwAeh0JeA?gH)、[2 巡目 E](https://fumen.zui.jp/?v115@igBtEewhi0BtBehlwhRpg0R4CeglwhRpR4ilAeglwh?AtRpQ4glwwBeg0BtRpR4xwAeg0AtzhQ4wwAeh0JeAgH)、[2 巡目 F](https://fumen.zui.jp/?v115@hgR4FewhR4h0AtBehlwhRpg0BtCeglwhRpg0AtilAe?glwhAtRpQ4glwwBeg0BtRpR4xwAeg0AtzhQ4wwAeh0JeAgH)、[2 巡目 G](https://fumen.zui.jp/?v115@XgQ4IeR4Fewhh0Q4AeAtBehlwhg0RpBtCeglwhg0Rp?AtilAeglwhAtRpQ4glwwBeg0BtRpR4xwAeg0AtzhQ4wwAeh?0JeAgH)、[2 巡目 H](https://fumen.zui.jp/?v115@ggRpGewhRpR4AtBehlwhg0R4BtCeglwhi0AtilAegl?whAtRpQ4glwwBeg0BtRpR4xwAeg0AtzhQ4wwAeh0JeAgH)、[2 巡目 I](https://fumen.zui.jp/?v115@VgwhIewhCeQ4EewhAeh0R4BehlwhAtg0RpQ4CeglBt?g0RpilAeglBtRpQ4glwwBeg0BtRpR4xwAeg0AtzhQ4wwAeh?0JeAgH)、[2 巡目 J](https://fumen.zui.jp/?v115@VgwhIewhAeQ4GewhAeR4RpBehlwhAtg0Q4RpCeglBt?i0ilAeglBtRpQ4glwwBeg0BtRpR4xwAeg0AtzhQ4wwAeh0J?eAgH)、[2 巡目 K](https://fumen.zui.jp/?v115@VgQ4IeR4HewhQ4Aeh0AtBehlwhRpg0BtCeglwhRpg0?AtilAeglwhAtRpQ4glwwBeg0BtRpR4xwAeg0AtzhQ4wwAeh?0JeAgH)、[2 巡目 L](https://fumen.zui.jp/?v115@VgQ4IeR4HewhQ4RpAeAtBehlwhg0RpBtCeglwhi0At?ilAeglwhAtRpQ4glwwBeg0BtRpR4xwAeg0AtzhQ4wwAeh0J?eAgH)
- 2 巡目の置き方: 12 通り。2 巡目の並び 5040 通りのうち、それぞれの置き方で TST まで組める数: A 2258、B 3528、C 1904、D 3360、E 1232、F 2436、G 2296、H 1624、I 2320、J 2184、K 2048、L 2184。
- 両側セットアップ 63.33%、完走率 35.46%(TSD だけ・方策 f)/ 53.69%(PC なら何でも・方策 f)、完走時の平均フレーム 429.5 / 417.3。

#### ツクヨミ砲 5 号(g_0_13863)

<img src="img/c5_routes.png" alt="ツクヨミ砲 5 号の 1 巡目と 2 巡目の置き方" width="520">

【1 巡目(7 個)】

```
..........
..........
..........
........Z.
I..JJJ.ZZ.
I...TJ.ZSS
I..TTOOSSL
I...TOOLLL
```

- テト譜: [1 巡目](https://fumen.zui.jp/?v115@7gAtAewhBei0AeBtAewhCewwg0AeAtR4whBexwRpR4?glwhCewwRpilJeAgH)、[2 巡目](https://fumen.zui.jp/?v115@ggRpCeAtBewhQ4RpBeBtBewhR4CeAth0AtxhQ4Aej0?BtxhglBewwh0AtR4whglAexwRpR4glwhhlAewwRpilJeAgH)
- 2 巡目の置き方: 1 通り。2 巡目の並び 5040 通りのうち、それぞれの置き方で TST まで組める数: 1064。
- 両側セットアップ 76.67%、完走率 6.07%(TSD だけ・方策 f)/ 10.04%(PC なら何でも・方策 f)、完走時の平均フレーム 418.8 / 415.9。


### 追加の候補(名前は未定)

ふるいの段で、合流先の盤面の情報が手元に無いために本評価から漏れていた 383 砲を、あとから測りました。
その中から 1 つ、TSD だけの数え方で基準 3 つより速い砲が見つかりました(g_0_9466)。
これは、**はちみつ砲の 2 巡目の盤面(A1)に、はちみつ砲とは別の 1 巡目(6 個 + L をホールド)から入る形**です。

<img src="img/candidate_g_0_9466.png" alt="追加の候補 g_0_9466 とはちみつ砲" width="820">

上の段が候補(1 巡目 → 2 巡目 → TST の後 → 3 巡目の例)、下の段がはちみつ砲です。
灰色は 1 巡目のマスです。

【1 巡目(6 個 + L をホールド)】

```
..........
..........
.......I..
.......I.Z
.......IZZ
....T..IZJ
..OOTT.SSJ
..OOT.SSJJ
```

- テト譜(1 ページ目 = 1 巡目、2 = TST の前、3 = TST の後、4 以降 = 3 巡目の完走の一例): [fumen.zui.jp](https://fumen.zui.jp/?v115@wgwhIewhAeAtGewhBtDewwBewhAtg0BeRpxwAeR4g0?BeRpwwAeR4h0JeAgWyAxX3JBEIfRA1Dq9BFooRBMYHDBwFh?RA1dE6BCYHDBQpHSA1dc9BCYHDBwExRAylAAAlgilAtBeRp?BeglAeBtwhQ4RpDeAtAewhR4ilDewhg0Q4glFewhg0Heh0R?eAAPcAyX3JBEIfRA1Dq9BFooRBUNuSA1AJEBEoAVBlgiWAP?BexSBegWQaBPQawDxSCeQaBPQaxDiWglwhgWAeQagHAPwhQ?LAeglBegWAewhBeRLAegHwSgWTeAAPJAUNuSA1AWSBjAAAA?1gAtHeBtHeAtleAAPhAzX3JBEIfRA1Dq9BFoo2AxXPNBS+E?SA1Dq9BFoo2A6AAAAVhywHewwNeAAPnAzX3JBEIfRA1Dq9B?Foo2AyXPNBS+ESA1Dq9BFoo2AUoo2AUNSBAVhRpHeRpNeAA?PhAzX3JBEIfRA1Dq9BFoo2AzXPNBS+ESA1Dq9BFoo2AvAAA?AKhilGeglZeAAPhAzX3JBEIfRA1Dq9BFoo2A0XPNBS+ESA1?Dq9BFoo2AsAAAANhzhdeAAPhAzX3JBEIfRA1Dq9BFoo2A1X?PNBS+ESA1Dq9BFoo2ApAAAAHhh0Heg0Ieg0SeAAPmAzX3JB?EIfRA1Dq9BFoo2A2XPNBS+ESA1Dq9BFoo2AKoo2AQ1AAA)、[fumen for mobile](https://knewjade.github.io/fumen-for-mobile/#?d=v115@wgwhIewhAeAtGewhBtDewwBewhAtg0BeRpxwAeR4g0?BeRpwwAeR4h0JeAgWyAxX3JBEIfRA1Dq9BFooRBMYHDBwFh?RA1dE6BCYHDBQpHSA1dc9BCYHDBwExRAylAAAlgilAtBeRp?BeglAeBtwhQ4RpDeAtAewhR4ilDewhg0Q4glFewhg0Heh0R?eAAPcAyX3JBEIfRA1Dq9BFooRBUNuSA1AJEBEoAVBlgiWAP?BexSBegWQaBPQawDxSCeQaBPQaxDiWglwhgWAeQagHAPwhQ?LAeglBegWAewhBeRLAegHwSgWTeAAPJAUNuSA1AWSBjAAAA?1gAtHeBtHeAtleAAPhAzX3JBEIfRA1Dq9BFoo2AxXPNBS+E?SA1Dq9BFoo2A6AAAAVhywHewwNeAAPnAzX3JBEIfRA1Dq9B?Foo2AyXPNBS+ESA1Dq9BFoo2AUoo2AUNSBAVhRpHeRpNeAA?PhAzX3JBEIfRA1Dq9BFoo2AzXPNBS+ESA1Dq9BFoo2AvAAA?AKhilGeglZeAAPhAzX3JBEIfRA1Dq9BFoo2A0XPNBS+ESA1?Dq9BFoo2AsAAAANhzhdeAAPhAzX3JBEIfRA1Dq9BFoo2A1X?PNBS+ESA1Dq9BFoo2ApAAAAHhh0Heg0Ieg0SeAAPmAzX3JB?EIfRA1Dq9BFoo2A2XPNBS+ESA1Dq9BFoo2AKoo2AQ1AAA)

| | TSD だけ・方策 f | PC なら何でも・方策 f |
|---|---|---|
| 完走率 / 平均フレーム | 5.80% / 423.4 | 8.15% / 415.3 |
| 迷走 Z との差(標本 1 / 標本 2) | −4.0±1.0 / −4.7±1.0 | +1.9±1.0 / +3.2±1.0 |
| 迷走 7 との差 | −3.9±1.0 / −4.1±1.0 | +2.2±1.0 / +1.7±1.0 |
| はちみつとの差 | −8.8±1.6 / −7.9±1.5 | −3.4±1.5 / −2.7±1.4 |
| 判定 | **速い(両標本)** | 速いと言えない |

両側セットアップ率は 50.00% です。

## 速さの証明

中身は、全数の期待値計算と、同じ並びどうしの差の統計的な比較です。

差は「同じミノの並びで両方が完走したときの、フレームの差の平均 ± 標準誤差」です(方策 f、負なら速い)。
標本 1 と標本 2 は、別の乱数で作った 20,160 並びずつです。
判定は、標本ごとに「3 つの基準との差のうち一番悪いもの + 標準誤差の 2 倍 < 0」を見て、両方の標本で通れば「速い(両標本)」としました。

### TSD だけを完走と数えた場合

| 砲 | 迷走 Z との差(標本 1 / 標本 2) | 迷走 7 との差(標本 1 / 標本 2) | はちみつ との差(標本 1 / 標本 2) | 判定 |
|---|---|---|---|---|
| ツクヨミ砲 1 号 | −6.8±1.0 / −7.9±1.0 | −5.5±1.0 / −6.6±1.0 | −9.4±1.7 / −8.1±1.7 | **速い(両標本)** |
| ツクヨミ砲 2 号 | −3.2±0.8 / −5.4±0.8 | −2.4±0.8 / −4.1±0.8 | −2.8±1.1 / −4.7±1.0 | **速い(両標本)** |
| ツクヨミ砲 3 号 | −4.1±1.0 / −4.2±1.0 | −2.1±1.0 / −2.3±1.1 | −2.6±1.1 / −4.0±1.2 | 片方の標本だけ |
| ツクヨミ砲 4 号 | −4.0±0.5 / −4.7±0.6 | −3.6±0.6 / −4.0±0.6 | +1.5±0.6 / −0.8±0.6 | 速いと言えない |
| ツクヨミ砲 5 号 | −2.8±0.9 / −4.6±0.9 | −1.6±0.9 / −2.6±0.9 | −13.7±1.6 / −11.1±1.7 | 片方の標本だけ |

### PC なら何でもを完走と数えた場合

| 砲 | 迷走 Z との差(標本 1 / 標本 2) | 迷走 7 との差(標本 1 / 標本 2) | はちみつ との差(標本 1 / 標本 2) | 判定 |
|---|---|---|---|---|
| ツクヨミ砲 1 号 | −2.6±1.1 / −3.2±1.0 | −1.5±1.1 / −2.4±1.0 | −6.2±1.6 / −6.3±1.6 | 片方の標本だけ |
| ツクヨミ砲 2 号 | −3.2±0.7 / −4.3±0.7 | −4.2±0.7 / −5.1±0.7 | −7.4±0.8 / −7.6±0.8 | **速い(両標本)** |
| ツクヨミ砲 3 号 | −8.9±0.7 / −8.4±0.8 | −8.7±0.8 / −8.3±0.8 | −12.5±0.8 / −10.6±0.9 | **速い(両標本)** |
| ツクヨミ砲 4 号 | −3.0±0.4 / −3.8±0.4 | −4.1±0.5 / −4.9±0.5 | −3.7±0.5 / −4.2±0.5 | **速い(両標本)** |
| ツクヨミ砲 5 号 | +8.6±0.8 / +8.9±0.8 | +9.0±0.8 / +8.8±0.8 | −7.7±1.1 / −7.2±1.2 | 速いと言えない |

### 言えること

- TSD だけの数え方では 1 号・2 号(と追加の候補 g_0_9466)が、PC なら何でもの数え方では 2 号・3 号・4 号が、同じ並びで比べて基準 3 つすべてより少ないフレームで完走します(両方の標本で)。
- 速さの内訳は砲によって違います。1 号は TST の前のソフトドロップが少なく(平均 2.1 段、迷走砲は 5.9 段)、消去の演出も少ないです。3 号は TST の前の横移動・回転が少ないです。

### 言えないこと

- **完走率は迷走砲より低い**です(1〜5 号は 5.84〜35.46%、TSD だけ・方策 f。迷走砲は 45.74〜50.33%)。外れたときは別の形に逃げる前提です。
- 完走時の平均フレームは「完走できた並びだけ」の平均です。砲どうしで完走する並びが違うので、平均どうしの比較は速さの証明になりません。そのため、同じ並びどうしの差で判定しています。
- 5 号は、PC なら何でもの数え方では迷走砲に負けます(約 +9f)。
- 1 号の 2 巡目を自由にした列挙(手順 7)では、完走率は 5.84% → 10.25%(TSD だけ)、7.15% → 24.24%(PC なら何でも)に上がりますが、増えた完走は遅く、基準より速いとは言えなくなります。
- フレームは上の表のモデルで数えた値です。実機ですべての並びを測ったものではありません。
- 実機での試し打ち(月詠に組み込んで打たせること)は未実施です。
- PC なら何でもの判定は、TSD だけの数え方で選んだ候補にしかかけていません。16,773 砲すべてを PC なら何でもで測り直したわけではありません。
- 主張は探した範囲の中でのものです。範囲は、TST を先に撃つ 4 つの骨格、20 ミノ 8 ライン、T は 2 個、1 巡目の両側セットアップ率 5% 以上、並びだけの判定で 5% 以上です。

## 検算

### 公表値との一致

基準の 2 つの砲で、公表されているセットアップ率と 3 巡目のパーフェクトクリア率を同じ道具で測り、一致することを確かめました。

| 項目 | 公表 | この道具 |
|---|---|---|
| はちみつ砲 1 巡目(片側 / 左右反転あり、SD あり) | 50.00 / 65.56 | 50.00 / 65.56 |
| はちみつ砲 1 巡目(片側 / 左右反転あり、T スピン以外 SD なし) | 35.56 / 55.40 | 35.56 / 55.40 |
| 迷走砲 1 巡目(片側 / 左右反転あり、SD あり) | 75.00 / 90.00 | 75.00 / 90.00 |
| はちみつ砲 3 巡目 A: パフェ率 / TSD パフェ率 / BtB 継続 TSD パフェ率 | 96.87 / 68.89 / 61.11 | 96.87 / 68.89 / 61.11 |
| はちみつ砲 3 巡目 B: パフェ率 / TSD パフェ率 | 70.63 / 18.10 | 70.63 / 18.10 |
| 迷走砲 3 巡目 A / B / C / D: パフェ率 | 97.94 / 85.28 / 53.41 / 84.25 | 同じ |
| 迷走砲 3 巡目 A / B / C / D: TSD パフェ率 | 70.63 / 31.98 / 19.05 / 56.35 | 同じ |

一致しなかったのは、はちみつ砲 3 巡目 A の TSS パフェ率だけです(公表 42.86%、この道具 33.81%)。
T スピンミニの扱いの違いではないかと考えていますが、理由は未確認です。

### 再発見

- 71,334 砲の中に、迷走砲(Z ホールドの形)とはちみつ砲の 1 巡目がそのまま入っていました。
- 1 号の 2 巡目を自由にした列挙(手順 7)は、1 号の元の 2 巡目の置き方を、同じ 3 巡目の率(37.30%)で見つけ直しました。

### 手で数えた例

はちみつ砲の片側で、並び IOTSJZL / SJZOILT / TSLZJIO / OISZJLT のときを 1 手ずつ数えました。

- I を横に置く: 9 + 5(横 3 マス = 2 × 3 − 1)= 14
- O を左端に置く: 9 + 7 = 16
- TST: 9 + 29(横 1、ソフトドロップ 13 段 = 26、回転 1)+ 40(3 ライン)= 78
- TSD: 9 + 34 + 2(ホールド)+ 40(2 ライン)= 85

20 手の和は 392f で、道具の出力と一致しました。

### テト譜

各砲のテト譜は、自作の符号化で作りました。
公開されている v115 のテト譜 13 本を自作の復号で読み、同じ盤面を自作の符号化に通すと、盤面の部分が元の文字列と同じになることを確かめています。

## さいごに

### 残っていること

- 2 巡目を自由にした列挙(手順 7)を、1 号以外の砲にもかけること。4 号は実行中です。
- 外れたとき(完走できない並び)の具体的な逃げ方。今は未計測です。
- 月詠への組み込みと、実機での試し打ち。

### データ

- `data/cannons.txt`: 各砲の 1 巡目と 2 巡目の置き方(盤面の文字列とテト譜)
- `data/compare.csv`: 比較表の元の数字
- `data/paired_diff.csv`: 同じ並びどうしの差(砲・基準・標本ごと)
- `data/cannons.json`: 各砲の 1 巡目・2 巡目の盤面(左右反転とテト譜つき、機械で比べられる形)
- `candidate6.html`: 追加の候補 g_0_9466 のまとめ
- `docs/index.html`: すべての置き方・3 巡目の例・流れ図をまとめたページ

探索のソースコードは、今は公開していません。

### 参考

- [テトリステンプレ集@ウィキ風](https://tetristemplate.info/)(迷走砲・はちみつ砲の形と公表値)
- [Hard Drop Wiki](https://harddrop.com/wiki/)(SRS・用語)
- [テト譜(fumen)](https://fumen.zui.jp/)(盤面の共有)

迷走砲・はちみつ砲の考案者と、テンプレ集をまとめている方々に感謝します。
比べる相手になる良い開幕と、検算に使える公表値があったので、この探索ができました。

---

図・数値・文章は、出典を示せば自由に使ってかまいません。
