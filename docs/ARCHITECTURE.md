# Architecture

## Proposed layers

- **Presentation:** Jetpack Compose screens, reusable components, navigation, and UI state.
- **Domain:** browser actions and use cases such as open URL, create tab, bookmark page, and enqueue download.
- **Browser engine:** GeckoView session and runtime integration, navigation delegates, permission delegates, and web content lifecycle.
- **Data:** repositories backed by Room and DataStore where appropriate.
- **Platform:** Android notifications, DownloadManager or a carefully managed downloader, package-installer hand-off, Credential Manager, and intents.

## Key boundaries
- Compose UI should not directly own GeckoView internals.
- Browser sessions should be scoped and disposed with explicit lifecycle rules.
- Private sessions must not write normal browsing history or persistent cookies.
- Downloads should be modeled independently of a screen so they can continue when UI is backgrounded.
- Secrets and authentication material must not be stored in ordinary preferences.

## Suggested package structure
\`\`\`text
app/src/main/java/<package>/
  app/
  core/
    common/
    database/
    network/
    design/
  feature/
    home/
    browser/
    tabs/
    bookmarks/
    history/
    downloads/
    settings/
    privacy/
  domain/
  data/
  platform/
\`\`\`

This is a proposed structure; adapt it to actual module boundaries once implementation begins.
