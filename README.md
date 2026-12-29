# YourFeed

ジャンルごとに Web を検索し、見つけた記事を AI が要約して 1 つのタイムラインに並べるセルフホスト型フィードリーダーです。架空の人物の投稿も混ぜられ、検索には同梱の [SearXNG](https://docs.searxng.org/) を使います。デザインは **Blueprints** の墨（完全白黒、ライト/ダーク対応・4px スケール）を適用しています。

## 画面

| タイムライン | 記事詳細（Management ネタ帳連携） |
|---|---|
| <img src="docs/images/timeline.png" width="440" alt="YourFeed タイムライン"> | <img src="docs/images/detail.png" width="440" alt="YourFeed 記事詳細ダイアログ"> |

## クイックスタート

Docker・Docker Compose と、AI の接続先（OpenAI 互換 API / Claude API / Claude・Codex・Gemini CLI のいずれか 1 つ）が必要です。

**1. 入れる**

```sh
git clone https://github.com/ir0m/YourFeed.git ~/dev/core/YourFeed
cd ~/dev/core/YourFeed
cp .env.example .env
```

**2. `.env` に書く**

- `POSTGRES_PASSWORD`: 英数字のパスワード
- `SEARXNG_SECRET`: ランダム文字列（`openssl rand -hex 32` など）
- 使う AI の URL・API キー、またはサブスクリプション CLI 指定（`YOURFEED_CLIS`）

**3. 起動する**

```sh
docker compose up -d --build
```

`http://localhost:8000` を開き、右上の「設定」で ①AI 接続先とモデル → ②ジャンル追加 → ③比率を決めて「今すぐ更新」を押します（1 回の更新は数分〜30 分、要約できた順にタイムラインへ表示されます）。

## 主な機能

- **タイムライン**: 要約が新しい順に並び、更新中も読んでいる位置を保ちながら先頭へ追加。表示期間を過ぎた投稿は自動削除されます。
- **記事詳細＆Management 連携**: 事実と解釈を分けて表示し、元記事リンクを掲載。下部の **「Management のネタ帳へ送る」** ボタンでタイトル・要約・URL を **Management** の `#/stock-draft` へそのまま送れます（ローカル起動時は `:8310`、それ以外のホストでは `:10001` を既定宛先にします）。
- **架空の人物の投稿**: プロフィール・話題・口調を設定すると、直近 20 件の重複を避けつつタイムラインへ投稿を混ぜられます。
- **複数 AI・自動フォールバック**: OpenAI 互換 API・Claude API・Claude Code・Codex・Gemini CLI に対応し、上限や障害時は最大 4 件の切り替え先へ自動退避します。
- **デザイン・テーマ**: **Blueprints** の `irom-theme.css`（墨・完全白黒、ライト/ダーク対応・角丸 `4px`）と `irom-ui.css` を適用しています。

## コマンド・設定

### コマンド一覧

| 用途 | コマンド |
|---|---|
| 起動・再ビルド | `docker compose up -d --build` |
| 停止 / データ・CLI ログイン含め削除 | `docker compose down` / `docker compose down -v` |
| Docker なしで Web 起動 | `uv run uvicorn yourfeed.main:app --host 127.0.0.1 --port 8000` |
| Docker なしで更新ワーカー実行（1 回のみは `--once`） | `uv run python -m yourfeed.worker [--once]` |
| バックエンドテスト | `uv run pytest` |
| フロントエンド型検査・隔離ビルド | `~/dev/core/dev-blueprints/scripts/prepare-web YourFeed` |

### 画面設定と詳細仕様

| 設定 | ジャンルの編集 |
|---|---|
| <img src="docs/images/settings.png" width="440" alt="設定"> | <img src="docs/images/genre.png" width="440" alt="ジャンルの編集"> |

設定:

| 項目 | 内容 |
|---|---|
| 比率 | ジャンルと人物の配分。ジャンルと人物は合わせて1回の件数を分ける。右に1回で作る件数が出る。0のものは使わない |
| 更新間隔 | 15分〜24時間。0時から区切る |
| 1回の件数 | 1回に投稿する数（50件まで）。比率で分け、記事が足りないジャンルの分は他のジャンルや人物に回す |
| 表示期間 | これを過ぎた投稿は消える。更新間隔より短くはできない |
| 今すぐ更新 | 次の更新を待たずに更新する。左に最後の更新の時刻と投稿数が出る。問題があればその内容も出る（「うまくいかないとき」） |
| 接続先・モデル | 要約に使うAI（「AIの接続先」）。モデルが空なら、Claude API と Claude Code は `claude-opus-5-5`、Codex と Gemini CLI はそれぞれの既定を使う |
| 切り替え先 | 4つまで。上の接続先が利用の上限やログイン切れなどで使えなくなると、その更新の間は次の切り替え先を使う。次の更新はまた「接続先」から試す。「上へ」で順番を変える |

ジャンルの編集:

| 項目 | 内容 |
|---|---|
| 名前 | 必須。検索語になる |
| 新しさ | 最新：1週間以内の記事だけを使う。問わない：期間を限らずに探す（「検索」） |
| 国と地域・言語 | 検索する国と地域、言語。複数選ぶと候補を等しく分けて探す。ほかの言語のページは使わない（既定は日本・日本語）。日本語以外を選ぶと、名前と注目する語、除外する語をAIがその言語に訳して検索する（設定を変えたときに1回） |
| 翻訳 | する：要約を日本語で書く。しない：記事と同じ言語で書く（英語などは文字数を2.5倍に広げる） |
| サイト | 1行に1つ（`example.com` や `https://example.com/news`）。先にこの中を検索する |
| 注目する語 | 1行に1つ。ジャンル名と合わせて検索し、要約でも取り上げる |
| 注目語以外 | ジャンル名だけで検索した記事を混ぜる割合 |
| 除外する語 | 1行に1つ。この語を含む記事は使わない |
| 文字数 | 要約の最小と最大 |
| 事実と解釈 | 事実のみ / 事実中心 / 半々 / 解釈多め |

人物の編集:

| 項目 | 内容 |
|---|---|
| 名前 | 必須。投稿の上に出る |
| プロフィール | どんな人か（年代、仕事、住んでいる所、好きなことなど） |
| 投稿内容 | 何について投稿するか |
| 口調 | 書き方（話し言葉、です・ます調、例文など）。日本語以外で書かせるときはここに書く |
| 文字数 | 1件の最小と最大 |

人物の投稿はWebを検索せず、AIがプロフィールなどから書きます。1回の更新で、その人物の分を1回の呼び出しでまとめて書きます（10件まで）。同じ話題を繰り返さないように、タイムラインに残っているその人物の最近の投稿20件をAIに渡します。実在の人や団体について事実のように見える話は書かないように指示しています。人物を消すと、その投稿も消えます。

## 検索

更新のたびに、1回の件数の1.5倍（最低50件）の新しいURLを比率で分けて探します。読めないページやジャンルと関係のない記事があるので、多めに探します。

- 最新：1週間以内の記事だけを使います。ニュース、Web全体、論文の順に探し、1週間より古い記事は除きます。SearXNG は期間を指定するとほとんどのニュースと論文の検索エンジンを使わないため、日付はここで確かめます。投稿には日付の分かる記事を先に使い、日付の分からない記事はその後に使います。
- 問わない：AIがジャンルの小テーマを30個作り、更新ごとに候補2件につき1つを使って、期間を限らずにWeb全体と論文を探します。使い切ったら作り直します。速報や告知など、その時だけの話題は使いません。

候補も投稿も、まずジャンルごとに比率どおりに埋めます。そのジャンルで埋められない分だけ、他のジャンルに回します。たとえば「最新」のジャンルに1週間以内の記事が足りないときです。検索の回数（1回の更新で80回まで）も比率で分けます。

同じ話題に偏らないように、1つの検索語や小テーマからは2件ずつ順に取ります。前に見つけた記事しか出てこない検索語では、次のページを検索しません。サイトは1回の更新で10件まで検索します。サイトと注目する語の組み合わせは、更新ごとに順に変わります。

ページはHTMLとPDFを読み、robots.txt に従います。記事の一覧やジャンルと関係のない記事は使いません。直近14日に本文を読めなかったことが3回以上あり、一度も読めていないサイトは、候補にしません。SearXNG の設定は `deploy/searxng/settings.yml` にあります。

## 保存するデータ

古いデータは更新のたびに消します。消えたURLは、また候補として見つかることがあります。

| データ | 残す期間 |
|---|---|
| タイムラインの投稿 | 表示期間（人物の投稿も同じ） |
| 投稿した記事 | 要約はタイムラインから消えるまで。URLは30日（同じ記事を再び投稿しないため） |
| 本文を読めなかった記事 | 14日（読めないサイトの判定に使う） |
| 使わなかった候補 | 3日 |
| 更新の記録 | 7日（最後の1回は残す） |

## うまくいかないとき

設定画面の「今すぐ更新」の左に、最後の更新の結果が出ます。

| 表示 | 意味と対処 |
|---|---|
| 12/50件 | 投稿が1回の件数に届かなかった。下の表示が出ていればその対処をする。出ていなければ記事が足りないので、注目する語や国と地域・言語を増やす |
| 候補 32/75 | 探す数に届かなかった。対処は上と同じ |
| モデル未設定 | 「モデル」を入れる（OpenAI互換APIでは必須） |
| APIキーが無効 | `.env` のキーを確かめ、`docker compose up -d` で反映する |
| モデルが見つかりません | モデル名を確かめる |
| AIの利用制限 | APIやサブスクリプションの上限に達した。時間をおくと戻る。何度も出るときは、更新間隔を長くするか1回の件数を減らすか、切り替え先を足す |
| Claude Code（AIの利用制限） → Codex | 接続先が使えなくなり、切り替え先に替えた。括弧の中が理由。最後が「AIなし」なら、使えるAIが残らず要約が止まった |
| CLIが見つかりません | `.env` の `YOURFEED_CLIS` にそのCLIを書き、`docker compose up -d --build` で作り直す（「サブスクリプションを使う」）。Dockerを使わないときはCLIを入れる |
| CLIにログインしていません | 「サブスクリプションを使う」の手順でログインし直す |
| AIに接続できません、AIが応答しません | `OPENAI_BASE_URL` と、AIのサーバーが動いているかを確かめる |
| 検索に接続できません | `docker compose ps` で searxng が動いているかを確かめる |
| 検索がJSONに未対応 | 自分で用意した SearXNG なら、`search.formats` に `json` を加える |
| 検索の回数制限 | 検索エンジン側の制限。時間をおくと戻る |

## AIの接続先

設定画面の「接続先」で選び、URLとキーは `.env` に書いて `docker compose up -d` で反映します。

| 使うもの | 接続先 | `.env` |
|---|---|---|
| OpenAI | OpenAI互換API | `OPENAI_BASE_URL=https://api.openai.com/v1`、`OPENAI_API_KEY` |
| Gemini | OpenAI互換API | `OPENAI_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai`、`OPENAI_API_KEY` |
| OpenRouter | OpenAI互換API | `OPENAI_BASE_URL=https://openrouter.ai/api/v1`、`OPENAI_API_KEY` |
| Ollama | OpenAI互換API | `OPENAI_BASE_URL=http://host.docker.internal:11434/v1`（Dockerなしでは `http://localhost:11434/v1`） |
| Claude | Claude API | `ANTHROPIC_API_KEY` |
| Claude のサブスクリプション | Claude Code | `YOURFEED_CLIS=claude` |
| ChatGPT のサブスクリプション | Codex | `YOURFEED_CLIS=codex` |
| Gemini Code Assist（Standard・Enterprise） | Gemini CLI | `YOURFEED_CLIS=gemini` |

個人の Google アカウント（無料、Google AI Pro・Ultra）では、2026年6月18日から Gemini CLI を使えません。Gemini を使うときは、[Google AI Studio](https://aistudio.google.com/) のAPIキーで「OpenAI互換API」を選びます。

### サブスクリプションを使う

Claude Code・Codex・Gemini CLI を Docker のイメージに入れて使います。CLIは1つで数百MBあるので、使うものだけを入れます。

1. `.env` の `YOURFEED_CLIS` に使うCLIを書き（複数はカンマ区切り。例：`YOURFEED_CLIS=claude,codex`）、`docker compose up -d --build` でイメージを作り直す
2. 下の表のコマンドでログインする。表示されたURLを手元のブラウザで開き、出てきたコードを貼り付ける
3. 設定画面の「接続先」で選ぶ

| CLI | ログイン |
|---|---|
| Claude Code | `docker compose run --rm -it worker claude auth login` |
| Codex | `docker compose run --rm -it worker codex login --device-auth` |
| Gemini CLI | `docker compose run --rm -it -e NO_BROWSER=true worker gemini` で「Login with Google」を選ぶ。終わったら `/quit` で閉じる |

ログインは各CLIが自分で `cli-home` ボリュームに保存し、YourFeed はログイン情報を読みません。`docker compose down -v` を実行すると消えます。

Docker を使わないときは、CLIを入れてログインした環境で動かします（「Dockerを使わずに動かす」）。この場合に対応するのは Linux と macOS で、Windows では WSL2 の中で動かします。

どのCLIもツールを無効にして呼び出し、AIには記事の本文だけを渡します。

サブスクリプションの使い方は、各社の規約に従ってください。YourFeed は、各社の公式CLIを改変せずに、ログインした本人のアカウントで呼び出します。ただし、利用上限は個人が普通に使うことを前提にしています。また、Anthropic は製品から Claude を使うときは API キーを勧めています（[Claude Code の規約](https://code.claude.com/docs/en/legal-and-compliance)）。定期的に多くの記事を要約するなら、APIキーを使うのが確実です。

AIは1件につき1〜2回呼びます（50件の更新で90回ほど）。サブスクリプションには利用の上限があるので、更新間隔が短いと上限に達して投稿が止まり、設定画面に「AIの利用制限」と出ます。50件なら更新間隔を3時間以上にするのが目安です。

## 別の端末から開く

ログイン機能はないので、インターネットに直接公開しないでください。VPNやリバースプロキシを通して開くときは、そのホスト名を `.env` の `YOURFEED_ALLOWED_HOSTS` にカンマ区切りで書きます。

## 環境変数

| 変数 | 内容 |
|---|---|
| `YOURFEED_PORT` | ポート（既定 8000） |
| `YOURFEED_TIMEZONE` | 更新間隔の起点の時間帯（既定 `Asia/Tokyo`） |
| `YOURFEED_SEARCH_PORT` | SearXNG のポート（既定 8888） |
| `SEARXNG_VERSION` | SearXNG のイメージのタグ（既定 `latest`） |
| `SEARXNG_URL` | Dockerなしで使う SearXNG のURL（既定 `http://127.0.0.1:8888`） |
| `YOURFEED_ALLOW_PRIVATE_URLS` | `1` でLAN内やlocalhostのページも読む |
| `YOURFEED_CLIS` | Dockerのイメージに入れるCLI（`claude`、`codex`、`gemini` をカンマ区切り） |

## 運用・テスト

### 更新・停止

```sh
git pull && docker compose up -d --build   # 更新
docker compose down                         # 停止
docker compose down -v                      # 停止してデータとCLIのログインも消す
```

## Dockerを使わずに動かす

Python 3.12、[uv](https://docs.astral.sh/uv/)、Node.js 20以上、PostgreSQL 14以上を使います。SearXNG は `.env` を書いて `docker compose up -d searxng` で動かすか、`search.formats` に `json` を加えた SearXNG のURLを `SEARXNG_URL` に書きます。

```sh
createdb yourfeed
export DATABASE_URL=postgresql://<user>:<password>@127.0.0.1:5432/yourfeed
uv sync
(cd web && npm ci && npm run build)
uv run alembic upgrade head
uv run uvicorn yourfeed.main:app --host 127.0.0.1 --port 8000
```

更新は別に動かします。`--once` を付けると1回だけ更新して終わります。

```sh
uv run python -m yourfeed.worker
```

systemd で動かすときは、環境変数を `~/.config/yourfeed/env` に書き、`deploy/systemd/` のファイルを `~/.config/systemd/user/` に置きます。`~/YourFeed` 以外に置いた場合はファイル内のパスを直します。

```sh
systemctl --user daemon-reload
systemctl --user enable --now yourfeed-web yourfeed-worker
```

### テスト

```sh
uv run pytest
~/dev/core/dev-blueprints/scripts/prepare-web YourFeed   # フロントエンドの型検査・隔離ビルド確認
```

`YOURFEED_TEST_DATABASE_URL` にテスト用のDBを指定すると、DBを使うテストも動きます。そのDBの中身は消えます。

## ライセンス

MIT
