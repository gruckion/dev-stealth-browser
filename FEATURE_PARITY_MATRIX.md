# Stealth Browser Feature Parity Matrix

Exhaustive comparison of stealth browser approaches for the dev-stealth-browser project.

---

## Legend

| Symbol | Meaning |
|--------|---------|
| ✅ | Native/Full Support |
| 🔌 | Requires Plugin/Extension |
| ⚙️ | Manual Configuration Required |
| ⚠️ | Partial/Limited Support |
| ❌ | Not Supported |

---

## 1. Core Anti-Detection Techniques

| Feature | stealth-browser-mcp (nodriver) | Patchright | playwright-extra + stealth | dev-browser (current) |
|---------|-------------------------------|------------|---------------------------|----------------------|
| **No `navigator.webdriver` property** | ✅ Native | ✅ Native | 🔌 Plugin | ❌ Exposed |
| **No `Runtime.enable` CDP leak** | ✅ CDP-minimal design | ✅ Patched | ❌ Exposed | ❌ Exposed |
| **No `Console.enable` leak** | ✅ Not used | ✅ Disabled | ❌ Exposed | ❌ Exposed |
| **No `--enable-automation` flag** | ✅ Native | ✅ Removed | ⚙️ Manual | ❌ Present |
| **`--disable-blink-features=AutomationControlled`** | ✅ Native | ✅ Added | ⚙️ Manual | ❌ Missing |
| **No HeadlessChrome in User-Agent** | ✅ Native | ✅ Native | 🔌 Plugin | ❌ Present |
| **Real browser process (not instrumented)** | ✅ Native | ⚠️ Patched Playwright | ⚠️ Still Playwright | ❌ Standard Playwright |
| **No WebDriver protocol artifacts** | ✅ Native | ⚠️ Reduced | ⚠️ Reduced | ❌ Present |

---

## 2. Browser Fingerprint Evasions

| Feature | stealth-browser-mcp (nodriver) | Patchright | playwright-extra + stealth | dev-browser (current) |
|---------|-------------------------------|------------|---------------------------|----------------------|
| **chrome.app mock** | ✅ Native | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **chrome.csi mock** | ✅ Native | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **chrome.loadTimes mock** | ✅ Native | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **chrome.runtime mock** | ✅ Native | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **navigator.plugins mock** | ✅ Native | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **navigator.mimeTypes mock** | ✅ Native | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **navigator.languages override** | ✅ CDP-level | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **navigator.permissions mock** | ✅ Native | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **navigator.hardwareConcurrency spoof** | ✅ Native | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **navigator.vendor override** | ✅ Native | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **WebGL vendor/renderer spoof** | ⚙️ Manual | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **iframe.contentWindow fix** | ✅ Native | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **media.codecs spoofing** | ✅ Native | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **window.outerDimensions match** | ✅ Native | ⚙️ Manual | 🔌 Plugin | ❌ Missing |
| **sourceurl evasion** | ✅ Native | ⚙️ Manual | 🔌 Plugin | ❌ Missing |

---

## 3. CDP (Chrome DevTools Protocol) Capabilities

| Feature | stealth-browser-mcp (nodriver) | Patchright | playwright-extra + stealth | dev-browser (current) |
|---------|-------------------------------|------------|---------------------------|----------------------|
| **Direct CDP command execution** | ✅ 13 tools | ✅ Full access | ✅ Full access | ✅ Via Playwright |
| **User-Agent override (CDP-level)** | ✅ Native | ✅ Native | ⚙️ Script | ⚙️ Manual |
| **Extra HTTP headers injection** | ✅ Native | ✅ Native | ⚙️ Script | ⚙️ Manual |
| **Network interception (Fetch domain)** | ✅ Full | ✅ Full | ✅ Playwright routes | ⚠️ Basic |
| **Request/response modification** | ✅ Dynamic hooks | ✅ Routes | ✅ Routes | ⚠️ Basic |
| **Resource blocking** | ✅ Native | ✅ Routes | ✅ Routes | ❌ Missing |
| **Cache control** | ✅ CDP | ✅ CDP | ✅ CDP | ⚙️ Manual |
| **Cookie management (CDP)** | ✅ 3 tools | ✅ Native | ✅ Native | ⚙️ Manual |
| **Network condition emulation** | ✅ Latency/bandwidth | ✅ Native | ✅ Native | ❌ Missing |
| **JavaScript execution contexts** | ✅ Full access | ✅ Isolated (stealth) | ✅ Full access | ✅ Via Playwright |
| **DOM inspection (CDP)** | ✅ Full | ✅ Full | ✅ Full | ✅ Via Playwright |
| **CSS inspection (CDP)** | ✅ 300+ properties | ✅ Full | ✅ Full | ⚠️ Limited |
| **Event listener discovery** | ✅ Full (React/Vue) | ✅ Full | ✅ Full | ❌ Missing |

