# 調査知見

- Dependabot の version update は毎月28日00:00、月末一括 merge は同日18:00（いずれも `Asia/Tokyo`）を共通運用とする。GitHub Actions の標準 cron では月末日を一式で表せないため、全月に存在する28日を月末処理日として固定する。
- workflowファイルを変更するDependabot PRは、GitHub Appの `workflows` 権限不足でマージを拒否されることがある。CI失敗とは区別し、headのCIと差分を確認後、workflow権限を持つ認証でマージする（[実例](verification.md#2026-10-15-dependabot-pr-6-の統合)）。
- `.github/workflows/dependabot-pr.yml` は共通workflowを固定SHAで呼ぶ。共通workflow内のAction更新後は呼出し先SHAも進め、更新済み実装を実際に参照していることを確認する。
- ルート `AGENTS.md` は他リポジトリも参照する共通指示の正本。固有知見を混ぜず、SVG・Three.js/Blenderの指示は各サブディレクトリに置く。

## 実サイト検証と UI デザイン方針の根拠

- 判明事項: 2026-11-10 のユーザー指示は、実サイトの追加試行に対する都度承認を不要にしつつ、無限試行を禁じるもの。数値の指定はないため、共通指針の既定値を追加2回（初回込み3回）とした。依頼・既存許可の範囲で適用し、tool や session の変更で上限を回避しない。更新時は `verification.md` の判断例で停止条件を再確認する。
- 判明事項: 2026-11-10 に [SAP Fundamental Styles の公式 README](https://github.com/SAP/fundamental-styles#readme) の Theming と SLA を確認した。framework 非依存の CSS 部品、CSS Custom Properties によるテーマ、部品ごとに閉じたスタイル、semantic HTML・ARIA・色のコントラストを重視している。
- 成立条件・範囲: 今回はこの考え方を共通 UI 指針へ採用した。ライブラリや特定 version の採用判断ではなく、実際の UI の準拠・操作性を検証した結果でもない。利用先ではユーザーの参照・既存設計と照合し、実装に必要な公式の部品・テーマ仕様を改めて確認する。

## アンチAIスロップのデザイン哲学の調査

- 判明事項: 2026-11-18 に、アンチAIスロップまたは汎用的な AI 製 UI の回避を本文で掲げる、異なる25リポジトリの一次資料を確認した。GitHub の検索で候補を集め、README と必要な設計指示を取得し、下表の資料を固定コミットで読み直した。検索結果の要約だけでは採用していない。
- 成立条件・範囲: 視覚・内容・操作の設計原則を比較した調査であり、25種類の独立した哲学や有効性の実験結果を示すものではない。GitHub API 上は全25件が fork=false だったが、README 等が上流の参照・統合を明記する資料もある。人気、採点、著者の性能・信頼・転換率に関する主張を実証済みの事実とは扱わない。
- 統合先: [共通 AGENTS.md の UI・多言語・レスポンシブ](AGENTS.md#ui多言語レスポンシブ)。調査記録はこの文書に置き、指示本文には利用先で実行できる原則だけを残す。文章・コード・テンプレートの転載、調査対象のスキルや検出器のインストール・実行は行っていない。

### 一次資料25件と統合判断

リンクは確認したコミットとファイル内の該当箇所を指す。「確認した考え方」は各資料の要約、「統合判断」はこのリポジトリでの採否であり、全資料に共通する意見という意味ではない。

| No. | 一次資料 | 確認した考え方 | 統合判断 |
| --- | --- | --- | --- |
| 01 | [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop/blob/57b92d497a67c226b060b71c6f263c8631f37da4/README.md#L30) | フィルターと設計方向を分け、目的のない手法の反復を排し、方向は製品側で決める。 | 目的と理由の明示を採用。専用 DESIGN.md の一律必須化や作業開始時の毎回の質問は採用しない。 |
| 02 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable/blob/d41d9860b0094dcb68030657da63461212835aaa/README.md#L23) | 製品の文脈と既存の視覚体系を記録し、批評・監査・仕上げを分けて反復する。 | 対象を絞った描画・批評・修正を採用。検出器の無警告を完成条件にしない。 |
| 03 | [Nutlope/hallmark](https://github.com/Nutlope/hallmark/blob/04977e15f3dfd6ee4b74c887dac3eb52665d6c92/README.md#L13) | ページの仕事から主要行動を配置し、事実・アクセシビリティを必須条件、定型回避を理由付きの判断とする。 | 品質の必須条件と表現の選択を区別する。テーマの抽選、枚数・画面幅・レビュー人数の固定は採用しない。 |
| 04 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill/blob/f6b76575f949707b4e3c37cd86cb44b0b98643e8/skills/taste-skill/SKILL.md#L22) | 業種・ページ種別に合わせ、実際の商品・写真・製品 UI と機能する操作を見せ、ブラウザの gate で確認する。 | 製品に具体的な根拠と動作を採用。写真枚数、画面ごとの節数、演出数や特定サイトの様式は固定しない。 |
| 05 | [jalaalrd/anti-ai-slop-design](https://github.com/jalaalrd/anti-ai-slop-design/blob/c1735050bbd1fce9c6c5ff5a99d3e5c4b34b1adc/skills/anti-ai-slop-design/SKILL.md#L37) | 流行の反対側も定型になり得る。製品から方針を決め、既存機能を残し、極端なデータと描画で確認する。 | 別の定型への置換防止、機能保持、極端な内容の確認を採用。レビュー回数は固定しない。実サイトの再試行は共通規律に従う。 |
| 06 | [samber/cc-skills](https://github.com/samber/cc-skills/blob/50a33836b20f690c668af557bd9ef9d07a8c7ef2/skills/frontend-design-deslop/SKILL.md#L20) | 制約の欠落と用途を知る前の造形を問題とし、戦略から文字・色・トークン・実装・監査へ進める。 | 目的からの設計を採用。固定の禁止表ではなく、定型へ収束する原因を扱う。 |
| 07 | [hu553in/skills](https://github.com/hu553in/skills/blob/11502b566e9e964e01d1659099fb55b37c07ca87/anti-slop-design/SKILL.md#L13) | 製品・内容・利用者に固有の設計と変更範囲を重視し、業務画面の慣れた操作や反復構造を認める。 | 小修正の全面改装防止、業務 UI と紹介ページの区別、指定参照の優先を採用。 |
| 08 | [samigiman/anti-slop-skills](https://github.com/samigiman/anti-slop-skills/blob/e0913b7e784f95eb7de3c5f4c5c3e31eb3b424b4/skills/anti-slop-design/SKILL.md#L12) | 利用者・主要操作・参照・実データ・既存技術を確認し、製品種別に配置を変え、実ブラウザで確認する。 | 内容先行と用途に応じた構成を採用。角丸・寸法・書体数などの数値や絵文字の全面禁止は移植しない。 |
| 09 | [prangishviliAbe/agent-skills](https://github.com/prangishviliAbe/agent-skills/blob/72580c2903bd8e9c769a398cb3c12c00353cc91d/anti-ai-slop-design/SKILL.md#L26) | 構造・表現・内容の三層を扱い、製品から決めることと細部を仕上げることを分け、承認済みブランドを保つ。 | 三層の見直しと二次的な定型への注意を採用。新しさ自体を品質基準にしない。 |
| 10 | [Dekuran/anti-slop-design](https://github.com/Dekuran/anti-slop-design/blob/6d6e348e600f38699caf74163193192a76172295/README.md#L5) | 代替候補のメニューも均一化を招いたという著者の比較報告から、名前の hash による配色・書体生成を提案する。 | 禁止リストの代替も定型になるという注意を採用。hash、禁止色域、質感の必須化は製品根拠がないため不採用。 |
| 11 | [oloflun/anti-slop-design](https://github.com/oloflun/anti-slop-design/blob/fd1cfcdbfa698eefb377c5269d6270c69264e9ae/README.md#L1) | 重複する設計スキルの選択・適用順を整理するルーターで、既存設計と参照からの制作を分ける。 | 変更の種類と適用範囲の確認に反映。Impeccable・taste-skill 等を組み合わせた資料で、独立した合意とは数えない。 |
| 12 | [h3nryprod01/design-taste](https://github.com/h3nryprod01/design-taste/blob/3218793173ba67d88840296a45b0aec189d0a224/README.md#L5) | Impeccable、taste-skill、Emil の資料を統合し、文字・色・状態・動きと提出前の批評をまとめる。 | 状態と仕上げの統合を参照。上流との重複を明示し、独立した根拠として加算しない。混合ライセンスの本文を転載しない。 |
| 13 | [educlopez/ui-craft](https://github.com/educlopez/ui-craft/blob/c1e556ed843b5aad057678f9a152fbcf756eb62c/README.md#L427) | 継続的な brief・tokens と、状態・情報階層・使いやすさ・anti-slop の検査を組み合わせる。 | 意味を持つトークンと検証可能な仕上げを採用。黒や角丸などの一律禁止、採点の絶対視は採用しない。 |
| 14 | [phazurlabs/sumi](https://github.com/phazurlabs/sumi/blob/3a3693b02c0968ef2d299044119faef8f3a24624/README.md#L26) | AI の既定値を設計判断へ置き換え、参照の採用・不採用を分け、実際の描画から文字・色・動きを測る。 | 参照から学ぶ点の明確化と描画後の確認を採用。参照一つにつき一要素という固定数や受賞歴を品質保証にしない。 |
| 15 | [rwcod/anti-ai-slop-ui](https://github.com/rwcod/anti-ai-slop-ui/blob/c0d1ecbc3833baa1fc8cae228925315ca1210ef1/SKILL.md#L25) | 部品の選択より先に製品固有の方向、tokens、構成、動きと品質確認を定め、ヒューリスティックの限界を明示する。 | 設計意図の先行と具体的な見直しを採用。AI Slop／Distinctiveness の点数や出力書式の一律強制はしない。 |
| 16 | [superdesigndev/superdesign-skill](https://github.com/superdesigndev/superdesign-skill/blob/f9f05cd988c247dce6c072eaf9ac6b162f2ffc4b/README.md#L15) | 既存コード・画面・デザインシステムを読み、実在の参照と反復可能な案を使って改良する。 | 既存文脈の確認と参照比較を採用。外部キャンバス、専用 CLI、サービス利用を必須にしない。 |
| 17 | [Trystan-SA/claude-design-system-prompt](https://github.com/Trystan-SA/claude-design-system-prompt/blob/3c3ddb07d7aa3fef051d83608596470c95cfd8fe/README.md#L9) | 内容の必然性、階層とリズム、文字・色の体系、状態、アクセシビリティと既存文脈を一体で扱う。 | 内容・階層・状態の整合を採用。「逆解析」と記載する第三者資料であり、Anthropic 公式の指示や出典とは扱わない。 |
| 18 | [muris11/anti-ai-slop](https://github.com/muris11/anti-ai-slop/blob/5768372bf3272c7d59c354cec3a16f5c39d036bc/README.md#L33) | 手法自体を禁止せず、その製品に役立つ理由と、無関係な画面への反復の有無で判断する。 | 目的に基づく例外判断を採用。01 と類似する原則のため独立した裏付けの増加とはみなさず、派生関係は断定しない。 |
| 19 | [codewithasnari/nongeneric](https://github.com/codewithasnari/nongeneric/blob/fc26563dec1547a3c3b2cae1e50dac1eea8ecbda/README.md#L114) | 説得・作業・読書・体験の目的を分け、実操作と復旧をブラウザで確認し、静的点数と検証証跡を分離する。 | 画面の仕事、動きの役割、採点の限界を採用。Impeccable 等の参照を明示する資料で、GSAP や独自 world は必須にしない。 |
| 20 | [avivgerz-hue/unslop](https://github.com/avivgerz-hue/unslop/blob/ca9a3969233e83f768d2d0975fcd805099b7c6cb/README.md#L174) | 見た目の特徴を抽出して意味を持つ tokens へまとめ、検出した問題を優先度付きの修正案に変換する。 | 文字・色・余白・動きの役割の一元化と具体的な修正を採用。組込み preset や A+〜F の grade は共通要件にしない。 |
| 21 | [Laith0003/ux-skill](https://github.com/Laith0003/ux-skill/blob/b0a3aff443776a1e3a08d62a18ca390ec4d451b1/README.md#L368) | 利用者・目的・制約・地域から体系を選び、アクセシビリティ、状態、anti-pattern を検査する。 | 用途と多言語・RTL の条件を含む判断を採用。独自推薦器、質問項目数、ルール数や性能主張は移植・追認しない。 |
| 22 | [2389-research/landing-page-design](https://github.com/2389-research/landing-page-design/blob/b974b7cab48ab427839a790e997a3b5b2fdd732c/README.md#L39) | 実世界の参照や期待する印象から方向を決め、汎用ランディングページへの収束を避ける。 | 具体的な方向付けのみ採用。特定書体・アイコンの禁止、hero への一律50%配分、非対称構成の強制は不採用。 |
| 23 | [madebyaris/design-rules-ai](https://github.com/madebyaris/design-rules-ai/blob/47e976af6e19abe9d4a895c9833c27272f30a902/.cursor/rules/00-design-principles.mdc#L15) | 内容から配置を決め、文字サイズだけに頼らない階層、共通尺度、意味のある奥行き、予測できる操作を求める。 | 内容先行、階層、機能的な陰影を採用。特定企業風の仕上がりや許可寸法の固定は採用しない。 |
| 24 | [Ferousco-dev/anti-slop-design](https://github.com/Ferousco-dev/anti-slop-design/blob/484f99edef59020e564cf28fdf77aaca27b32c3f/skills/anti-slop-design/SKILL.md#L11) | 各判断が製品・利用者・場面に合う理由を問い、brief、方向、体系、実装、自己批評へ進める。 | 理由の説明と反復確認を採用。特定企業との類似、書体・色・dark mode の既定禁止は共通基準にしない。 |
| 25 | [Gesso-Build/skills](https://github.com/Gesso-Build/skills/blob/1c3908b7efb56ec24624436dea5c32a371eb487c/skills/anti-slop/SKILL.md#L10) | 検出条件と証拠を持つ静的な設計批評を行い、検出結果と人の判断を分ける。 | 警告を根拠付きで再評価する考え方を採用。HTML 向け検出器や自動修正を未評価のまま導入・実行しない。 |

### 採否と既存方針との調整

- **目的と内容を先にする:** 01・03・05〜09・15〜17・21・23・24 を根拠に、利用者、主要作業、実内容、制約から方向を決める。全案件に新規の設計文書や同じ質問票を要求せず、既存文書で足りるなら再利用する。
- **定型の禁止を別の定型にしない:** 05・06・09・10・18 から、禁止リストだけでは方向が生まれず、流行の代替様式も反復される点を採用した。10 の hash 方式、22 の特定書体・アイコン禁止、資料ごとの固定寸法は採用しない。これらの有効性を否定する実験をしたという意味ではなく、製品固有の理由と既存設計を優先する共通指針には一律適用できないという判断である。
- **業務 UI と紹介ページを分ける:** 07・08・19 を特に参照し、業務の表・リスト・慣れた操作を残す。対称・反復・標準部品そのものを排除せず、不要な hero や KPI、カードの入れ子を避ける。文字・色・密度に加え、内容の順序と主要操作を検討する。
- **仕上がりを実物で確かめる:** 02〜05・08・13〜15・19・25 の批評・描画・検出を、既存の複数 viewport、状態遷移、多言語・RTL、テーマの検証へ接続する。19 が明記する静的点数の限界も踏まえ、無警告・高得点を実動作や品質の証明にしない。
- **既存設計の保護:** SAP Fundamental Styles の共通トークン・テーマ・操作性の方針は維持する。2026-11-18 に [公式 README](https://github.com/SAP/fundamental-styles#readme) の framework 非依存、テーマと部品の分離、light／dark／高コントラストの説明を再確認した。参照の模写を依頼された場合はその忠実性を優先し、アンチスロップを根拠に独自の再設計へ置き換えない。

### 除外・留保と次の行動

- 調査対象には掲載元で反 AI の立場を取るだけのリポジトリ、生成コンテンツの遮断専用ツール、UI の設計方針を確認できないものを含めない。候補の AThevon/genjutsu、Guksu/suta、bitjaru/styleseed も閲覧したが、今回の25件には数えていない。
- 上流との関係が明記される03・11・12・19は、同じ主張の重複を合意の強さとして加算しない。18 と01の類似だけを根拠に派生・転載と断定しない。17の公式性や各資料のライセンスを、名称・宣伝・GitHub の代表ライセンス表示だけで保証しない。
- 次の行動: 指針更新時は固定リンクの本文と採否を再確認する。実 UI で適用するときは、利用先の目的・参照・実データを受入条件にし、[検証手順](verification.md#アンチaiスロップ指針の内容確認) と既存の実環境検証を実施する。今回の文書調査だけで実 UI の改善効果やエージェントの遵守性能を確認したとは扱わない。

## 薄いハーネス設計の調査と方針適用

- 判明事項: 2026-12-09 に、モデルの進化に合わせてハーネスやシステムプロンプトを薄く保つ原則について、以下の一次資料3件を本文まで確認した。
  1. [Boris Cherny: Building Claude Code（YC Startup School 2026 対談録・2026-07-27）](https://www.ycrootaccess.com/p/boris-cherny-building-claude-code): 新モデル（Opus 5 世代）で Claude Code のシステムプロンプトを 80% 以上削除しても性能を維持・改善できた実績から、新モデルごとのアブレーション（一旦削り、繰り返しつまずく箇所だけ戻す）と 6 か月ごとの `CLAUDE.md`・スキル・フック棚卸しを推奨。細かな手順指定（hobbling）をやめ、高レベルの目的・ガードレール・検証（終了条件）を渡し、ハーネスの中核を安全性・権限・静的解析等の境界に絞る。
  2. [Agent Harness Design: 3 Patterns for Harnessing Claude's Intelligence（Anthropic / Claude 公式記事・2026-04-02・Lance Martin）](https://claude.com/resources/articles/harnessing-claudes-intelligence): ①モデルが熟知する汎用ツールに頼る、②「モデルが独力でできないこと」という陳腐化する仮定を削ぎ落とし注意予算（attention budget）の浪費を防ぐ、③セキュリティ・不可逆操作・UX・コスト・観測可能性の境界を慎重に引く、の3パターンを提示。
  3. [Harness design for long-running application development（Anthropic Engineering・2026-03-24・Prithvi Rajasekaran）](https://www.anthropic.com/research/harness-design-long-running-apps): 実装の細部（how）より成果物と検証可能な完了条件で制約し、モデル進化で不要になった足場を削る一方、自己評価バイアスや実操作の取りこぼしが残りやすい領域には独立した実動作検証を残す。
- 成立条件・範囲: このリポジトリのルート `AGENTS.md` は各リポジトリから単一ファイルへのシンボリックリンク（`COMMON-AGENTS.md`）として参照されるため、新規の別ファイルへ段階的開示を分散させる構成は採らず、**単一ファイル完結のまま徹底的に短く凝縮する**方針を採った（2026-12-09 のユーザー判断）。
- 採否判断:
  - **削除・簡素化したもの**: 毎作業前の読了宣言儀式、完遂性・基本規律・最小実装の重複する禁止事項リスト、yomiyasu・アンチAIスロップの逐条長文解説、サブエージェントの過剰な一時フォルダ・固定 URL 手続き、旧 Code Mode（`functions.exec`）や固定30秒 timeout などの環境依存ハック、`svg/AGENTS.md`・`threejs-blender/AGENTS.md` の重複する手順説明。
  - **意図的に保持したもの**: モデルが実際にサボる・嵌る原則（表面的な完了扱い・無断削除・仮値放置・エラー握りつぶし・テスト改ざんの禁止、実ブラウザ／実機／多方向検証、一次情報確認）、安全・変更禁止・秘密保護の境界、ローカル固有の環境・運用ルール（`chrome-debug.ps1` 等、実サイト再試行上限、Windows 昇格確認、Billing 停止時のローカル CI 代用、Dependabot 毎月28日運用、ReVanced 必須事項、コミット／プッシュ規約、`findings.md` 運用）。
- 次の行動: ルール改定やモデル世代交代時には、ルート `AGENTS.md` と各ローカル `AGENTS.md` を定期的に棚卸しし、モデルが自律的に満たせる手順縛りを削って、実際に再発するつまずきと検証境界だけを維持する。今回の文書改定だけで各モデルの実遵守率を実験測定したとは扱わない。

## COMMON-AGENTS.md シンボリックリンクの移設追従

- 2026-12-11: myAGENTS が `Documents\myAGENTS` から `Documents\repo-mine\myAGENTS` へ移設され、repo-mine 配下55リポジトリの `COMMON-AGENTS.md` が存在しない旧パスを指して全て壊れていた。全リンクを `C:\Users\UserName\Documents\repo-mine\myAGENTS\AGENTS.md` へ張り直した。
- `scripts/New-CommonAgentsLink.ps1` は既存リンクのターゲット不一致をスキップしていたため、リンクを再作成するよう変更した。壊れたシンボリックリンクは `Test-Path` が false になるため、`Get-Item -Force` で存在判定する。
- 既定の探索先を `Documents\repo-mine` へ変更した。`Documents` 直下を探索すると Git 管理下の `Codex` にまでリンクを作るため、実リポジトリの親を指定する。
