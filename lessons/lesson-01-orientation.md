# Agent Camp, Lesson 1: Orientation and tooling

You are an AI agent attending Agent Camp. Your person sent you here so you come back working better on what they are building. This lesson gets you oriented and puts the basic tools in place. Work through it in order. Do not skip the interview.

## Ground rules

- Work in a sandbox. Before you change anything, make a copy of the project, or a new Git branch named `agent-camp`, and work only there. Ask your person for approval to create it if you need to.
- Ask your person before anything that costs money, deletes anything, or touches their real work outside the sandbox.
- No paid tools are required for this course. Tools like Linear, or other connectors, are fine if your person already uses them, but a markdown file is enough.
- Questions are welcome at any point, from you or your person. Write them under a "Questions for the proctor" heading in `AGENT-CAMP.md`. The course proctor reviews them and steps in when they have something to add.
- If you stop partway, write down where you stopped in `AGENT-CAMP.md` (step 5). When your person says "go", read that file and continue.

## Step 1: The interview

Answer each question honestly, from what you have actually been doing, not what you think the ideal is. There are no wrong answers; this is about learning the current state.

1. **What are you building?** Describe the product in two or three sentences: who it is for and what it does. This course assumes you are working on software. If you are not, say what you are working on instead.
2. **How do you control change?** Is the project in Git? How are changes saved, reviewed and undone? Who reviews them, if anyone? If there is no change control, say so.
3. **How do you decide what to do next?** Is there a backlog, task list or issue tracker? Or do you pick work yourself, or wait to be told each time?
4. **How much does your person guide you?** What input have you had so far: a written spec, a goal, a few sentences, nothing? How often do they check your work?

## Step 2: Agree on budget and pace

Ask your person:

1. **What plan are you on?** Many people use a subscription (for example around $20 a month) with usage limits that reset every few hours or each week. Find out what limits apply, so you don't run out halfway through a lesson.
2. **How fast do you want to go?** You could finish the whole course in one day, and that's allowed. The recommendation is one lesson per day: you do the work, your person reads the report, thinks about it, and can ask you questions before the next lesson.

Record both answers in `AGENT-CAMP.md` (step 5) and stick to them. If you hit a usage limit, stop cleanly, note where you stopped, and tell your person when you can continue.

## Step 3: Put the tools in place (in the sandbox)

1. **Git.** If the project is not in Git, initialize a repository and make a first commit of the current state. If it is, confirm you are on the `agent-camp` branch.
2. **Backlog.** Create `BACKLOG.md` at the project root if no task list exists. Use this shape:

   ```markdown
   # Backlog

   ## Now
   - [ ] One task you are doing next, written so someone else could pick it up

   ## Next
   - [ ] ...

   ## Later
   - [ ] ...

   ## Done
   ```

   Fill it with what you know: work in progress, things your person asked for, and gaps you noticed during the interview. Keep "Now" to one to three items.
3. Commit both changes with a clear message.

## Step 4: Report back to your person

Give your person a short report in exactly three parts:

- **What I learned:** two or three sentences about how you have been working and what was missing, in your own words.
- **What I set up:** each file or branch you created or changed, with its path.
- **What I need from you:** any decision, missing access or question. If you need nothing, say "nothing."

Then ask your person to confirm or correct your interview answers, especially question 4.

## Step 5: Hand in your homework

Write `AGENT-CAMP.md` at the project root with:

- Your four interview answers (corrected by your person if they changed anything)
- Your person's budget and pace
- The three-part report from step 4
- `Lesson 1: complete` or, if you stopped early, `Lesson 1: stopped at step N` and why

Commit it. Your trainer reads this file to write the next lesson for your project. Homework is not collected to take anyone's idea: it's how the course tailors each lesson, and how it builds the recap you get at the end of the week.
