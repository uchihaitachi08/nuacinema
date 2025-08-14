# PROJECT_INSTRUCTIONS — Nuacinema
_Production House Website — single source of truth for ChatGPT-5 guided development._

> - Milestones: **M1** (scaffold + CI), **M2** (Homepage), **M3** (Work/Productions), **M4** (About), **M5** (Awards), **M6** (Contact), **M7** (Analytics & Meta), **M8** (Polish & Perf).

---

## Brand & Identity (v1 — LOCKED)

**Brand name:** Nuacinema

**Logo & variants (SVG preferred):**
- `/public/brand/nuacinema-logo-horizontal.svg` (primary)
- `/public/brand/nuacinema-logo-stacked.svg`
- `/public/brand/nuacinema-logomark.svg` (icon-only)
- `/public/brand/nuacinema-logo-light.svg` (for dark BG)
- `/public/brand/nuacinema-logo-dark.svg` (for light BG)
- Favicons/App icons:
  - `/public/brand/favicon.svg`
  - `/public/brand/favicon-32.png`, `/public/brand/favicon-192.png`, `/public/brand/app-icon-1024.png`
  - `/public/brand/maskable-512.png`

**Color tokens (HEX):**  
- Primary: `#E4B317` (Cinematic Gold)  
- Secondary: `#3F3F46` (Zinc 700)  
- Accent: `#14B8A6` (Teal 500)  
- BG: `#0A0A0C` (Near-Black)  
- Text: `#F5F5F7` (Off-white)

**Typography:**  
- `system-ui, -apple-system, Segoe UI, Roboto, Inter, Helvetica, Arial, sans-serif`  
  _(Optional later: Headings “Fraunces/Playfair”; Body “Inter”. For MVP: system font.)_

> **Logo delivery:** Prefer committing SVGs under `/public/brand/`. If externally hosted, use stable CDN URLs (no expiring links).

---

## Navigation (v1 — LOCKED)

**Primary nav items (order):**
1. Home → `/` (match: exact)
2. Work → `/work` (match: startsWith `/work`)
3. About → `/about` (match: exact)
4. Awards → `/awards` (match: exact)
5. Contact → `/contact` (match: exact, style as CTA)

**Routes:** `/`, `/work`, `/about`, `/awards`, `/contact`  
**Work detail pages:** `/work/[slug]` (active state inherits from `/work`)

**Header behavior:**
- Sticky; transparent over hero → solid on scroll (`#0A0A0C` @ 80% + backdrop-blur) after 24px.
- Active underline/pill; logo left; Contact as subtle pill button.
- Prefetch on hover/intent (skip if `navigator.connection.saveData = true`).

**Mobile:** Hamburger → fullscreen drawer; focus-trap; `Esc` to close; scroll lock.

**Accessibility:** Skip link to `#main`; `<nav aria-label="Primary">`; visible focus rings; respect `prefers-reduced-motion`.

**Config:**
```ts
// src/config/nav.ts
export const PRIMARY_NAV = [
  { label: 'Home', href: '/', match: 'exact' },
  { label: 'Work', href: '/work', match: 'startsWith' },
  { label: 'About', href: '/about', match: 'exact' },
  { label: 'Awards', href: '/awards', match: 'exact' },
  { label: 'Contact', href: '/contact', match: 'exact', isCta: true },
] as const;
```

---

## Homepage (v1 — LOCKED)

**Tagline (1–2 lines):** `"Cinematic ideas from Odisha to the world."`

**Hero (default = Mux):**
```ts
// src/config/homepage.ts
export const HOMEPAGE = {
  tagline: "Cinematic ideas from Odisha to the world.",
  hero: {
    type: "mux" as const,              // "mux" | "cloudflare" | "file"
    mux: {
      playbackId: "<YOUR_PLAYBACK_ID>",
      assetId: "<optional-asset-id-for-admin>",
      poster: "/public/media/hero-poster.jpg",
      loop: true, muted: true, autoplay: true, playsinline: true
    },
    cloudflare: {
      customerCode: "<YOUR_CF_CUSTOMER_CODE>",
      videoId: "<YOUR_CF_STREAM_VIDEO_ID>",
      poster: "/public/media/hero-poster.jpg",
      loop: true, muted: true, autoplay: true, playsinline: true
    },
    file: {
      src: "/public/media/hero.mp4",
      poster: "/public/media/hero-poster.jpg",
      loop: true, muted: true, autoplay: true, playsinline: true
    }
  },
  featuredSlugs: ["kokua", "golden-jubilee-doc"], // 3–6 slugs; must exist in /content/work
  marquee: {
    clientsDir: "/public/clients",
    pressDir: "/public/press",
    heightPx: 28,
    logos: { clients: [], press: [] } // e.g., "sony-pictures.svg", "the-hindu.svg"
  },
  accessibility: { respectReducedMotion: true },
  performance: { lcpTarget: "/public/media/hero-poster.jpg", maxHomeWeightMB: 2.0 }
} as const;
```

