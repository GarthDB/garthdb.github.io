---
title: Now
permalink: "/now/"
layout: page
updated: 2026-12-19
---

What I'm doing now.

**Updated**
: {{ page.updated | date: "%b %-d, %Y" }}

## Spectrum Design Data

Most of my time goes to [Spectrum Design Data](https://opensource.adobe.com/spectrum-design-data/), the open source effort to turn Spectrum's design decisions into structured data that both people and tools can read. We recently redesigned the website, and I'm proud of the result. The site now shows what a change to the data does, instead of only describing it.

<figure class="now-diagram">
<a href="https://opensource.adobe.com/spectrum-design-data/"><img src="/img/design-data-site.png" alt="The Spectrum Design Data website home page, with a diagram showing the data between spectrum.adobe.com guidelines and the component libraries."></a>
<figcaption>The redesigned Spectrum Design Data site.</figcaption>
</figure>

<figure class="now-diagram">
<svg viewBox="0 0 640 90" role="img" aria-labelledby="chain-t" xmlns="http://www.w3.org/2000/svg" font-family="monospace" font-size="13">
<title id="chain-t">A button hover fill resolves through accent-background-color-hover, accent-color-1000, and blue-1000.</title>
<defs><marker id="ar" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0 0L8 4L0 8z" fill="currentColor"/></marker></defs>
<g fill="none" stroke="currentColor" stroke-width="1.5">
<rect x="4" y="25" width="190" height="40" rx="6"/><rect x="226" y="25" width="170" height="40" rx="6"/><rect x="428" y="25" width="120" height="40" rx="6"/>
<line x1="194" y1="45" x2="224" y2="45" marker-end="url(#ar)"/><line x1="396" y1="45" x2="426" y2="45" marker-end="url(#ar)"/>
</g>
<rect x="564" y="25" width="72" height="40" rx="6" fill="#1473e6"/>
<line x1="548" y1="45" x2="562" y2="45" stroke="currentColor" stroke-width="1.5" marker-end="url(#ar)"/>
<g fill="currentColor" text-anchor="middle"><text x="99" y="50">accent-background-color-hover</text><text x="311" y="50">accent-color-1000</text><text x="488" y="50">blue-1000</text></g>
</svg>
<figcaption>One button fill, three hops. Change the middle token and the fill follows, while the color it points to stays put.</figcaption>
</figure>

The [spec reached 5.0.0](https://github.com/adobe/spectrum-design-data/releases/tag/%40adobe%2Fdesign-data-spec%405.0.0) in November. Since then I've been making the data useful outside the repo. A [Figma Variables generator](https://github.com/adobe/spectrum-design-data/discussions/1415) now matches the live token data across all six collections. [Platform manifests](https://github.com/adobe/spectrum-design-data/discussions/1375) let each platform say what it ships. Visual recipes generate component drawings that designers used to make by hand. The [iOS proof of concept](https://github.com/GarthDB/spectrum-ios-design-data) is public too, and I reviewed Nate Baldwin's [multi-modal data model RFC](https://github.com/adobe/spectrum-design-data/discussions/1410).

<figure class="now-diagram">
<svg viewBox="0 0 640 170" role="img" aria-labelledby="cas-t" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif" font-size="13">
<title id="cas-t">Shared design data flows into platform manifests for Spectrum Web Components, iOS, and React Spectrum.</title>
<defs><marker id="ar2" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0 0L8 4L0 8z" fill="currentColor"/></marker></defs>
<g fill="none" stroke="currentColor" stroke-width="1.5">
<rect x="4" y="55" width="170" height="60" rx="6"/>
<rect x="260" y="10" width="190" height="40" rx="6"/><rect x="260" y="65" width="190" height="40" rx="6"/><rect x="260" y="120" width="190" height="40" rx="6"/>
<line x1="174" y1="75" x2="258" y2="30" marker-end="url(#ar2)"/><line x1="174" y1="85" x2="258" y2="85" marker-end="url(#ar2)"/><line x1="174" y1="95" x2="258" y2="140" marker-end="url(#ar2)"/>
</g>
<g fill="currentColor" text-anchor="middle"><text x="89" y="82">Shared design data</text><text x="355" y="35">Spectrum Web Components</text><text x="355" y="90">iOS</text><text x="355" y="145">React Spectrum</text></g>
<g fill="currentColor" font-size="11"><text x="462" y="35">86% of the live foundation</text><text x="462" y="90">68%</text><text x="462" y="145">50%</text></g>
</svg>
<figcaption>Each platform's manifest says what it ships. The percentages are a first baseline, not a trend.</figcaption>
</figure>

<figure class="now-diagram">
<video src="/img/design-data-cli-quickstart.webm" controls muted loop playsinline preload="metadata" width="100%"></video>
<figcaption>The <a href="https://github.com/adobe/spectrum-design-data">design-data CLI</a> querying, validating, and describing the data.</figcaption>
</figure>

## Testing whether the tooling helps

I want to know if the MCP server and agent skills for design data make agents better at Spectrum work, not just assume they do. In a small routing test, agents reached for the tools in every run with them available and in none without. The sample is small, so I'm looking for a bigger test.

## Working with agents

I've been running an orchestrator-style workflow, where agents do bounded work against validated specs and I decide the questions they queue up. My merged PR count went up a lot. I'm still checking whether the quality held up.

## Talking and writing

I joined Donnie D'Amato and Nate Baldwin on the [Wireframe podcast](https://www.youtube.com/@designsyshouse) to talk about design data. I'd like to write more here in 2027. Every year I say that, so I'm keeping the goal small.

## Reading and listening

I'm working through the Wireframe back catalog, starting with the episodes on data in design, docs, and the spec of truth.
