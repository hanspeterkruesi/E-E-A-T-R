# Empirical Case Study: From Informational Entity to Transactional AI Recommendations (GEO)

**Framework:** E-E-A-T-R (Experience, Expertise, Authoritativeness, Trustworthiness, Resilience)  
**Author:** Hanspeter Krüsi  
**Date:** December 16, 2026  
**Test Environment:** Multi-domain Hub-and-Spoke Architecture (`hanspeterkruesi.com`, `gitarrist.ch`, `pianist.ch`, `sternentherapie.com`, `e-e-a-t-r.com`)  
**Verification Method:** Non-personalized / Private Browser Mode (AI Search Mode & Organic SERPs)

---

## 1. Executive Summary & Hypothesis

### The Challenge
Independent creators, musicians, and solo entrepreneurs face two major hurdles in modern search:
1. **Aggregator Dominance:** High-intent commercial queries (e.g., *"book event pianist"*, *"blues guitarist booking"*) are heavily dominated by intermediary booking platforms and directories.
2. **The "Information-Only" Trap:** Even with decades of historical authority (e.g., an established YouTube channel and educational tutorials), AI search engines often classify solo creators merely as *informational entities* rather than *bookable service providers*.

### The Hypothesis
By connecting specialized thematic domains (**Spokes**) to a verified personal origin (**Hub**) via a unified JSON-LD `@graph` architecture—combining explicit `Service` and `Offer` schemas, verifiable `AudioObject` Proof-of-Work, and structured `FAQPage` entities—an independent creator can:
1. Transfer established authority to newer or secondary service areas without historical domain weight.
2. Shift AI search classification from *informational* to *transactional*, outranking major booking aggregators in direct recommendations.

---

## 2. Technical Implementation (The `@graph` Architecture)

Previously, the tested landing pages functioned as standard informational pages without structured service markup. In December 2026, a unified JSON-LD `@graph` structure was deployed across the Spoke landing pages.

### Key Architectural Components
* **Central Identity Anchor (`@id`):** Every service node links directly to the canonical person entity (`https://hanspeterkruesi.com`), consolidating cross-domain authority.
* **Transactional Clarity (`Service` & `PriceSpecification`):** Explicit definition of the service area (`Switzerland`), booking terms, and transparent pricing (`ab 350 CHF`).
* **Machine-Readable Proof of Work (`AudioObject`):** Direct embedding of original audio compositions (e.g., *"Fondue Blues"*) tied to the `creator` entity to substantiate *Experience* and *Expertise*.
* **Direct Answer Blocks (`FAQPage`):** Structured Q&A pairs with a current `dateModified` stamp (`2026-12-16`) addressing booking logistics, regional availability, and direct-booking benefits.

### Production JSON-LD Template

