# Environmental Policy Lab website

This repo is the Environmental Policy Lab website at **https://epl.milliechapman.info**.

Lab members are welcome to update their own page, add news, or fix anything that looks off. Every change goes through a **pull request**, and Millie reviews and merges it. You can't push to `main` directly. Your change goes live a minute or two after it's merged.

## The short version

Most changes mean editing one small text file on GitHub:

| To… | Edit |
| --- | --- |
| Update your profile | `_members/<first-last>.md` |
| Add a new lab member | Add a new file in `_members/` and a photo in `assets/img/members/` |
| Add a news item | `_data/news.yml` |

You don't need to write any HTML. The site's layout, header and People section are generated from these files.

## How to make a change (in the browser)

1. Open the file on GitHub and click the pencil icon (**Edit this file**).
2. Make your edits. The **Preview** tab shows roughly how text will look.
3. Click **Commit changes…**, choose **Create a new branch for this commit and start a pull request**, and click **Propose changes**.
4. Click **Create pull request**. Millie gets a notification to review it.

To add a photo: go to `assets/img/members/`, click **Add file → Upload files**, and again choose to create a new branch and pull request. You can add the photo and your profile file in the same pull request.

If you don't have write access, GitHub will offer to **fork** the repo when you click the pencil. Accept, and the steps are the same.

## Your profile file

Each member has one file in `_members/`, for example `_members/lydia-dai.md`:

```markdown
---
name: Lydia Dai
role: Research Assistant
photo: lydia-dai.jpg
order: 5
website: https://example.com   # optional
---
Your bio goes here, in plain text. Leave a blank line between paragraphs.
Links look like [this](https://example.com) and *italics* like this.
```

- **name** and **role** appear on your page and on your card in the People section.
- **photo** is the file name of your photo in `assets/img/members/`.
- **order** sets where your card appears in the People section. Lower numbers come first.
- **website** is optional. Add a personal website or remove the line.
- **Bio:** everything below the second `---`. If it's empty, your page says "More information coming soon!"

Keep the `---` lines and the `field: value` format exactly as they are.

## Adding a new member

1. **Photo:** upload a roughly square photo to `assets/img/members/`, named `first-last.jpg`. Please keep it under about 500 KB.
2. **Profile:** copy an existing profile in `_members/` to `_members/first-last.md` and fill it in. Use the next free `order` number.

That's it. The page at `/members/first-last.html` and the card on the home page are created automatically.

## Adding news

Add an entry at the top of `_data/news.yml` (newest first):

```yaml
- date: March 2027
  text: Short news text, with a [link](https://example.com) if useful.
```

## Other files

| File / folder | What it is |
| --- | --- |
| `index.html` | Home page text: research themes, reading group, Want to join |
| `reading-group.html` | Reading group page |
| `_layouts/` | Shared page templates: header, footer, member page |
| `assets/css/style.css` | Styles for the whole site |
| `CNAME` | The site's web address. Please don't change it. |

Changes to these are welcome too, but say in the pull request what you changed and why.

## Previewing the whole site on your computer (optional)

This isn't needed for profile or news edits. GitHub builds the site with Jekyll. If you have Ruby installed:

```bash
gem install jekyll kramdown-parser-gfm webrick
jekyll serve
```

Then go to http://localhost:4000.

## Pull request checklist

- [ ] The description says what changed.
- [ ] Photos are in `assets/img/members/` and are a reasonable size.
- [ ] No personal contact details you don't want public. This repo and the site are public.

Questions? Ask Millie.
