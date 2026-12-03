# Page Watch — Support

**Page Watch** is a Stream Deck plugin that watches a web page for you.
Set a URL and a keyword, and the key checks the page on a schedule. When your keyword appears, disappears, or the page's visible text changes, the key sparkles, blinks, and plays a sound. Press the key to open the page.

This page is the support site for the plugin. If something does not work, please check the FAQ below first, then open an Issue in this repository.

## Features

- Three watch modes per key:
  - **Keyword appears** — alert when the keyword shows up on the page
  - **Keyword disappears** — alert when the keyword goes away
  - **Page changes** — alert when the visible text of the page changes (markup-only changes are ignored)
- Blink and sound alerts (each can be turned off)
- Check interval from 30 seconds to 10 minutes
- Runs fully locally: no account, no API key, no cloud service
- English / Japanese property inspector

## Setup

1. Add the **Page Watch** action to a key.
2. Enter the page **URL**.
3. Choose a watch mode. For keyword modes, enter the **keyword** (matching is case-insensitive).
4. Set the check interval and alert options.

## Reading the key

- **WATCH** badge: watching, nothing detected yet.
- **Sparkles + red frame + FOUND / GONE / CHANGED**: detected. Press the key to open the page (this also clears the "page changed" state).
- **ERROR** badge: the page could not be fetched (network problem, page down, or the site blocks automated access). Watching continues and recovers automatically.
- **SET URL**: no URL is set yet.

## FAQ

**The key always shows ERROR.**
The site may block automated access (bot protection) or require a login. Such pages cannot be watched with this plugin. Pages that need JavaScript to render their content may also fail or never trigger.

**"Page changes" triggers too often.**
Some pages contain clocks, counters, or rotating content, so their visible text changes constantly. Use a keyword mode for such pages, or watch a more specific page.

**The sound does not play.**
Check that the alert sound option is on, and check your system audio output device. The plugin plays a short WAV file through the default output.

**Does it work on pages behind a login?**
No. The plugin fetches pages without any login session.

## Privacy

Page Watch runs entirely on your computer. The URLs and keywords you set are stored only in your Stream Deck profile and are never sent anywhere except to the pages you choose to watch.

## Contact

Please open an Issue in this repository for bug reports and questions.

---

# Page Watch — サポート（日本語）

**Page Watch** は、Webページを Stream Deck のキーで見張るプラグインです。
URLとキーワードを設定しておくと、キーが定期的にページを確認し、キーワードが現れた／消えた、またはページの表示テキストが変化したときに、キラキラ＋点滅＋音で知らせます。キーを押すとページが開きます。

不具合がある場合は、まず下のFAQを確認のうえ、このリポジトリの Issue でご連絡ください。

## 監視方法（キーごとに設定）

- **キーワードが現れたら**
- **キーワードが消えたら**
- **ページが変化したら**（表示テキストの変化のみ検知。HTMLだけの変更では反応しません）

## キーの見方

- **WATCH**: 監視中（まだ検知していません）
- **キラキラ＋赤枠＋FOUND / GONE / CHANGED**: 検知しました。キーを押すとページが開きます（「ページが変化したら」の場合は検知状態も解除されます）
- **ERROR**: ページを取得できませんでした（通信の問題、ページの停止、サイト側の自動アクセスブロックなど）。監視は続き、復旧すれば自動で戻ります
- **SET URL**: URLが未設定です

## よくある質問

**ずっと ERROR になる**
サイト側が自動アクセスをブロックしている（Bot対策）か、ログインが必要なページの可能性があります。そのようなページは監視できません。JavaScriptで内容を表示するページも、取得できなかったり検知できなかったりする場合があります。

**「ページが変化したら」が頻繁に反応する**
時計・カウンタ・ローテーション表示など、表示テキストが常時変わるページでは頻繁に反応します。その場合はキーワード方式を使うか、より限定的なページを監視してください。

**音が鳴らない**
設定で通知音がオンになっているか、PCの音声出力先を確認してください。

**ログインが必要なページは監視できますか？**
できません。プラグインはログインセッションなしでページを取得します。

## プライバシー

Page Watch はすべてお使いのPC上で動作します。設定したURLとキーワードは Stream Deck のプロファイル内にのみ保存され、監視対象のページ以外に送信されることはありません。

## お問い合わせ

不具合報告・質問は、このリポジトリの Issue へお願いします。
