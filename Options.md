# General

### Popup dark mode
Makes the settings popup dark mode. This does not effect the rest of the page as that level of styling is best left to the professionals. You might check out an extension like [Dark Reader](https://darkreader.org/) for that.

### Use old styling
Makes the blog look more like the old blog, [Slate Star Codex](https://slatestarcodex.com/). Keeps the post and comment styles, as well as the date formats and new post indicators.

### Fix header
Fixes the top banner so that it only appears when you scroll to the top of the page. Normally, it appears if you scroll up even a little, and is generally quite useless.

### Zen mode
Removes the like and share prompts from the post, as well as the footer listing more posts.

### Smooth scroll
Enables smooth scrolling between comments when using the parent button or keyboard navigation. If disabled, will jump directly to the comment instead.

# Comment Formatting

### Highlight new comments
Highlights comments that haven't been seen yet. Comments are considered new if they have been posted or edited since you last visited the page. Note that going to individual comment threads doesn't update the last visited time.

#### New comment time range
Provides a way for comments to be shown as new if they were posted within a certain time. For example, if the time is set to 3 days, then any comments posted in the last 3 days will show as new, even if they have already been seen. The available units are days, hours, and minutes, and the number can be set to any positive integer, or 0 to disable the feature.

### Apply comment styling
Applies basic Markdown styling to the contents of comments. Currently the supported features are
- italics, denoted by surrounding a word or phrase with asterisks or underscores
    - \*italic\* or \*italic phrase\*
    - \_italic\_ or \_italic phrase\_
    - this will not work: not\*italic\* or 3 * 4 * 5 or a\_var\_name
- blockquotes, for lines starting with one or more ">"
    - \> quoted text
    - \> \> double quoted text

### Show full comment date
Shows the full date and time that a comment was posted, instead of a relative time or just the day. By default, it will use 12 hour time.

#### Use 24 hour time
If showing the full comment date, the time will be shown using the 24 hour time format.

### Show hearts
Re-add the hearts to comments. Only people who have this extension or one that adds back heart functionality like [EdwardScizorhands'](https://github.com/EdwardScizorhands/ACX-simple) or [Astral Codex Eleven](https://github.com/maksverver/astral-codex-eleven) will be able to see hearts also, so they won't be as active as they were before. However, with enough users, there may still be some activity and use.

### Add parent links
Adds links to the bottom of each comment with a link that takes you to the parent comment. Top level comments have a link to take you to the top of the comment page instead.

# Comment Visibility

### Default comment sorting
Controls the comment sorting to be chronological or reverse chronological. Can also be set to use the value specified from the post, which seems to be chronological for most posts, and reverse chronological for open threads.

### Auto collapse depth
Automatically collapse comments nested beyond the given depth, 0 indexed. Setting the value to 0 will collapse all top level comments, setting to 3 will show three levels of comments and collapse children beyond that. Leave blank or set to a negative number to disable.

#### Apply to multiples of auto collapse depth
If this is checked, then all multiples of the auto collapse depth are also collapsed. For example, if the auto collapse depth is 3, then three levels of comments are uncollapsed. If any collapsed comments are expanded, then three more levels are shown, and so on. If the auto collapse depth is set to 0 or 1 and this is checked, then all children comments are collapsed.

### Automod behavior
Controls how comments flagged by the Substack automoderator are handled.
- Remove: remove the comment entirely
- Collapse: collapse the comment by default, and add a label showing that it has been flagged by the automod
- Flag: don't collapse by default, but show the label
- None: render the comment normally

### Hide user comments
Hides comments by the listed users, and all child comments of their comment. Usernames can be given in a comma separated list.

### Remove comments
Hides the comments section entirely. This can be useful for reducing page load lag somewhat.

# Keyboard shortcuts

### Allow keyboard shortcuts
Allows various navigation between comments with keyboard shortcuts, which can be either a single key or key combo with shift, control, option, and meta.

#### Jump to comment section
Jumps to the start of the comment section.

#### Jump to parent comment
If the top of the screen is in the middle of a comment, jumps to the top of that comment. If already at the top of a comment, jumps to the top of the parent comment. Does nothing if at a top level comment.

#### Jump to previous comment
Jumps to the previous comment on the screen. If the top of the screen is currently in the middle of a comment, goes to the top of that comment. If the top of a comment is already at the top of the screen, goes to the comment before that one. If above all the comments, wraps around to the bottom.

#### Jump to next comment
Jumps to the next comment on the screen. If the top of the screen is currently in the middle of a comment, goes to the next comment. If the top of a comment is already at the top of the screen, also goes to the comment before that one. If below all the comments, wraps around to the top.

#### Jump to previous unread
Same behavior as jumping to the previous comment, but only jumps to unread comments. On wrap around, jumps to the last unread comment. Does nothing if there are no unread comments.

#### Jump to next unread
Same behavior as jumping to the next comment, but only jumps to unread comments. On wrap around, jumps to the first unread comment. Does nothing if there are no unread comments.

# Advanced

See the [Customization](https://github.com/Pycea/ACX-tweaks/wiki/Customization) page for examples.

### Custom CSS
Applies the given custom CSS to the page.

### Debug
Prints out debugging info the the console if the debug handle matches the string in the field. You can specify multiple handles separated by commas, and glob notation is supported, e.g. `option*,pageEvent` matches any debug handle starting with `option` as well as the handle `pageEvent`.

Debug handles:
```
option*
    optionInitial: initial option values
    optionGet: receive option change
    optionSet: setting option value
processCommentOption: each comment option run
processComment: each comment processed
keyPress*
    keyPressEvent: each key press
    keyPressSearch: key press search internals
pageEvent: related to page events (onStart, onPreload, and onLoad)
commentAction*
    commentActionReply: replying to comments
    commentActionEdit: editing comments
    commentActionDelete: deleting comments
func*
    func_<func_name>: function calls that are called a lot and probably not too useful
    funcs_<func_name>: other function calls
```

# If you're having issues

### Reset all data
Deletes all local data the extension has and reset the options to defaults. Use this if something breaks and refreshing doesn't fix it. Note that this will delete data about which comments have been seen.