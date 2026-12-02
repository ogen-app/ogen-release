# Faster post images, search across your posts, Ogen in Ukrainian

## Overview

Ogen 6 makes post images load faster, adds search to your posts and calendar, and brings Ogen to Ukrainian-speaking beta testers. New posts also start in Auto, with every control ready to use.

## Faster post images

The calendar, post cards and editor now show a lighter copy of each image, sized for the screen. Before, they downloaded the full original every time, often several megabytes for a picture a few hundred pixels wide.

Images you have already seen now load from your browser's cache, so moving back and forth between calendar weeks no longer downloads them again. Photos in HEIC, AVIF, TIFF and BMP now show a cover on your cards too.

Nothing changes when you publish: your social platforms still receive the full-quality original.

## Search your posts

The posts lists and the calendar now have a search box. Type a few words and Ogen finds every post that contains them, in the title, the text or any part of a thread. Partial words work too, so "pric" finds "pricing".

Search works together with your other filters, such as status, platform, post type and dates. It is also saved in the page address, so you can share a filtered view with your team.

The assistant can search for you. Ask "show me the posts about pricing" and it fills in the search box. When you then ask it to select everything that matches, it selects exactly the posts you see.

## New posts start in Auto

Every new post now starts as Auto, the most flexible post type, on every platform. Auto shows every control the platform supports, including adding images, so you can start writing without switching types first.

Want a narrower format, like a text-only or image post? Choose it when you need it.

## Ogen in Ukrainian

Ogen now speaks Ukrainian. The translation is available to our beta testers first.

## Fixes and Improvements

- Asking the assistant about one week now gets an answer about that week, plus one line on what's left across the rest of the campaign
- Summary and Ideas for a new Markdown asset wait until it has content, and no longer fail
- Pasting formatted text into a post works again
- A published post in the posts list shows when it went out, instead of "Not scheduled"
- Feed previews keep each image's own shape, cropped only where the network crops it
- Selected items show as one line in the list header instead of a floating bar
- Long values in Post Overview are shortened instead of scrolling the tab, and View post has its own line
- A locked platform tile says how to unlock it, and campaign settings link to your workspace settings
- A campaign's stopped series can be added back
- During setup, a document that couldn't be read is uploaded again, and retrying keeps its card
- A consistent text size scale and button style across the app

<!--
Left out of this post, from the Release Ogen 6 notes (PR #16):
Harbor Lifecycle tab (CON-437) and canvas-size editor (CON-355): Harbor is internal.
Greptile code review (CON-530), make test-remote, dependency bumps, Dependabot cadence: tooling.
Polar billing plans (CON-531, CON-532): groundwork, nothing visible yet.
Deleted-asset job retries (CON-546), signed-in hint cookie: not visible to users.
Builds table.
-->