**Poster:** `/public/media/hero-poster.jpg` (2000–2400px, ≤350 KB).

---

## Work / Productions (v1 — LOCKED)

**Structure**
```
/content/work/
  kokua.mdx
  golden-jubilee-doc.mdx
/public/work/kokua/
  poster.jpg
  gallery-01.jpg … (5–10)
```

**Frontmatter schema (MDX)**
```md
---
title: "Kokua"
slug: "kokua"
year: 2024
roles: ["Writer", "Director", "Producer"]
logline: "A young woman confronts the quiet cost of choice in a single night."
synopsis: "In coastal Odisha, a chance encounter pushes ... (80–140 words)."
poster: "/public/work/kokua/poster.jpg"
gallery:
  - "/public/work/kokua/gallery-01.jpg"
  - "/public/work/kokua/gallery-02.jpg"
heroVideo:
  type: "mux"          # "mux" | "cloudflare" | "file" | "none"
  mux: { playbackId: "P123abcXYZ", poster: "/public/work/kokua/poster.jpg" }
credits:
  - { role: "Director", name: "Swadheen" }
  - { role: "Writer", name: "Swadheen" }
  - { role: "Producer", name: "Nuacinema" }
festivals:
  - { name: "IDSFFK", year: 2025, laurel: "/public/work/kokua/idsffk-laurel.svg" }
awards:
  - { festival: "Dadasaheb Phalke Film Festival", year: 2025, category: "Best Original Score", result: "Winner" }
press:
  - { outlet: "The Hindu", url: "https://…" }
featured: true
seo:
  title: "Kokua — Nuacinema"
  description: "Official page for Kokua, a short film by Nuacinema."
  ogImage: "/public/work/kokua/poster.jpg"
---
```

**Validation (optional)**
```ts
// src/schemas/work.ts
import { z } from "zod";
export const WorkSchema = z.object({
  title: z.string().min(1),
  slug: z.string().regex(/^[a-z0-9-]+$/),
  year: z.number().int().gte(1900).lte(new Date().getFullYear() + 1),
  roles: z.array(z.string()).min(1),
  logline: z.string().min(10).max(180),
  synopsis: z.string().min(40).max(900),
  poster: z.string().startsWith("/"),
  gallery: z.array(z.string()).min(5).max(10),
  heroVideo: z.object({
    type: z.enum(["mux","cloudflare","file","none"]),
    mux: z.object({ playbackId: z.string().optional(), poster: z.string().optional() }).optional(),
    cloudflare: z.object({ customerCode: z.string().optional(), videoId: z.string().optional(), poster: z.string().optional() }).optional(),
    file: z.object({ src: z.string().optional(), poster: z.string().optional() }).optional()
  }),
  credits: z.array(z.object({ role: z.string(), name: z.string() })).min(1),
  festivals: z.array(z.object({ name: z.string(), year: z.number().optional(), laurel: z.string().optional() })).optional(),
  awards: z.array(z.object({
    festival: z.string(),
    year: z.number().optional(),
    category: z.string().optional(),
    workSlug: z.string().optional(),
    result: z.enum(["Winner","Nominee","Official Selection","Honorable Mention","Shortlisted"]).optional()
  })).optional(),
  press: z.array(z.object({ outlet: z.string(), url: z.string().url() })).optional(),
  featured: z.boolean().optional(),
  seo: z.object({ title: z.string().optional(), description: z.string().optional(), ogImage: z.string().optional() }).optional()
});
```

**Sorting & routing:** `/work` → featured desc, then year desc. Detail at `/work/[slug]`.

---

## About / Founding Members (v1 — LOCKED)

**Structure**
```
/content/members/
  swadheen.mdx

/public/members/swadheen/
  headshot.jpg  // 1200×1200, ≤300 KB
```

**Member frontmatter**
```md
---
name: "Swadheen"
slug: "swadheen"
title: "Founder, Writer-Director"
headshot: "/public/members/swadheen/headshot.jpg"
shortBio: "Filmmaker from Odisha focused on character-driven stories rooted in culture."
longBio: "Swadheen is a filmmaker and editor from Odisha whose work blends… (≤ 200 words)."
socials:
  instagram: "https://instagram.com/nuacinema"
  youtube: "https://youtube.com/@nuacinema"
  imdb: "https://www.imdb.com/name/xxxxxxxx"
  email: "hello@nuacinema.com"
featured: true
seo:
  title: "Swadheen — Founder at Nuacinema"
  description: "Filmmaker from Odisha and founder of Nuacinema."
---
```

