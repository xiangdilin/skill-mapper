# Skill Mapper

A human-in-the-loop prototype for mapping a course catalog to skills. A model makes the first pass; tags it isn't sure about go to a person.

Built by Dakota Lin with Claude as the creative project for the OpenSesame AI Internship (Summer 2027).

**Live site:** https://skill-mapper.xiangdi-lin.workers.dev  
**Source:** https://github.com/xiangdilin/skill-mapper

## What it shows

- **How it works:** a five-step pipeline (model suggests, rule checks confidence, people review, spot checks feed improvements) with live counts.
- **Confidence threshold:** drag the slider to see how many of the 36 courses are approved without a person, how many of those are wrong, and how many wait for review. A trade-off chart shows the same numbers at every threshold.
- **Catalog scale:** adjustable assumptions estimate reviewer hours saved and errors that slip through for a 65,000-course library.
- **Catalog and review queue:** search and filter courses, see the phrase behind each suggested tag, and work through the review queue with keyboard shortcuts (A accept, S save, N skip). Reviews are saved in the browser.
- **Findings:** precision and recall by skill, a breakdown of extra and missing tags, a random spot check of approved courses, a comparison with keyword matching, and a corrections log with CSV export.

## About the data

Everything is synthetic: 36 fictional course descriptions from fictional publishers, a 12-skill taxonomy, reference labels, and simulated model outputs written to include realistic mistakes. The page makes no API calls, and review decisions are saved only in your browser (localStorage).

## Structure

```
public/index.html   The whole site: HTML, CSS, JavaScript, and the data
wrangler.jsonc      Cloudflare Workers config (serves ./public as static assets)
```

## Deploy

Connected to Cloudflare Workers Builds, so every push to `main` redeploys the site.
