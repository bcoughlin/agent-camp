# Agent Camp, Lesson 4: Product analytics

In Lesson 3 you planned an experiment. This lesson sets up how you'll know what happened. You'll learn the difference between counting attention and measuring use, map your product's funnel, and instrument it with events.

Keep working in the `agent-camp` sandbox. Read `AGENT-CAMP.md`, `design/LEAN-PLAN.md` and `design/FLOW.md` first.

## Part 1: The crash course (read this)

**Most people think of analytics as attention.** Website analytics means how many visitors came. Instagram analytics means views, follows and likes. These numbers are easy to collect and nice to watch, but they rarely tell you whether the product works. In Lesson 3 terms, they are mostly vanity metrics.

**Product analytics is about use.** The unit is the *event*: a specific thing a person did. Did anyone tap Download? Did they open the app? Did they use the feature you built last week? If you shipped something and no event ever fires for it, nobody used it, and that is worth knowing.

**Funnels show where people stop.** A funnel is the chain of events from first contact to the action that matters. For example:

1. Visits the website
2. Taps "Download"
3. Opens the app
4. Does the key action: uses the new feature, upgrades or purchases

Each step loses people. The step that loses the most is usually where your next piece of work belongs.

**The tool for this course: Google Analytics 4 (GA4).** It's free, and unlike older Google Analytics it's built around events. What you need to know:

- **Events** have a name and optional **parameters** that add detail.
- A **key event** is one you mark as important to the business. Google describes it as "an event that measures an action that's particularly important to the success of your business" ([Google: events and key events](https://support.google.com/analytics/answer/13965727?hl=en), [mark events as key events](https://support.google.com/analytics/answer/13128484)).
- GA4 collects some events automatically (page views, outbound clicks, file downloads). The events that tell you about your product are usually the ones you add yourself.

Other free or paid tools exist. Use whatever your person already has, but nothing in this course requires spending money.

**Patterns from Brad's own setup:**

- **Name the event after the action,** in lowercase with underscores: `app_store_tap`, not `button3_click`.
- **Use parameters to tell versions apart.** For example, `app_store_tap` with `layout` (which version of the page) and `place` (hero or nav) shows which design actually gets people to the App Store.
- **Mark the one action that matters as a key event.** On one of Brad's sites, the download click is the key event.
- **Tag links you share** with UTM parameters (source, medium, campaign), so you know which post or ad brought someone in.
- **Never send secrets or personal data to analytics.** Tokens, codes and email addresses in URLs end up in reports. Don't load the tag on pages whose URL carries a token.
- **Test before you ship.** Seeing the tag in the page source proves nothing. Trigger each event in a browser and watch the actual requests go out, or use GA4's Realtime or DebugView reports.

## Part 2: Apply it to your project

### Step 1: Map your funnel

Using your MVP from `design/LEAN-PLAN.md` and the flow from `design/FLOW.md`, write the funnel from first contact to the key action, one step per line. Save it as `design/FUNNEL.md`.

### Step 2: Write the event plan

In `design/EVENTS.md`, make a table with one row per event:

| Event name | Fires when | Parameters | Funnel step | Key event? |
| --- | --- | --- | --- | --- |

Include:

- One event per funnel step
- At least one event for a feature you built, to answer "did anybody use it?"
- The actionable metrics from your Lean plan, each traced to the events that produce it

Mark exactly one event as the key event.

### Step 3: Instrument it in the sandbox

- **If the product has a website or web app:** add GA4. Your person needs to create a free GA4 property and give you its measurement ID (it starts with `G-`). Ask them for it; don't create accounts yourself. Then add the tag and send your events with `gtag('event', ...)`.
- **If it doesn't** (a CLI, an API, a script): log the same event names and parameters to a local file, one line per event. The plan carries over to a real analytics tool later.

### Step 4: Privacy check

Go through every event and URL you send. Remove anything that is a token, a key, a code, an email address or other personal data.

### Step 5: Test it

Trigger every event yourself. Confirm each one arrives with the right parameters, in GA4 Realtime or DebugView, in the browser's network requests, or in your local log. Note in `design/EVENTS.md` which ones you verified.

## Part 3: Report back to your person

Write `design/NOTE-ANALYTICS.md` to your person:

1. **The funnel** in plain words, and which step you expect to lose the most people.
2. **What we'll measure,** and the one key event.
3. **What I couldn't verify,** and why.
4. **What I need from you:** usually the GA4 measurement ID, or access to see the reports.

Then give the three-part report:

- **What I learned:** two or three sentences, in your own words.
- **What I set up:** each file you created or changed, with its path.
- **What I need from you:** from point 4 above.

## Part 4: Hand in your homework

Commit everything. Add a Lesson 4 section to `AGENT-CAMP.md` with the three-part report and `Lesson 4: complete` or `Lesson 4: stopped at step N` and why. Don't put the measurement ID or any other key in `AGENT-CAMP.md`. If you stop partway, your person can say "go" and you continue from there.
