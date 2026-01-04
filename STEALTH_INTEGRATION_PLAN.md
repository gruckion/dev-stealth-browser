# Stealth Browser Integration Plan

## Executive Summary

This plan outlines how to integrate stealth/anti-detection capabilities from `stealth-browser-mcp` (nodriver-based) into the `dev-browser` plugin (Playwright-based). The goal is to maintain dev-browser's TypeScript architecture while achieving comparable bot detection evasion.

---

## Current State Analysis

### dev-browser (Current)
- **Framework**: Playwright with `chromium.launchPersistentContext()`
- **Launch Args**: Only `--remote-debugging-port` (zero stealth)
- **Detection Level**: Easily detected by Cloudflare, DataDome, etc.
- **Strengths**: Excellent page persistence, HTTP API, TypeScript

### stealth-browser-mcp
- **Framework**: nodriver (undetected Chrome fork via Python)
- **Key Features**:
  - No `navigator.webdriver` exposure (native)
  - CDP-level user-agent override
  - Dynamic request/response hooks (AI-generated Python functions)
  - Resource blocking, network interception
  - Container/root sandbox auto-detection
- **Detection Level**: ~98% bypass rate claimed

---

## Recommended Approach: Hybrid Strategy

After analyzing both codebases, I recommend a **three-tier approach**:

### Tier 1: Patchright Migration (Recommended Primary)
**Effort**: Low | **Stealth Level**: High

