Custom CSS can be added directly as an option. With the advent of manifest v3 for extensions, javascript can no longer be injected and run.

CSS is added under the "Advanced" tab in the settings popup. The field only shows one line, so it's best to edit what you want somewhere else and paste it in when you're finished.

Here are some examples of what can be done:

# CSS Changes

## Removing Substack table of contents
To remove the table of contents bar on the left side of the page, add this to the "Custom CSS" field:

```
button[aria-label="Table of Contents"] {
    display: none;
}
```

## Margin width
You can change the margin width for the post and comments. To the "Custom CSS" field, add:

```
/* Width of the post */
.single-post-container > .container {
    width: 1000px;
}

/* Width of the comments */
.comments-page > .container {
    width: 1000px;
}
```

Replace with 1000px with whatever width you want. If you're using the old styling setting, use this instead to set the width of both the post and comments.

```
/* Width of post and comments */
#main {
    width: 1500px !important;
    max-width: 1500px !important;
}
```

## New comment formatting
New comments are given the `.new-comment` class, so you can use that to format them however you like. To change the background for example, add to the "Custom CSS" field:

```
.new-comment .comment-content {
    background: #e67e2240;
}
```

In the case of background, if you're using the old styling setting, you'll need to change it to

```
.new-comment > .comment-content .comment-main {
    background: #e67e2240;
}
```

Check out [Flat UI](https://flatuicolors.com/) for color ideas.

See the structure of comments on the site for more options.

## Custom string for new posts
To change the text that marks new posts (default "\~new\~"), add to the "Custom CSS" field:

```
/* hide the default text */

.new-tag-text {
    display: none !important;
}


/* new text */

.new-tag-text {
    width: 0;
    height: 0;
    overflow: hidden;
}

.new-tag-text::after {
    position: absolute;
    top: 0;
    content: "<text>";
    color: red;
}
```

You can apply any styling you want to `.new-tag-text::after`, including size, background color, and opacity.

Unfortunately, any text you add may not be searchable depending on your browser.