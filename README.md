<div align="center">
  
  <!-- Minimal elegant banner -->
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a1a2e,100:4a1a5e&height=180&section=header&text=Velvet&fontSize=80&fontColor=e0c3fc&fontAlignY=45&desc=quiet%20%C2%B7%20smooth%20%C2%B7%20free&descAlignY=70&descSize=20&animation=twinkling" width="100%" />

  <br/>

  <!-- Badges -->
  <p>
    <img src="https://img.shields.io/badge/price-free-4a1a5e?style=for-the-badge" alt="price" />
    <img src="https://img.shields.io/badge/version-1.0.0-8e44ad?style=for-the-badge" alt="version" />
    <img src="https://img.shields.io/badge/status-active-brightgreen?style=for-the-badge" alt="status" />
    <img src="https://img.shields.io/badge/license-MIT-c9b6e4?style=for-the-badge" alt="license" />
  </p>

  <h3>🟣 Velvet VPN</h3>
  <p><i>Premium feel. Zero price.</i></p>

  <p>
    <a href="#-quick-start">Quick Start</a> ·
    <a href="#-features">Features</a> ·
    <a href="#-configurations">Configurations</a> ·
    <a href="#-faq">FAQ</a>
  </p>
</div>

---

## 📖 About the Project

**Velvet VPN** is a free VPN with a premium feel. Smooth, silent, and elegant — it connects quietly and stays out of your way. No subscription, no ads, no data caps, no premium tier. Just clean configs that work.

> 🟣 **Our promise:** premium feel, zero price.

The repository bundles ready-to-use configurations for **VLESS + Reality, Trojan, WireGuard, and Shadowsocks**, along with simple setup guides and scripts that keep your subscriptions fresh automatically.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🟣 **Premium feel** | Minimal, elegant setup — no clutter |
| 🆓 **100% free** | Every feature, server, and protocol, no paywall |
| 🚀 **Fast nodes** | Curated servers with low ping |
| 🔒 **Modern encryption** | VLESS + XTLS Reality, Trojan, WireGuard, Shadowsocks |
| 🧩 **Cross-platform** | Windows, macOS, Linux, Android, iOS |
| 🔄 **Auto-update** | One-command subscription refresh |
| 🕵️ **No logs** | Zero traffic logging, zero registration |

---

## ⚡ Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/username/velvet-vpn.git
cd velvet-vpn
2. Pick your client
Platform	Recommended client	Link
🪟 Windows	v2rayN / NekoRay	Download
🍎 macOS	V2Box / FoXray	Download
🐧 Linux	NekoBox / v2rayA	Download
🤖 Android	v2rayNG / NekoBox	Download
📱 iOS	Streisand / FoXray	Download
3. Import your subscription
Copy a link from subscriptions.md and paste it into your client:

text
vless://...#Velvet-Node-01
4. Connect and enjoy 🌐
⚠️ Important: configurations are provided "as is" for personal and educational use. Comply with the laws of your country.

📂 Repository Structure
text
velvet-vpn/
├── configs/             # Ready-made configs by protocol
│   ├── vless/
│   ├── trojan/
│   ├── shadowsocks/
│   └── wireguard/
├── scripts/             # Subscription auto-update scripts
├── docs/                # Detailed guides
├── subscriptions.md     # Current subscription links
└── README.md
🛠 Configurations
<details> <summary><b>VLESS + XTLS Reality</b> — recommended</summary>
Protocol: VLESS

Transport: tcp + XTLS Reality

Port: 443

Obfuscation: TLS 1.3

Ping: ~30–60 ms (Europe)

</details><details> <summary><b>Trojan</b> — compatibility and reliability</summary>
Protocol: Trojan

Transport: grpc

Port: 443

Obfuscation: HTTPS

</details><details> <summary><b>WireGuard</b> — maximum speed</summary>
Protocol: WireGuard

Port: 51820/UDP

Ideal for streaming and gaming

</details><details> <summary><b>Shadowsocks</b> — lightweight and simple</summary>
Protocol: Shadowsocks 2022

Cipher: chacha20-ietf-poly1305

Port: 8388

</details>
❓ FAQ
<details> <summary><b>Is it really free?</b></summary>
Yes. No ads, no data selling, no premium tier. The project runs on community effort and voluntary donations.

</details><details> <summary><b>Do you keep logs?</b></summary>
No. We do not log traffic and do not require registration.

</details><details> <summary><b>Why "Velvet"?</b></summary>
Because it should feel smooth and effortless — like a premium service, but free.

</details><details> <summary><b>Can I use it on a router?</b></summary>
Yes, WireGuard and Shadowsocks configurations work on OpenWrt and Keenetic.

</details>
🤝 Support & Contributions
⭐ Star the repository — it's the best motivation!

🐛 Found a bug? Open an Issue.

💡 Got an idea? Create a Pull Request.

💬 Discussions — in the Discussions section.

⚖️ License
Distributed under the MIT license. See LICENSE for details.

<div align="center"> <img src="https://capsule-render.vercel.app/api?type=rect&color=0:4a1a5e,100:1a1a2e&height=100&section=footer" width="100%" />
<sub>Velvet VPN · 2025 · quiet · smooth · free</sub>

</div> ```
