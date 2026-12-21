# Skill Mapper

A human-in-the-loop prototype for mapping a course catalog to skills. A model makes the first pass; tags it isn't sure about go to a person.

Built by Dakota Lin with Claude as the creative project for the OpenSesame AI Internship (Summer 2027).

**Live site:** https://skill-mapper.xiangdi-lin.workers.dev  
**Source:** https://github.com/xiangdilin/skill-mapper

## What it shows

- **Confidence threshold:** drag the slider to see how many of the 24 courses are approved without a person, how many of those are wrong, and how many wait for review.
- **Review workflow:** for courses below the threshold, accept the suggested tags or change them. Each suggested tag shows the phrase in the course description it was based on.
- **Blind spot:** a threshold can't catch a tag the model never suggested, which is why approved courses still need spot checks.
- **Baseline:** the model is compared with simple keyword matching. You can try the keyword baseline on your own text.

## About the data

Everything is synthetic: 24 fictional course descriptions from fictional publishers, a 12-skill taxonomy, reference labels, and simulated model outputs written to include realistic mistakes. The page makes no API calls, and review decisions live only in the browser tab.

## Structure

```
public/index.html   The whole site: HTML, CSS, JavaScript, and the data
wrangler.jsonc      Cloudflare Workers config (serves ./public as static assets)
```

## Deploy

Connected to Cloudflare Workers Builds, so every push to `main` redeploys the site.
