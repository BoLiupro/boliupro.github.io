# Validation

## CV refresh — 27 November 2026

- Replaced the shared CV download with the supplied one-page `CV.pdf`, preserving the URL used by both language variants.
- The published source asset matches the supplied file by SHA-256.

## CIE Youth Annual Conference and research interests — 22 November 2026

- Added one bilingual News item covering the user's oral presentation and poster at the 28th CIE Youth Annual Conference, dated November 2026.
- Added two presentation-selection records to Awards, with the corresponding certificate covers and PDF downloads; 23 records now generate 45 homepage preview cards (10/7/23/5).
- Reduced current research interests to Agentic AI and Human–AI Interaction in both language variants, About Me, metadata, the website README and the GitHub profile README.

## Temporarily hide AgentApp — 27 October 2026

- Marked AgentApp as hidden and filtered it from both language variants of Publications and homepage previews.
- Excluded its standalone PDF and cover from the generated public site and removed the corresponding AAAI venue from both About Me paragraphs.
- Retained the source record for restoration. The public lists now contain ten papers and 43 preview cards (10/7/21/5).
- Checked the GitHub profile README: it contains no AgentApp entry or anonymous repository link requiring removal.

## Research Interests card refinement — 26 October 2026

- Removed the Vision-Language Models card from both language variants of the homepage Research Interests section.
- Each homepage now shows four interest cards: Agentic AI, Spatial Understanding, Spatial Intelligence and Human–AI Interaction.

## Human–AI Interaction research interest — 26 October 2026

- Added Human–AI Interaction to the bilingual Research Interests cards, research vision and About Me paragraph.
- Updated English and Chinese page metadata and the website repository README.
- The GitHub profile README also includes this interest in its English list, Chinese introduction and PhD research directions.

## WWW 2027 manuscript updates — 26 October 2026

- Replaced MOTION with the supplied latest 12-page PDF and refreshed its framework cover.
- Added Image2Traffic as an 11-page WWW 2027 manuscript under review, with a bilingual abstract summary, Figure 3 cover and anonymous code link.
- Image2Traffic follows MOTION in the shared publication list. Both languages now contain 11 papers and 44 homepage preview cards (11/7/21/5).
- Both downloadable PDFs are unchanged copies of the supplied files. Image2Traffic displays the six authors in the order confirmed by the user, with Bo Liu emphasized consistently with other papers.

## HPDM manuscript refresh — 24 October 2026

- Replaced the HPDM PDF with the supplied 31-page manuscript and synchronized its title, author order and bilingual summary.
- The shared publication record updates both Publications pages and homepage previews. The user confirmed Accident Analysis & Prevention (AAP) as the submission venue; both About Me venue lists also reflect AAP. The status remains Under Review.
- The published PDF is an unchanged copy of the supplied source.

## CV refresh — 24 October 2026

- Replaced the CV download with the supplied one-page `LiuBo_CV.pdf`, preserving the existing URL used by both language variants.
- The published copy matches the supplied file by SHA-256.

## MOTION submission update — 24 October 2026

- Updated MOTION from KDD 2027 to WWW 2027 while keeping its status as Under Review.
- Replaced the downloadable MOTION PDF with the revised 12-page anonymous WWW manuscript.
- Added WWW to the bilingual About Me venue list; KDD remains because R2-Transfer is still listed as KDD 2027 Under Review.

## 2026 National Scholarship — 17 October 2026

- Added the 2026 National Scholarship for Graduate Students as the newest bilingual News item and the first entry in the Awards timeline.
- Created a privacy-safe WebP proof image from the supplied selection notice. It retains the notice heading, college seal and Bo Liu's selected-record row while excluding the student number and unrelated student records.
- Both homepages now generate 43 preview cards: 10 publications, 7 projects, 21 awards and 5 hobbies / volunteering entries.

## Smart City competition certificate — 2 October 2026

- Replaced the project-presentation placeholder with the formal National Third Prize certificate for the 11th China Graduate Smart City Technology and Creative Design Competition.
- The bilingual award entry now labels the image as an award certificate and uses localized accessible text.

## Research vision and application files — 29 September 2026

- Replaced the CV and self-introduction downloads with the latest supplied `LB_CV-v3.pdf` and 16-slide `HNU_BoLiu_web.pptx`; their published copies match the source files by SHA-256.
- Updated both homepages to show Agentic AI as the core focus and Spatial Understanding, Spatial Intelligence and Vision-Language Models as research directions.
- Updated the About Me vision paragraph, bilingual metadata and the visible PPTX size label.

## Application file refresh — 25 September 2026

- Replaced the CV download with the latest supplied `LB_CV-v3.pdf` and the self-introduction download with the supplied 17-slide `HNU_BoLiu_v1.pptx`.
- SHA-256 comparisons confirm that both published assets match their supplied source files exactly.
- Updated the visible PPTX size from 31 MB to 24 MB.

