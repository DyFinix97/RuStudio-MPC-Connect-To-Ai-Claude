# RuStudio-MPC-Connect-To-Ai-Claude
How do Connect RuStudio Connect to Ai Claude?

# Connect RuStudio (Android) to Claude with MCP

Control RuStudio on your Android phone from Claude on a Windows PC.

```
Claude  ->  Windows PC  ->  adb forward  ->  RuStudio MCP server (phone)
```

Tested with RuStudio MCP server 1.1.0.

## Requirements

- Android phone with RuStudio installed
- Windows PC
- [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) (for `adb`)
- For Claude Desktop: [Node.js](https://nodejs.org)
- For claude.ai on the web: `cloudflared` (`winget install --id Cloudflare.cloudflared`)

## 1. Start the MCP server on the phone

1. Open RuStudio and **sign in**.
2. Open a place.
3. Tap **MCP** in the top bar.
4. Check for a green dot and `Listening on 127.0.0.1:44755`.
5. Find your token in the MCP panel. Keep it private.

Keep RuStudio **on screen**. If it goes to the background, tools fail with:

```
Rustudio is backgrounded on Android; bring it to the foreground before calling MCP tools.
```

## 2. Connect the phone to the PC

Enable Developer options (tap **Build number** 7 times), then choose USB **or** Wi-Fi.

Open Command Prompt in the `platform-tools` folder:

```bat
cd %USERPROFILE%\Downloads\platform-tools
```

### Option A: USB

1. Turn on **USB debugging**.
2. Plug in the cable and tap **Allow** on the phone.

```bat
adb devices
adb forward tcp:44755 tcp:44755
```

### Option B: Wi-Fi (Android 11 or newer)

The phone and PC must be on the same Wi-Fi. Turn on **Wireless debugging**.

First time only, tap **Pair device with pairing code** and keep the popup open:

```bat
adb pair PHONE_IP:PAIRING_PORT
```

Type the 6-digit code when asked.

Every time you reconnect, use the **IP address & Port** from the main Wireless debugging screen. This port is different from the pairing port and can change.

```bat
adb connect PHONE_IP:PORT
adb devices
adb forward tcp:44755 tcp:44755
```

If both USB and Wi-Fi are connected, use `adb -d forward ...` for USB.

## 3. Test the server

Replace `YOUR_TOKEN`:

```bat
curl -i -X POST http://127.0.0.1:44755/mcp -H "Authorization: Bearer YOUR_TOKEN" -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{\"protocolVersion\":\"2025-03-26\",\"capabilities\":{},\"clientInfo\":{\"name\":\"test\",\"version\":\"1.0\"}}}"
```

`HTTP/1.1 200 OK` with `"name":"rustudio"` means it works.

## 4. Connect Claude

Pick **one** method.

### Option A: Claude Desktop (no public URL)

Go to **Settings > Developer > Edit Config** and add:

```json
{
  "mcpServers": {
    "rustudio": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "http://127.0.0.1:44755/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer YOUR_TOKEN" }
    }
  }
}
```

If the file already has `mcpServers`, add only the `rustudio` entry. Quit Claude Desktop completely, then open it again.

### Option B: Claude Code

```bat
claude mcp add --transport http rustudio http://127.0.0.1:44755/mcp --header "Authorization: Bearer YOUR_TOKEN"
claude mcp list
```

### Option C: claude.ai on the web

claude.ai cannot reach `127.0.0.1`, so you need a public tunnel. Keep this window open:

```bat
cloudflared tunnel --url http://127.0.0.1:44755
```

Then open [Connectors](https://claude.ai/customize/connectors) and add a custom connector:

| Field | Value |
|---|---|
| URL | `https://YOUR-TUNNEL.trycloudflare.com/mcp` |
| Authentication | No sign-in |
| Request header name | `authorization` |
| Request header value | `Bearer YOUR_TOKEN` |

Notes:

- The tunnel address **changes every time** you restart `cloudflared`. Remove the old connector and add the new address.
- The free plan allows one custom connector.
- Request headers are in beta and may not appear on every account.

## After restarting the PC

1. Open RuStudio and check that MCP is green.
2. Run `adb connect` (Wi-Fi only), then `adb forward tcp:44755 tcp:44755`.
3. Web only: start `cloudflared` again and update the connector.

## Troubleshooting

| Problem | Fix |
|---|---|
| `device offline` | `adb disconnect`, `adb kill-server`, toggle Wireless debugging, connect again |
| `failed to connect` / `actively refused` | Use the current port from the main Wireless debugging screen |
| `protocol fault` while pairing | Check you used the pairing port in the command and the 6-digit code at the prompt |
| `401` | Wrong or missing token. Include `Bearer ` before it |
| Empty reply / connection reset | Open RuStudio, check MCP, run `adb forward` again |
| "backgrounded on Android" | Bring RuStudio to the foreground |
| Connector needs reconnect | Sign in to RuStudio, check the tunnel and token, then reconnect |

## Security

- Never commit or share your token. Use `YOUR_TOKEN` in screenshots and docs.
- Anyone with your tunnel URL and token can change your game.
- Press `Ctrl + C` to stop the tunnel when you finish.
- If a token leaks, replace it if RuStudio offers that option.
