# Server-Side GTM (sGTM), GA4 & Meta CAPI Templates for Next.js

Production-ready **Web GTM + Server-Side GTM + GA4 + Meta Conversions API (CAPI)** implementation patterns for Next.js App Router, featuring `event_id` deduplication, Consent Mode v2, and SPA `virtual_page_view` tracking.

🔗 **Live Tools & SEO Audit:** [BizAIPro](https://bizaipro.com/tools/seo-audit)

## Included Architecture
- **SPA Route Tracking:** Zero-duplicate `virtual_page_view` using `usePathname` + `useSearchParams`
- **Event Deduplication:** Shared `event_id` passed to both Browser Meta Pixel (`fbq`) and sGTM Meta CAPI
- **Consent Mode v2:** Default-denied consent initialization with 1-click update

## Core `dataLayer.push` Helper

```ts
export function createEventId(prefix = "evt"): string {
  return `${prefix}_${Date.now()}_${Math.random().toString(36).slice(2, 8)}`;
}

export function trackEvent(event: string, params: Record<string, unknown> = {}) {
  if (typeof window === "undefined") return;
  const event_id = typeof params.event_id === "string" ? params.event_id : createEventId(event);
  window.dataLayer = window.dataLayer || [];
  window.dataLayer.push({ event, event_id, page_path: window.location.pathname, ...params });
}
```

## Author
Maintained by [Alton Sajib Halder](https://bizaipro.com/authors/alton-sajib-halder) — [BizAIPro](https://bizaipro.com/).