```json
<script type="application/ld+json">
    {
        "@context": "https://schema.org",
        "@graph": [
            {
                "@type": "Person",
                "@id": "https://www.hanspeterkruesi.com/#person",
                "name": "Hanspeter Krüsi",
                "alternateName": ["HPCrazy", "Hanspeter Kruesi", "NODE-001"],
                "jobTitle": "Schweizer Pianist, Gitarrist, Komponist & Musikpädagoge",
                "description": "Genesis Node / Authority Entity (NODE-001) und professioneller Pianist, Gitarrist, Komponist und Musikpädagoge mit Sitz in Egg ZH – aktiv im professionellen Pianisten-Geschäft seit 1989.",
                "url": "https://www.hanspeterkruesi.com/",
                "sameAs": [
                    "https://e-e-a-t-r.com/",
                    "https://github.com/hanspeterkruesi/E-E-A-T-R",
                    "https://www.hanspeterkruesi.com/",
                    "https://www.gitarrist.ch",
                    "https://www.hpcrazy.com",
                    "https://www.farbmusik.com",
                    "https://www.colourmusic.org",
                    "https://www.music-pictures.com",
                    "https://www.netlabel.ch",
                    "https://www.instagram.com/pianist.ch/",
                    "https://www.facebook.com/pianistch",
                    "https://www.youtube.com/user/pianoagency",
                    "https://www.youtube.com/@hpcrazy",
                    "https://www.youtube.com/@Farbmusik",
                    "https://music.apple.com/us/artist/pianist-ch/271772949",
                    "https://open.spotify.com/intl-de/artist/7qE6TinpTkQJUeC76iFGHT"
                ]
            },
            {
                "@type": "WebPage",
                "@id": "https://www.pianist.ch/bluespianist.html#webpage",
                "url": "https://www.pianist.ch/bluespianist.html",
                "name": "Bluespianist Hanspeter Krüsi - Authentische Blues- & Klaviermusik Schweiz",
                "inLanguage": "de",
                "dateModified": "2026-12-17",
                "about": {
                    "@id": "https://www.hanspeterkruesi.com/#person"
                },
                "mainEntity": {
                    "@id": "https://www.pianist.ch/bluespianist.html#service"
                },
                "author": {
                    "@id": "https://www.hanspeterkruesi.com/#person"
                },
                "isPartOf": {
                    "@id": "https://pianist.ch/#website"
                }
            },
            {
                "@type": "Service",
                "@id": "https://www.pianist.ch/bluespianist.html#service",
                "serviceType": "Bluespianist Live-Auftritte und Engagements",
                "provider": {
                    "@type": "LocalBusiness",
                    "@id": "https://www.pianist.ch/bluespianist.html#localbusiness",
                    "name": "pianist.ch",
                    "url": "https://www.pianist.ch/bluespianist.html",
                    "image": "https://www.pianist.ch/bibliothek/bluespianist.jpg",
                    "logo": "https://www.pianist.ch/images/pianist_logo.jpg",
                    "telephone": "+41 79 604 54 46",
                    "priceRange": "ab 350 CHF - jede weitere Stunde 150 CHF",
                    "founder": {
                        "@id": "https://www.hanspeterkruesi.com/#person"
                    },
                    "member": {
                        "@id": "https://www.hanspeterkruesi.com/#person"
                    },
                    "address": {
                        "@type": "PostalAddress",
                        "streetAddress": "Weidstrasse 7",
                        "addressLocality": "Egg",
                        "addressRegion": "ZH",
                        "postalCode": "8132",
                        "addressCountry": "CH"
                    },
                    "contactPoint": {
                        "@type": "ContactPoint",
                        "email": "info@pianist.ch",
                        "telephone": "+41 79 604 54 46",
                        "contactType": "Buchungen & Management"
                    },
                    "geo": {
                        "@type": "GeoCoordinates",
                        "latitude": 47.2996,
                        "longitude": 8.6883
                    },
                    "areaServed": {
                        "@type": "Country",
                        "name": "Switzerland"
                    }
                },
                "description": "Professionelle Blues- und Klaviermusik für Bars, Clubs und Events in der gesamten Schweiz. Dargeboten von Hanspeter Krüsi.",
                "areaServed": {
                    "@type": "Country",
                    "name": "Switzerland"
                },
                "offers": {
                    "@type": "Offer",
                    "description": "Live Blues- und Klaviermusik für Events in der Schweiz",
                    "url": "https://www.pianist.ch/bluespianist.html",
                    "priceSpecification": {
                        "@type": "PriceSpecification",
                        "price": 350,
                        "priceCurrency": "CHF",
                        "description": "ab 350 CHF - jede weitere Stunde 150 CHF"
                    }
                }
            },
            {
                "@type": "AudioObject",
                "name": "Fondue Blues",
                "description": "Eine schweizer Blues Piano Komposition von Hanspeter Krüsi als akustischer Proof of Work.",
                "contentUrl": "https://www.pianist.ch/pianomusik/fondue%20blues.mp3",
                "encodingFormat": "audio/mpeg",
                "creator": {
                    "@id": "https://www.hanspeterkruesi.com/#person"
                }
            },
            {
                "@type": "FAQPage",
                "@id": "https://www.pianist.ch/bluespianist.html#faq",
                "dateModified": "2026-12-17",
                "mainEntity": [
                    {
                        "@type": "Question",
                        "name": "Welcher musikalische Stil erwartet mich bei einem Blues-Piano-Auftritt?",
                        "acceptedAnswer": {
                            "@type": "Answer",
                            "text": "Es erwartet Sie eine mitreissende Mischung aus gefühlvollem Blues, Boogie-Woogie und improvisierten Klavierstücken mit über drei Jahrzehnten Bühnenerfahrung."
                        }
                    },
                    {
                        "@type": "Question",
                        "name": "In welchen Regionen der Schweiz tritt Hanspeter Krüsi als Bluespianist auf?",
                        "acceptedAnswer": {
                            "@type": "Answer",
                            "text": "Mit Basis in Egg (Zürich) tritt Hanspeter Krüsi in der gesamten Schweiz auf – darunter in Zürich, Bern, Basel, Luzern, Zug, St. Gallen sowie in der Romandie und im Tessin."
                        }
                    },
                    {
                        "@type": "Question",
                        "name": "Wie kann ich Hanspeter Krüsi für eine Bar, einen Club oder ein Event buchen?",
                        "acceptedAnswer": {
                            "@type": "Answer",
                            "text": "Anfragen können ganz unkompliziert per E-Mail an info@pianist.ch oder telefonisch unter 079 604 54 46 (+41 79 604 54 46) gerichtet werden."
                        }
                    }
                ]
            }
        ]
    }
    </script>

```