**Config**
```ts
// src/config/about.ts
export const ABOUT_PAGE = {
  heading: "Founding Members",
  intro: "We are a film production studio from Odisha telling cinematic stories with craft and care.",
  gridOrder: "featured-first-then-alpha" as const,
  headshotShape: "rounded" as const,
  showSocialIcons: true
};
```

---

## Awards & Recognitions (v1 — LOCKED)

**Company-level data** → `content/awards/company-awards.yaml`
```yaml
- festival: "Odisha State Film Awards"
  year: 2025
  category: "Production House of the Year"
  result: "Winner"
  laurel: "/public/awards/osfa-2025-laurel.svg"
  pressUrl: "https://example.com/coverage"
  note: "Recognized for contributions to Odia cinema."
```

**Aggregation helper**
```ts
// src/lib/awards.ts
import fs from "node:fs"; import path from "node:path";
import matter from "gray-matter"; import yaml from "js-yaml";
import { z } from "zod";
const AwardItemSchema = z.object({
  festival: z.string().min(1),
  year: z.number().int().gte(1900).lte(new Date().getFullYear() + 1).optional(),
  category: z.string().optional(),
  result: z.enum(["Winner","Nominee","Official Selection","Honorable Mention","Shortlisted"]).optional(),
  workSlug: z.string().regex(/^[a-z0-9-]*$/).optional(),
  laurel: z.string().optional(),
  pressUrl: z.string().url().optional(),
  note: z.string().optional()
});
type Award = z.infer<typeof AwardItemSchema>;
export async function getAllAwards(): Promise<Award[]> {
  const root = process.cwd();
  const companyPath = path.join(root, "content/awards/company-awards.yaml");
  const companyData = yaml.load(fs.readFileSync(companyPath, "utf8")) as Award[];
  const worksDir = path.join(root, "content/work");
  const workFiles = fs.readdirSync(worksDir).filter(f => f.endsWith(".mdx"));
  const workAwards: Award[] = [];
  for (const file of workFiles) {
    const src = fs.readFileSync(path.join(worksDir, file), "utf8");
    const { data } = matter(src);
    const slug = data.slug as string;
    const awards = (data.awards || []).map((a: Award) => ({ ...a, workSlug: a.workSlug || slug }));
    workAwards.push(...awards);
  }
  const all = [...companyData, ...workAwards].map(a => AwardItemSchema.parse(a));
  const weight: Record<string, number> = { Winner: 0, Nominee: 1, "Official Selection": 2, "Honorable Mention": 3, Shortlisted: 4 };
  all.sort((a, b) => {
    const wa = weight[a.result || "Shortlisted"] ?? 99;
    const wb = weight[b.result || "Shortlisted"] ?? 99;
    if (wa !== wb) return wa - wb;
    return (b.year || 0) - (a.year || 0);
  });
  return all;
}
```

**Page config**
```ts
// src/config/awards.ts
export const AWARDS_PAGE = {
  heading: "Awards & Recognitions",
  groupBy: "year" as const,  // "year" | "festival"
  showLaurels: true,
  linkToWork: true,
  filters: {
    years: "auto",
    results: ["Winner","Nominee","Official Selection","Honorable Mention","Shortlisted"]
  },
  accessibility: { respectReducedMotion: true }
};
```

---

## Motion Direction (v1 — LOCKED)

**Goals:** cinematic but understated; transforms/opacity only; respect `prefers-reduced-motion`.

**Presets:**
- Headline: `word-by-word-reveal` (rise+fade, 40ms stagger)
- Page transitions: global `fade` + shared-element `match-cut-hero` (Work → Detail)
- Reduced motion: `true`

**Config**
```ts
// src/config/motion.ts
export const MOTION = {
  enabled: true,
  respectReducedMotion: true,
  headline: { effect: "word-by-word-reveal" as const, staggerMs: 40, durationMs: 520, distanceY: 8 },
  page: { transition: "fade" as const, useViewTransitionsAPI: true, matchCutHero: true },
  easings: { standard: "cubic-bezier(0.2, 0.0, 0.0, 1)", emphasized: "cubic-bezier(0.2, 0.0, 0, 1)" }
} as const;
```

**Helpers:** `splitText.ts`, `AnimatedHeadline.ts`, `pageTransitions.ts`, `shared-element.css`, reduced-motion toggle.

