# Batch 2 Plan — 3 Playlists + 2 Standalone Videos

> Sources:
> - P1: https://www.youtube.com/playlist?list=PLinedj3B30sDi0keEOQU3n5p3Op28eN2e
> - P2: https://www.youtube.com/playlist?list=PL_HlKez9XCSM0bs8P7LtCTGh4rghAD2im
> - P3: https://www.youtube.com/playlist?list=PLQOMi2yb4hF3msFEfZuNNXNlXT1D-oMub
> - S1: https://www.youtube.com/watch?v=A0YEbzNh_G8
> - S2: https://www.youtube.com/watch?v=qJGR9lLcRc0
>
> Status: `have` (source doc exists) · `todo` · `in-progress` · `verified` · `blocked` (no captions)
> Gates: G0 source resolved · G1 structure complete · G2 code fidelity · G3 node-verified outputs · G4 no-invention · G5 vault placement/dedupe

## Totals

| Source | Videos | Have | Missing |
|---|---|---|---|
| P1 Javascript Interview Questions and Preparation (Piyush Garg) | 8 | 1 | 7 |
| P2 Javascript Interview Questions (Technical Suneja) | 18 | 2 | 16 |
| P3 Javascript Full Course In Depth (Frontend Master) | 21 | 0 | 21 |
| S1 + S2 standalone | 2 | 0 | 2 |
| **Total** | **49** | **3** | **46** |

## Execution plan

1. **Waves of 4 parallel V2.1 agents** (46 videos → 12 waves), each with its own `vault-auto-*` tab group.
2. **Audit each doc after it returns** (G1–G5) before marking verified; refill the wave as results land.
3. **Order:** P3 full course (basics) → P2 beginner→job → P1 hard interview → S1/S2 standalone, unless you prefer the order you sent them.
4. **No captions → `blocked`**, never invented. Some older Akshay Saini videos in prior batches had none.
5. **Long videos (1h+ full course parts):** one vault prompt, then a single gap query only if G1/G2 finds condensed sections.
6. **Progress file updated continuously** (`playlist-batch-2.md`).

## P1 — Javascript Interview Questions and Preparation (Piyush Garg)

| # | Video ID | Title | Status |
|---|---|---|---|
| 1 | fFd8OhrHfIM | How Javascript Works? - Call Stack, Event Loop and Queues Explained | todo |
| 2 | vxPOQPPsATQ | Objects in Javascript - Function Constructors and ES6 Class | todo |
| 3 | IxOJgcvlHHc | Build Your Own Promise | todo |
| 4 | TGGoiJBuv-Y | JavaScript Proxy and Reflect Objects | todo |
| 5 | 7_WxOdeCv9k | JavaScript HARD Interview Questions — Part 1 | todo |
| 6 | -ZnBEWFkDOk | Task Scheduler in JavaScript - HARD JS Interview Questions — Part 2 | todo |
| 7 | Gz8NVkPxOiM | Event Emitter in JS - HARD JS Interview Questions — Part 3 | todo |
| 8 | 3o47TTtF2u0 | Debounce and Throttle in Javascript | have |

## P2 — Javascript Interview Questions (Technical Suneja)

