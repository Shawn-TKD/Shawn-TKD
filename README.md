<h2 align="center">Hi, I'm Shawn 👋</h2>
<p align="center"><b>AI hardware GTM &amp; product.</b> I take AI gadgets apart down to the BLE protocol and firmware, then turn what I learn into products, launches, and stories.</p>
<p align="center">
  <a href="https://shawn-tkd.github.io"><b>Portfolio</b></a> ·
  <a href="mailto:shawnzhong9@gmail.com">shawnzhong9@gmail.com</a> ·
  <a href="https://mp.weixin.qq.com/mp/appmsgalbum?__biz=Mzg4MjYyMjg4OQ==&action=getalbum&album_id=4406037693063872515">WeChat: 肖恩的部落格 (~12K)</a> ·
  Shenzhen · Open to remote
</p>

---

- 🛠️ **Now:** Co-founder at Everlasting AI (incubated at INNOX Shenzhen) and, part-time, Head of GTM at [CHIU](https://www.chiubalance.com), a bedside sleep companion funded on Kickstarter.
- 🌏 **Before:** Started as a hardware DQE at **Anker**, then nearly 3 years of global go-to-market at **Anker** and **Shokz** (EU, SEA, LATAM, APAC): launches, pricing, channel margin.
- 🔍 **On the side:** I write about consumer electronics, from teardowns to earnings reports (Anker, Insta360, UGREEN, Segway-Ninebot...).
- 💼 **Open to:** AI hardware GTM / product marketing / hardware PM, and hardware-focused venture roles.

## 🔓 "Own Your Device": AI recorder interoperability series

> The hardware never stopped working. Only the app did.
> I bought these devices, and I wanted my recordings back without being locked into a subscription. So I worked out how each one talks, and built open tools that let owners connect from a PC or browser.

| Device | What's inside / what I found | Code | Write-up (CN) |
|---|---|---|---|
| **soundcore Work / Feishu Recording Bean (D3200)** | ECDH + HKDF + AES session; full Web Bluetooth client with local decryption, transcription, ZIP export | [recording-bean-web](https://github.com/Shawn-TKD/recording-bean-web) · [live demo](https://recording-bean-web.pages.dev) | [我把录音豆"越狱"了](https://mp.weixin.qq.com/s/R2xzqQFjovo3h3UPiL7PPg) |
| **DingTalk A1** | Per-device `deviceSecret` + AES-128-CBC challenge-response; read-only download, DTYJ → Ogg/Opus | [dingtalk-a1-pc-tools](https://github.com/Shawn-TKD/dingtalk-a1-pc-tools) | [我把 dingtalk A1 也"越狱"了](https://mp.weixin.qq.com/s/9xUKxjVZ59TTj6dXor0dww) |
| **PLAUD Note Pro / NotePin S** | RSA-2048 SN signature + ChaCha20-Poly1305; long-term offline PC sessions via the official SDK bootstrap, no auth bypass | [plaud-direct-pc-research](https://github.com/Shawn-TKD/plaud-direct-pc-research) | [我把 PLAUD 也"越狱"了](https://mp.weixin.qq.com/s/cgSotazlBoBzeSNfeH-ZZg) |
| **GetSeed AI Card (GSC10)** | BES best1306p; complete BLE command table and firmware analysis; plaintext Ogg Opus, plus a privacy assessment | [getseed-ble-protocol](https://github.com/Shawn-TKD/getseed-ble-protocol) | [我把得到录音卡"越狱"了](https://mp.weixin.qq.com/s?__biz=Mzg4MjYyMjg4OQ==&mid=2247484952&idx=1&sn=4cdf5cecb6ffaf3a89f34dbd5d648d39) |
| **Looki L1** | Bluetooth control + hotspot media download; "a phone without a screen inside a camera shell" | [looki-pc-sdk](https://github.com/Shawn-TKD/looki-pc-sdk) | [Looki L1 拆解报告](https://mp.weixin.qq.com/s?__biz=Mzg4MjYyMjg4OQ==&mid=2247484906&idx=1&sn=af1db2dd0d3b0ff27487e056bb785138) |

📘 Method: [硬件从未停止工作，停止工作的只是那个 App](https://mp.weixin.qq.com/s?__biz=Mzg4MjYyMjg4OQ==&mid=2247484957&idx=1&sn=9c7de24b397e7b8ae715e1638d5c0c48) is a step-by-step guide to AI-assisted BLE reverse engineering, from btsnoop capture to a working client.

**Ground rules:** owner-controlled devices only · official SDK first ("use the door before picking the lock") · read-only by default · no vendor firmware or keys redistributed · no unbind / OTA / factory-reset controls in public tools.

## 🧪 Things I build

| Project | What it is |
|---|---|
| [**memory-bread**](https://github.com/Shawn-TKD/memory-bread) | Open-source e-paper AI voice-note card (ESP32-S3): offline WAV → ASR → LLM summary → MCP notes. Bring your own model, no subscription. [Story](https://mp.weixin.qq.com/s?__biz=Mzg4MjYyMjg4OQ==&mid=2247484830&idx=1&sn=49fd4432f94db1e434482efa3b163c9f) |
| [**Fiona**](https://fiona-web-production-f2a49b7e.up.railway.app/) | Embodied robot head (19 servos, 6-DoF Stewart neck) that hosts a podcast as a sci-fi android character, with LLM-driven speech and facial choreography. Built with Dax at **AdventureX 2026** (D-Robotics track award). [Story](https://mp.weixin.qq.com/s?__biz=Mzg4MjYyMjg4OQ==&mid=2247484821&idx=1&sn=4fb9bbf8a601f8e871a4c96bd61b7fba) |
| [**FuntechLab · Daydreamer**](https://github.com/Shawn-TKD/FuntechLab) | Heart-rate-triggered Insta360 capture that re-imagines your day as an AI-generated story. Insta360 **BOLD MAKER 2026**. |
| [**echo**](https://github.com/Shawn-TKD/echo) | AI social agent Chrome extension (X / Weibo / Xiaohongshu / LinkedIn), built at Flux Hackathon S2. |
| [**aeterna_**](https://github.com/Shawn-TKD/aeterna_) | End-to-end encrypted digital will and time-locked data escrow. |

## ✍️ Selected writing (Chinese)

- [追觅、大疆、安克，以及晚点的三篇 PR](https://mp.weixin.qq.com/s/ufj8rAygde8g85H62iTAfA): 70K+ reads, quoted by Huxiu / TMTPost / 36Kr
- [韶音的七十二绝技](https://mp.weixin.qq.com/s?__biz=Mzg4MjYyMjg4OQ==&mid=2247484493&idx=1&sn=832da2780a39cf9d5b76d8416cd33018) · [安克 2026 三季报解析](https://mp.weixin.qq.com/s?__biz=Mzg4MjYyMjg4OQ==&mid=2247485016&idx=1&sn=962063beaf7acb0c0d39e4b7fefaaf65) · [算法圈养、订阅焦虑，以及录音卡片](https://mp.weixin.qq.com/s?__biz=Mzg4MjYyMjg4OQ==&mid=2247484510&idx=1&sn=0e8e8a0c7a5427f8b6dfbd9ec054c88d)
- [去参加黑客松吧，年轻人](https://mp.weixin.qq.com/s?__biz=Mzg4MjYyMjg4OQ==&mid=2247485028&idx=1&sn=fa6d8fb48959dd5edb40364f9875db4e) · [AdventureX 是我的火人节](https://mp.weixin.qq.com/s?__biz=Mzg4MjYyMjg4OQ==&mid=2247484821&idx=1&sn=4fb9bbf8a601f8e871a4c96bd61b7fba)

<sub>Projects here are independent interoperability research on hardware I own. Not affiliated with any vendor mentioned.</sub>
