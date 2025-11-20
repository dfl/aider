---
nav_order: 30
has_children: true
description: How to use aider to pair program with AI and edit code in your local git repo.
---

# Usage

Run `aider` with the source code files you want to edit.
These files will be "added to the chat session", so that
aider can see their
contents and edit them for you.
They can be existing files or the name of files you want
aider to create for you.

```
aider <file1> <file2> ...
```

At the aider `>` prompt, ask for code changes and aider
will edit those files to accomplish your request.


```
$ aider factorial.py

Aider v0.37.1-dev
Models: gpt-4o with diff edit format, weak model gpt-3.5-turbo
Git repo: .git with 258 files
Repo-map: using 1024 tokens
Use /help to see in-chat commands, run with --help to see cmd line args
───────────────────────────────────────────────────────────────────────
> Make a program that asks for a number and prints its factorial

...
```

{% include help-tip.md %}

## Adding files

To edit files, you need to "add them to the chat".
Do this
by naming them on the aider command line.
Or, you can use the in-chat
`/add` command to add files.


Only add the files that need to be edited for your task.
Don't add a bunch of extra files.
If you add too many files, the LLM can get overwhelmed
and confused (and it costs more tokens).
Aider will automatically
pull in content from related files so that it can
[understand the rest of your code base](https://aider.chat/docs/repomap.html).

You can use aider without adding any files,
and it will try to figure out which files need to be edited based
on your requests.

{: .tip }
You'll get the best results if you think about which files need to be
edited. Add **just** those files to the chat. Aider will include
relevant context from the rest of your repo.

### File confirmation prompts

When aider detects that you've mentioned files in your chat messages,
it will prompt you to add them to the chat:

```
file1.txt
Add file to the chat? (Y)es/(N)o/(A)ll/(S)kip all/(W)always yes/(D)on't ask again [Yes]:
```

The available options are:

- **Y** - Yes, add this file to the chat
- **N** - No, don't add this file
- **A** - All, add this file and all remaining files mentioned in this message
- **S** - Skip all, skip this file and all remaining files mentioned in this message
- **W** - Always yes, add this file and automatically add similar files in future sessions
- **D** - Don't ask again, skip this file and automatically skip similar files in future sessions

{: .note }
Responses are case-insensitive. You can type `y`, `Y`, `yes`, `Yes`, or `YES` - they all work the same.
You can also type just the first letter or the full word.

The "Always yes" (W) and "Don't ask again" (D) options will remember your preference
for the current file and automatically apply it in future sessions, so you won't be
prompted again for that specific file.

## LLMs

{% include works-best.md %}

```
# o3-mini
$ aider --model o3-mini --api-key openai=<key>

# Claude 3.7 Sonnet
$ aider --model sonnet --api-key anthropic=<key>
```

Or you can run `aider --model XXX` to launch aider with
another model.
During your chat you can switch models with the in-chat
`/model` command.

## Making changes

Ask aider to make changes to your code.
It will show you some diffs of the changes it is making to
complete you request.
[Aider will git commit all of its changes](/docs/git.html),
so they are easy to track and undo.

You can always use the `/undo` command to undo AI changes that you don't
like.
