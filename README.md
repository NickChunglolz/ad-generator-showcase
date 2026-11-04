# Ad Creative Studio

AI-powered Instagram and Facebook static ad generator. Brand context in → creative ideas, ad copy, and on-brand images out, exportable as DOCX or XLSX.

🌐 **Live demo:** [brieflab.nickchunglolz.com](https://brieflab.nickchunglolz.com/)

> **Public showcase repo** — architecture and screenshots only. Source lives in a private repo.

## Stack

| Layer | Tech |
|-------|------|
| **frontend** | Next.js 14 · React · TypeScript · Tailwind CSS |
| **backend** | Bun · Express · TypeScript |
| **auth** | Google OAuth (with `BYPASS_AUTH` dev mode) |
| **LLMs** | OpenAI · Google Gemini · xAI Grok (factory + fallback) |
| **images** | DALL-E · Ideogram · Nano Banana · Stable Diffusion |
| **export** | `docx` (single ad) · `exceljs` (batch) |
| **storage** | Postgres on AWS RDS via Drizzle ORM · Redis cache for trends |
| **deploy** | AWS Lambda (arm64 container via ECR) + Amplify (frontend), GitHub Actions OIDC |

## Screens

| Project setup | Dashboard |
|---|---|
| ![](screenshots/project-setup.png) | ![](screenshots/dashboard.png) |
| **Ideas** | **Static ads** |
| ![](screenshots/ideas.png) | ![](screenshots/ads.png) |
| **Brief Builder** | **Performance history** |
| ![](screenshots/brief.png) | ![](screenshots/history.png) |

## Architecture

```mermaid
flowchart LR
    User([User<br/>browser])

    subgraph FE["Frontend · Next.js 14"]
        Pages["App Router pages<br/>home · dashboard · setup<br/>ideas · generate-ad · ads · image-chat"]
        APIClient["lib/api.ts<br/>(x-user-id header)"]
        Overlay["lib/imageTextOverlay.ts<br/>(canvas text overlay)"]
    end

    subgraph BE["Backend · Express on Bun"]
        Routes["Routes<br/>/api/projects · /api/ideas · /api/static-ads<br/>/api/images · /api/image-chat · /api/export<br/>/api/models · /api/inspirations"]
        Auth["middleware/auth<br/>(Google OAuth · BYPASS_AUTH)"]
        LLM["services/llm<br/>factory + providers<br/>(openai · gemini · grok · fallback)"]
        ImgGen["services/imageGeneration<br/>factory + providers<br/>(dalle · ideogram · nanoBanana · sd · fallback)"]
        Vision["services/visionAnalysis<br/>imageQualityCheck · imageChat"]
        Export["docx · exceljs"]
        DB[("Postgres<br/>via Drizzle ORM")]
    end

    subgraph Ext["External APIs"]
        Google["Google OAuth"]
        OpenAI["OpenAI<br/>GPT-* · DALL-E"]
        Gemini["Google Gemini"]
        Grok["xAI Grok"]
        Ideogram["Ideogram"]
        NanoBanana["Nano Banana"]
        SD["Stable Diffusion"]
    end

    User --> Pages
    Pages --> APIClient
    Pages --> Overlay
    APIClient -- "HTTP + x-user-id" --> Routes
    Routes --> Auth
    Auth --> Google
    Routes --> LLM
    Routes --> ImgGen
    Routes --> Vision
    Routes --> Export
    Routes --> DB
    LLM --> OpenAI
    LLM --> Gemini
    LLM --> Grok
    ImgGen --> OpenAI
    ImgGen --> Ideogram
    ImgGen --> NanoBanana
    ImgGen --> SD
    Vision --> OpenAI
```

## Core flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant BE as Backend
    participant LLM
    participant Img as Image API

    User->>FE: Sign in (Google or BYPASS_AUTH)
    User->>FE: Fill project context
    FE->>BE: PUT /api/projects/:id
    BE-->>FE: Project saved

    User->>FE: Generate ideas
    FE->>BE: POST /api/ideas/generate
    BE->>LLM: Prompt(project + inspirations)
    LLM-->>BE: Ideas[]
    BE-->>FE: Ideas[]

    User->>FE: Select idea → generate ad
    FE->>BE: POST /api/static-ads/generate
    BE->>LLM: Prompt(project + idea + platform)
    LLM-->>BE: Ad copy + visual concept
    BE-->>FE: StaticAdCreative

    opt Generate image
        FE->>BE: POST /api/images (adId)
        BE->>Img: Prompt(visual concept)
        Img-->>BE: imageUrl
        BE-->>FE: imageUrl (+ needsTextOverlay)
        alt needsTextOverlay
            FE->>FE: canvas overlay (headline + CTA)
        end
    end

    User->>FE: Export
    FE->>BE: GET /api/export/docx/:id
    BE-->>FE: .docx download
```

## Data model

```mermaid
erDiagram
    USER ||--o{ PROJECT : owns
    PROJECT ||--o{ IDEA : has
    PROJECT ||--o{ STATIC_AD : has
    IDEA ||--o{ STATIC_AD : "may seed"

    USER { string id PK }
    PROJECT {
        string id PK
        string userId FK
        string productName
        string productDescription
        string targetAudience
        string brandTone
        string marketingGoal
        string offer
        string preferredCTA
    }
    IDEA {
        string id PK
        string projectId FK
        string title
        string hook
        string description
        string layoutSuggestion
        string[] inspirationsUsed
    }
    STATIC_AD {
        string id PK
        string projectId FK
        string ideaId FK
        string platform
        string format
        string headline
        string primaryText
        string callToAction
        string visualConcept
        string designNotes
        string imageUrl
        string[] inspirationsUsed
    }
```

## What's new

- **Brief Builder.** Synthesizes a structured campaign brief (audience / tone / goal / CTA / rationale) from the project's history, past briefs, past ads, and live Reddit trends. Each field is editable inline; the diff between draft and accepted is persisted so future generations can learn from the user's corrections.
- **Performance history.** Drag-drop CSV of past ad performance — auto-recognizes raw Meta and Google Ads export headers (`Ad name`, `Link clicks`, `Amount spent (USD)`, etc.) without a column-mapping step. Top-quartile CTR rows are flagged as winners and feed the brief.
- **Idea → ad → history lineage.** When a CSV row's ad copy matches a previously-generated static ad, the history row is linked back to its originating idea. Closes the loop: which ideas actually shipped and won, vs which ones flopped.
- **Admin + allowlist.** Pre-approve premium emails before signup; entries auto-consume when the user registers. Server-side `requireAdmin` is the security boundary, with the frontend redirecting non-admins as UX.

## Design choices

- **Provider abstraction over vendor lock-in.** LLM and image generation each use a factory + provider pattern so the active backend is swapped via `.env`. A `fallback` provider returns deterministic stub data when no API key is set, so the app runs end-to-end without credentials — convenient for demos and CI.
- **Text overlay on the client.** DALL-E mis-spells text in generated images. For providers that can't render copy reliably, the frontend overlays the headline/CTA onto the image using a canvas, so headlines are always pixel-perfect.
- **Drizzle + Neon Postgres.** Migrations live in-repo and auto-apply on Lambda boot; no separate `migrate` step in CI. Connection pooling via Neon's serverless driver keeps cold-start cost low.
- **Lambda container, not zip.** Bun + native deps need an arm64 container image; deployed via GitHub Actions OIDC (no long-lived AWS keys). `--provenance=false --sbom=false` forces Docker v2 manifests because Lambda rejects OCI.
- **`BYPASS_AUTH` for fast iteration.** A single env flag swaps Google OAuth for a deterministic test user — same code path, no oauth dance during development.

## Why I built this

Static ad creative is a high-volume, high-iteration task that's well-suited to LLM-assisted ideation but poorly suited to LLM-only output (the image text gets butchered, the brand voice gets generic). The interesting design problem is the seam between the two: how much you let the model freelance, where you constrain it with structured prompts, and what you fix up in deterministic code on the way out.

## Author

[Nick Chung](https://github.com/NickChunglolz)
