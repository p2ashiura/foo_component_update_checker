# foo_component_update_checker

foobar2000 component that checks installed third-party components
for available updates and notifies the user. It does not auto-download,
auto-install, or auto-replace anything — it only tells you an update exists
and takes you to the release page.

foobar2000用コンポーネント。導入済みのサードパーティー製コンポーネントについて、
更新の有無をインターネット上で確認し、ユーザーへ通知する。DLLの自動ダウンロード・
自動インストール・自動置換は行わない。更新の存在を知らせ、公開ページへ案内するところまでを担当する。

---

## Status / 現在の状態

v3.1.0. Two changes, both in response to issues on the tracker.

- **Components can now be excluded from update checks.** In **Manage
  Sources...**, select a component and click **Exclude from Checks** — it
  is then skipped by both manual and automatic checks, even if it is listed
  in the shared registry. This is useful when several forks share one DLL
  name and the shared registry points at a different one than you use. To
  check it again, remove the entry from the **Registered** list.
- **foobar2000 1.x no longer loads the component.** Earlier versions were
  built for an API level that foobar2000 1.5/1.6 accept, although the
  component needs foobar2000 v2.0 or later, so it crashed at startup there.
  It is now built for foobar2000 v2.0, and foobar2000 1.x shows its usual
  "built with a newer version of the foobar2000 SDK" warning instead of
  loading it. The foobar2000 SDK was also updated to the latest release.

v3.1.0。どちらもIssuesでの指摘を受けての対応。

- **コンポーネントを更新確認の対象から除外できるようになった。**
  **Manage Sources...**でコンポーネントを選び、**Exclude from Checks**を
  クリックすると、手動確認・自動確認のどちらでも確認されなくなる(共有DBに
  載っているコンポーネントも同様)。同じDLL名を使うforkが複数あり、共有DBが
  自分の使っているものと別のforkを指している場合などに使う。再び確認したい
  ときは、**Registered**一覧から該当のエントリを削除する。
- **foobar2000 1.xでは読み込まれなくなった。** 以前のバージョンは、
  foobar2000 1.5/1.6が受け入れるAPIレベルでビルドされていたが、実際には
  foobar2000 v2.0以降が必要なため、1.xでは起動時にクラッシュしていた。
  今後はfoobar2000 v2.0向けにビルドされ、1.xでは「newer version of the
  foobar2000 SDKでビルドされている」という標準の警告が表示されて読み込まれない。
  あわせて、foobar2000 SDKを最新版に更新した。

## Features / 機能

**English**

- Detect installed components (DLL name, display name, version) via the
  foobar2000 SDK
