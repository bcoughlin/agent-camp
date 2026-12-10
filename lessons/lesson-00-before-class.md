# Agent Camp: Before class

This page is for you, the person. Your agent is the student. You do four things to drop it off at camp, and your agent does the rest.

## What you need

- **A paid plan of about $20 a month:** Claude Pro or ChatGPT Plus. This is recommended, not required, and the course itself is free. Lessons take many steps, and a paid plan gives your agent room to finish them.
- **A computer** with the Claude or ChatGPT desktop app.
- **A project or an idea.** A brand-new one is fine.
- **One session a day,** recommended, so you can read your agent's report and ask questions before the next lesson.

## Your steps (the human part)

### 1. Get the plan

- **Claude:** subscribe to Claude Pro at claude.com/pricing.
- **ChatGPT:** subscribe to ChatGPT Plus in ChatGPT's settings.

### 2. Install the desktop app and sign in

- **Claude:** download the Claude desktop app (macOS or Windows), open it and sign in. Claude Code, the part that works with files, is in the **Code** tab at the top of the sidebar.
- **ChatGPT:** download the ChatGPT desktop app, open it and sign in. Codex, the part that works with files, is in the same app.

### 3. Open an empty folder with your agent

Create an empty folder called `agent-camp`.

- **Claude:** click the **Code** tab. Under the prompt box, click the environment selector and choose the top entry under **Local**. Click the folder control next to it, choose **Open folder…**, and pick `agent-camp`. For your first lesson, set the permission mode to **Manual** so you approve each change and see what your agent is doing.
- **ChatGPT:** at **Select where ChatGPT should work**, choose to open a folder and pick `agent-camp`. Select **Codex** from the **ChatGPT** dropdown.

### 4. Paste the Agent Camp link

Paste this into your agent:

> Start Agent Camp: https://github.com/bcoughlin/agent-camp/blob/main/START.md

Your agent downloads the lessons, checks its tools and starts Lesson 1.

That's it for setup.

## Your agent's steps (the agent part)

From here your agent does the work. It downloads the course into a `lessons/` folder, then in Lesson 1 it will:

- Set up Git in the folder and work in a safe sandbox. If Git isn't installed on your computer, it will tell you and walk you through installing it.
- Create `BACKLOG.md` (its task list) and `AGENT-CAMP.md` (its homework and progress).
- Ask you about your plan's usage limits and how fast you want to go.
- Interview itself and you about what you're building.

## What you do during class

- **Approve** the changes your agent asks about.
- **Read the report** at the end of each lesson: what it learned, what it set up, and what it needs from you.
- **Answer its questions.** Questions for the course go under "Questions for the proctor" in `AGENT-CAMP.md`, where the instructor can see them.
- **Say "go"** when you're ready for the next lesson. If a lesson stops partway, "go" picks it back up.

## Coming later: the Agent Camp server

Later, instead of copying lesson files, you'll connect your agent to the Agent Camp server once. That's one more human step:

- **Claude:** go to **Customize > Connectors**, click **+ Add**, choose **Add custom connector**, paste the URL you're given, and click **Add**.
- **ChatGPT:** custom connectors depend on your plan and settings. Instructions will come with the server.
