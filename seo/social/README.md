# WietStore social profiles: setup kit

Created 2026-12-10. Same workflow as the free blog posts: the owner signs up (password, email/phone codes, CAPTCHAs), then Claude fills in the profile.

## Identity (use the same everywhere)

| Field | Value |
|---|---|
| Display name | WietStore |
| Username / handle | `bestwiets` (matches Tumblr @bestwiets). Fallbacks: `wietstore_nl`, `bestwiets_com` |
| Website | https://bestwiets.com |
| Sign-up email | bestwiets@outlook.com (not a personal Gmail) |
| Profile picture | `profile-1000.png` (1000×1000, crops to a circle cleanly) |
| X header | `banner-x-1500x500.png` |
| Facebook cover | `cover-facebook-1640x624.png` |
| Category (FB / IG / Pinterest) | Education / "Magazine" or "Website". Do NOT pick "Shopping & retail" |

## Content rule for all four platforms

Meta (Facebook, Instagram) and Pinterest don't allow content that promotes buying or selling cannabis. Profiles that do get restricted, and the linked domain can be blocked across the platform. X is more permissive but still restricts promotion in some countries. So, like the blog posts:

- Profiles present WietStore as **guides, strain knowledge and Dutch cannabis culture**, 18+.
- No prices, no "order now", no "DM to buy", no delivery claims in bios, posts or pins.
- Link to the homepage or guide pages, not to product or checkout pages.

## Bios

**X (max 160):**
Sortenwissen, Qualität & Lagerung, Guides aus Holland 🇳🇱 | Strain & quality guides for DE · BE · CH · AT | 18+

**Instagram (max 150):**
🌿 Guides zu Sorten, Qualität & Lagerung
🇳🇱 Cannabis-Kultur aus Holland
DE · BE · CH · AT | 18+

**Facebook page, intro (max 101):**
Guides zu Cannabis-Sorten, Qualität und Lagerung, mit Wissen aus Holland. Nur für Erwachsene 18+.

**Facebook page, About (longer):**
WietStore teilt praxisnahe Guides rund um Cannabis: Sortenprofile (Indica, Sativa, Hybride), Qualität erkennen, richtige Lagerung und die Geschichte der niederländischen Coffeeshop-Kultur. Für Leserinnen und Leser in Deutschland, Belgien, der Schweiz und Österreich. Nur für Erwachsene ab 18 Jahren. Informiere dich über die Gesetze in deinem Land.

**Pinterest, About (max 500):**
WietStore: guides about cannabis strains, quality and storage, with know-how from the Netherlands. Strain profiles (Amnesia Haze, White Widow, Northern Lights…), how to recognise quality, storage tips and Dutch coffeeshop history. In German, French and English. Adults 18+ only.

## Website ↔ profile linking (after the accounts exist)

1. Profile → site: the website field on each platform points to https://bestwiets.com.
2. Site → profiles: ✅ done 2026-12-10 in the index.html template (regenerated into all pages). The Organization schema `sameAs` lists all 4 profiles, there's a footer icon row, and the header top bar's Facebook, X and Pinterest icons now link to the real profiles (LinkedIn and Telegram there are still `#`).
3. Pinterest "claim website": ✅ `<meta name="p:domain_verify">` added to the template head. After the push goes live, press "Claim your website" in Pinterest.

## Status

| Platform | Handle | Profile URL | Bio | Avatar | Banner | Website link | Notes |
|---|---|---|---|---|---|---|---|
| X | @Bestwiets | https://x.com/Bestwiets | ✅ | ⏳ owner uploads | ⏳ owner uploads | ✅ bestwiets.com | Created 2026-12-10, name WietStore, location Nederland. Pinned intro post → /indica-sativa-hybride-unterschied: https://x.com/Bestwiets/status/2131059457056444728. New-account "graduated access" limits reach for now. (An older unrelated account @Liamfitness_88 was logged out, not used.) Avatar/header: X shows them in the editor but doesn't save uploads made by script, so the owner uploads them by hand. |
| Facebook page | (no username yet) | https://www.facebook.com/profile.php?id=61597421581047 | ✅ | ✅ leaf logo | ✅ WietStore cover | ✅ https://bestwiets.com | Page created 2026-12-10, category "Education website", type Business; marketing emails off. Later: set a username (facebook.com/bestwiets) under Page settings. |
| Instagram | @bestwiets | https://www.instagram.com/bestwiets/ | ✅ | ✅ leaf logo | n/a | ✅ https://bestwiets.com (clickable bio link, added by owner in the app 2026-12-10; temporary bio text line removed) | Created 2026-12-10 (renamed from the auto username), name WietStore. Professional account ✅ (category Education, confirmed on profile 2026-12-10); Connected to the WietStore Facebook Page (owner, in the app). Signed up with a separate Gmail, not bestwiets@outlook.com. |
| Pinterest | bestwiets | https://www.pinterest.com/bestwiets/ | ✅ About | ⏳ owner uploads | n/a | ✅ https://bestwiets.com | Business account created 2026-12-10, name WietStore (username changed from the auto-generated one). Website claimed by owner 2026-12-10 (meta tag deployed in commit 5664a45). Board: "Cannabis-Guides". |

## Posts log

| Date | Topic | Platform | URL | Links to |
|---|---|---|---|---|
| 2026-12-10 | THC-Gehalt erklärt (DE), branded card image | Facebook | https://www.facebook.com/photo/?fbid=122097772773580719 | /thc-gehalt-erklaert (in text) |
| 2026-12-10 | THC-Gehalt erklärt | X | https://x.com/Bestwiets/status/2131118343583326369 | /thc-gehalt-erklaert |
| 2026-12-10 | THC-Gehalt erklärt | Instagram | https://www.instagram.com/bestwiets/p/Dgx-eC-iYCM/ | "Link in Bio" (bestwiets.com) |
| 2026-12-10 | THC-Gehalt erklärt (2:3 pin) | Pinterest | https://de.pinterest.com/pin/228346643604286462/ | /thc-gehalt-erklaert (Pinterest adds utm tags) |

Card images are drawn in the browser from the favicon leaf (1080×1350 for FB/X/IG, 1080×1620 for Pinterest). Next topic ideas from existing guides: /indica-sativa-hybride-unterschied, /vorgerollte-joints-lagerung-frische, /haschisch-kaufen-sorten-qualitaet, /cali-weed-kaufen.