---

## 4. Network Interception & Debugging

| Feature | stealth-browser-mcp (nodriver) | Patchright | playwright-extra + stealth | dev-browser (current) |
|---------|-------------------------------|------------|---------------------------|----------------------|
| **Request logging** | ✅ 5 tools | ✅ Events | ✅ Events | ❌ Missing |
| **Response body capture** | ✅ Full | ✅ Full | ✅ Full | ❌ Missing |
| **Header inspection** | ✅ Full | ✅ Full | ✅ Full | ❌ Missing |
| **Dynamic hook system (AI-generated)** | ✅ 10 tools | ❌ Not available | ❌ Not available | ❌ Missing |
| **Request blocking by pattern** | ✅ Native | ✅ Routes | ✅ Routes | ❌ Missing |
| **Request modification (URL/body/headers)** | ✅ Full | ✅ Routes | ✅ Routes | ❌ Missing |
| **Response modification** | ✅ Full (Base64) | ✅ Routes | ✅ Routes | ❌ Missing |
| **Ad/tracker blocking** | ✅ Built-in patterns | ⚙️ Manual | ⚙️ Manual | ❌ Missing |
| **Offline mode simulation** | ✅ Native | ✅ Native | ✅ Native | ❌ Missing |

---

## 5. Browser Configuration

| Feature | stealth-browser-mcp (nodriver) | Patchright | playwright-extra + stealth | dev-browser (current) |
|---------|-------------------------------|------------|---------------------------|----------------------|
| **Custom User-Agent** | ✅ Native | ✅ Native | 🔌 Plugin | ❌ Missing |
| **Custom viewport** | ✅ Native | ✅ Native | ✅ Native | ❌ Hardcoded |
| **Headless mode** | ✅ Optional (headed default) | ✅ Optional | ✅ Optional | ✅ Optional |
| **Persistent context (cookies/storage)** | ✅ user_data_dir | ✅ Native | ✅ Native | ✅ Native |
| **Proxy support** | ✅ Native | ✅ Native | ✅ Native | ❌ Missing |
| **Custom timezone** | ⚙️ Manual | ✅ Native | ✅ Native | ❌ Missing |
| **Custom locale** | ⚙️ Manual | ✅ Native | ✅ Native | ❌ Missing |
| **Geolocation spoofing** | ⚙️ Manual | ✅ Native | ✅ Native | ❌ Missing |
| **Device emulation** | ⚙️ Manual | ✅ Native | ✅ Native | ❌ Missing |
| **Extension support** | ✅ Native | ✅ Patched to enable | ⚠️ Limited | ✅ Via extension mode |

---

## 6. Platform & Environment Support