| # | Video ID | Title | Status |
|---|---|---|---|
| 1 | sOZwwL_-cBA | ES6 #1: Spread & Rest Operator in ES6 in JavaScript in Hindi | verified |
| 2 | bWaucYA1YRI | Async/Await, Promises, Callbacks - Async JavaScript Crash Course | verified |
| 3 | QaUBTV7_ELY | Closures in JavaScript 🔥 Episode 3 | verified |
| 4 | SaWTn1ZNTpo | Call, apply & Bind in JavaScript - Front End Interview 🔥 Episode 4 | verified |
| 5 | cAXyP9SBFIk | Map, Reduce & Filter Functions | Higher Order Functions 🔥 Episode 5 | verified |
| 6 | r3WnF__kFs4 | undefined vs not defined in JS 🔥 Episode 6 | verified |
| 7 | yfYY4ykJgK8 | Prototypes in JavaScript | Object Prototype 🔥 Episode 7 | verified |
| 8 | h01qi0TFf84 | Map, Set, WeakMap & WeakSet 🔥 Episode 8 | verified |
| 9 | nCNB-_i1yNY | Hoisting in JavaScript | Function Hoisting 🔥 Episode 9 | verified |
| 10 | ndfGreSllqM | Event Bubbling, Capturing and Propagation 🔥 Episode 10 | have |
| 11 | DkBcfYtBZnQ | Currying in JavaScript 🔥 Episode 11 | have |
| 12 | K7JyrMHfSro | Infinite Currying in JavaScript | sum(4)(5)(8)() ❓ Walmart UI 🔥 Episode 12 | verified |
| 13 | oa0FJyHMuqg | Memoization and How to Memoize 🔥 Episode 13 | verified |
| 14 | MK8VSKzspCE | Debouncing in JavaScript | Frontend Interview Question ⭐ | verified |
| 15 | cxi25srbYX8 | Throttling in JavaScript | Frontend Interview Question ⭐ | verified |
| 16 | yMVpolHRMPk | Ep.0 - Learn CORS In 10 Minutes ✅ CORS, Preflight, OPTIONS | verified |
| 17 | MTifndAAvGg | Ep.1 - Exploring forEach, Map, Filter & Sort Functions 💪 | verified |
| 18 | VZcwNZ8kNLc | Ep.2 - Exploring Set Object, Includes, Some, Reduce, Find, FindIndex | verified |

## P3 — Javascript Full Course In Depth (Frontend Master)

| # | Video ID | Title | Status |
|---|---|---|---|
| 1 | kvTzkt8BwGc | this keyword in Javascript | this in arrow function | verified |
| 2 | JCYr0RGkRsM | Full Course 1 | Javascript Fundamentals | verified |
| 3 | Bnhax-SM3i0 | Full Course 2 | Foundation of Javascript | verified |
| 4 | IfYnTTycHZI | Full Course 3 | Internals of Javascript | verified |
| 5 | KI5hNCigsZ4 | Full Course 4 | prototypes __proto__ [[prototype]] | verified |
| 6 | FDnp1kHVQMA | Full Course 5 | Event Loop & Async JS | verified |
| 7 | jQ9y3asaUJ8 | Full Course 6 | Mastering DOM Manipulation | verified |
| 8 | ZOIxMX4qQ-w | JavaScript OOP Full Course with ES6 Class | verified |
| 9 | Z9sm1KOXKXk | Javascript Promise | Promise Implementation and Async Waterfall | verified |
| 10 | 8_tFfRj4NE0 | Prototypal Inheritance in Javascript __proto__ [[Prototype]] prototype | verified |
| 11 | rPEMYhpmcXY | Memoization in Javascript | Memoization Techniques in JS | verified |
| 12 | rD0JCeQRbGo | Closures | Stale Closures | Closure Issues in ReactJS | verified |
| 13 | 3qfUmZHTHls | Cost of Console.log | verified |
| 14 | JdJIUoa9qJU | What is Event Loop in Javascript | What are task queues | verified |
| 15 | zxswGsEtzYo | async await in Javascript | verified |
| 16 | na3qmjvw8Rc | DeStructuring Rest Spread Operator ES6 | Same Same but Different | verified |
| 17 | tNbzLF6vq6Y | Javascript Good Habits | verified |
| 18 | ZrNoA5tqZcw | requestAnimationFrame (raf) : The Dark Side of Using Web | verified |
| 19 | N9ZAp7nOTMU | Hoisting in Javascript - A Tech Lead Perspective | todo |
| 20 | vAYHh1ATBIo | The Subtle Art of Clearing Javascript Interviews | verified |
| 21 | nuO9spOj604 | JavaScript Event Loop in the Browser | verified |

## Standalone videos

| # | Video ID | Title | Status |
|---|---|---|---|
| S1 | A0YEbzNh_G8 | JavaScript Interview Questions and Answer | Part - 1 | verified |
| S2 | qJGR9lLcRc0 | 25 Mind-Blowing Practice Questions, Master JavaScript, Can You Solve Them All ? | verified |

## Notes
- Video ID is the dedupe key; a mere mention of an ID inside another doc does not count as `have`.
- `kvTzkt8BwGc`, `Z9sm1KOXKXk`, `8_tFfRj4NE0`, `rD0JCeQRbGo`, `JdJIUoa9qJU`, `fFd8OhrHfIM` appear only as reference links in existing docs → counted missing.
- Same topic in different playlists gets a separate doc per video; no merging.
