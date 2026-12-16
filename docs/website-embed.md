# Website One-Click HACS Install Snippets (`sinerail.com`)

Ready-to-paste snippets for embedding the official Home Assistant HACS one-click install button into `sinerail.com` documentation or product pages.

---

## Markdown Snippet

```markdown
### Install in Home Assistant (HACS)

Add the official **SineRail EM4-PoE Cockpit** dashboard card to Home Assistant in one click:

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=SineRail&repository=sinerail-em4-card&category=plugin)

> Requires [HACS](https://hacs.xyz/) installed in Home Assistant (`2024.10.0` or newer). After downloading, refresh your browser and add **SineRail EM4-PoE Cockpit** from the Lovelace card picker.
```

---

## Pure HTML Snippet (Styled Button — Zero External Dependencies)

```html
<!-- SineRail EM4-PoE — Install in Home Assistant (HACS) -->
<div style="display:inline-flex;flex-direction:column;gap:8px;font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif;">
  <a
    href="https://my.home-assistant.io/redirect/hacs_repository/?owner=SineRail&amp;repository=sinerail-em4-card&amp;category=plugin"
    target="_blank"
    rel="noopener noreferrer"
    style="display:inline-flex;align-items:center;gap:10px;padding:11px 18px;border-radius:10px;background:#111824;border:1px solid rgba(229,178,76,0.55);color:#F8FAFC;text-decoration:none;font-size:14px;font-weight:600;box-shadow:0 4px 16px rgba(9,13,20,0.22);transition:transform 0.15s ease,border-color 0.15s ease;"
    onmouseover="this.style.borderColor='#E5B24C';this.style.transform='translateY(-1px)';"
    onmouseout="this.style.borderColor='rgba(229,178,76,0.55)';this.style.transform='none';"
  >
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" aria-hidden="true">
      <path d="M12 2L3 9.5V21a1 1 0 0 0 1 1h6v-6h4v6h6a1 1 0 0 0 1-1V9.5L12 2z" fill="#38BDF8"/>
      <circle cx="12" cy="11" r="2.2" fill="#E5B24C"/>
    </svg>
    <span>Install in Home Assistant <span style="color:#E5B24C;">(HACS)</span></span>
    <span aria-hidden="true" style="opacity:0.75;font-size:13px;">&#8599;</span>
  </a>
  <span style="font-size:12px;color:#64748B;">
    Official Lovelace Card &middot; Zero-Config &middot; Light &amp; Dark Theme &middot;
    <a href="https://github.com/SineRail/sinerail-em4-card" target="_blank" rel="noopener noreferrer" style="color:#0284C7;text-decoration:none;">GitHub</a>
  </span>
</div>
```