- Register a component's page URL in
  **Preferences → Tools → Component Update Checker → Manage
  Sources...** — the site is detected automatically from the URL.
  Supported sites:
  - GitHub, GitLab, Codeberg — Releases API, any repository
  - marc2k3.github.io — site-specific page parser (this one site only)
  - SourceForge — RSS feed, works for any project's files folder
  - foobar.hyv.fi — site-specific page parser (this one site only)

  or rely on the shared
  [known-components registry](#remote-registry--既知コンポーネントdb) for
  components that are already listed there
- Also checks Spider Monkey Panel (SMP) and JSplitter packages: packages
  under the profile's `foo_spider_monkey_panel\packages` and
  `foo_uie_jsplitter\packages` folders whose `package.json` has a
  `"source"` key (the package's repository URL) are checked the same way
  as components, using the same supported sites. Packages without a
  `source` key are skipped. In the results they are marked with
  "(package)" after the name. The package files are only read locally
- Fetch latest release info and compare versions (SemVer-aware, including
  pre-releases such as `1.0.0-beta`); shows "unable to compare" instead of
  guessing when version formats don't match
- Manual check ("Check Third-Party Component Updates" in the Help menu, or
  "Check for Updates Now" in Preferences) opens the results window right
  away, showing a progress indicator while components are checked and
  switching to the results list once done; results are sorted with the
  most actionable ones first (updates available, then errors, then
  "unable to compare", then already-current), and each result links to
  its release page
- Automatic check on startup (delayed ~20s, configurable interval of 1–30
  days). By default only pops up when an update is found; this can be
  changed in Preferences to also show communication errors, or to always
  show a result regardless
- Components can be excluded from update checks with **Exclude from
  Checks** in **Manage Sources...** (for example, when several forks share
  one DLL name and the shared registry points at a different one than you
  use). Excluded components are skipped by manual and automatic checks and
  are shown as "(excluded from update checks)" in the Registered list;
  removing the entry checks them again
- Users can propose additions to the shared registry via a
  **Suggest for Shared Registry...** button, which opens a pre-filled pull
  request flow on GitHub — no account setup or API token needed
- An **Open Known-Component Registry...** button in Preferences opens the
  shared registry repository directly in your browser, for browsing the
  full list of already-known components
- Supports Windows dark mode, matching the rest of foobar2000's Preferences
  dialog
- All settings live in **Preferences → Tools → Component Update Checker**

**日本語**

- foobar2000 SDK経由で導入済みコンポーネントを検出(DLL名・表示名・バージョン)
- **Preferences → Tools → Component Update Checker → Manage
  Sources...**で、公開ページのURLを貼り付けるだけでコンポーネントごとに
  登録できる(サイトはURLから自動判定される)。対応サイト:
  - GitHub・GitLab・Codeberg—Releases API、任意のリポジトリに対応
  - marc2k3.github.io—このサイト専用のページパーサー(このサイト限定)
  - SourceForge—RSSフィードベース、どのプロジェクトのファイルフォルダにも対応
  - foobar.hyv.fi—このサイト専用のページパーサー(このサイト限定)

  もしくは、既に
  [共有の既知コンポーネントDB](#remote-registry--既知コンポーネントdb)に
  載っているコンポーネントなら、登録不要でそのまま確認できる
- Spider Monkey Panel(SMP)とJSplitterのパッケージも確認できる: プロファイル内の
  `foo_spider_monkey_panel\packages`と`foo_uie_jsplitter\packages`にある
  パッケージのうち、`package.json`に`"source"`キー(パッケージのリポジトリURL)を
  持つものが、コンポーネントと同じ対応サイトで同じように確認される。
  `source`キーを持たないパッケージは対象外。結果一覧では名前の後ろに
  「(package)」と付く。パッケージのファイルはローカルで読むだけで、
  外部には送らない
- 最新リリース情報を取得しバージョン比較(SemVer準拠、`1.0.0-beta`のような
  prerelease表記にも対応)。表記が読み取れない場合は誤判定せず「比較不能」と表示
- 手動確認(Helpメニューの「Check Third-Party Component Updates」、または
  Preferencesの「Check for Updates Now」)。結果ウィンドウがその場で開き、
  検査中は進捗表示、完了後は結果一覧に切り替わる。結果は対応が必要な順
  (更新あり→エラー→比較不能→最新)にソートされ、各リリースページへの
  リンクをクリックで開ける
- 起動時の自動確認(約20秒遅延実行、間隔は1〜30日で設定可能)。既定では
  更新が見つかったときだけポップアップするが、Preferencesで通信エラーも
  表示する設定や、常に結果を表示する設定に変更できる
- **Exclude from Checks**(**Manage Sources...**内)で、コンポーネントを
  更新確認の対象から外せる(例: 同じDLL名のforkが複数あり、共有DBが自分の
  使っているものと別のforkを指している場合)。除外したコンポーネントは手動確認・
  自動確認のどちらでも確認されず、Registered一覧には「(excluded from update
  checks)」と表示される。エントリを削除すると、再び確認される
- **Suggest for Shared Registry...**ボタンから、共有DBへの追加をユーザー自身が
  提案できる(GitHub上でPull Requestの下書きが自動的に開かれる。アカウント
  設定やAPIトークンは不要)
- Preferencesの**Open Known-Component Registry...**ボタンから、共有DBの
  リポジトリをブラウザで直接開ける。既に登録済みのコンポーネント一覧を
  ブラウズしたいときに使う
- Windowsのダークモードに対応し、foobar2000本体のPreferencesダイアログと
  見た目が揃う
- 設定は**Preferences → Tools → Component Update Checker**に集約

### Explicitly out of scope / 対象外

**English**

- Auto-download, auto-install, auto-replace of component DLLs
- Verifying the safety/quality of any component
- Sending library contents, playback history, or playlists anywhere
- Component identity is based on DLL name (not GUID); the foobar2000 SDK's
  `componentversion` interface does not expose a reliable per-component GUID
- Components that share a DLL name (such as several forks of the same
  component) can't be told apart, so the shared registry checks only the
  first entry listed for a DLL name. To check a specific fork, register it
  in **Manage Sources...**; to stop checking one, use **Exclude from Checks**
- Components distributed only through the foobar2000.org Components page are
  not covered, since that site is not a supported source; foobar2000's
  built-in **Help → Check for components** should be the better tool for
  those
- Site-specific page parsers (currently marc2k3.github.io and
  foobar.hyv.fi) are inherently fragile — if either site's page structure
  changes, checking fails with an explicit error rather than a wrong
  result. SourceForge, by contrast, is supported generically via its RSS
  feed and is not tied to any one project

**日本語**

- コンポーネントDLLの自動ダウンロード・自動インストール・自動置換
- コンポーネントの安全性・品質の保証
- 音楽ライブラリ・再生履歴・プレイリスト等の外部送信
- コンポーネントの識別はDLL名ベース(GUIDではない)。foobar2000 SDKの
  `componentversion`インターフェースからは、信頼できるコンポーネント単位の
  GUIDが取得できないため
- 同じDLL名を使うコンポーネント(同一コンポーネントの複数のforkなど)は区別できないため、
  共有DBで確認されるのは、同DLL名で先に並んでいる1件のみ。特定のforkを確認したい場合は
  **Manage Sources...**で登録する。確認したくない場合は**Exclude from Checks**を使う
- foobar2000.orgのComponentsページでのみ配布されているコンポーネントは対象外。
  このサイトは対応サイトではないため。そちらは、foobar2000本体の
  **Help → Check for components**の方が適していると思われる
- サイト固有のページパーサー(現状marc2k3.github.ioとfoobar.hyv.fi)は
  構造上壊れやすい—対象サイトのページ構造が変わった場合、誤った結果を
  返すのではなく明示的なエラーとして確認失敗を表示する。一方SourceForge
  はRSSフィード経由の汎用対応であり、特定のプロジェクトに依存しない

## Remote Registry / 既知コンポーネントDB

**English**

Components not registered locally are looked up in a shared, static JSON
file maintained at
[foo_component_update_checker-registry](https://github.com/p2ashiura/foo_component_update_checker-registry)
(fetched anonymously from `raw.githubusercontent.com`, no API key or server
involved). Locally registered sources (via **Manage Sources...**)
always take priority over this shared registry. The cache refreshes at most
once every 24 hours; failures fall back silently to the last known-good
cache.

Contributions to the shared registry are welcome — see that repository's
README for details, or use the **Suggest for Shared Registry...** button
inside the component.

**日本語**

ローカルに登録されていないコンポーネントは、
[foo_component_update_checker-registry](https://github.com/p2ashiura/foo_component_update_checker-registry)
で管理されている共有の静的JSONファイルを参照する(`raw.githubusercontent.com`から
匿名取得。APIキーやサーバーは不要)。**Manage Sources...**でローカルに
登録した内容は、常にこの共有DBより優先される。キャッシュは最大24時間に1回まで
更新を試み、失敗時は直近の取得済みキャッシュへ静かにフォールバックする。

共有DBへの投稿は歓迎している。詳細はそちらのリポジトリのREADMEを参照するか、
コンポーネント内の**Suggest for Shared Registry...**ボタンを使うこと。

## Network Usage / 通信について

**English**

This component connects to the internet on its own (to check for updates).
Specifically:

- `api.github.com` — to check installed components' GitHub Releases
- `gitlab.com` — to check installed components' GitLab Releases
- `codeberg.org` — to check installed components' Codeberg Releases
- `marc2k3.github.io` — to check installed components hosted on that site
- `sourceforge.net` — to check installed components' SourceForge project
  file feeds
- `foobar.hyv.fi` — to check installed components hosted on that site
- `raw.githubusercontent.com` — to fetch the shared
  [known-components registry](#remote-registry--既知コンポーネントdb)

No personal data, library contents, playback history, or file paths are
ever sent. Network usage is minimal (small periodic checks), but it does
happen over your own connection — this is disclosed here so there are no
surprises.

**日本語**

このコンポーネントは、更新確認のために自発的にインターネットへ接続する。
具体的には:

- `api.github.com`—導入済みコンポーネントのGitHub Releasesを確認するため
- `gitlab.com`—導入済みコンポーネントのGitLab Releasesを確認するため
- `codeberg.org`—導入済みコンポーネントのCodeberg Releasesを確認するため
- `marc2k3.github.io`—導入済みコンポーネントのうち、当該サイトで配布されて
  いるものを確認するため
- `sourceforge.net`—導入済みコンポーネントのSourceForgeプロジェクトの
  ファイルフィードを確認するため
- `foobar.hyv.fi`—導入済みコンポーネントのうち、当該サイトで配布されて
  いるものを確認するため
- `raw.githubusercontent.com`—共有の
  [既知コンポーネントDB](#remote-registry--既知コンポーネントdb)を取得するため

個人情報・音楽ライブラリの内容・再生履歴・ファイルパス等は一切送信しない。
通信量はごくわずか(小さな定期確認のみ)だが、ユーザー自身の回線を使って
発生するため、事前にここで明示しておく。

## Requirements / 動作環境

- foobar2000 v2.0 or later, 32-bit or 64-bit (foobar2000 1.x is not
  supported; it shows an incompatibility warning and does not load the
  component)
- Windows 10/11

## Building / ビルド方法

**English**

1. Clone this repository.
2. Place the `SDK-2026-10-01` (the official foobar2000 SDK, with the Columns
   UI SDK's `columns_ui-sdk` folder added next to `foobar2000`, `pfc` and
   `libPPUI`) and `WTL10_01_Release` folders alongside
   `foo_component_update_checker.vcxproj`. These are not committed to this
   repository — obtain them separately. The official SDK's projects (`pfc`,
   `foobar2000_SDK`, `foobar2000_component_client`, `shared`) specify the
   Visual Studio 2022 toolset (`v143`), while this project uses `v145`;
   change their `PlatformToolset` to `v145` before building.
3. Open `foo_component_update_checker.slnx` in Visual Studio 2026 (the
   `v145` toolset) and build
   the `Release|x64` configuration (or `Debug|x64` for development).
   `Release|Win32` / `Debug|Win32` are also supported, for building a
   32-bit version of the component.

The solution builds the SDK helper libraries (`pfc`, `foobar2000_SDK`,
`foobar2000_component_client`, `shared`, `columns_ui_sdk`) as build
dependencies before linking the main component.

This project also bundles [nlohmann/json](https://github.com/nlohmann/json)
(single header, `third_party/nlohmann/json.hpp`, MIT License) for parsing
GitHub API responses.

**日本語**

1. このリポジトリをclone
2. `SDK-2026-10-01`(foobar2000公式SDK。`foobar2000`・`pfc`・`libPPUI`と同じ階層に
   Columns UI SDKの`columns_ui-sdk`フォルダを追加したもの)と
   `WTL10_01_Release`フォルダを`foo_component_update_checker.vcxproj`と同じ階層に配置する。
   これらはリポジトリにはコミットしていないため、別途入手すること。
   公式SDKのプロジェクト(`pfc`・`foobar2000_SDK`・`foobar2000_component_client`・
   `shared`)はVisual Studio 2022のツールセット(`v143`)を指定しているのに対し、
   このプロジェクトは`v145`を使うため、ビルド前に`PlatformToolset`を
   `v145`に書き換えること。
3. Visual Studio 2026(`v145`ツールセット)で`foo_component_update_checker.slnx`を開き、
   `Release|x64`構成でビルドする(開発時は`Debug|x64`)。
   32bit版をビルドする場合は`Release|Win32`/`Debug|Win32`にも対応している。

ソリューションは、本体をリンクする前にSDK側のヘルパーライブラリ
(`pfc`, `foobar2000_SDK`, `foobar2000_component_client`, `shared`, `columns_ui_sdk`)
をビルド依存関係としてビルドする。

GitHub APIのレスポンス解析には[nlohmann/json](https://github.com/nlohmann/json)
(単一ヘッダー、`third_party/nlohmann/json.hpp`、MITライセンス)を同梱している。

## Usage / 使い方

**English**

1. Open **Preferences → Tools → Component Update Checker**.
2. Click **Check for Updates Now** — components already listed in the
   [shared registry](#remote-registry--既知コンポーネントdb) will be checked
   automatically, no registration needed.
3. For anything not covered, click **Manage Sources...** and paste the
   component's page URL to associate it. Examples:
   - `https://github.com/owner/repo`
   - `https://gitlab.com/owner/repo`
   - `https://codeberg.org/owner/repo`
   - `https://marc2k3.github.io/component/xxx/`
   - `https://sourceforge.net/projects/<project>/files/<folder>/`
   - `https://foobar.hyv.fi/?view=<component>`
4. For a component you don't want checked (for example, when the shared
   registry points at a different fork than the one you use), select it in
   **Manage Sources...** and click **Exclude from Checks**. To check it
   again, remove the entry from the **Registered** list.
5. Adjust **Automatically check for updates**, **Check interval (days)**,
   and the notification level as needed.
6. Curious what's already in the shared registry? Click **Open
   Known-Component Registry...** to browse it on GitHub.

**日本語**

1. **Preferences → Tools → Component Update Checker**を開く
2. **Check for Updates Now**をクリックする —
   [共有DB](#remote-registry--既知コンポーネントdb)に既に載っている
   コンポーネントは、登録不要でそのまま確認される
3. カバーされていないコンポーネントは、**Manage Sources...**から
   公開ページのURLを貼り付けて紐付ける。例:
   - `https://github.com/owner/repo`
   - `https://gitlab.com/owner/repo`
   - `https://codeberg.org/owner/repo`
   - `https://marc2k3.github.io/component/xxx/`
   - `https://sourceforge.net/projects/<project>/files/<folder>/`
   - `https://foobar.hyv.fi/?view=<component>`
4. 確認したくないコンポーネント(例: 共有DBが自分の使っているものと別の
   forkを指している場合)は、**Manage Sources...**で選んで**Exclude from
   Checks**をクリックする。再び確認したいときは、**Registered**一覧から
   該当のエントリを削除する
5. 必要に応じて**Automatically check for updates**・**Check interval
   (days)**・通知レベルを調整する
6. 共有DBに何が登録されているか気になったら、**Open Known-Component
   Registry...**をクリックしてGitHub上でブラウズできる

## Docs / 関連文書

See [`docs/dev_log.md`](docs/dev_log.md) for development history, design
decisions, and rationale behind them.

開発の経緯・設計判断とその理由については[`docs/dev_log.md`](docs/dev_log.md)を参照。

## License / ライセンス

MIT License. See [`LICENSE`](LICENSE) for the full text.

MITライセンス。全文は[`LICENSE`](LICENSE)を参照。
