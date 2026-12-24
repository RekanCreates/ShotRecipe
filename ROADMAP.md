# ROADMAP.md — ShotRecipe

Prioritised, **free-first** product and engineering roadmap for ShotRecipe.

> **Verification rule:** Do not mark any item complete (`[x]`) until the implementation has been verified in code, tests, or CI on `main`. All items below start unchecked pending the baseline audit (`TASK-001`) and verification.

---

## P0 — Stability, Baseline Audit & Collaboration Foundations

- [ ] **Application stability & baseline audit:** Complete a read-only audit of `MainActivity.java`, `AccountActivity.java`, `SupabaseService.java`, `CloudConfig.java`, `AndroidManifest.xml`, `supabase/schema.sql`, and scripts (`TASK-001`).
- [ ] **Automated verification baseline:** Add JUnit unit tests for recipe generation/formatting/lens mapping logic, run `validate_references.py` in CI, and enable Android Lint checks.
- [ ] **Safe favorites sync & auth lifecycle:** Fix offline-to-cloud favorites overwrite risk, add Supabase access-token refresh using `refresh_token`, review encrypted token storage and `allowBackup`, and improve account error states.
- [ ] **Repository maintainability decision:** Evaluate and (only with owner approval) migrate from ZIP-based source storage to unpacked tracked source files with a root `.gitignore` and optional Gradle Wrapper.
- [ ] **CI hygiene & deprecated APIs:** Resolve the deprecated API warning in `MainActivity.java` (modern back navigation), monitor `actions/upload-artifact` Node.js 24 upgrade, and keep free-tier storage/minutes lean.

## P1 — Photography Reference Quality, Assets & Category Accuracy

- [ ] **Storage & manifest alignment:** Standardise bucket name (`reference-images` vs `reference-masters`), object key paths (`masters/`/`previews/`/`thumbs/` vs `references/ref_###/`), and asset preparation/upload tooling (`tools/upload_to_supabase.sh`).
- [ ] **Photography reference quality & rights clearance:** Replace all 120 placeholder images (`rights_status = REPLACE_WITH_CLEARED_LICENSE`) with genuinely high-resolution (3840 px+ long edge, >= 1.5 MB master gate, <= 50 MP), properly licensed/owned masters with completed creator, source URL, and license metadata.
- [ ] **Category accuracy audit:** Review every recipe's title, description, visual match, and exposure settings across all 20 categories (6 items each) and fix misclassified or weak references.
- [ ] **Recipe data externalisation:** Move hardcoded recipe/device definitions out of `MainActivity.java` into a structured, testable dataset kept in sync with `reference_manifest.csv` and future Supabase `public.references`.

## P1 — Image Loading, Caching & Performance

- [ ] **Image loading & caching strategy:** Verify Glide thumbnail sizing, disk/memory caching, placeholder/error states, and zero unnecessary network traffic while offline or before cloud masters are populated.
- [ ] **Cloud master progressive loading (free-tier aware):** Once `reference-images` is populated, load fast local/thumbnail previews first and fetch high-resolution masters on demand with deterministic offline fallback and zero wasted bandwidth.
- [ ] **Deep-zoom performance:** Profile `SubsamplingScaleImageView` tile DPI, memory footprint, loading states, and recovery on invalid/missing image sources across low- and mid-range Android devices.
- [ ] **App & scroll performance:** Profile cold start time, `ListView` scrolling (evaluate `RecyclerView` migration if warranted), and avoid main-thread I/O or unnecessary object allocations.

## P2 — Reference Detail Screens, Lens Comparisons & Camera Guidance

- [ ] **Reference detail screen polish:** Audit layout spacing, scrolling ergonomics, typography hierarchy, metadata completeness (lighting, composition, distance, best time, white balance rationale), and accessibility across screen sizes.
- [ ] **Lens comparisons:** Make Ultra-wide / Main / Telephoto comparisons clearer and more actionable per device (`vivo X300`, `vivo X300 Pro`, Generic Android), while honestly labeling simulated/guidance changes vs real per-lens captures.
- [ ] **Camera guidance:** Replace generic fallback explanations in `whyText` / `adaptNote` with specific, photography-accurate Pro Mode guidance (exposure triangle trade-offs, motion control, highlight protection, tripod warnings, WB intent).
- [ ] **Device profiles expansion:** Structure device optical specs (focal lengths, apertures, sensor/lens notes) cleanly so additional Android devices can be added without hardcoding string conditionals.

## P2 — UI Quality & Accessibility

- [ ] **UI quality & design consistency:** Standardise spacing, typography, cards, empty states, offline banners, and dark-theme contrast across library, detail, and account screens.
- [ ] **Edge-to-edge & orientation support:** Verify system-bar insets (`targetSdk 35`), font scaling, talkback/content descriptions, minimum touch targets, and whether portrait lock should remain.
- [ ] **App branding & launch basics:** Add proper app icon assets (`mipmap`), release-ready naming/versioning hygiene, privacy policy/terms placeholders, and release build verification (without publishing until approved).

## P3 — Future Product Ideas (Uncommitted / Post-Foundation)

- [ ] **User-imported references & EXIF reader:** Allow users to inspect EXIF metadata on their own photos locally without paid backend services.
- [ ] **Saved/custom recipes cloud sync:** Wire the existing `public.saved_recipes` schema table with clear conflict rules once favorites sync is stable.
- [ ] **On-device shooting guidance helpers:** Explore free, offline helpers (golden/blue hour calculator from local clock/optional coarse location, reciprocity/shutter helpers) before any ML/network features.
- [ ] **Reference-to-recipe analysis & live assistant:** Deferred until core library quality, licensing, stability, and UX are solid.