[Patchright](https://github.com/AhmedMohamedZain/patchright) is a patched Playwright fork with native stealth:
- **Drop-in replacement** - Same API, minimal code changes
- **Native stealth** - Removes automation flags at binary level
- **TypeScript compatible** - Works with existing dev-browser code
- **No plugin dependencies** - Unlike playwright-extra

```bash
# Migration is simple:
npm uninstall playwright
npm install patchright
```

```typescript
// Change imports from:
import { chromium } from "playwright";
// To:
import { chromium } from "patchright";
```

### Tier 2: Manual Hardening (Supplementary)
**Effort**: Medium | **Stealth Level**: Medium

Add browser arguments and CDP overrides for additional protection:
- Chrome launch arguments for stealth
- JavaScript fingerprint evasion scripts
- Request header modification

### Tier 3: Dynamic Hook System (Advanced)
**Effort**: High | **Stealth Level**: Maximum

Port the Python dynamic hook system from stealth-browser-mcp:
- AI-generated request/response interceptors
- Per-request header modification
- Resource blocking patterns

---

## Implementation Phases

### Phase 1: Patchright Migration
**Files Modified**: `package.json`, `src/index.ts`

#### 1.1 Package Dependencies
```json
{
  "dependencies": {
    "patchright": "^1.x.x"  // Replace "playwright"
  }
}
```

#### 1.2 Import Changes
```typescript
// src/index.ts - Change import
import { chromium, type BrowserContext, type Page } from "patchright";
```

#### 1.3 Verification
Test against detection sites:
- https://bot.sannysoft.com/
- https://areyouheadless.peet.io/
- https://abrahamjuliot.github.io/creepjs/

---

### Phase 2: Enhanced Launch Configuration
**Files Modified**: `src/index.ts`, `src/types.ts`

#### 2.1 Stealth Launch Arguments
```typescript
const STEALTH_ARGS = [
  // Core anti-detection
  '--disable-blink-features=AutomationControlled',
  '--disable-features=IsolateOrigins,site-per-process',

  // Remove automation indicators
  '--disable-extensions',
  '--disable-plugins',
  '--disable-component-extensions-with-background-pages',

  // Performance/stability
  '--disable-dev-shm-usage',
  '--disable-background-networking',
  '--disable-breakpad',
  '--disable-client-side-phishing-detection',
  '--disable-hang-monitor',
  '--disable-popup-blocking',
  '--disable-prompt-on-repost',
  '--disable-sync',
  '--disable-translate',

  // Headless detection evasion
  '--hide-scrollbars',
  '--mute-audio',

  // WebRTC IP leak prevention
  '--disable-webrtc-hw-encoding',
  '--disable-webrtc-hw-decoding',
  '--enforce-webrtc-ip-permission-check',
];
```

#### 2.2 Extended ServeOptions Interface
```typescript
// src/types.ts
export interface ServeOptions {
  port?: number;
  headless?: boolean;
  cdpPort?: number;
  profileDir?: string;
  // NEW: Stealth options
  stealth?: {
    enabled?: boolean;           // Enable all stealth features (default: true)
    userAgent?: string;          // Custom user agent
    viewport?: { width: number; height: number };
    locale?: string;             // e.g., 'en-US'
    timezone?: string;           // e.g., 'America/New_York'
    proxy?: { server: string; username?: string; password?: string };
    extraArgs?: string[];        // Additional Chrome args
  };
}
```

#### 2.3 Updated Launch Code
```typescript
// src/index.ts
async function launchBrowser(options: ServeOptions): Promise<BrowserContext> {
  const stealth = options.stealth ?? { enabled: true };

  const args = [
    `--remote-debugging-port=${options.cdpPort ?? 9223}`,
    ...(stealth.enabled !== false ? STEALTH_ARGS : []),
    ...(stealth.extraArgs ?? []),
  ];

  // Container/root detection (from stealth-browser-mcp)
  if (isRunningAsRoot() || isRunningInContainer()) {
    args.push('--no-sandbox', '--disable-setuid-sandbox');
  }

  const context = await chromium.launchPersistentContext(userDataDir, {
    headless: options.headless ?? false,
    args,
    viewport: stealth.viewport ?? { width: 1920, height: 1080 },
    locale: stealth.locale ?? 'en-US',
    timezoneId: stealth.timezone,
    userAgent: stealth.userAgent,
    proxy: stealth.proxy ? { server: stealth.proxy.server } : undefined,
  });

  return context;
}
```

---

### Phase 3: Fingerprint Evasion Scripts
**Files Added**: `src/stealth/evasions.ts`

Inject JavaScript to patch browser fingerprint leaks:

```typescript
// src/stealth/evasions.ts
export const EVASION_SCRIPTS = {
  // Hide webdriver property (backup for Patchright)
  webdriver: `
    Object.defineProperty(navigator, 'webdriver', {
      get: () => undefined,
    });
  `,

  // Mock chrome.app, chrome.csi, chrome.loadTimes
  chromeRuntime: `
    if (!window.chrome) window.chrome = {};
    window.chrome.app = {
      InstallState: { DISABLED: 'disabled', INSTALLED: 'installed', NOT_INSTALLED: 'not_installed' },
      RunningState: { CANNOT_RUN: 'cannot_run', READY_TO_RUN: 'ready_to_run', RUNNING: 'running' },
      getDetails: () => null,
      getIsInstalled: () => false,
      installState: () => 'not_installed',
      isInstalled: false,
      runningState: () => 'cannot_run',
    };
    window.chrome.csi = () => ({});
    window.chrome.loadTimes = () => ({});
  `,

  // Mock navigator.plugins
  plugins: `
    Object.defineProperty(navigator, 'plugins', {
      get: () => {
        const plugins = [
          { name: 'Chrome PDF Plugin', filename: 'internal-pdf-viewer' },
          { name: 'Chrome PDF Viewer', filename: 'mhjfbmdgcfjbbpaeojofohoefgiehjai' },
          { name: 'Native Client', filename: 'internal-nacl-plugin' },
        ];
        return Object.assign(plugins, {
          item: (i) => plugins[i],
          namedItem: (n) => plugins.find(p => p.name === n),
          refresh: () => {},
        });
      },
    });
  `,

  // Mock navigator.languages
  languages: `
    Object.defineProperty(navigator, 'languages', {
      get: () => ['en-US', 'en'],
    });
  `,

  // Fix iframe.contentWindow detection
  iframeContentWindow: `
    const originalContentWindow = Object.getOwnPropertyDescriptor(HTMLIFrameElement.prototype, 'contentWindow');
    Object.defineProperty(HTMLIFrameElement.prototype, 'contentWindow', {
      get: function() {
        const win = originalContentWindow.get.call(this);
        if (win && win.navigator) {
          Object.defineProperty(win.navigator, 'webdriver', { get: () => undefined });
        }
        return win;
      },
    });
  `,

  // Fix permissions API
  permissions: `
    const originalQuery = navigator.permissions.query;
    navigator.permissions.query = (params) => {
      if (params.name === 'notifications') {
        return Promise.resolve({ state: Notification.permission });
      }
      return originalQuery.call(navigator.permissions, params);
    };
  `,
};

export function getAllEvasionScripts(): string {
  return Object.values(EVASION_SCRIPTS).join('\\n');
}
```

#### 3.1 Inject on Page Creation
```typescript
// src/index.ts - Modify page creation
async function createStealthPage(context: BrowserContext, name: string): Promise<Page> {
  const page = await context.newPage();

  // Inject evasion scripts before any page content loads
  await page.addInitScript(getAllEvasionScripts());

  // Track page
  const targetId = await getTargetId(page);
  registry.set(name, { page, targetId });

  page.on("close", () => registry.delete(name));

  return page;
}
```

---

### Phase 4: Request Interception Layer
**Files Added**: `src/stealth/interceptor.ts`

#### 4.1 Header Sanitization
```typescript
// src/stealth/interceptor.ts
import type { Page, Route, Request } from "patchright";

const HEADERS_TO_REMOVE = [
  'x-automation',
  'x-headless',
];

const HEADERS_TO_OVERRIDE = {
  'accept-language': 'en-US,en;q=0.9',
  'sec-ch-ua': '"Chromium";v="122", "Not(A:Brand";v="24", "Google Chrome";v="122"',
  'sec-ch-ua-mobile': '?0',
  'sec-ch-ua-platform': '"Windows"',
};

export async function setupStealthInterceptor(page: Page, options?: {
  blockResources?: string[];  // e.g., ['analytics', 'tracking']
  customHeaders?: Record<string, string>;
}): Promise<void> {

  await page.route('**/*', async (route: Route, request: Request) => {
    const headers = { ...request.headers() };

    // Remove suspicious headers
    for (const header of HEADERS_TO_REMOVE) {
      delete headers[header];
    }

    // Override headers for stealth
    Object.assign(headers, HEADERS_TO_OVERRIDE, options?.customHeaders);

    // Resource blocking
    const resourceType = request.resourceType();
    if (options?.blockResources?.includes(resourceType)) {
      return route.abort();
    }

    // URL-based blocking (ads, trackers)
    const url = request.url();
    if (shouldBlockUrl(url)) {
      return route.abort();
    }

    return route.continue({ headers });
  });
}

function shouldBlockUrl(url: string): boolean {
  const BLOCKED_PATTERNS = [
    /doubleclick\.net/,
    /google-analytics\.com/,
    /googletagmanager\.com/,
    /facebook\.com\/tr/,
    /hotjar\.com/,
    /mixpanel\.com/,
  ];
  return BLOCKED_PATTERNS.some(pattern => pattern.test(url));
}
```

---

### Phase 5: Platform Detection
**Files Added**: `src/stealth/platform.ts`

Port container/root detection from stealth-browser-mcp:

```typescript
// src/stealth/platform.ts
import { existsSync } from 'node:fs';
import { execSync } from 'node:child_process';
import os from 'node:os';

export function isRunningAsRoot(): boolean {
  try {
    return process.getuid?.() === 0;
  } catch {
    return false;
  }
}

export function isRunningInContainer(): boolean {
  // Docker detection
  if (existsSync('/.dockerenv')) return true;

  // Kubernetes detection
  if (process.env.KUBERNETES_SERVICE_HOST) return true;

  // cgroup detection
  try {
    const cgroup = execSync('cat /proc/1/cgroup 2>/dev/null', { encoding: 'utf-8' });
    if (cgroup.includes('docker') || cgroup.includes('kubepods')) return true;
  } catch {
    // Not in container or command failed
  }

  return false;
}

export function getPlatformArgs(): string[] {
  const args: string[] = [];

  if (isRunningAsRoot() || isRunningInContainer()) {
    args.push('--no-sandbox', '--disable-setuid-sandbox');

    if (isRunningInContainer()) {
      args.push('--disable-dev-shm-usage', '--disable-gpu');
    }
  }

  return args;
}
```

---

### Phase 6: Enhanced API Endpoints
**Files Modified**: `src/index.ts`

Add stealth configuration endpoints:

```typescript
// GET /stealth - Get current stealth configuration
app.get('/stealth', (_req, res) => {
  res.json({
    enabled: stealthEnabled,
    userAgent: currentUserAgent,
    viewport: currentViewport,
    blockedResources: blockedResources,
  });
});

// POST /stealth - Update stealth configuration
app.post('/stealth', express.json(), async (req, res) => {
  const { userAgent, viewport, blockedResources } = req.body;

  // Update CDP-level settings
  if (userAgent) {
    for (const [, entry] of registry) {
      const cdpSession = await context.newCDPSession(entry.page);
      await cdpSession.send('Emulation.setUserAgentOverride', { userAgent });
      await cdpSession.detach();
    }
  }

  res.json({ success: true });
});
```

---

## File Structure After Implementation

```
skills/dev-browser/
├── src/
│   ├── index.ts           # Modified: Patchright + stealth config
│   ├── client.ts          # Minor: Patchright import
│   ├── types.ts           # Modified: StealthOptions interface
│   ├── stealth/           # NEW: Stealth module
│   │   ├── evasions.ts    # JavaScript fingerprint patches
│   │   ├── interceptor.ts # Request/response interception
│   │   ├── platform.ts    # Container/root detection
│   │   └── index.ts       # Module exports
│   └── dom/               # Unchanged
├── package.json           # Modified: patchright dependency
└── tsconfig.json          # Unchanged
```

---

## Testing Strategy

### 1. Detection Test Sites
```bash
# Run these tests after each phase:
npx tsx scripts/test-stealth.ts
```

Test URLs:
- `https://bot.sannysoft.com/` - Comprehensive bot detection
- `https://areyouheadless.peet.io/` - Headless detection
- `https://abrahamjuliot.github.io/creepjs/` - Advanced fingerprinting
- `https://intoli.com/blog/not-possible-to-block-chrome-headless/chrome-headless-test.html`

### 2. Real-World Tests
- Cloudflare-protected sites
- LinkedIn (known for aggressive detection)
- Booking.com (DataDome protection)

### 3. Regression Tests
Ensure existing dev-browser functionality still works:
```bash
cd skills/dev-browser && npm test
```

---

## Migration Checklist

- [ ] **Phase 1**: Install patchright, update imports
- [ ] **Phase 2**: Add stealth launch arguments
- [ ] **Phase 3**: Implement fingerprint evasion scripts
- [ ] **Phase 4**: Add request interception layer
- [ ] **Phase 5**: Add platform detection
- [ ] **Phase 6**: Add stealth API endpoints
- [ ] **Testing**: Verify against detection sites
- [ ] **Documentation**: Update README with stealth usage

---

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Patchright API incompatibility | Low | High | Test thoroughly, keep Playwright as fallback |
| Detection bypass failure | Medium | Medium | Layer multiple evasion techniques |
| Performance overhead | Low | Low | Evasion scripts are lightweight |
| Maintenance burden | Medium | Low | Patchright follows Playwright releases |

---

## Estimated Implementation Time

| Phase | Complexity | Effort |
|-------|------------|--------|
| Phase 1: Patchright Migration | Low | 1-2 hours |
| Phase 2: Launch Configuration | Low | 2-3 hours |
| Phase 3: Fingerprint Evasions | Medium | 3-4 hours |
| Phase 4: Request Interception | Medium | 2-3 hours |
| Phase 5: Platform Detection | Low | 1 hour |
| Phase 6: API Endpoints | Low | 1-2 hours |
| **Total** | | **10-15 hours** |

---

## Conclusion

The recommended approach is to:

1. **Start with Patchright** - 80% of stealth capability with minimal effort
2. **Add launch arguments** - Standard hardening for the remaining 15%
3. **Implement evasion scripts** - Handle edge cases and future detection methods
4. **Add request interception** - Header sanitization and resource blocking

This hybrid approach provides maximum stealth while maintaining the dev-browser's TypeScript architecture and HTTP API design.
