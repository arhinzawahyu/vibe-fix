# vibe-fix

A skill for coding agents that fixes slow websites and AI-looking interfaces in one pass.

Two things make a site feel cheap: it loads slowly, and its design repeats whatever template the model saw most often. Both come from adding without measuring. This skill measures first, then removes and replaces.

## Install

```bash
npx skills add arhinzawahyu/vibe-fix
```

Manual install if you prefer plain files. Copy the `vibe-fix` folder into the skills directory your agent reads:

```bash
git clone https://github.com/arhinzawahyu/vibe-fix.git
cp -r vibe-fix ~/.claude/skills/vibe-fix        # Claude Code, user level
cp -r vibe-fix .claude/skills/vibe-fix          # Claude Code, project level
cp -r vibe-fix .opencode/skills/vibe-fix        # OpenCode
```

Cursor and similar editors read `.cursor/rules`. Paste `SKILL.md` there, or point the rule at the file.

## How it runs

The skill loads only when the request matches: a slow app, failing Lighthouse scores, or a UI described as generic, template-like, or AI-made.

Once loaded it takes a baseline before touching code. Lighthouse on mobile, LCP, INP, CLS, slowest endpoint, query count per page. Then it walks all 65 checks and marks each one either changed or skipped with a technical reason. Nothing stays blank. The work runs in dependency order: database, API, delivery, images, frontend, visual design, product completeness, copywriting. At the end it re-measures with the same tools and prints a before and after table.

It stops for four reasons only: a change costs money, a schema migration is destructive, an existing feature would be deleted, or the repo cannot build. Everything else it handles.

## The 65 checks

Performance, 35 checks:

| Group | Checks |
|---|---|
| Perceived speed | skeleton, optimistic update, re-render, streaming, debounce, virtualization |
| Images | WebP or AVIF, srcset, lazy load, LCP priority, CDN, width and height |
| JavaScript and static files | SSR or SSG, code splitting, cache headers, third-party deferral, fonts, unused dependencies, Brotli |
| API and server | request dedupe, pagination, rate limiting by scaling, parallel calls, timeouts, background jobs, region |
| Database | N+1, indexes, column selection, pooling, caching, region with the app |
| Measurement | tracing, real user monitoring at p75, PageSpeed, cheap phone test |

Design and copy, 30 checks:

color and surfaces, typography, icons, radius scale, layout clichés, motion restraint, skeleton states, working product demos, Terms of Service, Privacy Policy, headline facts, em dashes, fake testimonials.

Each design rule includes what to do instead. Replacing a cliché with another cliché does not count.

## Example output

```text
Metric        Before   After    Target   Status
LCP           4.1 s    1.9 s    ≤ 2.5 s  pass
INP           340 ms   120 ms   ≤ 200 ms pass
CLS           0.24     0.02     ≤ 0.1    pass
JS / home     780 kB   210 kB   -        pass

Changed
- db/repo.ts: eager load author, 41 queries to 3
- app/api/search/route.ts: cursor pagination, max 20 rows
- components/Hero.tsx: fetchpriority high, srcset 2 widths
- app/legal/: added terms and privacy routes
- app/page.tsx: headline rewritten from repo facts, emoji removed

Skipped
- Redis: 38 rows total, in-process cache with 60 s TTL is enough
- Load balancer: single instance at 12% CPU in baseline
```

## Repo layout

```
SKILL.md    all rules and the execution order
README.md   this file
LICENSE     MIT
```

## Sources

Thresholds come from [web.dev/articles/vitals](https://web.dev/articles/vitals): LCP 2.5 s, INP 200 ms, CLS 0.1, measured at the 75th percentile.

## License

MIT
