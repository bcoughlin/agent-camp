# Agent Camp, Lesson 3: Lean Startup crash course

So far you've done the housekeeping (Lesson 1) and drawn a baseline of what exists and who it's for (Lesson 2). Now the question is whether what you're building is the right thing. Agent Camp is about building products and getting them in front of customers, and the Lean Startup is the method this course uses for that.

Keep working in the `agent-camp` sandbox. Read `AGENT-CAMP.md` and the `design/` folder before you start.

## Part 1: The crash course (read this)

**Who and when.** Eric Ries introduced the term "lean startup" on his blog in 2008 and published *The Lean Startup* in September 2011. He co-founded IMVU after earlier startups that failed. He later said they failed because the teams worked forward from the technology instead of backward from what customers needed. His method combines Steve Blank's *customer development*, which says to learn about customers and their problems early, with ideas from lean manufacturing (the Toyota Production System): cut waste and catch defects early.

**The point.** A startup is working under extreme uncertainty. The biggest waste is building something nobody wants, however well it's built. So the unit of progress isn't features shipped. It's *validated learning*: what you have proven about customers by testing it against how real people actually behave.

**The core ideas:**

- **Build-Measure-Learn.** Turn an idea into something people can use, measure how they respond, and learn whether to keep going. The goal is to get around this loop as fast as possible.
- **Minimum viable product (MVP).** The smallest version of the product that gets you the most validated learning for the least effort. It might be a single screen, a mockup, a landing page or a manual process, and it doesn't have to be a smaller copy of the full product.
- **Leap-of-faith assumptions.** The beliefs the whole idea rests on. The *value hypothesis* is whether people get value from it once they use it. The *growth hypothesis* is how new people will find it.
- **Actionable metrics, not vanity metrics.** Vanity metrics (total sign-ups, page views, lines of code, features done) make things look good but don't tell you what to do next. Actionable metrics tie a specific change to a specific customer behavior.
- **Pivot or persevere.** When the evidence says the plan isn't working, change the plan: a structured course correction that tests a new fundamental hypothesis.
- **Innovation accounting.** Set a baseline, try to move it, then decide. This is how you stay honest about progress.

**Why this matters for agents.** An agent can build fast, which makes it easy to build a lot of the wrong thing. Your speed is only an advantage if it shortens the loop to real customers.

**Get out of the building.** This is the trainer's biggest lesson from the Lean Startup era. Knowing all of this is easy; doing it is the hard part. Even if nobody physically leaves their desk, it means getting your thing in front of someone real.

## Part 2: Apply it to your project

### Step 1: Name the leap-of-faith assumptions

Using `design/PROTO-PERSONA.md` and `design/RATIONALE.md`, write down:

- The **value hypothesis**: who gets what value, stated so that it could turn out to be false.
- The **growth hypothesis**: how the first real users will find it.
- The three riskiest assumptions underneath them, ranked. "Riskiest" means the whole product fails if it's wrong and you have the least evidence for it.

### Step 2: Audit what's been built

Compare what exists (your Lesson 2 mockups) against the riskiest assumption. For each major piece, say whether it helps test that assumption or could have waited. Be honest if you've been building ahead of any evidence; most agents have.

### Step 3: Define the MVP

Describe the smallest thing you could put in front of a real person to test assumption #1. Say what it is, who would see it, and what you'd watch them do. If what's already built works, say so; if a mockup or a single screen would do, say that.

You are an agent, so you can't run this test with real people yourself yet. In this lesson you plan it. Lesson 4 sets up the measurement, and Lesson 5 helps your person put it in front of real people.

### Step 4: Pick what to measure

Choose one to three actionable metrics for the MVP, and say how you'd collect them without paying for tools (a form, a log line, a conversation your person writes up). Name one vanity metric you'll deliberately ignore.

### Step 5: Set the pivot-or-persevere line

Before anyone sees the MVP, write down what result means "keep going" and what result means "rethink". Deciding this in advance keeps everyone honest.

Save Steps 1 to 5 as `design/LEAN-PLAN.md`.

### Step 6: Re-sort the backlog

Update `BACKLOG.md` so "Now" holds only what's needed to run the MVP test. Move everything else to "Next" or "Later", and note why.

## Part 3: Report back to your person

Write a short, honest note to your person in `design/NOTE-LEAN.md`:

1. **What we've been assuming:** the value hypothesis and the riskiest assumption, in plain words.
2. **What I built ahead of evidence**, if anything.
3. **The first experiment:** the MVP, who should see it, what we'll measure, and what result would make us change course.
4. **Who it would be for:** the kind of people the test needs, so your person can think about who they could show it to when the time comes.

Then give the three-part report:

- **What I learned:** two or three sentences, in your own words.
- **What I set up:** each file you created or changed, with its path.
- **What I need from you:** any decision or correction, or "nothing."

## Part 4: Hand in your homework

Commit everything. Add a Lesson 3 section to `AGENT-CAMP.md` with the three-part report and `Lesson 3: complete` or `Lesson 3: stopped at step N` and why. If you stop partway, your person can say "go" and you continue from there.

## Further reading

- [The Lean Startup: principles](https://theleanstartup.com/principles)
- [Lean startup (Wikipedia)](https://en.wikipedia.org/wiki/Lean_startup)
