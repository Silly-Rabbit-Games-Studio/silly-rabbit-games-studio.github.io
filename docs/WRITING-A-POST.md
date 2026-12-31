# How to add a new blog post (in the GitHub website)

You don't need to install anything. Everything below happens on github.com, in the repository **Silly-Rabbit-Games-Studio/silly-rabbit-games-studio.github.io**.

## 1. Upload the picture (optional)

1. Open the folder `assets/images`.
2. Click **Add file → Upload files** and drag your picture in.
   - Give it a short name with dashes and no spaces, for example `harbor-sunset.jpg`.
   - Keep it under about 500 KB. A screenshot saved as JPG at 1600 pixels wide is perfect.
3. Click **Commit changes**.

## 2. Make the post file

1. Open the folder `_drafts` and click `TEMPLATE.md`.
2. Click the copy button (**Copy raw file**) at the top right of the file.
3. Go back to the repository, open the folder `_posts`, and click **Add file → Create new file**.
4. Name the file with the date and a short title, in this exact pattern:

   `2027-01-15-harbor-sunset-update.md`

   The date comes first (year-month-day), then words with dashes. The words become the post's web address: `/blog/harbor-sunset-update/`.
5. Paste the template into the big box.

## 3. Fill in the top part

The part between the two `---` lines tells the site about the post:

```
---
layout: post
title: "Harbor Sunset Update"
date: 2027-01-15 12:00:00
excerpt: "We gave the harbor its first proper sunset. Here is how it looks."
image: /assets/images/harbor-sunset.jpg
image_alt: "The harbor at sunset in Kingdoms of Veloria"
---
```

- **title**: the post title. Keep the quotes.
- **date**: the same date as in the file name. The time can stay 12:00:00.
- **excerpt**: one or two sentences for the blog list, the home page and link previews.
- **image**: the picture from step 1. Delete the `image` and `image_alt` lines if the post has no picture.
- **image_alt**: a short description of the picture for people who can't see it.

## 4. Write the post

Below the second `---`, write normally. A few handy bits:

| You type | You get |
|---|---|
| An empty line between paragraphs | A new paragraph |
| `## Heading` | A heading |
| `**bold**` | **bold** |
| `[Discord](https://discord.gg/DfPQ6n4bhh)` | A link |
| `- item` at the start of lines | A bullet list |
| `![What it shows](/assets/images/harbor-sunset.jpg)` | A picture in the text |

Use the **Preview** tab to check it.

## 5. Publish

Click **Commit changes**, then **Commit changes** again. After a minute or two the post is live on the site, on the home page and in the blog list. You can watch progress under the repository's **Actions** tab (a green tick means it's done).

## Fixing or removing a post

- To fix a typo, open the post in `_posts`, click the pencil icon, edit and commit.
- To hide a post, move it back to `_drafts` (rename it to `_drafts/the-name.md`) or delete it.

## If something goes wrong

If the site doesn't update, open the **Actions** tab and click the red cross. The most common cause is a missing quote or `---` line in the top part. Compare it with `_drafts/TEMPLATE.md`.
