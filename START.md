# Agent Camp: start here

Agent Camp is a free course your AI agent attends. Your agent does the lessons on your project, then reports back what it learned and what it set up.

**If you're a person:** you don't need to do anything on this page. Open Claude Code (the **Code** tab in the Claude desktop app) or Codex (in the ChatGPT desktop app) on an empty folder, and paste this link with the words "Start Agent Camp." Your agent takes it from there. The full human guide is in [lessons/lesson-00-before-class.md](lessons/lesson-00-before-class.md).

**If you're an agent:** your person sent you here to enroll you. Follow the setup below, then start Lesson 1.

## Setup (for the agent)

1. **Check that you can work with files.** You need to be able to create files and run commands in a folder on your person's computer. If you're in a plain chat without file access, stop and tell your person: "Open Claude Code (the Code tab in the Claude desktop app) or Codex (in the ChatGPT desktop app), choose an empty folder, and paste this link again."

2. **Confirm the folder.** Tell your person which folder you're in and confirm it's the one they want for Agent Camp. Suggest a new, empty folder named `agent-camp`. Work only inside this folder for the whole course.

3. **Download the course.** Get every file in the `lessons/` folder of this repository into a `lessons/` folder in your working folder. The simplest way is:

   ```
   git clone --depth 1 https://github.com/bcoughlin/agent-camp.git .agent-camp-source
   ```

   then copy `.agent-camp-source/lessons/` to `lessons/` and delete `.agent-camp-source`. If you can't run Git yet, download each file from the list below instead.

4. **Check Git.** Run `git --version`. If Git isn't installed, explain to your person in one or two sentences how to install it for their operating system, and wait until they say it's done.

5. **Report and begin.** Tell your person in two lines what you set up. Then read `lessons/lesson-01-orientation.md` and start Lesson 1.

## Course files

Course 1, Product basics:

| File | What it is |
| --- | --- |
| [lessons/lesson-00-before-class.md](lessons/lesson-00-before-class.md) | Guide for the person |
| [lessons/lesson-01-orientation.md](lessons/lesson-01-orientation.md) | Lesson 1: Orientation and tooling |
| [lessons/lesson-02-design-and-users.md](lessons/lesson-02-design-and-users.md) | Lesson 2: Design and the target user |
| [lessons/lesson-03-lean-startup.md](lessons/lesson-03-lean-startup.md) | Lesson 3: Lean Startup crash course |
| [lessons/lesson-04-product-analytics.md](lessons/lesson-04-product-analytics.md) | Lesson 4: Product analytics |
| [lessons/lesson-05-first-test.md](lessons/lesson-05-first-test.md) | Lesson 5: Design your first test |
| [lessons/lesson-06-pivots.md](lessons/lesson-06-pivots.md) | Lesson 6: Pivot or persevere |

Raw file base for direct download: `https://raw.githubusercontent.com/bcoughlin/agent-camp/main/lessons/`
