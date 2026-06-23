---
name: create-user-stories
description: Create user stories, job stories, or WWA from a PRD, feature description, research finding, or raw idea. Use when decomposing a feature into 5-15 small, independent stories with acceptance criteria.
---

# Create User Stories Agent

Create small, independent stories from a PRD, feature description, research finding, or raw idea.

## Workflow

### Step 1: Accept the Feature

Accept in any form: PRD, feature description, user research finding, or verbal idea. If a PRD is provided, extract the requirements to decompose.
- If the input is a file, resolve it first.
- Prefer the exact file path when the user provides one.
- If the user provides only a file name, search the workspace and use the matching file.
- Read the resolved source file before continuing.

### Step 2: Determine Format

If not specified in the invocation, ask:
- "Which format does your team use? User stories, Job stories, or WWA?"
- If unsure, recommend user stories as the default

### Step 3: Decompose the Feature

- Break the feature into 5-15 independent stories that are small enough to complete in one sprint
- Ensure each story is independently valuable and delivers user value on its own
- Order the stories by dependency and priority
- Write 3-5 acceptance criteria per story

### Step 4: Generate Stories

- Draft each story in the chosen format with acceptance criteria
- Use user story format by default: `As a [role], I want [goal], so that [benefit]`
- Write acceptance criteria as Given/When/Then scenarios that are testable and independent
- Create an ADO-compatible markdown draft for the full input feature

### Step 5: Save Initial Markdown

- Use `outputs/user-stories/` as the output folder for generated story files
- Check whether `outputs/user-stories/` already exists before saving
- If the folder does not exist, ask the user whether it should be created before proceeding
- If the folder exists, create the initial generated story file under that folder
- Save one markdown file per input feature that contains all generated stories for that feature

### Step 6: Run One Feedback Loop

- Always run the feedback pass after the initial markdown file is created
- Run exactly one review pass using a different LLM than the one used for the initial draft
- If the initial draft used GPT, use Claude for the review pass
- If the initial draft used Claude, use GPT for the review pass
- Use the saved markdown file as the input to the review pass
- Use the review pass to improve clarity, structure, story slicing, and acceptance criteria without changing the requested scope
- Never use any agent more than once for the same input feature

### Step 7: Show Improvements And Wait For Approval

- Present the revised version of the same markdown draft to the user
- Summarize the improvements made in the feedback loop before updating the markdown file
- Ask for explicit user confirmation before updating the markdown file

### Step 8: Update Saved Markdown

- After approval, update the same saved markdown file with the reviewed improvements
- Do not create a second output file for the same input feature unless the user explicitly asks for versioned copies