| Feature | stealth-browser-mcp (nodriver) | Patchright | playwright-extra + stealth | dev-browser (current) |
|---------|-------------------------------|------------|---------------------------|----------------------|
| **Windows** | ✅ Full | ✅ Full | ✅ Full | ✅ Full |
| **macOS** | ✅ Full | ✅ Full | ✅ Full | ✅ Full |
| **Linux** | ✅ Full | ✅ Full | ✅ Full | ✅ Full |
| **Docker/Container detection** | ✅ Auto-detect | ⚙️ Manual | ⚙️ Manual | ❌ Missing |
| **Root/Admin auto-sandbox** | ✅ Auto-detect | ⚙️ Manual | ⚙️ Manual | ❌ Missing |
| **Chrome browser support** | ✅ Auto-detect | ✅ Recommended | ✅ Full | ⚠️ Chromium only |
| **Edge browser support** | ✅ Auto-detect | ⚠️ Limited | ⚠️ Limited | ❌ Missing |
| **Firefox support** | ❌ Chrome only | ❌ Chromium only | ❌ Chromium only | ❌ Chromium only |
| **WebKit support** | ❌ Chrome only | ❌ Chromium only | ❌ Chromium only | ❌ Chromium only |

---

## 7. Element Interaction & Extraction

| Feature | stealth-browser-mcp (nodriver) | Patchright | playwright-extra + stealth | dev-browser (current) |
|---------|-------------------------------|------------|---------------------------|----------------------|
| **CSS selector queries** | ✅ Full | ✅ Full | ✅ Full | ✅ Full |
| **XPath queries** | ✅ Full | ✅ Full (shadow DOM too) | ✅ Full | ✅ Full |
| **Closed shadow DOM interaction** | ⚙️ Manual | ✅ Native | ❌ Limited | ❌ Limited |
| **Human-like clicking** | ✅ Native | ✅ Native | ✅ Native | ✅ Native |
| **Human-like typing** | ✅ With delays | ✅ Native | ✅ Native | ✅ Native |
| **Paste text (instant)** | ✅ CDP insert_text | ⚙️ Manual | ⚙️ Manual | ❌ Missing |
| **CDP element cloning** | ✅ 9+ tools | ⚙️ Manual | ⚙️ Manual | ❌ Missing |
| **Computed styles extraction (300+)** | ✅ CDP-accurate | ⚙️ Manual | ⚙️ Manual | ❌ Missing |
| **Event listener extraction** | ✅ Full | ⚙️ Manual | ⚙️ Manual | ❌ Missing |
| **Animation extraction** | ✅ Full | ⚙️ Manual | ⚙️ Manual | ❌ Missing |
| **Progressive cloning** | ✅ 10 tools | ❌ Not available | ❌ Not available | ❌ Missing |

---

## 8. AI/MCP Integration

| Feature | stealth-browser-mcp (nodriver) | Patchright | playwright-extra + stealth | dev-browser (current) |
|---------|-------------------------------|------------|---------------------------|----------------------|
| **Native MCP protocol** | ✅ FastMCP | ❌ Not available | ❌ Not available | ❌ HTTP API only |
| **Tool count** | ✅ 90 tools | N/A | N/A | ~10 tools |
| **Modular tool loading** | ✅ 11 sections | N/A | N/A | ❌ Fixed |
| **AI-generated hooks** | ✅ Python functions | ❌ Not available | ❌ Not available | ❌ Missing |
| **ARIA/accessibility snapshot** | ⚙️ Manual | ✅ Native | ✅ Native | ✅ Native |
| **Screenshot capture** | ✅ Native | ✅ Native | ✅ Native | ⚙️ Via Playwright |

---

## 9. Bot Detection Test Results

| Detection System | stealth-browser-mcp | Patchright | playwright-extra + stealth | Standard Playwright |
|-----------------|---------------------|------------|---------------------------|---------------------|
| **Cloudflare** | ✅ ~98% bypass | ✅ High success | ⚠️ Often blocked | ❌ Blocked |
| **Akamai** | ✅ Works | ✅ Works | ⚠️ Mixed | ❌ Blocked |
| **DataDome** | ✅ Works | ✅ Works | ⚠️ Mixed | ❌ Blocked |
| **PerimeterX** | ✅ Works | ⚠️ Mixed | ❌ Blocked | ❌ Blocked |
| **Kasada** | ✅ Works | ✅ Works | ❌ Blocked | ❌ Blocked |
| **CreepJS** | ✅ Undetected | ⚠️ ~67% detection | ⚠️ High detection | ❌ 100% detected |
| **Sannysoft** | ✅ Passes | ✅ Passes | 🔌 With plugin | ❌ Fails |
| **Intoli** | ✅ Passes | ✅ Passes | 🔌 With plugin | ❌ Fails |
| **areyouheadless** | ✅ Passes | ✅ Passes | 🔌 With plugin | ❌ Fails |

