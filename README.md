<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png" />
    <img src="assets/banner-dark.png" width="100%" alt="dadada98hu — Native macOS craft, local-first AI tools, and open source" />
  </picture>
</p>

Independent macOS & iOS engineer building native Swift utilities and local-first AI tools with zero telemetry and 8-language support.

- **Flagship Product**: [**Raydock**](https://raydock.app) — native multi-AI & agent workspace for Apple devices
- **Social**: [X `@dadada98hu`](https://x.com/dadada98hu) · [Bluesky `@dadada98hu.bsky.social`](https://bsky.app/profile/dadada98hu.bsky.social) · [Homebrew Tap](https://github.com/dadada98hu/homebrew-tap)

### Open-Source Tools

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/dadada98hu/edge-pad">
        <img src="https://raw.githubusercontent.com/dadada98hu/edge-pad/main/docs/assets/hero-preview.png" alt="EdgePad preview" />
      </a>
      <br /><br />
      <strong><a href="https://github.com/dadada98hu/edge-pad">EdgePad</a></strong>
      &nbsp;<a href="https://github.com/dadada98hu/edge-pad/releases"><img src="https://img.shields.io/github/v/release/dadada98hu/edge-pad?style=flat-square&label=&color=0ea5e9" alt="EdgePad release" /></a>
      <br />
      Slide Mac trackpad edges for brightness, volume &amp; precision scroll with direct Taptic Engine mechanical detents and a notch-aware pill HUD.
      <br /><br />
      <sub>Universal macOS 15+ (Apple silicon &amp; Intel) · Swift 6 · 0 deps · 8 languages</sub>
      <br />
      <sub><a href="https://dadada98hu.github.io/edge-pad/">Website</a> · <a href="https://github.com/dadada98hu/edge-pad/blob/main/README.zh-CN.md">简体中文</a> · <code>brew install --cask dadada98hu/tap/edge-pad</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/dadada98hu/x-post-stamper">
        <img src="https://raw.githubusercontent.com/dadada98hu/x-post-stamper/main/docs/assets/demo-preview.png" alt="X Post Stamper preview" />
      </a>
      <br /><br />
      <strong><a href="https://github.com/dadada98hu/x-post-stamper">X Post Stamper</a></strong>
      &nbsp;<a href="https://github.com/dadada98hu/x-post-stamper/releases"><img src="https://img.shields.io/github/v/release/dadada98hu/x-post-stamper?style=flat-square&label=&color=0ea5e9" alt="X Post Stamper release" /></a>
      <br />
      Dims X engagement-bait, clout-chasing quotes &amp; wallet scams to 36% while keeping primary sources crisp. Works out of the box offline (no API key required) or with BYOK AI.
      <br /><br />
      <sub>Chrome · Edge · Firefox · Safari · MV3 · Ollama / OpenAI / Gemini · 8 languages</sub>
      <br />
      <sub><a href="https://dadada98hu.github.io/x-post-stamper/">Website</a> · <a href="https://github.com/dadada98hu/x-post-stamper/blob/main/README.zh-CN.md">简体中文</a> · <a href="https://github.com/dadada98hu/x-post-stamper/releases">Releases</a></sub>
    </td>
  </tr>
</table>

Also maintaining [**homebrew-tap**](https://github.com/dadada98hu/homebrew-tap) for official Homebrew Cask distribution (`brew tap dadada98hu/tap`).

### Selected Upstream Contributions

- [**vinta/awesome-python**](https://github.com/vinta/awesome-python) — removed stale PyPI override drift and added regression guard ([#3480](https://github.com/vinta/awesome-python/pull/3480))
- [**rxhanson/Rectangle**](https://github.com/rxhanson/Rectangle) — completed Simplified Chinese (`zh-Hans`) localization for Layout Helper and macOS 27.3 permissions ([#2009](https://github.com/rxhanson/Rectangle/pull/2009))
- [**Minireel/HGhub**](https://github.com/Minireel/HGhub) — fixed iOS landscape exit orientation & next-episode prefetch TTL/retry bugs ([#181](https://github.com/Minireel/HGhub/pull/181), [#202](https://github.com/Minireel/HGhub/pull/202))
- [**hejingzhouai/geminidock**](https://github.com/hejingzhouai/geminidock) — fixed `fair_lock` SIGTERM self-deadlock, MCP/setup path hardening, and Colab process-group cleanup ([#26](https://github.com/hejingzhouai/geminidock/pull/26), [#27](https://github.com/hejingzhouai/geminidock/pull/27), [#29](https://github.com/hejingzhouai/geminidock/pull/29), [#30](https://github.com/hejingzhouai/geminidock/pull/30))
- [**aglose/apksim**](https://github.com/aglose/apksim) — seeded host ABI / `VMRuntime` ISA, added native `system_properties` NULL & PCM `AudioRecord` tests, and fixed class-level `@Ignore` ([#1069](https://github.com/aglose/apksim/pull/1069), [#1115](https://github.com/aglose/apksim/pull/1115), [#1551](https://github.com/aglose/apksim/pull/1551), [#1635](https://github.com/aglose/apksim/pull/1635))

<details>
<summary>More merged upstream PRs (LenoLang, CellDock, go-music-dl, OPPO-Pad-Mini-macOS, PerPay)</summary>

- [**cheng8214/LenoLang**](https://github.com/cheng8214/LenoLang) & [**LenoMoudleSrc**](https://github.com/cheng8214/LenoMoudleSrc) — Apple Silicon ARM64 FFI fixes and macOS Universal `.dylib` build & runtime integration ([#8](https://github.com/cheng8214/LenoLang/pull/8), [#9](https://github.com/cheng8214/LenoLang/pull/9), [LenoMoudleSrc#1](https://github.com/cheng8214/LenoMoudleSrc/pull/1))
- [**celldock/celldock-for-mac**](https://github.com/celldock/celldock-for-mac) — GitHub Actions CI & templates, SwiftUI build fix, and SIM ICCID traffic baseline reset ([#32](https://github.com/celldock/celldock-for-mac/pull/32), [#33](https://github.com/celldock/celldock-for-mac/pull/33), [#34](https://github.com/celldock/celldock-for-mac/pull/34))
- [**GuangYiDing/OPPO-Pad-Mini-macOS-Release**](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release) — log sanitizer IPv6/home redaction and `OPDTuneView` / `opd-tuned` telemetry consistency ([#39](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/pull/39), [#209](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/pull/209))
- [**guohuiyuan/go-music-dl**](https://github.com/guohuiyuan/go-music-dl) — optional `.elrc` word-by-word lyrics export and Docker Compose project-name update fix ([#337](https://github.com/guohuiyuan/go-music-dl/pull/337), [#338](https://github.com/guohuiyuan/go-music-dl/pull/338))
- [**Mashiro0619/PerPay**](https://github.com/Mashiro0619/PerPay) — macOS temp path, `realpath`, and high-concurrency loopback test fixes ([#15](https://github.com/Mashiro0619/PerPay/pull/15))

</details>

---

<sub>Try an app, open an issue, or browse <a href="https://github.com/dadada98hu/x-post-stamper/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22">good first issues</a> — bug reports and minimal PRs are always welcome.</sub>