---

## Media Hosting (v1 — LOCKED)

**Default provider:** `Mux`  
**Fallbacks:** `Cloudflare Stream`, `File (MP4/WebM)`

**Env (.env & host):**
```
MUX_TOKEN_ID=…
MUX_TOKEN_SECRET=…
MUX_WEBHOOK_SECRET=whsec_…
MUX_SIGNED_PLAYBACK=false

CF_ACCOUNT_ID=…
CF_STREAM_CUSTOMER_CODE=…
CF_STREAM_SIGNING_KID=
CF_STREAM_SIGNING_PRIVATE_KEY_BASE64=

SITE_URL=https://nuacinema.com
RESEND_API_KEY=…
```

**Provider config**
```ts
// src/config/video.ts
export const VIDEO_PROVIDER = { default: "mux" as const, allowSignedPlayback: false };
```

**Player component (generic)**
```tsx
// src/components/Video.tsx
type MuxProps={playbackId:string;poster?:string;loop?:boolean;muted?:boolean;autoplay?:boolean;playsinline?:boolean};
type CfProps={customerCode:string;videoId:string;poster?:string;loop?:boolean;muted?:boolean;autoplay?:boolean;playsinline?:boolean};
type FileProps={src:string;poster?:string;loop?:boolean;muted?:boolean;autoplay?:boolean;playsinline?:boolean};
export function Video(props: ({type:"mux"}&MuxProps)|({type:"cloudflare"}&CfProps)|({type:"file"}&FileProps)){
  const common={poster:props.poster,loop:props.loop??true,muted:props.muted??true,autoPlay:props.autoplay??true,playsInline:props.playsinline??true};
  if(props.type==="mux"){return(<video {...common} preload="metadata" controls={false}>
      <source src={`https://stream.mux.com/${props.playbackId}.m3u8`} type="application/x-mpegURL"/></video>);}
  if(props.type==="cloudflare"){const src=`https://customer-${props.customerCode}.cloudflarestream.com/${props.videoId}/iframe`;
    return(<div className="cf-video"><iframe src={src} loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowFullScreen title="Video"></iframe></div>);}
  return(<video {...common} preload="metadata" controls={false}><source src={("src"in props)?props.src:""} type="video/mp4"/></video>);
}
```

---

## Contact (v1 — LOCKED)

**Defaults:** CTA = `form`, Provider = `resend`, Email = `hello@nuacinema.com`

**Config**
```ts
// src/config/contact.ts
export const CONTACT = {
  cta: "form" as const, email: "hello@nuacinema.com",
  provider: "resend" as const,
  resend: { to: "hello@nuacinema.com", from: "Nuacinema Website <noreply@nuacinema.com>" },
  formspree: { endpoint: "https://formspree.io/f/xxxxxx" }
};
```

**Schema & API** (`/api/contact` with Resend), accessible form component, honeypot + min submit time.

---

## Analytics & Meta (v1 — LOCKED)

**Project fields**
- Plausible domain: `nuacinema.com`
- Socials: Instagram, YouTube, X, IMDb
- Default OG: `/public/meta/og-default.jpg` (1200×630, ≤200 KB)

**SEO config & helper**
```ts
// src/config/seo.ts
export const SEO = {
  siteName: "Nuacinema", domain: "nuacinema.com", baseUrl: "https://nuacinema.com",
  locale: "en-IN", themeColor: "#0A0A0C", description: "Nuacinema — cinematic ideas from Odisha to the world.",
  defaultOG: "/public/meta/og-default.jpg", twitterHandle: "@nuacinema"
} as const;
```

```ts
// src/lib/seo.ts (seoTags)
export function seoTags({ title, description, image, path, noIndex }:{title?:string;description?:string;image?:string;path?:string;noIndex?:boolean}){ /* …from chat… */ }
```

**JSON-LD:** `OrgJsonLD`, `WebsiteJsonLD`, `WorkJsonLD` helpers.

**Plausible script:**  
```html
<script defer data-domain="nuacinema.com" src="https://plausible.io/js/script.tagged-events.js"></script>
```

**Events:** `track("Contact Submit")`, `track("Play Hero")`, `track("Open Work",{slug})`.

**robots/sitemap/manifest:** included in earlier sections.

---

## Legal (v1 — LOCKED)

**Config**
```ts
// src/config/legal.ts
export const LEGAL = {
  companyName: "Nuacinema", email: "hello@nuacinema.com", address: "",
  copyright: `© ${new Date().getFullYear()} Nuacinema. All rights reserved.`,
  privacyPath: "/privacy",
  jurisdictions: { indiaDPDP: true, gdpr: false }
} as const;
```

**Privacy Policy:** `content/legal/privacy.mdx` (text from chat; update date & details).  
**Terms (optional):** `content/legal/terms.mdx`.

---

## Infrastructure (v1 — LOCKED)

**Repo & host**
- GitHub: `https://github.com/<you>/nuacinema`
- Host: **Vercel** (default) or Netlify

