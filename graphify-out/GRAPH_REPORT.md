# Graph Report - landing  (2026-12-12)

## Corpus Check
- 32 files · ~14,082 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 18 file(s) not represented in the graph (top: .ttf 16, (none) 1, .ico 1)

## Summary
- 165 nodes · 249 edges · 12 communities (8 shown, 4 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `53e168fd`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- package.json
- next
- layout.tsx
- hero.tsx
- compilerOptions
- components.json
- eslint.config.mjs
- Canary — marketing site
- landing — agent guide
- postcss.config.mjs

## God Nodes (most connected - your core abstractions)
1. `compilerOptions` - 16 edges
2. `next` - 14 edges
3. `react` - 9 edges
4. `site` - 8 edges
5. `BasicHeader()` - 7 edges
6. `container` - 7 edges
7. `tailwind` - 6 edges
8. `aliases` - 6 edges
9. `ContactLink()` - 6 edges
10. `BasicHero()` - 5 edges

## Surprising Connections (you probably didn't know these)
- `PrivacyPage()` --calls--> `LegalPage()`  [EXTRACTED]
  app/privacy/page.tsx → components/legal-page.tsx
- `TermsPage()` --calls--> `LegalPage()`  [EXTRACTED]
  app/terms/page.tsx → components/legal-page.tsx
- `RootLayout()` --calls--> `BasicHeader()`  [EXTRACTED]
  app/layout.tsx → components/basic/header.tsx
- `RootLayout()` --calls--> `Footer()`  [EXTRACTED]
  app/layout.tsx → components/footer/index.tsx
- `RootLayout()` --calls--> `ThemeProvider()`  [EXTRACTED]
  app/layout.tsx → components/theme-provider.tsx

## Import Cycles
- None detected.

## Communities (12 total, 4 thin omitted)

### Community 0 - "package.json"
Cohesion: 0.07
Nodes (38): dependencies, @ibm/plex-mono@^1.1.0, lucide-react@^0.475.0, next@15.1.0, react@^19.0.0, react-dom@^19.0.0, tailwindcss-animate@^1.0.7, devDependencies (+30 more)

### Community 1 - "next"
Cohesion: 0.12
Nodes (17): metadata, PrivacyPage(), sections, routes, metadata, sections, TermsPage(), ContactLink() (+9 more)

### Community 2 - "layout.tsx"
Cohesion: 0.18
Nodes (12): metadata, RootLayout(), viewport, BasicHeader(), ThemeToggle(), CanaryWordmarkText(), Footer(), ThemeProvider() (+4 more)

### Community 3 - "hero.tsx"
Cohesion: 0.19
Nodes (12): NotFound(), Home(), Brand, BrandMark(), brands, BrandStrip(), BasicHero(), container (+4 more)

### Community 4 - "compilerOptions"
Cohesion: 0.11
Nodes (18): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+10 more)

### Community 5 - "components.json"
Cohesion: 0.11
Nodes (17): aliases, components, hooks, lib, ui, utils, iconLibrary, rsc (+9 more)

### Community 6 - "eslint.config.mjs"
Cohesion: 0.29
Nodes (4): compat, __dirname, eslintConfig, __filename

### Community 7 - "Canary — marketing site"
Cohesion: 0.50
Nodes (3): Canary — marketing site, Develop, Pages

## Knowledge Gaps
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `next` connect `next` to `package.json`, `layout.tsx`, `hero.tsx`?**
  _High betweenness centrality (0.205) - this node is a cross-community bridge._
- **Should `package.json` be split into smaller, more focused modules?**
  _Cohesion score 0.06794871794871794 - nodes in this community are weakly interconnected._
- **Why does `react` connect `layout.tsx` to `package.json`, `next`, `hero.tsx`?**
  _High betweenness centrality (0.067) - this node is a cross-community bridge._
- **Should `next` be split into smaller, more focused modules?**
  _Cohesion score 0.1206896551724138 - nodes in this community are weakly interconnected._
- **Why does `@eslint/eslintrc` connect `package.json` to `eslint.config.mjs`?**
  _High betweenness centrality (0.060) - this node is a cross-community bridge._
- **Should `compilerOptions` be split into smaller, more focused modules?**
  _Cohesion score 0.10526315789473684 - nodes in this community are weakly interconnected._
- **Should `components.json` be split into smaller, more focused modules?**
  _Cohesion score 0.1111111111111111 - nodes in this community are weakly interconnected._