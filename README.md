# 副業ジャンル診断アプリ MVP

5つの質問に答えるだけで、向いていそうな副業ジャンルを診断するWebアプリ。HAKONIWA LAB([[subsidy-checker]]と同じアーキテクチャ)の2本目のツール。ビルドツール不要のVanilla HTML/CSS/JS。

## ローカルでの動作確認

```
cd sidejob-checker
python -m http.server 8000
```

ブラウザで `http://localhost:8000/` を開く。`index.html` を直接ダブルクリックしても動作する(`js/data.js` にデータを埋め込み済みのため `fetch` は使っていない)。

## ファイル構成

```
sidejob-checker/
├─ index.html          … 診断フォーム+結果表示のSPA本体
├─ css/style.css        … subsidy-checkerと同じCSS変数デザインシステム
├─ js/
│   ├─ data.js           … GENRES配列(data/genres.jsonのコピー、グローバル変数として埋め込み)
│   ├─ match.js           … タグベースのスコアリングによるマッチングエンジン(純粋関数、DOM非依存)
│   ├─ quiz.js            … 質問フロー・状態管理・DOM描画
│   └─ render.js          … 結果カードのDOM生成
└─ data/genres.json     … データの原本(人間が編集する場所)
```

## データの更新手順

1. `data/genres.json` を編集する。
2. 編集後、`js/data.js` を更新する:
   ```
   printf 'const GENRES = ' > js/data.js
   cat data/genres.json >> js/data.js
   printf ';\n' >> js/data.js
   ```
3. `node --check js/data.js` で構文チェック。

### tagsフィールドの語彙

- `skill`: `writing` / `design` / `data` / `communication` / `physical` / `none`
- `purpose`: `quick_cash` / `skill_up` / `hobby` / `independence`
- `time_commitment`: `under_30min` / `1_2h` / `3h_plus` / `weekend_only`
- `requires_budget`: 初期費用(仕入れ資金・材料費等)が実質必須なジャンルは `true`(`budget=none`回答時にハード除外される)
- `social_preference`: `people_person` / `solo_worker` / `either`

### priorityの向き

`data/genres.json`の`priority`は**1が最重要・数字が大きいほど重要度が低い**(1=Webライティング/プログラミング等の推したいジャンル、4=ポイ活)。`js/match.js`はスコア同点時に`priority`の小さい順で並べる。**2026-09-28にこのタイブレークの向きが逆(大きい数字が先)になっていた不具合を修正した**。同点だとポイ活がWebライティングより上に出ていたため。subsidy-checker/career-checker/insurance-checkerも同じ向き。

`links_to_subsidy_checker: true` を付けたジャンルは、回答の`purpose`が`skill_up`のとき、結果カードに[[subsidy-checker]](給付金・補助金診断アプリ)への相対リンク(`../subsidy-checker/`)が表示される。この相対パスは、両アプリがGitHub Pages上で兄弟リポジトリ(`hakoniwa-lab.github.io/subsidy-checker/` と `hakoniwa-lab.github.io/sidejob-checker/`)として公開されている前提で機能する。ローカルの別ポートサーバーでは正しく動作しないので、クロスリンクの実地確認はデプロイ後に行うこと。

2026-07-31、回答の`purpose`が`independence`のときは[[career-checker]](転職エージェント診断アプリ)への相対リンク(`../career-checker/`)も表示するようにした(`js/render.js`の`buildCrossLinkBanner`)。subsidy-checker/career-checker側にも同様の相互リンクを実装済みで、3アプリ間で双方向にたどれる。

収入目安・必要スキル等のデータは一般的な相場観として記述しており、公的制度のような一次情報検証は行っていない。断定的な数字ではなく幅を持たせた表現にしている。

## マネタイズ導線

各ジャンルの `related_offers` フィールド(`{label, url, type}`形式のオブジェクト配列)に追加すると、結果カードに「PR」バッジ付きボタンが自動表示される(`js/render.js`の`buildOfferLinks`)。2026-07-29に、`platforms`にクラウドワークス/ランサーズ/ココナラのいずれかを含むジャンル(10件)にA8.net「クラウディア」、`web-development`に「IT求人ナビ フリーランス」を実装(いずれもsubsidy-checkerで承認済みのA8.net案件を流用)。リンクは`rel="noopener sponsored"`付与、フッターにもプロモーション表記あり(景品表示法のステマ規制対応)。他のジャンル(せどり・すきま時間系・物販等)向けの案件は未選定。

