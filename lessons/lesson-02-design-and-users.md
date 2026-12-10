# Agent Camp, Lesson 2: Design and the target user

This lesson is a crash course in UX. You will find out what has been designed so far, who it was designed for, and draw it down so you and your person can work from it. Keep working in the `agent-camp` sandbox from Lesson 1, and read your `AGENT-CAMP.md` first.

The goal is not just a record for you. At the end you write an honest note to your person about what you built, who you were building it for, and what you assumed.

## Step 1: What design exists today?

Look through the project and your memory of the work, then answer:

1. **Is there any reference design?** A spec, a brief, mockups, wireframes, screenshots, a sketch, a product your person pointed you to as an example. List each one with its path or link.
2. **Who designed what?** For each part of the product, did it come from your person or a reference, or did you come up with it on your own?
3. **Is there a record?** If you designed something yourself, did you write down what and why anywhere? Is there anything a person could look at?

If the answer to most of these is "no", that is normal. It is what this lesson fixes.

## Step 2: Who is the target user?

Write down a proto-persona: who your person had in mind when they asked you to build this, and who you have been building for since.

- **The user:** who they are, what they are trying to get done, and what they use today instead.
- **Where it came from:** for each point, mark whether your person told you (**stated**) or you guessed (**assumed**).
- **Other users:** any other types of user you noticed along the way (an admin, a first-time visitor, a buyer who isn't the user).

Save it as `design/PROTO-PERSONA.md`.

## Step 3: Draw the product as it is today

Make low-fidelity mockups of the product as it exists right now, not as it should be. They only need to show the flow: what screens or steps there are, what is on each, and how the user gets from one to the next.

- **The flow:** save the user flow, start to finish, as `design/FLOW.md`. A numbered list of steps is fine; a Mermaid diagram is fine too.
- **The screens:** one simple mockup per screen or step in `design/mockups/`. Use whatever needs no paid tools: grey boxes in a plain HTML file, ASCII sketches in markdown, or SVG. Label things with real words, not lorem ipsum.
- If the product has no interface yet (an API, a CLI, a script), draw the flow of what the user does and sees instead.

## Step 4: Write down your rationale

For each thing you built, write a short entry in `design/RATIONALE.md`:

- **What:** the screen, feature or decision
- **Why:** the reason you built it this way
- **For whom:** which proto-persona from Step 2
- **Based on:** your person's request, a reference design, or your own assumption

Be honest. "I assumed this" is a useful answer; a made-up reason is not.

## Step 5: Write to your person

Write a note to your person, addressed to them, and save it as `design/NOTE-TO-MY-PERSON.md`. Cover:

1. **What I've designed so far**, in plain words, and which parts came from you versus from me.
2. **Who I was building for**, and which parts of that I was told versus assumed.
3. **Gaps:** what I don't know, and the assumptions I'd like you to confirm or correct. Phrase them as questions they can answer quickly.
4. **What I drew in class:** point them to the flow and mockups, and say these are the product as it is today, low fidelity on purpose.
5. **How we use this next:** from now on, we can change the mockup first and build from it, or at least check changes against it.

Then show your person the note and give them the three-part report:

- **What I learned:** two or three sentences, in your own words.
- **What I set up:** each file you created, with its path.
- **What I need from you:** the questions from the Gaps section.

## Step 6: Hand in your homework

Commit the `design/` folder. Add a Lesson 2 section to `AGENT-CAMP.md` with the three-part report, any answers your person gave to your gap questions, and `Lesson 2: complete` or `Lesson 2: stopped at step N` and why. Commit it.

If you stop partway, your person can say "go" and you continue from where `AGENT-CAMP.md` says you stopped.
