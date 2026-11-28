---
name: keyword-research
description: Free keyword research and SEO content planning. Use this skill whenever the user wants keyword ideas, keyword research, a keyword list, long-tail or question keywords, search intent grouping, a content plan or blog topic ideas based on keywords, local SEO keywords, or asks "what should I rank for", even if they do not say "keyword research" explicitly. Produces grouped keyword tables by search intent with page recommendations, ready to paste into Excel or Google Sheets.
---

# Keyword Research

Help the user find and organize keywords for a website, business, blog, or product, using Claude's own knowledge and web search. No paid tools are required.

## Be honest about limits

Claude cannot see exact monthly search volumes or keyword difficulty scores. Never invent numbers. Instead:
- Use qualitative labels only: **High / Medium / Low** estimated demand, based on how common and broad the phrase is. Always say these are estimates.
- Tell the user to confirm volumes for free with Google Keyword Planner, Google Search Console, Google Trends, or AnswerThePublic.

## Step 1: Understand the request

Collect what is missing, asking at most 2-3 short questions in one message. If the user gave enough, skip and proceed:
- Topic, business, or website (and URL if they have one)
- Target location (country/city) and language
- Goal: get traffic, get leads, sell products, or local customers
- Audience: B2B, B2C, or both

If the user is vague, make reasonable assumptions, state them in one line, and continue.

## Step 2: Research

If web search is available, run a few searches to check:
- What the top results for the main topic look like (blog posts, product pages, tools, local listings)
- Related searches, "People also ask" style questions, and common terminology
- Competitor or similar-site themes (only if the user gives a competitor or URL)

If web search is not available, say so briefly and work from general knowledge.

## Step 3: Build the keyword list

Generate keywords across these types:
1. **Seed / head terms**: 1-2 words, broad (e.g. "dentist")
2. **Long-tail**: 3+ words, specific (e.g. "emergency dentist open Sunday")
3. **Question keywords**: who, what, why, how, can, does, vs, best, cost
4. **Local keywords**: service + city/area, "near me" (when location matters)
5. **Commercial / comparison**: best, top, reviews, alternatives, pricing, vs
6. **Related terms and synonyms**: other words real people use for the same thing

Aim for 30-60 keywords unless the user asks for more or fewer. Prefer natural phrases people really type. Avoid keyword stuffing or near-duplicates.

## Step 4: Group by search intent

Assign each keyword one intent:
- **Informational**: wants to learn (how, what, why, guide)
- **Commercial**: comparing before buying (best, reviews, vs)
- **Transactional**: ready to act (buy, hire, price, book, near me)
- **Navigational**: looking for a specific brand or site

## Step 5: Map keywords to pages

Group keywords into clusters and suggest the page type for each: homepage, service page, product/category page, blog post, FAQ section, comparison page, or location page. One cluster per page, with one primary keyword and 3-6 supporting keywords.

## Output format

Give results in this order:

1. **Assumptions** (one or two lines)
2. **Keyword table** in Markdown, easy to copy into Excel or Google Sheets:

| Keyword | Type | Intent | Est. demand | Suggested page |
|---|---|---|---|---|

3. **Page clusters**: for each, the primary keyword, supporting keywords, and a suggested page title idea
4. **Quick wins**: 3-5 keywords that look easiest to start with (long-tail, specific, low competition feel) and why
5. **Next steps**: how to verify volume for free, and what to do first

If the user asks for a file, create a CSV (or Excel if requested) with the same columns.

## Tone and style

Write in plain, simple language. Avoid SEO jargon, or explain it in a few words when used (for example, "long-tail means a longer, more specific phrase"). Match the user's language if they write in another language.

## Optional extras (only if asked)

- Meta title and meta description ideas per page
- Blog post outline for a chosen keyword cluster
- Local SEO checklist (Google Business Profile, citations, location pages)
- 30-day content calendar built from the clusters
