# DP
## 参考資料
- [動的計画法 (DP) の基礎と使い方](https://qiita.com/drken/items/dc53c683d6de8aeacf5a)
- [DPテーブルのすすめ](https://qiita.com/drken/items/ace3142967c4f01d42e9)
- [競プロ典型90問の解説ページ DP](https://github.com/E869120/kyopro_educational_90/blob/main/editorial/001-010/006.md)
- [DP (Dynamic Programming) の入門と、そのパターン集](https://qiita.com/drken/items/a5e6fe22863b7992efdb)
- [典型的な DP (動的計画法) のパターンを整理 Part 1 ～ ナップサック DP 編 ～](https://qiita.com/drken/items/a5e6fe22863b7992efdb)
- [区間 DP を勉強してみた - Kutimoti の競プロメモ](http://kutimoti.hatenablog.com/entry/2018/03/10/220819)
-　[ビット演算 (bit 演算) の使い方を総特集！ 〜 マスクビットから bit DP まで 〜　の　11 章](https://qiita.com/drken/items/7c6ff2aa4d8fce1c9361#11-bit-dp)
- [競技プログラミングにおける最長部分増加列問題まとめ](https://blog.hamayanhamayan.com/entry/2017/04/26/151849)

<br><br>

## 1次元DP
### 要点
ナップザックでのDPは２次元配列が普通だが、それを１次元でやることができる
時間計算量は変わらないが空間計算量がO(M)になりお得

[典型ナップサックを1次元配列で解く。](https://yebityon.hatenablog.com/entry/2017/03/31/004501)


### 例題
- [ ] [技術室奥プログラミングコンテスト#2 B](https://atcoder.jp/contests/tkppc2/tasks/tkppc2016_b)

## ナップザック問題（2次元DP）
### 要点
選ぶ場合の式と選ばない場合の式を理解する。２変数をどう配置するかも肝。

### 例題
- [x] [ALDS_10_A - フィボナッチ数](http://judge.u-aizu.ac.jp/onlinejudge/description.jsp?id=ALDS1_10_A&lang=ja)　超基本。「DP とは何か」を感じることができます。
- [x] [DPL_1_B - 0,1ナップザック問題](http://judge.u-aizu.ac.jp/onlinejudge/description.jsp?id=DPL_1_B&lang=ja)　基本問題です。
- [x] [DPL_1_C - ナップザック問題](http://judge.u-aizu.ac.jp/onlinejudge/description.jsp?id=DPL_1_C&lang=ja)　基本問題です。
- [x] [DPL_1_A - コイン問題](http://judge.u-aizu.ac.jp/onlinejudge/description.jsp?id=DPL_1_A&lang=ja)　基本問題です。
- [x] [AtCoder Beginner Contest 303 D - Shift vs. CapsLock](https://atcoder.jp/contests/abc303/tasks/abc303_d)
- [ ] [JOI 2011 予選 4 - 1 年生](https://atcoder.jp/contests/joi2011yo/tasks/joi2011yo_d)
- [ ] [JOI 2012 予選 4 - パスタ](https://atcoder.jp/contests/joi2012yo/tasks/joi2012yo_d)
- [ ] [JOI 2013 予選 4 - 暑い日々](https://atcoder.jp/contests/joi2013yo/tasks/joi2013yo_d)
- [ ] [JOI 2015 予選 4 - シルクロード](https://atcoder.jp/contests/joi2015yo/tasks/joi2015yo_d)
- [ ] [パ研杯2019 D - パ研軍旗](https://atcoder.jp/contests/pakencamp-2019-day3/tasks/pakencamp_2019_day3_d)
- [ ] [AOJ 1167 - ポロック予想](http://judge.u-aizu.ac.jp/onlinejudge/description.jsp?id=1167&lang=jp)
- [ ] [AOJ 2199 - 差分パルス符号変調](http://judge.u-aizu.ac.jp/onlinejudge/description.jsp?id=2199&lang=jp)

## 最長共通部分列（LCS）
### 要点
それまでに何回同じ文字列が出現したかをDPで保持して足していく。
最終的に dp[s.len()-1][t.len()-1]が答え

### 例題
- [x] [ALDS_10_C - 最長共通部分列](http://judge.u-aizu.ac.jp/onlinejudge/description.jsp?id=ALDS1_10_C&lang=ja)　基本問題です。

## 最長増加部分列（LIS）
### 要点
単調増加である区間の最長長さを求める問題<br>
[参考](https://blog.hamayanhamayan.com/entry/2017/04/26/151849)

### 例題
- [x] [AtCoder Beginner Contest 006 D - トランプ挿入ソート](https://atcoder.jp/contests/abc006/tasks/abc006_4)
- [x] [AtCoder Beginner Contest 038 D - プレゼント](https://atcoder.jp/contests/abc038/tasks/abc038_d)
- [x] [AtCoder Grand Contest 024 B - Backfront](https://atcoder.jp/contests/agc024/tasks/agc024_b)
- [x] [AtCoder Beginner Contest 134 E - Sequence Decomposing](https://atcoder.jp/contests/abc0134/tasks/abc134_e)


## 区間DP
### 要点
test
### 例題
- [ ] test

## 期待値DP
### 要点
test
### 例題
- [ ] test

## 確率DP
### 要点
test
### 例題
- [ ] test

## bitDP
### 要点
test
### 例題
- [ ] test

## 桁DP
### 要点
上の桁から順に処理した結果を DP で保持して解く

### 例題
- [x] [AtCoder Beginner Contest 135 D - Digits Parade](https://atcoder.jp/contests/abc135/tasks/abc135_d)
- [ ] [AtCoder Beginner Contest 077 D - Small Multiple](https://atcoder.jp/contests/abc077/tasks/arc084_b)
　  
  
  
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>