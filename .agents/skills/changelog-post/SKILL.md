---
name: changelog-post
description: Turn an Ogen release's notes (the "Release Ogen N" PR body, the GitHub Release "Ogen N", or its CHANGELOG.md section) into a customer-facing changelog post for the marketing website, in the style of Railway's changelog. Use when asked to write a changelog post, release post, "what's new" post or marketing release notes for an Ogen release.
---

# Changelog post from release notes

The release notes in this repo are written for the team: Linear issues, commit hashes, service
names and a build table. A changelog post is written for Ogen's customers and goes on the
marketing website. It says what changed for them, in their words, and nothing else.

The model is [Railway's changelog](https://railway.com/changelog): a title that lists the main
features, a one-paragraph overview, one short section per feature, then a one-line-per-item
"Fixes and Improvements" list. [`references/ogen-6.md`](references/ogen-6.md) is an approved post;
match its voice and shape.

## 1. Gather the material

1. **Release notes.** Read the source the user names:
   - an open Release PR: `gh pr view <number> --json title,body`
   - a shipped release: `gh release view ogen-<N>`, or the `## Ogen N` section of `CHANGELOG.md`
2. **Issue details.** A release-notes line is a title, not an explanation. For each CON issue
   that could reach the post, read the Linear issue (description, "What happens", "Expected",
   acceptance criteria) to learn what the user sees before and after. Use the Linear tools if
   you have them; otherwise work from the titles and say so.
3. **Commits without a CON id** (under Other). Their messages describe the change. A `(#123)`
   suffix is a ui or service PR number; open it with `gh pr view` when the message is unclear.

## 2. Decide what goes in

The reader uses Ogen; they never see Harbor, the services or the repos. Keep a change only if a
customer can notice it in the app.

**Keep:** new features, visible improvements (speed, search, defaults, languages), fixed bugs a
user could hit, visible UI polish.

**Drop:**
- Harbor (`· harbor` only): the internal operator tool, whatever the feature.
- Tooling and process: code review bots, CI, `make` targets, Dependabot, dependency bumps.
- Plans and groundwork with no visible change yet (e.g. a billing provider migration plan).
- Background fixes a user can't see (job retries, logging, a cookie only the marketing site reads).
- The Builds table, service names, tag and deploy mechanics.

A release-notes category is not a verdict: a fix listed under Other can be a customer-visible fix,
and an Improvement can be internal. Judge each item by what the user sees.

When unsure, leave it out and list it in your reply so the user can add it back.

## 3. Write it

**Title** (`#`): the two or three headline changes, as a comma-separated phrase in sentence case.
No version number, no "What's new". Example: "Faster post images, search across your posts, Ogen
in Ukrainian".

**`## Overview`**: one or two sentences. "Ogen N makes…, adds…, and brings…". Name the release
here, and only here.

**One `##` section per headline feature**, three to five of them, most noticeable first:
- A heading that names the benefit ("Faster post images", "Search your posts"), not the issue
  title.
- Two or three short paragraphs: what it does now, what it was like before when that makes the
  change clear, and one concrete example ("\"pric\" finds \"pricing\"").
- Say what did *not* change when readers would worry ("your platforms still receive the
  full-quality original").
- Mention the assistant when it can use the feature.

**`## Fixes and Improvements`**: everything else that made the cut, one line each, no trailing
period. State the result, not the bug report: "Pasting formatted text into a post works again".

**Voice:**
- Second person ("your posts"), present tense, plain words, sentences under 25 words.
- Product names as the user sees them in the app (Auto, Summary and Ideas, Post Overview), not
  API fields, query parameters, file names or internal names (`text=`, `cover_url`,
  `thumbnail_s3_key`, river-service).
- No links to Linear, commits, PRs or GitHub. No issue ids, no service names.
- No emoji, no exclamation marks, no "we're excited".

**Claims:**
- Only what the notes or issues support. No "instant", "10x", dates, or promises about what
  comes next (e.g. when a beta opens to everyone) unless the source says so.
- Feature-flagged or beta-only work says who has it ("available to our beta testers").
- Pixel sizes and internal limits stay out unless the user would act on them.

## 4. Deliver

Write the post as Markdown, ready to paste into the marketing site. Unless the user names another
destination, put it in a Claude Doc if you have the Claude Docs connector, or else print it in
your reply. Do not commit it to this repo: `CHANGELOG.md` stays the team's release notes.

In your reply, list what you left out and every claim you softened or dropped, so the user can
check them. Suggest screenshots for the top one or two sections; Railway's posts carry one per
feature.
