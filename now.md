---
title: Now
permalink: "/now/"
layout: page
description: What I'm working on and thinking about at the moment.
twitter:
  card: summary_large_image
  image: "/img/now-card.png"
updated: 2026-12-19
---

## Spectrum Design Data

Most of my time goes to [Spectrum Design Data](https://opensource.adobe.com/spectrum-design-data/), the open source effort to turn Spectrum's design decisions into structured data that both people and tools can read. We recently redesigned the website, and I'm proud of the result. The site now shows what a change to the data does, instead of only describing it.

<figure class="now-diagram now-wide">
<a href="https://opensource.adobe.com/spectrum-design-data/"><img src="/img/design-data-site.png" alt="The Spectrum Design Data website home page, with a diagram showing the data between spectrum.adobe.com guidelines and the component libraries."></a>
<figcaption>The redesigned Spectrum Design Data site.</figcaption>
</figure>

<figure class="now-diagram">
<svg viewBox="0 0 640 90" role="img" aria-labelledby="chain-t" xmlns="http://www.w3.org/2000/svg" font-family="monospace" font-size="11">
<title id="chain-t">A button hover fill resolves through accent-background-color-hover, accent-color-1000, and blue-1000.</title>
<defs><marker id="ar" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0 0L8 4L0 8z" fill="currentColor"/></marker></defs>
<g fill="none" stroke="currentColor" stroke-width="1.5">
<rect x="4" y="25" width="230" height="40" rx="6"/><rect x="262" y="25" width="140" height="40" rx="6"/><rect x="430" y="25" width="100" height="40" rx="6"/>
<line x1="234" y1="45" x2="260" y2="45" marker-end="url(#ar)"/><line x1="402" y1="45" x2="428" y2="45" marker-end="url(#ar)"/>
</g>
<rect x="558" y="25" width="72" height="40" rx="6" fill="#1473e6"/>
<line x1="530" y1="45" x2="556" y2="45" stroke="currentColor" stroke-width="1.5" marker-end="url(#ar)"/>
<g fill="currentColor" text-anchor="middle"><text x="119" y="49">accent-background-color-hover</text><text x="332" y="49">accent-color-1000</text><text x="480" y="49">blue-1000</text></g>
</svg>
<figcaption>One button fill, three hops. Change the middle token and the fill follows, while the color it points to stays put.</figcaption>
</figure>

We shipped [spec 5.0.0](https://github.com/adobe/spectrum-design-data/releases/tag/%40adobe%2Fdesign-data-spec%405.0.0) in November. Since then we've built a [Figma Variables generator](https://github.com/adobe/spectrum-design-data/discussions/1415) that matches the live token data across all six collections. Each platform now has a [manifest](https://github.com/adobe/spectrum-design-data/discussions/1375) that says what it ships. Visual recipes draw components that designers used to draw by hand. The [iOS proof of concept](https://github.com/GarthDB/spectrum-ios-design-data) is public too, and I reviewed Nate Baldwin's [multi-modal data model RFC](https://github.com/adobe/spectrum-design-data/discussions/1410).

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
<figcaption>The share of the live foundation tokens each platform's <a href="https://github.com/adobe/spectrum-design-data/discussions/1375">manifest</a> says it ships, as of December 3.</figcaption>
</figure>

<figure class="now-diagram now-wide">
<video controls muted loop playsinline preload="metadata" width="100%"><source src="/img/design-data-cli-quickstart.webm" type="video/webm">Your browser can't play this video. <a href="/img/design-data-cli-quickstart.webm">Download it</a>.</video>
<figcaption>The <a href="https://github.com/adobe/spectrum-design-data">design-data CLI</a> querying, validating, and describing the data.</figcaption>
</figure>

## MCP server and agent skills

We built an MCP server and agent skills for design data. In a small routing test, agents used them every time they were available and never when they weren't.

## Working with agents

I've been running an orchestrator-style workflow. Agents do small jobs against validated specs, and I decide the questions they queue up. My merged PR count roughly doubled.

## Talking and writing

I joined Donnie D'Amato on the [Wireframe podcast](https://www.youtube.com/@designsyshouse) to talk about design data, following Nate Baldwin's episode. I'd like to write more here in 2027.
