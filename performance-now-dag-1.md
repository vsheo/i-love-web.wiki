# Dag 1

## Tammy Everts
How fast is fast enough?
[catherineJue.com/fast](https://www.catherinejue.com/fast)
giving content you wanted before it even renders, is a magical feeling

How fast is fast enough? 1.2 seconds?
Giving content before it even renders is a magical feeling.
Fast is pragmatic: make it fast enough to improve metrics.
If there is no ROI, is that enough?
Pragmatic vs magical → pragmagical.

First ask who you are trying to please.
A/B testing or multivariate testing: people who got the throttled version during the test failed to come back as the other cohorts did.

LCP conversion rate = 6.2% correlated in 1s.
Perf plateau starts at 2.8s.
1.1s is the goal, but 2.8s is the threshold; 1.1s is not for everything, that’s just for a site.

Good Core Web Vitals is a starting point, not a finish line.
Google threshold is not your threshold.
Google: 200ms is good, but maybe your site could be done in 50ms.

Your users: they can spend a long time on your site, you could think they are engaging, but they could also be lost.
Pragmatic is unique to your site.
Magical is aiming for 100ms.
Pragmagical is in the middle.

Know who you’re trying to please.
Never stop monitoring.
Do usability testing.
Always err on the side of creating an experience that isn’t just enjoyable.


## Harry Roberts
performance consultant
How to think like a performance engineer
his ethos of how he takes on performance
he build obs.js to make your site faster

Tools of the trade, everything is free:
- CrUX: Chrome User Experience Report, lets you know how fast your site is.
- Treo: graphical way of looking at the data that CrUX lacks; for early analysis of the site and spying on other sites.

DevTools.
- WebPageTest: old but the rules are still good, like a hyper-version of DevTools.

The metrics that matter:
- Agree on what you’re benchmarking and which number on which dashboard you’re agreeing on.
- Recommended: Core Web Vitals — very elegant, imperfect, the most elegant way to measure performance.
- How quickly you can see the page (LCP).
- Interactive (INP).
- Do things move (CLS).

Enabler metrics:
- Time to First Byte: it’s a milestone timing.
- Bad first byte means a bad website.
- If it’s fast, you won’t notice.
- It’s a black hole because there are a lot of things to do to optimize this.

DOMContentLoaded:
- For a single-page app you’ll have to lean on CrUX.
- All your deferred JS is finished running.
- There is no good metric, in seconds, for this.
- Good for seeing app availability and interactivity.

The 75th percentile:
- Make the site fast for 75% of users.
- 75th percentile is not ambitious; for the BBC that would mean 365 million users not happy.
- Aim for p95, the 95th percentile.
- Reliable, realistic, repeatable:

Build, structure tests, and share outputs.  
Test conditions:
- Four options: URLs, device types, connection speed, and…
- Know which URLs to test; it depends on your site.
- Someone unsubscribing, make those pages slower.
- Test appropriately for device types, mobile/desktop.

Performance:
- Lighthouse not accurate; it might be seven times faster in reality.
- Most tools run too slowly.
- Lighthouse runs slow 4G; devices in Europe could run 5G.
- Find a test result that comes close to where you want to be (p75 or p95).

WebPageTest:
- Run loads of tests at different connection speeds until you get a test that matches your audience, and use that through the whole project as your baseline.
- Most tools’ defaults are pessimistic; make it good for your audience.

Globally this matters if you make a website global:
- Tweak geographic location and test using Brazil testing speeds.

Cold-start scenarios:
- Over-focus on the worst-case scenario.
- Most tools have the poorest baseline.
- It’s not what most users would experience.
- We test most pages with clear cache, but almost no user checks that box.
- It’s better to measure the first-ever visit.

Test scenarios:
- p25 represents diverse scenarios.

DevTools:
- Local storage.
- Session storage.

Cookie banner:
- Any off-the-shelf tool gives you a cookie banner; tests see the banner multiple times.
- In WebPageTest’s script panel you can add a script to accept cookies.

Shopping carts:
- Once per day you would check an empty checkout page.
- In WebPageTest only test the checkout page if it has items inside.
- Even this isn’t worthwhile because the customer would land on the checkout page without going to the product page.

Realistic tests are faster; this should be a user journey.  
His experience:
- time to first byte shot through the roof.
- This is a backend problem, not frontend.
- Tried to replicate that in testing, but nothing matched.
- Redirect on the page.
- He went through the page like an actual user and found the problem.
- Tests just paste the URL and run, but users go through redirects.

Single-page apps:
- Harder to test because WebPageTest can’t test SPA properly.
- You have to test like a real user going through it, a user journey.
- A phone screenshot showed how to make a more realistic WebPageTest.

Design tests that suit your context.

https://csswizardry.com/services/


## Marcy Sutton Todd
accesibilty and performance
bit.ly/ally-perfnow2025
marcysutton.com/accessibility-and-performance

She is a senior front-end engineer, testing accessibility, working with a testing library, and on the Wonder Blocks project.

Skeleton loaders:
- Gray-scale placeholders to show what the end will be.

Accessibility is there, the DOM exists for accessibility and appears in DevTools.

In an .tsx file she wrote a script with ARIA that gets read out.
The local area determines which language is read.

Key WCAG mobile web success criteria for good mobile sites (part of the list from Marcy):
- Use of color
- Bypass blocks
- Keyboard
- Link purpose
- No keyboard trap
- Focus visible
- The keystroke-level model for user … a paper from 1980:
- Skip link
- Forced to inactive widgets
- Can you tab through a page
- Can users find keyboard shortcuts

Cypress or Jest for automated testing.



## Michael Hladky
big data, zero JS
cross-browser virtual scrolling

Render performance concepts:
- Border-box
- Visible-boundary: limit area
- Screen viewport: where on the screen

CSS triggers optimize CSS:
- https://csstriggers.com/
- https://css-triggers.com/

Lab measurement in DevTools using the Performance panel and the record button: do your interaction and stop recording.

CSS property:
- contain
- contain: layout
- contain: paint
- contain: size
- content

Performance impact:
- Skip child nodes from layouting
- Shield from outer layout

Design impact:
- Layout relative to border-box

Layout:
- To guesstimate, record in DevTools and refresh the page; look for the purple areas and try to optimize them in CSS.
- In DevTools, click the Performance record button and stop after your interaction.
- Remove paint in your recording by setting width to 0 and overflow hidden, then record again; this captures layout only (just purple).

Paint:
- Design impact: if you have something cut off, it’s because you reduce the paint surface.

Size:
- Not a good performance impact because you have to specify height and width.

Shorthand:
- contain: content; layout and paint
- contain: layout paint size

content-visibility is supported in every browser and easy to use.  
It is native scrolling without JS.  
You put it on an element and it can be recognized when it’s on screen; also height and width are tracked.
Track the element, if it’s out of the viewport you can remove CSS.

content-visibility: auto;  
Promises everything layout, paint, and strict does.  
Promises to detect nodes and remove CSS when it goes off-screen.

contain-intrinsic-size: strict.



## Ines Akrap
google developer, sutainability, web performance specialist
WSG images:
- Do we need images?
- Benefits
- Reporting
- Measuring impact

Can we put this into practice?  
She thinks we can  
With progressive enhancement
prefers-reduced-motion, prefers-color-scheme, data-saving mode on, navigator.connection.downlink, and the Battery API

Carbon-aware: Electricity Maps provides carbon intensity

An API that changes based on user conditions: A Sustainable Internet for All – Issue 9, Summer 2025
From Green Web Foundation.
The colors of the website change, the API checks the electricity conditions and how clean it is, and the website is different depending on that.



## Umar Hansa
interest in developer tooling
get familier with modern tooling
about diagnosing instead of fixing (debugging)

1: Lesser known tools
- Insights pane in the Performance panel (DevTools).
- Timespan reports in DevTools Lighthouse.
- Challenges: repeatability, observability, continuity.
- With Recorder you can capture a set of user interactions, then use Replay to run them again.
- In the Performance panel you can codify a set of interactions to reproduce them; this can also run in a GitHub workflow.
- Site-wide throttle exists, but individual throttling (for fonts, for example) lets you see isolated issues.
- In Request Conditions under Network you can choose 3G, 4G, and 5G.
  -For now only in Canary.

2: State of performance debugging with AI  
From the 5-step mile, steps 4 and 5:
- Tool-calling AI
- Agentic AI

AI Assistant panel in DevTools:
- Explain the purpose, explain slowness, etc.
- Includes links in answers.

3: Code suggestions in DevTools
- You must enable it manually in Settings.
- Workspaces: in Sources you connect DevTools to your folders.

4: Playwright / DevTools MCP server
- DevTools MCP.
  - mcp.json file in VS Code; VS Code becomes the MCP server.
  - umaar.com / @umaar on X / UmarHansa on YouTube.

First pass:
- Instruct an LLM to continually go to your website.
- Every page journey and user interaction.
- Instruct the LLM to dump findings to an MD file:
- Element selectors, journey steps.

5: Lighthouse timespans
Previously you could codify and run this in GitHub workflows, but you had to do it manually.  
- Feature file (shown on a phone screenshot):
- Let an LLM perform the test as that user.
- High-level overview of where performance can be improved.
- This is automated Lighthouse reports.
  - Put it in a tool like Lighthouse CI, available on GitHub as an open-source project.

6: Automation with GitHub Actions
- Automated user testing.
- Dynamic performance prompts:
- Based on the pull request, prompts adjust so the test focuses on what was submitted.
- Instruct what must be tested and what must fail.


Umar will share the prompts he uses.

In GitHub Actions repos you can specify where results are saved.


## Ethan Gardner
Full stack engineer — ethaangardner.com

Soft-skills gaps in engineers:
- Communication
- Teamwork
- Creativity & problem solving
- Project management & organization
- Documentation
These stay with you throughout your career.

Communication & teamwork
- Don’t say no, say not right now — the door stays open.
- Think like a marketer, executive, salesperson, etc.
  - Marketing opens new doors, performance keeps them open.
- Making your message heard: if you can’t measure it, you can’t improve it.
  - Measure time on task or user error rate.
- Get-to-know-you questions:
  - Has there been friction working with engineers?

Creativity & problem solving
- Who are the competitors?
- Product competitors — make a report and show your CEO where they are ranked.
- People love when you solve problems for them or come with ideas.


Slow ads
- Ads can load for a long time because they sometimes make 100 requests.


Present a hypothesis
- We believe that …
- So if we …
- We will see …

Example: they had partner A and B.
A paid less per ad, B paid more.
But A’s response blocked B, so less ad money came through.
Solution: cut A and maybe look for other partners.
Required reading: Make Numbers Count.
Milliseconds take millions, but don’t make sense.
Team working agreement document


How to handle disagreements
- Parameters of the relationships
- Expectations
- When to re-evaluate

Contributing.md files and “how we work” repos on GitHub to look up.
On his website blog: “What I do when I’m approached with a Lighthouse score.”

Books:
- Get to the Point — Joe Schwarzberg
- Smart Talk — Lisa Marshall