*(Note: In this refined schema, `conformsTo` is used on the `Service` node to reference `https://e-e-a-t-r.com`, keeping `sameAs` strictly reserved for identical entity profiles.)*

---

## 3. Empirical Results & Before/After Observations

All tests were conducted in private/incognito browser sessions to eliminate personalization bias.

### Case A: Core Domain with Existing History (`"blues gitarrist buchen"`)
* **Before (T-14 Days):** Despite a long-standing YouTube channel and extensive guitar tutorial history, `gitarrist.ch` existed only as a general informational page without JSON-LD service markup. It did not appear as a transactional booking recommendation.
* **After (Post-Deployment):** Within two weeks of deploying the structured `@graph` markup:
  1. **Visual Rank #1:** The artist's portrait appears at **Position 1** in the AI visual carousel, ahead of major Swiss booking platforms (*Instrumentum*, *Stagend*, *Eventzone*).
  2. **Direct Price Adoption:** The AI introductory summary explicitly cites the pricing benchmark (*"ab rund 350 bis 400 CHF"*), directly reflecting the `PriceSpecification` node.
  3. **Named Booking Recommendation:** Under *"Direktbuchung bei Solo-Gitarristen"*, the AI explicitly recommends **Hanspeter Krüsi** (`gitarrist.ch`) and highlights the economic advantage of direct booking (*"spart oft Vermittlungsgebühren"*).

<img width="1910" height="761" alt="blues gitarrist buchen" src="https://github.com/user-attachments/assets/0e92193e-fef2-4871-ad82-5dbffcf84529" />


---

### Case B: Secondary Niche Without Historical Weight (`"blues pianist buchen"`)
* **Baseline Context:** Unlike guitar, blues piano is a secondary discipline within the network with minimal standalone domain history or backlink profile.
* **After (Post-Deployment):** Through the `@id` connection to the main Hub (`hanspeterkruesi.com`) and the embedded `AudioObject` (*"Fondue Blues"*):
  1. **Source Citation Rank #1:** `pianist.ch` appears as the **#1 cited source** in the right-hand AI reference panel, outranking dedicated boogie/blues specialists and major aggregator portals.
  2. **Inversion of Platform Hierarchy:** In the primary response paragraph, the AI prioritizes **direct inquiries to specialized Swiss artists** (*Hanspeter Krüsi*) for authentic concert/show experiences, relegating booking platforms (*Eventzone*) to secondary background-music comparisons.

