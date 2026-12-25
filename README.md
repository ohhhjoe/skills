# wrap-up

## How to use the `/wrap-up` skill

### What it does

Type `/wrap-up` at the end of a Claude chat. Claude reviews the whole chat and writes a short handoff file, named with the date (example: `handoff25dec2026.md`). You give that file to a new chat and pick up where you left off.

The file covers five things:

- **Goal:** what you are working on
- **Completed:** decisions made and problems solved
- **Artifacts and outputs:** every file or draft from the chat, and where each one stands
- **Current state:** what works, what is pending, what is unresolved
- **Next steps:** where to start next time

### Why use it

It saves usage. Claude works from the whole chat each time you send a message, so long chats use up your limit faster. A new chat with a one-page summary is much lighter.

- No need to explain it all again.
- The new chat starts with the goal, the decisions, and the next step.
- You get a record. The files are dated, so you can look back at what was decided and when.

### When to use it

Use it when:

- You are done for the day but not done with the project
- The chat has gotten long, or Claude is losing track of earlier details
- You finished one phase and want a clean start on the next

Skip it for quick questions or anything you will not come back to.

## How to set it up (one time)

Do this on a computer, in a web browser or the Claude desktop app. You only do it once.

### Step 1: Download the skill

Download [`wrap-up.skill`](wrap-up.skill). Leave it as is. Do not open, unzip, or rename it.

### Step 2: Turn on file creation

Sign in at `claude.ai` or open the desktop app. Open **Settings**, then **Capabilities**. Turn on **Code execution and file creation**. It may be called **Create and edit files**.

On a work account, your admin controls this setting.

### Step 3: Add the skill

Click **Plugins** in the sidebar, or go to `claude.ai/plugins`. Click **Add**, then **Upload plugin**. Choose the `wrap-up.skill` file.

Look for **wrap-up** under **Your plugins**. If it is off, turn it on.

If your sidebar says **Customize** instead of **Plugins**, go to **Customize**, then **Skills**. Click **+**, then **Create skill**, then **Upload a skill**.

### Step 4: Check that it works

Start a new chat. Type `/` and look for **wrap-up** in the list. If it is there, you are done.

### If something goes wrong

- **The upload fails:** Download the file again and upload the new copy. Your computer may have unzipped or changed the first one.
- **wrap-up is not in the list:** Check that the skill is on and that file creation is enabled. Then start a new chat.
- **You do not see an upload option:** On a work account, your admin may have turned it off. Ask them or use a personal account.

Menu names can change. If yours look different, check the Claude help page on skills.

## How to use it

When you are ready to stop, type `/wrap-up` in the chat and send it.

1. Read the handoff file Claude creates.
2. Fix anything that is wrong or missing.
3. Download it.
4. Next time, start a new chat, attach the file, and tell Claude to read it and pick up at **Next Steps**.
5. Attach any other files you still need.

The handoff lists those files but does not contain them.

## Good to know

- It is a summary, so some detail gets left out. If something must carry over, say so in the same message. Example: `/wrap-up and include the full vendor list`.
- Run it before you hit your usage limit. It needs some usage to work.
- Two wrap-ups on the same day get the same file name. Rename one so they do not get mixed up.
- Check the file before you share it. It can include anything from the chat, including private details.
