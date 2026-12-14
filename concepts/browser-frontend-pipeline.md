---
title: Browser frontend pipeline
tags: [concept, frontend, browser, svelte]
updated: 2026-12-13
sources:
  - raw/2026-12-13-heptabase-knowledge-graph.md
---

# Browser frontend pipeline

Tom filled a browser-frontend course on 2026-12-07. The board is `web frontend (browser domain)`. The 2026-11-29 snapshot still called that same board Browser Histroy and counted 20 older notes. A parent board, Build Professional Frontend Taste, was created on 2026-12-08 and only points at this board.

This is not a restatement of [[cometline-frontend]]. That page is a product note about one app. This page is the machine those notes sit on. The course says so: a framework sits on the browser. It does not replace it.

## Where it starts

The course assumes TCP, HTTP, and TLS from [[computer-networking-tcp-ip]] and [[https-tls-web-security]]. It starts when response bytes are already in the browser. It does not reteach the network.

A page is not a picture the server sends. The browser receives bytes, builds trees, decides sizes, then asks the GPU to draw tiles. The reading order is nine columns, left to right:

1. HTML is a contract.
2. Bytes become a DOM.
3. CSS becomes used values.
4. Style, layout, paint, composite.
5. One frame of input.
6. Why it is slow.
7. Frameworks on the machine.
8. Svelte and SvelteKit.
9. Workflow: test the contract, measure one interaction, change one stage.

Visual design systems, CSS framework catalogs, and interview trivia are out of scope on purpose. Accessibility is in the judgment column because it limits which DOM you may invent.

The primary sources named on the start card are the HTML Living Standard for parsing and Chrome's RenderingNG architecture for the stages after the DOM exists. Other engines use different names. The stages are the same idea.

## HTML is a contract

A tag is an instruction to the parser and to built-in behavior. The element has a role in the accessibility tree, a default keyboard behavior, and sometimes a default action. CSS can restyle it. CSS cannot give a `div` that behavior. Rebuilding the contract in JavaScript misses the cases you forgot.

`div` and `span` are the escape hatches, not the default. Sectioning elements (`main`, `nav`, `search`, `article`) name regions. Headings are an outline, not a font size. Lists and tables are structures. CSS grid can lay them out. It does not announce them.

Forms already work before JavaScript. A `form` submits successful controls to `action`. A `button` with no `type` inside a form is `submit`. That is the spec, not a browser bug. `input type` is a behavior switch. `hidden` is not a secret. Client validation is a hint. The server still checks. `details` discloses without a script. A styled `div` with a high `z-index` is not a `dialog`.

Embedded elements have an intrinsic size that arrives later. An `img` without width and height shifts layout. A missing `alt` is not the same decision as `alt=""`. Void elements have no children. Head elements configure the document. They are not boxes. `link rel="stylesheet"` is render-blocking. A classic `script` is parser-blocking unless `defer`, `async`, or `module`.

## Bytes become a DOM

The parser reads a byte stream, picks an encoding, then tokenizes. A token is a start tag, an end tag, text, a comment, or a doctype. It is not a DOM node yet. A charset declared after the tokenizer has already consumed the file can fail to apply to those bytes.

Tree construction consumes tokens and keeps a stack of open elements. It repairs illegal nesting. A `div` inside a `p` closes the `p` first. The tag you wrote and the element you get can differ. `document.write` is why a classic script must be able to stop the parser.

The DOM is a live object tree. A node does not have a width until layout runs. Reading layout from script forces that work. The accessibility tree is built from the DOM, not from CSS.

## CSS becomes used values

The CSSOM is the object form of style rules. It is not pixels. A used value is the end of a chain. The cascade is not the same thing as specificity. Selectors are filters, not styles.

After style, an element that participates in layout has a box: content, padding, border, and margin. Margin is outside the border. It collapses in some block cases and never paints a background. `box-sizing` changes which edge the stated width includes. `display` changes which boxes exist.

Layout is a constraint pass. The parent offers a size. The child returns the size it needs, or the size it was told to take. Normal flow, flex, and grid are different solvers. Mixing them without noticing is the usual "CSS is random" failure. Out-of-flow boxes leave the solver.

Paint still needs facts layout does not finish: how text is shaped, which box is on top, and whether a box is visible. Stacking contexts are paint order, not DOM order. Hit testing uses the same geometry.

## The pipeline and one frame

Chrome's RenderingNG names the stages after the DOM exists: style, layout, paint, composite. The split exists so a change can stop at the cheapest stage that can absorb it. Threads do that work. They are not magic.

Invalidation is the marking of dirty subtrees and dirty tiles. A change is slow when the dirty set is large. `contain: layout` and `content-visibility: auto` are promises to the engine. They are optimizations only when the promise is true.

A 60 Hz screen wants a frame every 16.7 ms. A 120 Hz screen wants one every 8.3 ms. The budget is the time until the next vsync. Miss it, and the user sees the previous frame again. A long task is main-thread JavaScript over 50 ms. `requestAnimationFrame` is the hook before the next paint.

A click is a hit test against the layer tree, then a path from the target to the window. Listeners run capture then bubble. The node you handle is often not the node you think. `preventDefault` is a behavior switch, not a way to stop the event from existing. Some listeners are passive on purpose so scrolling can stay off the main thread.