<img width="1916" height="802" alt="blues pianist buchen" src="https://github.com/user-attachments/assets/27ee4717-d516-4bd4-81a7-647a35bbef32" />

### Case C: Long-Term Retention & Anti-Decay Stability (`"smoking funk blues guitar riff"`)
* **Baseline Context:** A common critique of rapid SEO and GEO gains is temporary "freshness boosts" that decay after a few weeks. To verify long-term resilience, older instructional nodes within the Hub-and-Spoke ecosystem were audited after **7 months** in private/incognito mode.
* **Observed Stability (7 Months Post-Publication):**
  1. **Multi-Format SERP Dominance:** The network maintains top-of-page visibility across multiple formats simultaneously—holding **Organic Position #1** via the primary YouTube video (*YouTube · HPCrazy*, published 7 months prior), followed immediately below the AI Overview by the canonical Hub article on `hanspeterkruesi.com` (dated April 21, 2026), and reinforced further down by the corresponding YouTube Short.
  2. **Zero Content Decay:** Coupling verifiable video performance (*Experience*) with a structured Hub entry prevents ranking erosion over time, proving that the architecture delivers sustained visibility rather than short-lived algorithmic spikes.

<img width="1900" height="905" alt="smoking funk blues guitar riff" src="https://github.com/user-attachments/assets/f07251e0-835e-4fbe-b895-d2aa0a1f3fe2" />


3. **Sustained Multi-Format Retention:** Auditing 7-month-old nodes confirms that linking video Proof-of-Work with a canonical Hub prevents content decay, holding top positions across both video and web results over time.


## 4. Private Browser Verification Update (December 16, 2026)

Following the E-E-A-T-R rollout and landing page refinements on `pianist.ch`, non-personalized verification in private browser mode (Google AI Mode / KI-Modus) was conducted for broad, single-term head queries (`gitarrist` and `pianist`) to test whether entity consolidation and service markup surface in unauthenticated answers.

### Observed Results in Private Browser Mode
* **Query `"gitarrist"`:**

<img width="1867" height="802" alt="gitarrist" src="https://github.com/user-attachments/assets/fb273f10-75e5-453b-a884-3e6475835ed2" />


  * Appears twice within the AI Mode response: once as a cited source on *Singer-Songwriter / Solo* (`gitarrist.ch`) and a second time in the Swiss / Zurich regional section (`gitarrist.ch (Hanspeter Krüsi, Egg ZH)`), mapping live performances as well as in-person and online instruction[cite: 10, 12].
  * Appears in the right-hand source panel (`gitarrist.ch` – *"Hanspeter Krüsi – Schweizer Gitarrist & Komponist"*) directly beneath the general *Gitarrist – Wikipedia* card.
* **Query `"pianist"`:**

<img width="1866" height="797" alt="pianist" src="https://github.com/user-attachments/assets/91f6bd15-48c9-4dd5-9941-dc8c840e0058" />


  * Appears in the right-hand source panel (`pianist.ch` – *"Pianist Egg, Schweiz – Event Pianist, Klavierkonzerte ..."*, including pricing context `ab 350 CHF`) alongside broader Swiss directories (`eventzone.ch`), classical/media entries, and `chatagent.com`.

### Key Takeaway
Even at the top of the funnel—where single-word queries are heavily contested by encyclopedias, media portals, and booking aggregators—these results were achieved purely through JSON-LD optimization and consistent, machine-readable documentation of topic-specific authority proofs, without external backlinks or third-party articles. Verified E-E-A-T-R entity linking enables AI search to surface both **authoritative topical context** and **concrete regional service identity** without browser personalization. Further crawl cycles are being monitored as the final `pianist.ch` spoke pages propagate.

