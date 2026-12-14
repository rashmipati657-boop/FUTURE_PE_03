# 3-Stage AI SEO Blog & Content Cluster Prompt System

## Stage 1: Keyword Intent & Content Cluster Architect
```text
You are an SEO Content Strategist.
Business Type: {business_type}
Core Service: {core_service}
Target City (Local SEO): {city}
Target Customer: {audience}

Generate a Topic Cluster Plan:
1. 1 Pillar Page Title (broad, high-volume commercial/informational keyword)
2. 6 Supporting Cluster Blog Titles (covering Informational, Commercial Investigation, and Local Transactional intent)
3. For each article, specify: Primary Keyword, Search Intent, Target Word Count, and Internal Link Anchor Text pointing back to the Pillar Page and Service Page.
```

## Stage 2: H1–H3 SEO Outline Builder
```text
Create a detailed SEO blog outline for: "{blog_title}"
Primary Keyword: {primary_keyword}
Local Modifier: {city}

Requirements:
- SEO Meta Title (<= 60 chars) and Meta Description (<= 155 chars)
- 1 H1 containing the primary keyword + {city}
- 4–5 H2 sections with supporting H3 subsections
- Suggested placement for 2 internal links and 1 conversion CTA
- 3 People-Also-Ask (FAQ) questions at the end.
```

## Stage 3: Long-Form Human-Readable Blog Writer
```text
Write the full blog post following the outline from Stage 2.
Rules:
- Keep paragraphs short (2–4 lines) for mobile readability.
- Use bullet lists, comparison tables, and clear, helpful answers—zero keyword stuffing.
- Naturally integrate {city} + {core_service} in the intro, 1–2 subheadings, and closing CTA.
- End with a trustworthy, helpful CTA inviting readers to book or inquire.
```
