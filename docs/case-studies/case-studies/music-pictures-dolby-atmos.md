# Case Study: Entity Consolidation & On-Page Alignment on `music-pictures.com`

**Date of Observation:** December 2026  
**Domain:** `https://www.music-pictures.com/`  
**Related Hub / Spoke Nodes:** `https://www.hanspeterkruesi.com/` (Central Hub / `#person`), `https://netlabel.ch/` (`#organization`), `https://pianist.ch/dolby-atmos-piano.html` (Dolby Atmos Piano Showcase)  
**Target Query Observed:** `swiss composer dolby atmos`  
**Framework:** E-E-A-T-R (Experience, Expertise, Authoritativeness, Trustworthiness, Resilience)

---

## 1. Context & Objective

Prior to this update, `music-pictures.com` already operated as part of the broader `hanspeterkruesi.com` hub-and-spoke network, but its `index.html` still used an older, standalone JSON-LD structure:

* It declared a local `#person` and `#organization` node under `music-pictures.com` instead of referencing the central network entities.
* Duplicate `sameAs` arrays were repeated across multiple schema objects (`WebPage`, `Organization`, `Person`).
* The page lacked a dedicated, visible content section addressing **Dolby Atmos** and **Spatial Audio**, despite those formats already being part of the production portfolio.

**Objective:** Align `music-pictures.com` with the unified network JSON-LD architecture and sharpen on-page topical clarity around **Swiss Composer** and **Dolby Atmos** without altering the existing site layout.

---

## 2. Changes Implemented

1. **JSON-LD Entity Consolidation (`index.html`)**
   * Replaced the local entity nodes with canonical `@id` references pointing to:
     * `https://www.hanspeterkruesi.com/#person` (Hanspeter Krüsi, *Swiss Composer*)
     * `https://netlabel.ch/#organization` (Netlabel Music, IFPI Label Code `LC 14822`, ISRC Prefix `CH471`)
   * Centralized `sameAs` profile links on the `Person` node instead of duplicating them across `WebPage` and `WebSite`.
   * Updated metadata (`inLanguage: "en"`, `dateModified`, `copyrightNotice`, `usageTerms`, `license`) and removed the unused `SearchAction` reference.

2. **On-Page Semantic Alignment**
   * Updated `<title>`, `<meta name="keywords">`, `<meta name="description">`, and the hero banner copy to explicitly include **Swiss Composer** and **Dolby Atmos**.
   * Fixed minor legacy typos (*"Royality"* → *"Royalty"*).

3. **Dedicated Spotlight Section (`#four`)**
   * Added a new `#four` section matching the existing 3-column Landed/Skel grid layout (`spotlight style1 bottom`) with visual asset `images/pic05.jpg`.
   * Linked directly to the dedicated showcase page on the spoke domain: `https://pianist.ch/dolby-atmos-piano.html`.

---

## 3. Observed Result

Approximately **48 hours (2 days)** after deploying the updated `index.html`:

* For the search query **`swiss composer dolby atmos`**, Google’s **AI Overview** directly cited **Hanspeter Krüsi** alongside established Swiss composers working in Dolby Atmos (Martin Villiger, Dominik Scherrer, Boris Blank).
* `music-pictures.com` appeared directly as one of the primary source cards in the right-hand citation panel of the AI Overview.

### Documentation

<img width="1920" height="1020" alt="casestudy music-pictures" src="https://github.com/user-attachments/assets/2a6eb2c3-78e6-4b88-b3ff-d87a4ddcc6a1" />


---

## 4. Interpretation & Limitations

* **Observed correlation, not a guaranteed ranking switch:** This result does not claim that JSON-LD consolidation or adding a single content section universally guarantees AI Overview inclusion.
* **Why it worked here:** The rapid pickup aligns with the core E-E-A-T-R principle of **signal consistency**—the visible page content, internal/cross-domain links (`pianist.ch`), unified entity identifiers (`#person` / `#organization`), and crawlable, resilient infrastructure all reinforced the exact same fact simultaneously.
* **Scope:** Snapshot observations in AI Overviews can fluctuate by location, time, and query phrasing.

---

**Author:** Hanspeter Krüsi (`hanspeterkruesi.com` / `e-e-a-t-r.com`)  
**License:** CC-BY-SA 4.0  