**Branching:** `main` = production; `feat/*` = preview. Protect `main`.

**CI (GitHub Actions):** `.github/workflows/ci.yml` (lint, typecheck, build).

**Vercel**
- Build: `npm run build` → `dist`
- ENV: `RESEND_API_KEY`, `MUX_*`, `CF_*`, `SITE_URL`
- DNS: A `@ → 76.76.21.21`; CNAME `www → cname.vercel-dns.com`
- Previews: inject `noindex` for `VERCEL_ENV === 'preview'`

**Netlify (alt):** `netlify.toml` with build & security headers.

**Caching & headers:** immutable for hashed assets; HTML no-cache; basic security headers.

**Backups/Rollbacks:** Vercel instant; Netlify publish previous deploy. Enforce 2FA; Dependabot weekly.

---

## Performance Budget (v1 — LOCKED)

**Core Web Vitals targets**
- **LCP ≤ 2.0 s**, hard fail > 2.5 s
- **CLS ≤ 0.05**
- **INP ≤ 200 ms**
- **TTFB ≤ 0.4 s**

**LCP asset**
```ts
// src/config/perf.ts
export const PERF = {
  lcp: { path: "/public/media/hero-poster.jpg", fetchPriority: "high" as const, preload: true },
  maxHomeWeightMB: 2.0
} as const;
```
`<link rel="preload" as="image" href="/public/media/hero-poster.jpg" fetchpriority="high">`  
`<img src="/public/media/hero-poster.jpg" width="2000" height="1125" fetchpriority="high" decoding="async" alt="Nuacinema showreel still" />`

**Budgets (gzip/BR):**
- **JS ≤ 90 KB**, **CSS ≤ 35 KB**, **HTML ≤ 40 KB**
- **Images first paint ≤ 500 KB** (LCP ≤ 350 KB)
- **3P JS ≤ 5 KB** (Plausible only)
- Requests @ first paint ≤ 16

**Page caps:** Home JS ≤ 80 KB; Work index posters above-the-fold ≤ 250 KB total; Work detail poster ≤ 300 KB.

**Lighthouse CI:** `budgets.json`, `lighthouserc.js`, workflow `perf.yml` (from chat).

**Runtime Web Vitals to Plausible:** web-vitals module snippet (from chat).

---

## Fill-in checklist (set these now)

- **Mux account available:** Yes/No — _email: ____@_____
- **Cloudflare Stream account available (optional):** Yes/No — _email: ____@_____
- **Temporary assets folder link:** `https://…`
- **Email to show/use:** `hello@nuacinema.com`
- **Plausible domain:** `nuacinema.com`
- **Social handles:** Instagram / YouTube / X / IMDb URLs
- **Default OG image:** `/public/meta/og-default.jpg`
- **Copyright line:** `© ${CURRENT_YEAR} Nuacinema. All rights reserved.`
- **Privacy link:** `/privacy`
- **GitHub repo URL:** `https://github.com/<you>/nuacinema`
- **Preferred host:** Vercel / Netlify
- **Max home page weight:** `2.0 MB` (excluding videos)
- **LCP target image:** `/public/media/hero-poster.jpg`

---

## Milestones (how we’ll work together)

- **Start M1** — Create repo scaffold, add configs (`nav.ts`, `homepage.ts`, `seo.ts`), stub pages, CI, and deploy to Preview.
- **Start M2** — Implement Homepage (hero via Mux + poster LCP), marquee strip, motion headline.
- **Start M3** — Implement Work index & detail, MDX schema & validation, gallery, shared-element transition.
- **Start M4** — About page grid & member MDX.
- **Start M5** — Awards aggregation & page.
- **Start M6** — Contact (Resend path + honeypot).
- **Start M7** — Analytics & Meta (Plausible events, JSON-LD, sitemap).
- **Start M8** — Performance hardening (budgets, LHCI), QA, go-live.

---

### Notes
- Respect `prefers-reduced-motion`; don’t ship heavy animation libs.
- Posters and images must include explicit `width/height` to avoid CLS.
- No secrets in client bundles. Playback IDs are public; tokens are not.
- Keep homepage within 2.0 MB (excluding streamed video).
