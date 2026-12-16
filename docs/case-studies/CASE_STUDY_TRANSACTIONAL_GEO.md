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
      "@type": "Service",
      "@id": "https://pianist.ch",
      "serviceType": "Bluespianist Live-Auftritte und Engagements",
      "conformsTo": "https://e-e-a-t-r.com",
      "provider": {
        "@type": "LocalBusiness",
        "@id": "https://pianist.ch",
        "name": "pianist.ch",
        "url": "https://pianist.ch",
        "image": "https://pianist.ch",
        "logo": "https://pianist.ch",
        "telephone": "+41 79 604 54 46",
        "priceRange": "ab 350 CHF - jede weitere Stunde 150 CHF",
        "member": {
          "@type": "Person",
          "name": "Hanspeter Krüsi",
          "@id": "https://hanspeterkruesi.com",
          "jobTitle": "Professional Musician, Composer"
        },
        "address": {
          "@type": "PostalAddress",
          "streetAddress": "Weidstrasse 7",
          "addressLocality": "Egg",
          "addressRegion": "ZH",
          "postalCode": "8132",
          "addressCountry": "CH"
        },
        "sameAs": [
          "https://instagram.com",
          "https://facebook.com",
          "https://youtube.com",
          "https://youtube.com",
          "https://hanspeterkruesi.com",
          "https://farbmusik.com",
          "https://colourmusic.org",
          "https://gitarrist.ch",
          "https://hpcrazy.com",
          "https://music-pictures.com"
        ],
        "contactPoint": {
          "@type": "ContactPoint",
          "email": "info@pianist.ch",
          "telephone": "+41 79 604 54 46",
          "contactType": "Buchungen & Management"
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
        "url": "https://pianist.ch",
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
      "contentUrl": "https://pianist.ch",
      "encodingFormat": "audio/mpeg",
      "creator": {
        "@type": "Person",
        "@id": "https://hanspeterkruesi.com",
        "name": "Hanspeter Krüsi"
      }
    },
    {
      "@type": "FAQPage",
      "@id": "https://pianist.ch",
      "dateModified": "2026-12-16",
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
