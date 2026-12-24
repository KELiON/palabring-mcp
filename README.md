# Palabring for AI assistants

[Palabring](https://www.palabring.app) is an iPhone app for learning vocabulary with spaced repetition, in English, Spanish, Russian, German, French, Italian, Portuguese and Dutch. This repository holds the files that connect Palabring to ChatGPT, Claude, Cursor and other apps that support the Model Context Protocol (MCP). The server is hosted by Palabring, so there is nothing to install or run.

- **Server URL:** `https://api.palabring.app/mcp` (Streamable HTTP, OAuth sign-in with a code from the app)
- **Docs:** https://www.palabring.app/mcp
- **App:** [Palabring on the App Store](https://apps.apple.com/app/apple-store/id6574508945?pt=127217833&ct=github-palabring-mcp&mt=8)

## What your assistant can do

- See your language pairs
- Add words with translations, many at once, each with an example sentence from your chat
- List and search your words
- Remove a word (the assistant asks you first)
- Run a flashcard review of the words that are due, one word at a time, and grade each answer (again, hard, good, easy) so the next review is scheduled the same way as in the app
- Show your stats for the last 30 days: words added, reviewed and learned

Everything syncs with the Palabring app.

## Before you connect

- Palabring on iPhone with at least one language pair. No separate account is needed.
- When the assistant opens the Palabring sign-in page, open the app, go to **Profile → Connect Apps** and enter the code shown there. If you set an email and password in the app, you can sign in with those instead. Then choose **Allow**.

## Connect

**Claude** (web, desktop and mobile): Settings → Connectors → Add custom connector. Name it Palabring, paste the server URL, choose Add, then Connect. Sign in and choose Allow.

**ChatGPT:** Settings → Apps → Advanced settings → turn on Developer mode. Back in Apps, choose Create, name it Palabring, paste the server URL and pick OAuth. Sign in and choose Allow, then turn Palabring on from the + menu in a chat.

**Claude Code:**

```sh
claude mcp add --transport http palabring https://api.palabring.app/mcp
```

Then type `/mcp` and sign in. Or install it as a plugin, which also adds a `/palabring:review` skill for a daily flashcard review:

```
/plugin marketplace add KELiON/palabring-mcp
/plugin install palabring@palabring
```

**Cursor:** [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=palabring&config=eyJ1cmwiOiJodHRwczovL2FwaS5wYWxhYnJpbmcuYXBwL21jcCJ9), or add the server URL under Settings → MCP.

**Kiro:** [Add to Kiro](https://kiro.dev/launch/mcp/add?name=palabring&config=%7B%22url%22%3A%22https%3A%2F%2Fapi.palabring.app%2Fmcp%22%7D), then sign in when Kiro asks.

**VS Code:**

```sh
code --add-mcp '{"name":"palabring","type":"http","url":"https://api.palabring.app/mcp"}'
```

**Other clients:** add a remote MCP server with this configuration. Sign-in is discovered from the server.

```json
{
  "mcpServers": {
    "palabring": { "url": "https://api.palabring.app/mcp" }
  }
}
```

## Example prompts

- Add the new words from this article to my Spanish vocabulary.
- Quiz me on my due Palabring words.
- Make 10 words for ordering at a restaurant in Italian and add them to Palabring.
- Do I already have "aunque" in my Spanish words?
- How many words did I review this week?

## Privacy

- An assistant gets access only after you sign in and choose Allow, and only to the account you signed in with.
- It can read your language pairs, words, translations, review progress and stats, and it can add and remove words and record reviews.
- Palabring doesn't see your conversation with the assistant, only the requests the assistant sends to Palabring. A request to add a word can include one sentence from the chat as its example.
- Disconnect an assistant in its settings at any time. To revoke every connection or delete your data, email contact@palabring.app.

Full policy: https://www.palabring.app/privacy#ai-assistants

## Support

contact@palabring.app · https://www.palabring.app/contact

## License

The files in this repository are MIT licensed. The Palabring app and server are not open source.
