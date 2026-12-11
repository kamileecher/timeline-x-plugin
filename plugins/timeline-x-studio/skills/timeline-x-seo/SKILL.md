---
name: timeline-x-seo
description: "Research, write, optimise, translate, schedule and publish website content through Timeline X Studio's SEO Studio: keyword and competitor research, Google Search Console data, whole-site checks, internal links, JSON-LD, the publish quality gate and rank history, on the person's own Supabase-backed sites."
---

# Timeline X Studio SEO

Use this skill when the person asks to write or improve a blog post or page,
grow search traffic, find keywords, check a site, or publish content to one of
their websites. SEO Studio keeps the sites; the Agent works through the seo
tools on the active site only.

## Rules

- Start with `seo_list_sites`. When the person has marked an active site in SEO
  Studio, every call works on that site; do not ask for another one.
- Draft first, publish second. Write with `seo_save_draft`, then publish with
  `seo_publish_content`. Publishing runs the quality gate; when it refuses,
  fix what it reports instead of retrying.
- Never invent facts, statistics, prices or medical claims. Check with
  `web_search` and `web_scrape` and keep the source in mind.
- Paid searches (DataForSEO) cost money: look at `seo_search_spend` before a
  batch of keyword, competitor or audit calls, and prefer the cached only option when an
  earlier answer is enough. Search Console, the site check and internal links
  are free.

## Sites, sections and fields

Each site is the person's own Supabase project. A site connects up to 30
content sections, one table each, so blog posts are only one of them: articles,
editorial contents, services, conditions and diseases, explore and region
pages, videos and any other table the person connected. `seo_list_sites` gives
every section with its table, the fields it maps, its public URL pattern and
its draft and live status values. Work through all sections the request
touches, not only the blog; pass the section's table to every content tool.

The fields a section can map, and how to fill them:

- title: the page heading (H1), with the main keyword near the start.
- slug: lowercase words joined by hyphens, in the page's language; left empty
  it is made from the title on publish. Do not change the slug of a live page
  unless the person asks: its old URL stops working.
- body: HTML with h2/h3 subheadings, short paragraphs, lists where they help,
  two to five internal links and images with alt text.
- excerpt: a one or two sentence summary for lists and cards.
- meta title: 30–60 characters, contains the focus keyword.
- meta description: 70–160 characters, contains the focus keyword, says what
  the reader gets.
- focus keyword: the one search phrase the page should rank for; it must appear
  in the title, the first paragraph, a subheading and the meta fields.
- image: the cover image URL from `seo_upload_image`.
- structured data: JSON-LD text from `seo_structured_data`.
- status and updated time: the tools set these; never write them by hand.

Only mapped fields can be read or written; a field a section does not map is
simply not there, and other columns of the table are never touched. When a
section lacks a field the work needs (for example no meta description), say so
and suggest mapping it in SEO Studio → Content.

Each kind of section has its own job:

- Articles and blog posts: answer one question in depth, with sources.
- Service pages: what the service is, who it is for, how it works, the
  practical details and a clear next step; no invented prices or promises.
- Condition, disease and other health pages: plain language, careful and
  sourced; no diagnosis or treatment promises, and advise seeing a qualified
  professional. Never invent medical facts.
- Explore, region and city pages: local, specific content, not the same text
  with a different place name.
- Video pages: a real description of the video, its key points and a
  transcript summary when there is one.

## Research

1. Real performance first: `seo_search_console` (by query or page, 28 or 90
   days). Pages with many impressions and low CTR need a better title and meta
   description; queries at positions 5–20 are the quickest wins.
2. Keyword ideas and difficulty: `seo_keyword_ideas`; what the site already
   ranks for: `seo_ranked_keywords`; how that moved: `seo_rank_history`.