---

## 10. Architecture & Maintenance

| Aspect | stealth-browser-mcp (nodriver) | Patchright | playwright-extra + stealth | dev-browser (current) |
|--------|-------------------------------|------------|---------------------------|----------------------|
| **Language** | Python | Python/Node.js | Node.js (JS/TS) | TypeScript |
| **Base framework** | nodriver (CDP-minimal) | Playwright (patched) | Playwright + plugins | Playwright |
| **Actively maintained (2025)** | ✅ Yes | ✅ Yes | ⚠️ Plugin outdated (2022) | ✅ Yes |
| **Community size** | Growing | Growing | Large (Playwright) | Small |
| **Learning curve** | Medium | Low (Playwright API) | Low (Playwright API) | Low |
| **Breaking change risk** | Medium | Low | Low | Low |

---

## Summary: What dev-stealth-browser Needs for Feature Parity

### Must-Have (Critical for Stealth)

1. ❌ → ✅ Remove `navigator.webdriver` exposure
2. ❌ → ✅ Add `--disable-blink-features=AutomationControlled`
3. ❌ → ✅ Remove `--enable-automation` flag
4. ❌ → ✅ User-Agent override (remove HeadlessChrome)
5. ❌ → ✅ Browser fingerprint mocks (chrome.app/csi/runtime, navigator.plugins)

### Should-Have (Enhanced Stealth)

6. ❌ → ✅ Network request/response interception
7. ❌ → ✅ Resource blocking (ads/trackers)
8. ❌ → ✅ Custom viewport configuration
9. ❌ → ✅ Proxy support
10. ❌ → ✅ Container/root auto-detection

### Nice-to-Have (Full Parity)

11. ❌ → ✅ Dynamic hook system for request manipulation
12. ❌ → ✅ CDP element cloning tools
13. ❌ → ✅ MCP protocol support (alternative to HTTP API)

---

## Recommended Approach for dev-stealth-browser

| Priority | Approach | Effort | Stealth Level |
|----------|----------|--------|---------------|
| **Option 1** | Switch to **Patchright** | Medium | ⭐⭐⭐⭐ High |
| **Option 2** | Add **playwright-extra + stealth** | Low | ⭐⭐⭐ Medium |
| **Option 3** | Manual Chromium args + CDP overrides | Medium | ⭐⭐ Low-Medium |
| **Option 4** | Hybrid Python backend (nodriver) | High | ⭐⭐⭐⭐⭐ Maximum |

**Recommendation**: Use **Patchright** as a drop-in Playwright replacement. It's TypeScript/Node.js compatible, maintains the Playwright API you're already using, and provides native stealth without plugin dependencies.

---

## Sources

- [Patchright GitHub](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright)
- [puppeteer-extra-plugin-stealth evasions](https://github.com/berstend/puppeteer-extra/tree/master/packages/puppeteer-extra-plugin-stealth/evasions)
- [Nodriver vs Playwright comparison](https://medium.com/@dimakynal/baseline-performance-comparison-of-nodriver-zendriver-selenium-and-playwright-against-anti-bot-2e593db4b243)
- [ZenRows Playwright Extra Tutorial](https://www.zenrows.com/blog/playwright-extra)
- [Castle.io Anti-Detect Evolution](https://blog.castle.io/from-puppeteer-stealth-to-nodriver-how-anti-detect-frameworks-evolved-to-evade-bot-detection/)
- [Patchright vs Playwright](https://dev.to/claudeprime/patchright-vs-playwright-when-to-use-the-stealth-browser-fork-382a)
