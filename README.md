### Hi there, I'm Oleg Klenitsky (adminkov) 👋

**Engineer-designer-technologist of electronic computing machines** from Minsk, Belarus.  
I build self-contained, zero-bloat plugins for WordPress with a focus on client-side execution, native PHP 8+ architecture, and real-time media technologies.

---

### 🚀 Featured WordPress Plugins

| Plugin | Description | Latest Release | WordPress.org |
| :--- | :--- | :---: | :---: |
| **[LiteWebSynth](https://github.com/adminkov7/litewebsynth)** | Browser-based GM/GS/XG synthesizer, multi-track MIDI sequencer, sheet music viewer & local AI Audio-to-MIDI converter (Web Audio API + TensorFlow.js). | [![Release](https://img.shields.io/badge/Release-v2.0.0-blue)](https://github.com/adminkov7/litewebsynth/releases/tag/v2.0.0) | [Plugin Page](https://wordpress.org/plugins/litewebsynth/) |
| **[WP-WebRTC2](https://github.com/adminkov7/wp-webrtc2)** | Self-contained P2P video conferencing, screen sharing, file transfer & interactive whiteboard with zero external signaling servers (native PHP STUN + SSE). | [![Release](https://img.shields.io/badge/Release-v2.0.0-blue)](https://github.com/adminkov7/wp-webrtc2/releases/tag/v2.0.0) | [Plugin Page](https://wordpress.org/plugins/wp-webrtc2/) |
| **[SiteWatchman](https://github.com/adminkov7/adminkov7/blob/main/README.md)** | Lightweight system administration, security telemetry, token-level PHP file validator (`token_get_all`) & `wp-cron` manager. Without a console. | [![Release](https://shields.io/badge/Release-v1.0.0-blue)](https://github.com/adminkov7/adminkov7/blob/main/README.md) | [Plugin Page](https://wordpress.org/plugins/sitewatchman/) |
| **[SiteWatchman Pro](https://github.com/adminkov7/sitewatchman)** | Lightweight system administration, security telemetry, token-level PHP file validator (`token_get_all`) & `wp-cron` manager. With a console.| [![Release](https://shields.io/badge/Release-v1.0.0-blue)](https://github.com/adminkov7/sitewatchman/releases/tag/v1.0.0) | [Plugin Page](https://adminkov.bcr.by/support/) |

---

### 🛠 Core Engineering Principles
* **Zero External Server Bloat:** All DSP audio synthesis, ML inference, and P2P signaling run natively in the browser or directly via lightweight PHP 8+ modules.
* **Dependency-Free Codebase:** Clean, modular PHP & Vanilla JavaScript without heavy Composer or npm dependency chains.

---

### ⚖️ Architectural Limitations & Trade-offs

Choosing a dependency-free, self-contained architecture involves deliberate engineering trade-offs. These plugins are built for autonomy and predictability rather than hyperscale cloud orchestration:

- **LAMP/LEMP Concurrency Ceiling (WP-WebRTC2 & SiteWatchman):** Standard PHP-FPM workers are not designed for thousands of simultaneous long-lived Server-Sent Events (SSE) connections or high-frequency `.htaccess` rewrites. While this runs effortlessly out of the box on shared and VPS hosting for small-to-medium teams, high-concurrency deployments should pair it with an external TURN server and edge-level rate limiting (e.g., Nginx or Cloudflare).
- **Signature-Based WAF Boundaries (SiteWatchman):** The pure PHP Attack Analyzer uses a deterministic regex matrix and multi-pass URL decoding to block common scanners, brute-force floods, and injection vectors with zero external latency. However, it is not a replacement for deep behavioral analysis or full OWASP Core Rule Set (CRS) engines like ModSecurity when facing targeted zero-day obfuscation.
- **Client-Side Hardware Dependency (LiteWebSynth):** Offloading multi-threaded WebAudio synthesis and TensorFlow.js Audio-to-MIDI inference to the browser eliminates server GPU/CPU load and preserves user privacy, but real-time DSP performance depends directly on the visitor's local CPU and browser AudioWorklet support.
- **Mesh Topology Limits (WP-WebRTC2):** True peer-to-peer WebRTC without an SFU (Selective Forwarding Unit) media server avoids recurring infrastructure costs and ensures end-to-end privacy, making it ideal for 1-on-1 calls and small group sessions rather than large multi-hundred-participant webinars.

---
### 📚 Engineering Deep-Dive Series: *Zero-Bloat Engineering in WordPress*

Explore my four-part technical series on architectural decisions and low-level implementations (full index on [DEV Community](https://dev.to/adminkov7/zero-bloat-engineering-in-wordpress-how-i-built-p2p-video-conferencing-a-browser-midi-daw-and-4g5i)):

1. **Overview:** [P2P Video Conferencing, Browser MIDI DAW & Token-Level Security](https://dev.to/adminkov7/zero-bloat-engineering-in-wordpress-how-i-built-p2p-video-conferencing-a-browser-midi-daw-and-4g5i)
2. **LiteWebSynth:** [Under the Hood of a Browser DAW & SoundFont Engine](https://dev.to/adminkov7/under-the-hood-of-a-browser-daw-building-a-three-thread-midi-synthesizer-soundfont-engine-2b3m)
3. **WP-WebRTC2:** [WebRTC Without External Signaling Servers](https://dev.to/adminkov7/webrtc-without-external-signaling-servers-under-the-hood-of-wp-webrtc2-1842)
4. **SiteWatchman Pro:** [Zero-Bloat WAF & Pure PHP Attack Analyzer](https://dev.to/adminkov7/zero-bloat-waf-in-wordpress-building-a-pure-php-attack-analyzer-ips-engine-549m)

*Also available on [Hashnode](https://adminkovhashnodedev.hashnode.dev/zero-bloat-engineering-in-wordpress-how-i-built-p2p-video-conferencing-a-browser-midi-daw-and-token-level-security-without-external-servers) and [Medium](https://medium.com/@klenitskiy.oleg/zero-bloat-engineering-in-wordpress-how-i-built-p2p-video-conferencing-a-browser-midi-daw-and-4edb7301a1ae?postPublishedType=initial).*

---

### 🌐 Links & Support
* **Website & Documentation:** [https://adminkov.bcr.by](https://adminkov.bcr.by)
* **Support Portal:** [https://adminkov.bcr.by/support](https://adminkov.bcr.by/support/)
* **Email:** klenitskiy.oleg@mail.ru
