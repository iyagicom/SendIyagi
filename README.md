# SendIyagi

**P2P file sharing with no server in the middle — send files and whole folders straight from PC to PC, and chat while you do. Windows and Linux.**

[English](README.md) · [한국어](README_ko.md)

![SendIyagi](sendiyagi2.png)

## Why SendIyagi?

- **Straight from your PC to theirs.** Files travel directly between the two computers — no cloud upload, no size limit from a middleman, no account.
- **Whole folders, structure intact.** Drop a folder in and the receiver gets the same tree.
- **Finds your other PCs by itself.** Computers running SendIyagi on the same network show up automatically; click one and you're connected.
- **Works across the internet too.** UPnP opens the router port for you, and your external IP is shown ready to copy.
- **Big files that survive a bad connection.** The receiver retries on its own, and HTTP upload resumes where it stopped.
- **Talk while you send.** Text and image chat with up to 20 people at once.

## Features

### Transfer
- Direct P2P transfer over TCP — no relay server
- Drag & drop files and folders; folder trees kept as they are
- Several receivers can download at the same time
- Live transfer speed, automatic retry

### Receive from anyone's browser
- Built-in HTTP upload server — anyone can send you files from a web browser
- Chunked, resumable uploads; optional upload key (password)

### Network
- LAN auto-discovery, one-click connect
- UPnP port mapping for internet transfers, external IP display

### Chat
- Text and image chat, up to 20 participants
- Korean / English UI, chosen automatically

![](sendiyagi3.png)

## Download

**[⬇ Latest release](https://github.com/iyagicom/SendIyagi/releases/latest)**

| Your system | File to pick |
|---|---|
| Windows 10 / 11 | [Microsoft Store](https://apps.microsoft.com/search?query=SendIyagi) |
| Ubuntu · Debian | `.deb` |
| Any other Linux | `.AppImage` (run without installing) or `.zip` |

```bash
sudo apt install ./sendiyagi_*_amd64.deb     # Ubuntu / Debian
```

## License

[License](LICENSE) · [Privacy policy](privacy-policy.md)