2026-07-31、A8.net「クラウドワークス テック」(フリーランスエンジニア向け案件紹介、`a8mat=4B8BWV+6BFV4I+2OM2+ZQFQA`)を実装。`web-development`の`related_offers`に追加した他、対象を広げるため新規ジャンル`it-engineer`(ITエンジニア(システム開発・インフラ))を追加し、そちらにも同オファーを実装。18件→19件。

2026-09-20、`housekeeping` を「家事代行・料理代行」に広げ、タスカジ(家事代行スタッフ募集・料理代行の仕事)のリンクを追加。
A8は提携申請中(審査中: s00000019448001・s00000019448003、どちらもオンライン面談10,000円)なので、承認までは
`type: "official"`(広告ではない公式ページへのリンク。PR表記と sponsored を付けない)にしている。承認されたら A8 のリンクに替えて `type` を `affiliate` に戻す。

## デプロイ

`sidejob-checker/` フォルダをそのまま `hakoniwa-lab` アカウント配下の新規リポジトリ(`hakoniwa-lab/sidejob-checker`)にpushし、GitHub Pages(ブランチ`main`・ルート)を有効化する。git commitのauthor設定は、このリポジトリのローカル`git config`で`hakoniwa-lab <309971408+hakoniwa-lab@users.noreply.github.com>`に設定すること(globalのペルソナ設定を変更しない)。

## 2026-10-21 広告のあるページの冒頭の PR 表記

A8 の案件ページに「広告とわかる表示をファーストビュー等にわかりやすく(無いと提携解除の可能性)」とあるので、広告(A8・アクセストレード・バリューコマース)のあるページの見出しの直下に `<p class="pr-note">…プロモーション(広告)が含まれます。</p>` を出した(CSS は css/style.css の `.pr-note`。`.app-header` の直後は中央寄せ)。各リンクの「PR」バッジとフッターの注記はそのまま。**新しく広告を入れるページにも同じ1行を入れる。**

- index.html(診断結果の広告は js)
- guide/kaigyo-todoke-teishutsu/・guide/mailmag-jusho-virtual-office/(手書き)

## 2026-11-12 ジャンル追加: 統計調査員(国勢調査・家計調査など) 19件→20件
- ネタ帳の採用候補 #5「国勢調査員など公的な単発の仕事」。中身は総務省「統計調査員の仕事などについて」「統計調査員の募集などについて」(2026-11-12確認)だけで書いた: 調査ごとに任命される非常勤の公務員、営利事業の従事制限なし、報酬は法律・条例による、都道府県・市区町村の統計担当に登録
- 報酬の金額は公式の現行の数字が見つからなかったので書いていない。広告は無く、`type: "official"` で総務省のページへ
- `category` は既存の「実務・接客系」(10カテゴリのまま)。index.html の「19ジャンル」を20に

## 2026-12-15 メルマガの住所表示とバーチャルオフィスの記事を小さく直した
- きっかけ: 検索の表示が公開から計23回、10月上旬から0回(登録は済み)。タイトルに「バーチャルオフィス」が無く、サジェストに「メルマガ 住所 載せたくない」があった
- タイトルと見出しを「メルマガに自宅の住所を載せたくない。バーチャルオフィスを借りた手順と費用」に変更(URLは同じ)。index.html と開業届の記事のリンク文字もそろえた
- 追記: 合わない人(情報商材販売は申込み不可・途中解約不可・神保町店は会議室なし・転送は週1回)、転送費の平均491円。どれも公式のFAQとブログで2026-12-15に確認。**広告主ニュース(11/28)は489円だが、公式ページの現在の値は491円**なのでそちらを使った
- 割引制度は「2年目の更新の半年前まで」の申込みが条件。「翌年の更新前に見るつもり」と書いていた所を直した
- 約3か月(9/4〜12/15)で届いた郵便0通・転送費0円を追記(12/15に本人に確認)。DM廃棄を選んでいて、廃棄分は通知されないので数に入らないことも書いた。次に足すなら1年たった2027年9月の更新のとき
- 効果は Search Console で、このページの表示回数が0から動くかを見る
