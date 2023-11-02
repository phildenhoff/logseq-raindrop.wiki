You can choose what info to display on your Single-Page Import page by customizing your Bookmark Template using [mustache](https://mustache.github.io/mustache.5.html). 

This is the default template:

```mustache
[{{{title}}}]({{{url}}})
title:: {{{title}}}
url:: {{{url}}}
Tags:: {{{tags}}}
date-saved:: [[{{{dateCreated}}}]]
```

When using the [catppuccin Logseq theme](https://github.com/catppuccin/logseq), that template looks like this:
<img width="783" alt="Screenshot 2023-11-02 at 11 00 00" src="https://github.com/phildenhoff/logseq-raindrop/assets/17505728/45654e79-deaf-48e2-82e0-d8f6f2d0567d">.

You can add additional values by adding other variables, either as properties using `key:: value` or as regular text.

## Available variables:

- `title`: user-assigned title for the bookmark
- `url`: the original url of your bookmark
- `note`: user-assigned note for the bookmark. Note: this is not the description
- `tags`: any tags you have added in Raindrop. Comma separated list
- `dateCreated`: when you first saved this bookmark. Formatted using your preferred date format.
- `dateUpdated`: when you most recently made changes to this bookmark. Formatted using your preferred date format.
- `editBookmarkUrl`: a link to Raindrop allowing you to edit the title, note, description, tags, and URL of this bookmark.
- `previewBookmarkUrl`: a link to Raindrop allowing you to preview the bookmark within the Raindrop app.
- `permanentCacheUrl`: Pro users only. A link to a permanent cached version of your bookmark, in case it's taken down or deleted.