## Hunan University scholarship evidence — 22 September 2026

- The supplied university proof explicitly lists First Prize Scholarships in 2024 and 2025.
- Both bilingual award entries now point to one WebP proof image. The student ID, national ID and verification QR code are excluded from the published image; the original PDF stays outside the site.

## Research vision and application materials — 19 September 2026

- Both homepages show Spatiotemporal Intelligence first as current research, followed by Spatial Understanding, Embodied Intelligence and Human–AI Interaction as PhD directions.
- Sidebar CV links resolve to the supplied v3 PDF; both PhD notices expose the self-introduction PPTX with a download attribute.
- SHA-256 comparisons confirm that site assets and generated downloads match the user-supplied PDF and PPTX exactly.
- Jekyll production build, all 28 generated pages, 26 sitemap routes, local resources and anchors, and whitespace checks passed.

## Target management project — 18 September 2026

- Added English and Chinese `target-manage` detail pages, with links from each homepage and Projects list.
- Seven project records now generate 42 homepage preview cards, 28 HTML pages and 26 unique sitemap routes.
- The supplied architecture image is served as WebP, with localized image descriptions. The personal-role line is omitted when no role is provided.
- Jekyll production build, generated-site resource and anchor validation, bilingual route checks and Git whitespace checks passed.

## Previous validation

Validated on 15 September 2026.

- Jekyll 3.10 production build with strict front matter: passed.
- 26 generated HTML files: 24 content routes plus a 404 page and the legacy Chinese redirect.
- XML sitemap: 24 unique content routes.
- Both publication pages: all 10 papers present.
- All local page links, PDF links, images, YouTube destinations and local fragment anchors: resolved.
- Both language variants: correct HTML language and alternate-page metadata.
- Every content page: one main heading; no duplicate HTML IDs.
- All image descriptions present; YouTube iframes have descriptive titles, lazy loading, fullscreen support and no autoplay parameter.
- All three supplied YouTube IDs appear on their corresponding detail pages and in each language’s Projects demo gallery.
- No generated page contains the template author’s identity, tracking service or unresolved Liquid markup.
- Development notes, scripts, license and README are excluded from the generated public site.
- JavaScript syntax and Git whitespace checks: passed.

Images and video poster frames were visually inspected during preparation. Browser interaction and viewport screenshot testing were not performed.

The Mac’s system Ruby is 2.6. Temporary compatible build dependencies were installed under `/tmp/bo-site-gems`; this does not change the website’s runtime architecture. On a fresh machine, use the README’s Bundler workflow with a newer Ruby.


## Follow-up revision checks

- Exact publication order checked in both languages: MOTION, AgentApp, LLMApp, UniMob, RAG²-MP, CSTNet, MAEDE, MoE-LLM, HPDM, R2-Transfer.
- Removed MOTION / AgentApp / MAEDE project routes are absent from generated output; their paper records remain.
- Homepage: four research stages, both email addresses, three institutional links, two underlined advisor links, YouTube channel link, SVG envelope/GitHub/YouTube icons and the short CV label.
- News: full paper titles in quotation marks, italicized full journal names, acknowledgments and closing emoji.
- All 21 awards have evidence images. The 2026 National Scholarship proof excludes unrelated student records and the student number; the 2024 and 2025 HNU scholarship entries use one university-issued proof with ID numbers hidden; the 2023–2024 FZU scholarship retains its existing CV-record image; the smart-city entry uses its formal award certificate.
- Hobbies: 16 hobby photos plus 4 volunteering photos, with the part-time role and stated dates.
- Healthcare and C-V2X covers were checked against the user’s supplied images and extracted from the matching original materials.
- Production build, all local resource / anchor checks, JavaScript syntax and whitespace checks passed.

## Homepage and project revision

- Four homepage preview regions in both languages, with 43 linked cards (10 publications, 7 projects, 21 awards, 5 hobbies / volunteering entries).
- Anonymous repositories present for MOTION and AgentApp; public source-code links present for Healthcare V2 and C-V2X.
- New positioning-error-analysis project has English and Chinese detail routes; MAEDE remains in Publications only.
- Revised AgentApp, UniMob and positioning-analysis cover images were visually inspected against the source figures.
- Live YouTube playback and responsive browser interaction were not tested; embed markup, IDs, accessibility attributes and destination mapping were checked in generated HTML.
- Every external HTTP/HTTPS anchor opens in a new tab with `noopener noreferrer`; internal navigation and downloadable site resources stay in the current tab.
- Electronic Keyboard replaces Music in both language variants. Publication GitHub and anonymous-code links use the same burgundy icon button as project source-code links.
- The sidebar contains the official Hunan University emblem and no longer displays the short profile-note sentence.
- LLMApp is Published; UniMob links to arXiv:2602.19694; AI Voice Assistant and Walking Stick expose their supplied GitHub repositories.
