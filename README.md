# Zenn 公開記事

## Database

- **[🧱 MySQL/Postgres におけるトランザクション分離レベルと発生するアノマリーを整理する](https://zenn.dev/yumemi_inc/articles/rdb-transaction-isolations)
  &nbsp;[[✍Edit]️](./articles/rdb-transaction-isolations.md)**
- **[🎓 Postgres と MySQL における id, created_at, updated_at に関するベストプラクティス](https://zenn.dev/yumemi_inc/articles/rdb-ids-and-timestamps-best-practices)
  &nbsp;[[✍Edit]️](./articles/rdb-ids-and-timestamps-best-practices.md)**
- **[🔒 排他制御のためだけに Redis 渋々使ってませんか？データベース単独でアドバイザリーロックできるよ！](https://zenn.dev/yumemi_inc/articles/rdb-advisory-locks)
  &nbsp;[[✍Edit]️](./articles/rdb-advisory-locks.md)**
- **[📜 静的 SQL ジェネレータはなぜ Oracle と相性が悪いのか](https://zenn.dev/yumemi_inc/articles/rdb-sql-construction-strategies)
  &nbsp;[[✍Edit]️](./articles/rdb-sql-construction-strategies.md)**

## Go

- **[🪄 Go コンパイラを制御する疑似フィールドハック集](https://zenn.dev/yumemi_inc/articles/go-pseudo-field-hacks)**
  &nbsp;[[✍Edit]️](./articles/go-pseudo-field-hacks.md)
- **[🪵 重複エラーログ根絶 Linter: errlogreturn](https://zenn.dev/yumemi_inc/articles/go-errlogreturn-duplicate-error-logs)**
  &nbsp;[[✍Edit]️](./articles/go-errlogreturn-duplicate-error-logs.md)
- **[✨ AI が書く Go コードの品質を劇的に向上させる Linter: “declscope”](https://zenn.dev/yumemi_inc/articles/go-declscope-file-scoped-private)**
  &nbsp;[[✍Edit]️](./articles/go-declscope-file-scoped-private.md)
- **[🔮 Linter 開発こそ Vibe Coding の最も優れた適用例の 1 つである](https://zenn.dev/yumemi_inc/articles/go-linter-vibe-coding)**
  &nbsp;[[✍Edit]️](./articles/go-linter-vibe-coding.md)
- **[🚩 Feature Flag の量産に耐えられる Go のライブラリを作りました](https://zenn.dev/yumemi_inc/articles/go-context-feature-flags)**
  &nbsp;[[✍Edit]️](./articles/go-context-feature-flags.md)
- **[☠️ New Relic Go Agent 完全理解・実践導入ガイド](https://zenn.dev/yumemi_inc/articles/new-relic-go-agent-struggle)**
  &nbsp;[[✍Edit]️](./articles/new-relic-go-agent-struggle.md)
- **[🥹 なぜ Go ではロガーをコンストラクタ DI してはならないのか](https://zenn.dev/yumemi_inc/articles/go-dont-inject-logger)**
  &nbsp;[[✍Edit]️](./articles/go-dont-inject-logger.md)

## PHP 

### Laravel

- **[🥳 5年間 Laravel を使って辿り着いた，全然頑張らない「なんちゃってクリーンアーキテクチャ」という落としどころ](https://zenn.dev/yumemi_inc/articles/ce7d09eb6d8117)**
  &nbsp;[[✍Edit]️](./articles/ce7d09eb6d8117.md)
- **[🧐 [Laravel] createOrFirst の登場から激変した firstOrCreate, updateOrCreate に迫る！](https://zenn.dev/yumemi_inc/articles/laravel-v10-create-or-first)**
  &nbsp;[[✍Edit]️](./articles/laravel-v10-create-or-first.md)
- **[🕰️ 後悔しない日付時刻・タイムゾーン設計と Laravel での実践法](https://zenn.dev/yumemi_inc/articles/laravel-datetimezone-best-practices)**
  &nbsp;[[✍Edit]️](./articles/laravel-datetimezone-best-practices.md)
- **[☠️Generator の yield from を do-while ループの中で使ったら死んだ](https://zenn.dev/yumemi_inc/articles/php-yield-from-loop-trap)**
  &nbsp;[[✍Edit]️](./articles/php-yield-from-loop-trap.md)
- **[🤔 Laravel の FormRequest バリデーションの動きに忠実なテスト方法を考える](https://zenn.dev/yumemi_inc/articles/laravel-form-request-validation-and-tests)**
  &nbsp;[[✍Edit]️](./articles/laravel-form-request-validation-and-tests.md)
- **[🌐 Laravel で HTTP Request をコンソールコマンドからディスパッチする](https://zenn.dev/yumemi_inc/articles/laravel-handle-pseudo-requests-in-console)**
  &nbsp;[[✍Edit]️](./articles/laravel-handle-pseudo-requests-in-console.md)
- [⚡ [Laravel] Testbench の getPackageProviders() を larastan に自動的に読み取らせる方法](https://zenn.dev/yumemi_inc/articles/c9398789cb6514)
  &nbsp;[[✍Edit]️](./articles/c9398789cb6514.md)

### Others

- **[🧐 PHP 8.1 において名前付き引数で NULL と引数省略を区別する方法](https://zenn.dev/yumemi_inc/articles/php-enum-arg-identity)**
  &nbsp;[[✍Edit]️](./articles/php-enum-arg-identity.md)
- [🐘 [PHP] フレームワークの最新バージョンに対応したライブラリをフレームワークのリリース前から開発する方法](https://zenn.dev/yumemi_inc/articles/a99f3087829993)
  &nbsp;[[✍Edit]️](./articles/a99f3087829993.md)
- [📨 PHP でコンマ区切りのメールアドレスを分割する](https://zenn.dev/yumemi_inc/articles/5c2c69108d302f)
  &nbsp;[[✍Edit]️](./articles/5c2c69108d302f.md)

## TypeScript

- [🧩 TypeScript で「コンストラクタで渡さなかった引数だけ後で必須にする」の型制約を書く](https://zenn.dev/yumemi_inc/articles/3c063143fe884a)
  &nbsp;[[✍Edit]️](./articles/3c063143fe884a.md)

## Security

- **[🔑 本当にあなたのアプリケーションに DPoP 認証方式は必要ですか？](https://zenn.dev/yumemi_inc/articles/do-you-really-need-dpop)**
  &nbsp;[[✍Edit]️](./articles/do-you-really-need-dpop.md)
- **[🍪 SPA のリフレッシュトークンを HttpOnly Cookie に置く構成の作り方と DBSC](https://zenn.dev/yumemi_inc/articles/refresh-token-in-httponly-cookie)**
  &nbsp;[[✍Edit]️](./articles/refresh-token-in-httponly-cookie.md)

## その他

- **[🏷️ OK Claude, テプラのラベル作っといて](https://zenn.dev/yumemi_inc/articles/tepra-tm2-claude-labels)**
  &nbsp;[[✍Edit]️](./articles/tepra-tm2-claude-labels.md)
- **[⌨️ LLM の応答を人間が一文字ずつ手打ちするタイピングゲームを作った](https://zenn.dev/yumemi_inc/articles/you-are-llm-typing-trainer)**
  &nbsp;[[✍Edit]️](./articles/you-are-llm-typing-trainer.md)
- **[🔗 New Relic のログ検索結果に直リンクする隠し URL 仕様](https://zenn.dev/yumemi_inc/articles/new-relic-logs-deep-link)**
  &nbsp;[[✍Edit]️](./articles/new-relic-logs-deep-link.md)
- **[🔖 GitHub Release 作成をパッケージリリースのトリガーにするな！](https://zenn.dev/yumemi_inc/articles/github-release-not-a-publish-trigger)**
  &nbsp;[[✍Edit]️](./articles/github-release-not-a-publish-trigger.md)
- **[🔐 Git 感覚で AWS / Google Cloud / Azure のシークレットを管理できる CLI/TUI/GUI ツール「suve」](https://zenn.dev/yumemi_inc/articles/suve-git-like-secret-management)**
  &nbsp;[[✍Edit]️](./articles/suve-git-like-secret-management.md)
- [❣️ Serverless Framework の Deprecation warning: * is not accessible エラー対処法](https://zenn.dev/yumemi_inc/articles/b41b42b76480ec)
  &nbsp;[[✍Edit]️](./articles/b41b42b76480ec.md)