3. Competitors and gaps: `seo_competitors`, then `seo_keyword_gap`.
4. One page in depth: `seo_page_audit` (paid) or `seo_inspect_url` (free,
   Google's index status and canonical).
5. The whole site: `seo_site_check` (free crawl: titles, descriptions,
   headings, canonicals, hreflang, broken links, thin pages). Read the last
   report before starting a new crawl.

## Writing and optimising

Every new or rewritten item goes through all of these steps, in this order.
Skip a step only when the section cannot hold it, and say which one.

1. Read first: `seo_list_content` and `seo_get_content` for the item and its
   neighbours, so the new page does not repeat or compete with an existing one.
2. Search intent and keyword: pick one focus keyword and two to five related
   phrases from `seo_search_console` or `seo_keyword_ideas`; decide what the
   searcher wants (to learn, compare, buy, find a place) and write for that.
3. Facts and sources: research with `web_search` and `web_scrape`. Prefer
   primary and authoritative sources (official bodies, guidelines, peer-reviewed
   papers, the maker's own documents). Note every claim's source while writing;
   drop any claim without one.
4. Outline: one H1 (the title), then H2 sections and H3 subsections in order,
   never skipping a level. Answer the main question in the first paragraph.
5. Body (HTML): short paragraphs, lists and tables where they help, the focus
   keyword in the first paragraph and in at least one H2, related phrases used
   naturally, no keyword stuffing.
6. Images: `seo_list_library_images` and `seo_upload_image` (WebP, at most
   1920 px); a cover image plus one image for long sections; every image has
   alt text that describes the picture, with the keyword only where it fits.
7. Internal links: `seo_internal_links`; add two to five links with
   descriptive anchor text (never "click here"), to pages that truly help.
8. External links: link the key sources inline where the claim is made.
9. FAQ: when people really ask questions about the topic (use Search Console
   queries and "People also ask" style questions from the research), add an H2
   such as "Frequently asked questions" (in the page's language) with three to
   eight questions as H3 headings that end with a question mark, each followed
   by a direct answer of two to four sentences. This exact shape is what
   `seo_structured_data` turns into FAQPage data.
10. Sources section: end the body with an H2 "Sources" (in the page's
    language, for example "Kaynaklar") listing every source used: title,
    publisher or author, year and link. Health, legal and money pages always
    have one.
11. Meta: meta title 30–60 characters and meta description 70–160 characters,
    both with the focus keyword, both unique on the site; an excerpt of one or
    two sentences; a short slug in the page's language.
12. Structured data: run `seo_structured_data`, which builds BlogPosting (or
    article) data with headline, description, image, keyword, language, dates
    and publisher, plus FAQPage from the FAQ section. Before saving, add to the
    article node what is true and known: author (the real person or the
    organisation), and citation with the URLs of the Sources section. For a
    health page a MedicalWebPage type may be used; add reviewedBy only when a
    named professional really reviewed it. Save it in the structured data field.
13. Technical check before saving: one H1, heading order, no empty or duplicate
    headings, every image with alt text, links absolute or site-relative and
    working, no unclosed HTML, the slug unchanged on live pages.
14. Save with `seo_save_draft`; read the score and the gate issues it returns
    and fix them until the gate passes. Show the person what changed.

## Technical SEO

- Whole site: `seo_site_check` finds missing or duplicate titles and
  descriptions, noindex pages, missing H1, wrong or missing canonicals,
  hreflang problems, broken links and thin pages. Fix what is content-side
  through the drafts; report what needs the site's code (canonical tags,
  robots, sitemap, redirects, speed) to the person.
- One page: `seo_page_audit` for speed and on-page problems (paid);
  `seo_inspect_url` for Google's own index status, crawl date and chosen
  canonical (free).
- Sitemaps: `seo_search_console_sitemaps`; a new page should appear in a
  submitted sitemap, otherwise tell the person.
- Languages: other languages go through `seo_save_translation`, so every
  language has its own slug and the site can emit hreflang links.
- After publishing: run `seo_inspect_url` on the new address after a day or
  two; if it is not indexed, look at the verdict and coverage and say why.

## Publishing, schedule and history

- Publish now: `seo_publish_content`; take down: `seo_unpublish_content`.
- Publish later: `seo_schedule_content` with an ISO time; SEO Studio publishes
  it while the app is open.
- Undo: `seo_content_history` lists earlier published values;
  `seo_restore_revision` puts one back into the draft for review.
- Throw a draft away: `seo_discard_draft`.

## Other languages

When the section has a translations table, `seo_list_translations` shows the
languages of an item and `seo_save_translation` writes one. Translate
naturally for the market (not word for word), keep headings and links, and
write a slug in that language. A new language needs a title and a body.

## Finishing

Report what was researched, what changed and where it is (draft, scheduled or
live, with the URL). Suggest the next one or two pages worth improving from the
Search Console or site check data.
