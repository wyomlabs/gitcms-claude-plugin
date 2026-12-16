---
name: gitcms-media
description: "Use when someone wants to find, preview, add or replace images or other files on a GitCMS site, such as choosing a cover image for a post, adding a screenshot to an entry, uploading a new file, or fixing an image that doesn't show."
---

# Work with media in GitCMS

Call `open_site` first unless the site's guide is already in this conversation. Its Media section lists the site's media libraries and how entries refer to their files.

## Find and look at files

- List images: `gitcms media list <site or task folder>`. A task folder lists that draft's files. Narrow it with `--library <key>` or `--prefix <folder>`.
- See an image: open its path under the site's `media/` folder with `read`. Look at it before describing it or writing alt text.
- Get a preview URL: `gitcms media url <site path> <reference>`, where the reference is what an entry contains. Use that URL to show the image to the person, not inside an entry.

## Add a file

You can't upload images or other binary files. `gitcms media upload` only prints a link where a person uploads one.

1. On a review site, use the content task's folder so the file lands in its draft. Start a task with `gitcms task new` if there isn't one.
2. Run `gitcms media upload <site or task folder>` in the `gitcms` tool, with `--library <key>` or `--folder <path>` when needed.
3. Give the person the link, say which file to upload, and wait until they say it's done. Never say you uploaded it yourself.
4. Run `gitcms media list <site or task folder>` again to confirm the file is there and get its reference.

Text files such as `.svg` are the exception: `write` can save them under `media/`, inside the task's folder on a review site. The result gives the reference to use. On a direct site, a file saved to a library in the repository goes live at once.

## Use it in an entry

1. Write the reference exactly as GitCMS gave it. Don't write a `/sites/…` path, a preview URL or a guessed path.
2. Put it in the field the collection's `.schema.json` names for images, or in the body, with useful alt text.
3. Run `gitcms check <entry path>` and fix any image problem it reports.

If a command is refused, pass on the reason it gives. For options, run `gitcms media --help`.
