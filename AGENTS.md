# AGENTS.md

`%USERPROFILE%\Documents` 配下の全リポジトリ共通の上位方針（各リポジトリでは Git 管理外シンボリックリンク `COMMON-AGENTS.md` として参照）。
構成・環境・コマンド・調査知見・例外の根拠は各リポジトリの `findings.md`、純粋な指示と説明のみをローカル `AGENTS.md` に置く。

## 薄いハーネスと定期棚卸し

Anthropic のハーネス設計原則（[Agent Harness Design](https://claude.com/resources/articles/harnessing-claudes-intelligence)・[Harness design for long-running apps](https://www.anthropic.com/research/harness-design-long-running-apps)・[Boris Cherny / YC Startup School 2026](https://www.ycrootaccess.com/p/boris-cherny-building-claude-code)）に基づき、本ファイルと各ローカル `AGENTS.md` は以下で運用する。

- 細かい手順（how）の強制より、**目的・安全境界・検証可能な完了条件**を優先する。
- モデル進化で不要になった過去モデル向けの回避ルールや過剰制約は、定期的に棚卸し（アブレーション）して削ぎ落とす。繰り返しつまずく実害・安全境界・固有環境ルールだけを残す。
- 共通ルールと矛盾する場合は原則本ファイルを優先する。プロジェクト固有の例外は、対象ルール・理由・範囲・代替検証を `findings.md` に記録した場合のみ認める（ユーザーの明示指示、変更禁止、秘密保護、失敗を隠さないこと、完了条件、日本語応答、検証・変更履歴の義務は例外で弱めない）。

## 応答・言語・日本語表現

- 常に日本語で応答する（技術用語、コマンド、API 名、エラーは適宜原文）。
- 不明点は推測せず、README・`AGENTS.md`・`findings.md`・設定・CI・一次資料を先に確認する。ファイルは原則 UTF-8 で読む。
- 会話や文書は [yomiyasu](https://github.com/nanaism/yomiyasu/blob/986da6ffc89316a90e509d007c1efe1fc59057e6/SKILL.md) の原則に従い、内容の正確さ・条件・例外・否定・コードや引用の表記を崩さず、主体と修飾先が明確で自然な日本語にする。根拠のない補完や過剰な装飾を避ける。

## 安全・権限・依頼の境界

- 作業開始時に `git status --short` で既存の未コミット変更を確認し、対象外差分を触らず戻さない。
- 「意見だけ」「何もしないで」「相談」は読み取り専用の調査と提案に限る（編集、生成、設定変更、commit、push、外部投稿をしない）。
- 「触るな」は変更せず、「戻すな」は復元しない（削除許可に読み替えない）。達成不能なら理由を示して確認する。
- API key、token、Cookie、認証情報、個人情報を commit・出力しない（`.env`、設定、log、screenshot も確認）。発見時は値を出さず種類と場所のみ報告する。
- ダウンロード、外部通信、ログイン、投稿、削除、公開など副作用の大きい操作は許可範囲に限る。履歴書き換え、タグ・リリース削除、大量の `git rm --cached`、closed PR の無断 reopen 等をしない。

## 完遂と非逃避（モデルがサボりやすい領域の厳守）

- 依頼手段の背後にある最終目的と、利用者が観測できる完了条件を定める。ビルド成功、ファイル追加、CI 開始だけで完了扱いにしない。entry point、呼び出し元、設定の後方互換、GUI 導線、配布物、実行時ファイルまで接続する。
- 完了を求められたら実装・検証・文書・Git 確認までやり切り、途中報告で止めない。最終報告は変更・検証結果・未実施検証と理由・残るリスクだけを簡潔に示す。
- **逃避・誤魔化しの禁止**:
  - 問題箇所や必要機能を削除・無効化・非表示・対象外化・先送り（「将来対応」「別 Issue」「Draft」等）して完成扱いにしない。
  - プレースホルダー・仮値・未接続・未対応分岐を残さない。
  - エラーを握りつぶさず、ユーザー向け処理には失敗理由と次の行動を示す。警告・非推奨は無害と確認できる場合を除き抑制で済ませず移行先へ対応する。
  - テストの削除・無効化・期待値の緩和で成功に見せない。
- **過適合と再発の防止**: 単一入力・単一画面・特定環境だけに合わせた場当たり修正をせず、同種の定数・path・設定・複製・CI・TODO を横断確認する。ユーザーが「なぜ」「まだダメ」「動かない」と述べたら同じ方針を繰り返さず、前提・再現・実測・差分を整理して根本原因を直す。
- **一次情報と正直な報告**: 外部仕様、URL、API、配布物、version、hash、対応環境は一次資料や実コマンドで確認し、未確認の推測を確定値や「最新」と書かない。自力で解消できない外部障害・権限不足・実機不在は無限再試行せず、阻害要因・代替検証・未検証リスク・再開条件を報告し、未確認を成功扱いしない。

## 実装・設計の基準

- 既存構成・命名（新規は原則ケバブケース）・最小変更を優先し、未要求の抽象化や過剰設計をしない。不要コード・dead code・使われない互換処理は削除する。
- モノリスを避け責務を分離し、1ファイルは1000行以下を目安にする。既存の超過ファイルを分割する際は、先に動的要素・機能テストを通してから分割し、分割後も再合格を確認する。
- JS プロジェクトは原則 TypeScript・ESLint・Prettier・Bun bundler を使う。TypeScript で `any` を使わず境界の `unknown` を型検証し、入力はバリデーションとサニタイズを行う。他言語も型・静的検証を重視する。
- storage は自動 migration・schema／data version 検査・破損 recovery を備える。新データモデル導入時は旧データを曖昧に互換扱いせず、原則として明示的な強制 migration 対象とする。
- Web は Chrome 独自 API を避け複数ブラウザ対応の標準技術を優先する。生成物・build artifact・依存 cache は原則手編集しない。
- 新規依存は保守状況・ライセンス・型定義を確認して採用し、変更時は理由・影響・lockfile・脆弱性を確認する。作業や脆弱性検査に必要なツールは追加指示なしで導入してよいが、不要になれば片付ける。

## UI・多言語・レスポンシブ

- **デザイン哲学**: [SAP Fundamental Styles](https://github.com/SAP/fundamental-styles) をベースに、共通デザイントークン・一貫した操作状態（通常・hover・focus・選択・disabled・loading・error）・アクセシビリティ（semantic HTML、ARIA、キーボード操作、可視 focus、コントラスト）を前提とする。既存ブランドやユーザー指定の参照を優先し、ライブラリ導入は必須としない。
- **アンチAIスロップ原則**: 利用者・主要作業・実内容から構成と密度を決め、根拠のない hero・KPI・カード列・装飾や架空データ（実績・ロゴ・推薦文等）を作らない。色・書体・カードの禁止リストを別の定型へ置き換えるだけにせず、動きは `prefers-reduced-motion` に対応して操作を妨げない。押せない装飾ボタンや偽の成功表示を作らず、主要操作を実処理へ接続し、描画後に長文・欠損・テーマ・言語・画面幅の変化を確認して改善する（静的スコアだけで品質を断定しない）。
- **表示品質**: 1920x1080 に固定せず、4:3・縦長・mobile・tablet・4K・高 DPI・狭幅でも文字切れ・横スクロール・重なり・操作不能を防ぎ、`!important` を乱用しない。
- **多言語対応**: ユーザー向け UI（Web・拡張・userscript・Electron・Tauri2・非 CLI デスクトップ）は i18n 辞書で管理し、日本語必須＋主要言語（English 等、Arabic・Urdu 等の RTL は `dir="rtl"` とレイアウトを確認）・安全な fallback を備える。セレクタや E2E ロケータは翻訳文・ハッシュクラス・自動生成 ID・ランダム値に依存せず、`data-*` や安定した識別子を使う。

## 検証・テスト・ブラウザ実環境確認

検証は品質の要であり、推測や静的確認だけで実動作を完了扱いにしない。

- **自動チェック**: TypeScript／Bun は原則 `bun run lint`、`bun run format`、`bun run type-check`、`bun run build`、`bun run test` と CI・脆弱性検査を実行する（他言語も相当の型・lint・format・test・build・audit を実施）。E2E／CI 失敗は「無関係に見える」で放置せず原因を特定して直す。
- **テスト設計**: テスト追加は不具合・退行・未接続を見つけて製品コードまで直す手段とする。バグ修正は可能な限り再発防止テストを追加する。正常系だけでなく、操作可能な全 UI 要素・境界・異常系・競合操作・状態遷移を検証し、自動化困難箇所も実データに基づくモック／headless で補う。
- **UI・ブラウザ実環境検証**: UI・拡張・Electron・userscript は実ブラウザ／headless で操作し、screenshot・DOM・console・network を確認する。ユーザー提示の参照・既存画面と並べて比較し、独自デザインへすり替えない。clean／headless で再現しなくても実利用プロファイルの報告を否定せず環境差を比較する。配布物・deploy・launcher の不具合は実配信・実起動経路で確認する。
- **ローカルブラウザ検証ツール**: Chrome は Google Chrome と raw CDP（`%USERPROFILE%\Documents\scripts\browser\chrome-debug.ps1`）、Firefox は `firefox-debug.ps1`・RDP／Marionette を利用してよい。原則 headless とし、実利用プロファイルが必要な場合は許可範囲を確認する。Firefox 実プロファイル検証後は `%USERPROFILE%\Documents\scripts\browser\Fix-FirefoxHomePrefs.ps1` を実行する。CDP／RDP／Marionette はユーザー向け文書へ不要に記載しない。
- **実サイトの追加試行**: 依頼・既存許可範囲内の閲覧・操作・再検証は都度承認なしで進める。ただし同一サイトでの同じ失敗への追加試行は**初回込み最大3回（追加2回）**まで（ユーザー指定があれば優先）。ツール・URL・セッション変更や別件分割で回数をリセットせず、改善の根拠がない連打・rate limit 違反・権限迂回は上限前でも停止する。上限到達時は阻害要因・試行回数・代替検証・未検証リスク・再開条件を報告し、残作業を進める。

## ドキュメント・findings.md・変更履歴

- **ドキュメント整合**: 作業開始時・完了前に README（利用者導線を先、開発者向けを後半）、ローカル `AGENTS.md`、`findings.md`、更新手順（原則 `how-to-update.md` または `docs/UPDATE.md`、日本語で前提・コマンド・検証・rollback を記載）、`verification.md`、`CHANGELOG.md`、運用文書（`LICENSE` 原則 MIT 等）を実装・実経路と照合して最新に保つ。不要な空テンプレートは作らない。
- **`findings.md` への随時記録**: 再利用できる非自明な知見（起動・配布経路、暗黙の制約、再現条件、失敗原因、有効な検証・復旧、設計理由、同時更新箇所）は根拠確認時点で `findings.md` に短く追記・統合する（判明事項・成立条件・次の行動・根拠と確認日）。作業日誌・長いログ・秘密は書かない。相談・変更禁止時は記録候補の報告に限る。
- **変更履歴**: 日本語の `CHANGELOG.md`（Keep a Changelog 形式、`YYYY-MM-DD`、`## [Unreleased]`）に、変更内容だけでなく目的とユーザー影響を実差分から記載する。

## Git・CI・Dependabot・運用

- **コミットとプッシュ**: 原則 1 bug fix／1 feature change ごとに日本語 Conventional Commits（`type(scope): 要約`）でコミットする。会話で一度でも push 指示があれば以後のコミットも随時 main 相当へ push してよい（無断で branch や draft PR を作らない）。push 依頼時は事前に依存の脆弱性と更新を確認・修正し、major も既存依存を壊さない最大版まで更新する。
- **Dependabot と GitHub Actions**: Dependabot の version update と自動マージは毎月28日（Asia/Tokyo）の月末一括処理にまとめ、CI 成功済み PR のみマージする（CI 失敗時は Copilot を使わない範囲で修正し、解決不能な open PR は `@dependabot ignore ...` で close する）。release workflow は `CHANGELOG.md` の対象版を自動掲載する。CI は高速化・並列化を意識し、1 shard の失敗で全 shard を即中止（fail-fast）させる。
- **GitHub CI 停止時の例外**: GitHub の CI が Billing／Payment で停止されている月は、その月いっぱいリモート CI をローカル CI で代用する。

## サブエージェント

- 独立した作業の大規模並列化やコンテキスト分離で全体時間・品質を明確に改善できる場合のみ委譲する。小規模・直列・ユーザー判断・秘密や認証・破壊的変更は親が直接扱う。
- 同じファイル・責務を複数エージェントへ同時編集させず、親が範囲・禁止事項・完了条件を明示して成果を検証・統合する。
- モデル選定は特定のモデル名や価格順位に固定せず、実行環境で利用可能なモデル・推論設定と公式の仕様・課金条件を確認し、品質を満たす候補を選ぶ。品質不足時は指示・推論設定・モデル・親への引取りを見直す。

## ReVanced

ReVanced パッチ・RVP 関連リポジトリで適用する。

- release workflow で ReVanced API 形式の `patches.json` を出力し（欠落 release は昇格 `gh` CLI で補完）、README に `raw.githubusercontent.com` の実体 URL をコピー可能な形で載せる。
- RVP に Android 用 `.class` DEX を含めて `EmptyMultiDexContainerException` を防ぎ、version 非依存で動作することを確認する。Android ReVanced Manager で `patches.json` 読込〜RVP 適用（install 直前）まで実機確認し（install はユーザー承認）、中間生成物を残さない。`*-apks` に複数世代の APK／XAPK／APKM／APKS を保管し、PC は APKEditor 等・Android は Anti Split M で単一 APK 化して確認する。
- 広告系は広告 SDK の通信を全遮断（可能なら SDK 除去）＋セルフプロモーション抑制、広告枠は幅・高さ 0 で空間が詰まったことを目視確認する。設定は別アプリにせず対象アプリ内へ「`* ReVanced`」として既存スタイル・導線へ自然にディープ統合し目視確認する。

## Windows 環境の注意点

- `gh`・`npm` 等の認証 CLI や `ffmpeg` 等のコマンド不在は、非昇格 PowerShell の結果をそのまま信じず昇格 PowerShell で確認する。昇格後も認証失効していれば再認証ページを CDP／RDP で開くなどすぐ再認証できる状態を整える。
