You can use the [Stylebot](https://chrome.google.com/webstore/detail/stylebot/oiaejidbmkiecgbjeifoejpgmdaleoha/related?hl=en-US) extension to add additional CSS customization.

# Margin width
You can change the margin width for the post and comments with:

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

Replace with 1000px with whatever width you want. If you're using the old styling setting, you'll have to set post width to 50px more than the comment width if you want them to match visually:

```
/* Width of the post */
.single-post-container > .container {
    width: 1050px;
}
```

# New comment formatting
New comments are given the `.new-comment` class, so you can use that to format them however you like. To change the background, you can do something like

```
.new-comment .comment-content {
    background: #e67e2240;
}
```

In the case of background, if you're using the old styling setting, you'll need to change it to

```
.new-comment .comment-content td:nth-child(2) {
    background: #e67e2240;
}
```

Check out [Flat UI](https://flatuicolors.com/) for color ideas.

See the structure of comments on the site for more options.

# Custom string for new posts
To change the text that marks new posts (default "~new~"), add

```
/* hide the default text */
.new-tag-text {
    display: none;
}

/* new text */
.new-tag-css:after {
    content: "<text>";
    color: red;
}
```

You can apply any styling you want to `.new-tag-css:after`, including size, background color, and opacity.

Unfortunately, any text you add may not be searchable depending on your browser.
