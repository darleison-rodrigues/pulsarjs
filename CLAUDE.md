# PulsarJS Module Map

<!-- DOCS: H2 -->
The `packages/sdk/src/` structure contains the core browser SDK code.

- `packages/sdk/src/index.js` — Public API surface (`Pulsar.init()`, `Pulsar.enable()`, `Pulsar.disable()`), IIFE wrapper, and `createInstance` factory.

### `core/`
- `capture.js` — Capture pipeline: queue, deduplication, debounced flush, retry logic, and `beforeSend` hook.
- `config.js` — Default configurations (`DEFAULT_CONFIG`) and validation (`validateConfig()`).
- `scope.js` — Context isolation per async boundary (`Scope` class for tags, user, and breadcrumbs).
- `session.js` — Session ID generation (`crypto.randomUUID`), persistence, and retrieval.

### `collectors/`
- `errors.js` — Captures `window.onerror`, `onunhandledrejection`, and observes DOM for critical error UI (`MutationObserver`).
- `interactions.js` — Captures `SCROLL_DEPTH` milestones and detects `RAGE_CLICK` patterns.
- `navigation.js` — Tracks `PAGE_VIEW`, SPA routing (`pulsar:route-change`), `CAMPAIGN_ENTRY` attribution, and `TAB_VISIBILITY` events.
- `network.js` — Intercepts `fetch` and `XHR` for `COMMERCE_ACTION` detection, `API_FAILURE`, `NETWORK_ERROR`, and `API_LATENCY`.
- `rum.js` — Real User Monitoring metrics using `PerformanceObserver` (LCP, INP, CLS, TTFB).

### `providers/`
- `provider.js` — Base provider resolution and default logic for platform integrations.
- `sfcc.js` — Built-in Salesforce Commerce Cloud context extraction (`dwsid`, `dw.ac` variables).
- `shopify.js` — Built-in Shopify platform provider handling cart and checkout API patterns.

### `integrations/`
- `sfcc.js` — Additional integration code specifically for SFCC context.

### `utils/`
- `device.js` — Device characteristics extraction and cohort hashing (screen sizes, cpu cores, WebGL rendering context).
- `dom.js` — DOM manipulation helpers and specific query selector matching logic.
- `environment.js` — Context extraction for browser environment (`time_since_load_ms`, timezone, screen resolution).
- `sanitizers.js` — Privacy sanitization, PII redaction (`sanitize`, `sanitizeMessage`), and URL query stripping.
