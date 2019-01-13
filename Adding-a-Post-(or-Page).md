## Create the File
Content such as posts and pages are stored in the folders `_posts` and `_pages` respectively. To create a new post, make a new file in the `_posts` folder using the following naming syntax:

`
{YEAR}-{MONTH}-{DAY}-{TITLE}.md
`

Thus a post titled *Green Energy* published on April 3, 1986 would be named:

`
1968-04-03-Green-Energy.md
`

**Note:** The actual title specified in the file itself can differ from what the file is named.

## File Contents
Within your new file you need to add *front matter* that tells Jekyll how to process it. This front matter contains info such as the page style, splash images, tags describing the post content, and author details. Certain details which aren't provide will use the site defaults. Here is an example front matter which includes a head image and some tags:

```markdown
---
title: "Layout: Header Image and Text Readability"
header:
  image: /assets/images/unsplash-image-4.jpg
  caption: "Photo credit: [**Unsplash**](https://unsplash.com)"
tags: 
  - sample post
  - readability
  - test
---
```