First paint waits on a DOM fragment, a CSSOM that covers it, and a layout of what is on screen. The parser cannot paint a resource it has not discovered. Render-blocking CSS delays that paint. A render-blocking script is worse, because it stops discovery. Images and fonts are usually not render-blocking. They can still shift layout after paint.

## Why it is slow

A slow page is a stage that missed a deadline. "React is slow" or "CSS is slow" skips the only useful fact: which stage, on which interaction.

The notes name a short list of usual causes:

- Layout thrashing: read layout, write style, read layout again, in one frame.
- Too much DOM in layout.
- Main-thread work that did not need the DOM.
- Network on the critical path.
- Accidental invalidation: a change dirties more than it had to.

Measure before you change code. Lab (Performance panel, Lighthouse, WebPageTest) tells you that this click laid out twice. Field (CrUX, or your own RUM) tells you whether users on phones wait. A laptop trace hides a phone's parse cost. A recording of "using the app for a minute" is not a measurement. Record one keystroke, one submit, or one scroll.

An optimization is a change to the stage the trace named, checked by recording that interaction again. Changing three things and seeing a faster frame does not say which one paid. Bundle size matters on the hydrate path. It does not explain a 200 ms layout on a later click. `transform` is not a substitute for a layout the design actually needs.

## Frameworks sit on the machine

UI state is a cache of the DOM you want. Most frontend mess is two copies and no owner. The DOM is already a state store. Derive what you can recompute. One owner per fact.

A virtual DOM is a plain JS tree. Reconcile is the diff. The output is DOM operations. The browser then runs the real pipeline. Signals and fine-grained updates are the same contract with a smaller dirty set. They do not skip style, layout, and paint.

Hydration is not a second render that "makes the page interactive." The server already produced HTML. The browser already parsed it and may already have painted it. Hydration walks that DOM and attaches listeners and state. Until the walk finishes, clicks run default actions only. Your handler does not exist yet. Mismatches come from the server HTML and the client render disagreeing. Suspense and streaming change the timing, not the rule.

A component is a function from inputs to a DOM description. The useful cut is invalidation: when this changes, what must be recreated. Cut on data that changes together, on lifetime, and on the browser feature. "Is this reusable" is the weaker question.

A framework is justified when it maintains a tree you cannot safely patch by hand, or when the server and client must share a description. It is not justified when the platform already has the behavior. Links and forms are navigation, not click handlers. CSS is the styling language.

## Svelte and SvelteKit are the same pipeline

Svelte 5 compiles a component into DOM updates. There is no virtual-DOM diff of a whole subtree on each change. Runes mark reactivity. `$effect` is still a place to cause extra work. Scoped CSS is still CSS.

SvelteKit's default is a server that sends HTML, then a client router. It renders on the server, hydrates, and after that handles navigation in the client. Page options are a rendering mode, not a flavor. Do not fetch in an effect what a load function already ran on the server. Form actions are POST handlers. A real `<form method="POST">` works with JavaScript off. `use:enhance` is progressive enhancement, not the source of the write. A named action is how one page has several writes.

Svelte state follows the same cut as the DOM. `$state` is the owner. Bind when the DOM owns the value. A component boundary is a props boundary. Snippets are templates, not state.

Kit's performance defaults (code-splitting, hashed assets, coalesced server loads, inlined `fetch` during SSR, link preloading) are real. They do not aim the work at the right stage. Hydration is still a second render. Dev-server timings are not the trace. Measure the navigation, not only the first load.

"Server component" is not one feature. The notes warn that three different machines get that name in blog posts, and they do not hydrate the same way. Copying a React split into SvelteKit, or the reverse, is how you get a blank page. SvelteKit does not have that React split today. Remote functions in the notes are still the server-only model.

## Workflow

The loop is four questions. What should this page do? Does the HTML already do it? Which stage is slow? Did the change stay fixed? Tools only answer one of those. Collecting tools is not the work. Dev mode is not a measurement.

A test is a sentence you are afraid will become false. If the sentence cannot be said without naming a rune, you are testing Svelte. Query by role, so replacing a `button` with a `div` fails. Unit tests own pure functions. A component or page test owns the DOM result of a user action. One end-to-end check owns a real route. Do not test every CSS class.

Accessibility is a test, not a coat of paint. The accessibility tree comes from the DOM. SvelteKit already announces client-side route changes and moves focus. Do not test a warning away. Hydration has a window where assistive tech sees the server HTML before your handlers exist.

The practice the board asks for is one SvelteKit page that uses every column once, then three recorded interactions. The definition of done is that you can point at each part and name the stage. Shipping that page is the remaining gap. The board is not a substitute for a page in production.

## What this page does not claim

The Course Roadmap card is a tutor summary of the same board. It does not add a mechanism. It was not copied into the raw snapshot.

The older notes that used to sit on Browser Histroy were not re-read. If they disagree with this course, that disagreement is not resolved here.

No contradiction with [[cometline-frontend]] was found, because that page describes Cometline's app structure and this course describes the browser. If a later product note says a click handler replaces a form, this page says that is the mistake the course names.

## Related pages

- [[computer-networking-tcp-ip]] and [[https-tls-web-security]]: the course starts after those bytes arrive.
- [[cometline-frontend]]: the product UI. Not this course.
- [[data-intensive-applications]]: the storage map studied the same week. A different track.

## References

- [[2026-12-13-heptabase-knowledge-graph]] — The web frontend board, the parent pointer, and the note text captured on 2026-12-13.
