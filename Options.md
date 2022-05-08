# General

### Fix header
Fixes the top banner so that it only appears when you scroll to the top of the page. Normally, it appears if you scroll up even a little, and is generally quite useless.

### Use old styling
Makes the blog look more like the old blog, [Slate Star Codex](https://web.archive.org/web/20200601140029/https://slatestarcodex.com/). Keeps the post and comment styles, as well as the date formats and new post indicators.

### Hide subscriber only posts
Hide posts that are only available to subscribers. This works both on the main page and for articles underneath posts.

### Popup dark mode
Makes the settings popup dark mode. This does not effect the rest of the page as that level of styling is best left to the professionals. You might check out an extension like [Dark Reader](https://darkreader.org/) for that.

# Comments

### Remove comments
Hides the comments section entirely. This can be useful for reducing page load lag somewhat.

### Show hearts
Re-add the hearts to comments. Only people who have this extension or [EdwardScizorhands'](https://github.com/EdwardScizorhands/ACX-simple) will be able to see hearts also, so they won't be as active as they were before. However, with enough users, there may still be some activity and use.

### Show full comment date
Shows the full date and time that a comment was posted, instead of a relative time or just the day. By default, it will use 12 hour time. However, this will not work properly if the "Load new pages dynamically" option is checked.

### Use 24 hour time
If showing the full comment date, the time will be shown using the 24 hour time format.

### Highlight new comments
Highlights comments that haven't been seen yet. Comments are considered seen if they have been loaded on the page, even if you haven't scrolled to them yet. Comments that haven't been loaded, such as ones hidden behind a "Load more" button, are not counted as seen, and will show up as new the first time they are loaded.

### New comment time range
Provides a way for comments to be shown as new if they were posted within a certain time. For example, if the time is set to 3 days, then any comments posted in the last 3 days will show as new, even if they have already been seen. The available units are days, hours, and minutes, and the number can be set to any positive integer, or 0 to disable the feature.

### Apply comment styling
Applies basic Markdown styling to the contents of comments. Currently the supported features are
- italics, denoted by surrounding a word or phrase with asterisks or underscores
    - \*italic\* or \*italic phrase\*
    - \_italic\_ or \_italic phrase\_
    - this will not work: not\*italic\* or 3 * 4 * 5 or \_var\_name
- blockquotes, for lines starting with one or more ">"
    - \> quoted text
    - \> \> double quoted text
- Markdown style text links, of the form \[text](link)
    - A link to \[the extension](https://github.com/Pycea/ACX-tweaks)

### Add parent links
Adds links to the bottom of each comment with a link that takes you to the parent comment. Top level comments have a link to take you to the top of the comment page instead.

### Hide profile badges
Hides the blue circles next to some commenter's pictures.

### Load all comments
Loads all the comments for a post when the page is first loaded by repeatedly expanding and "Load more" buttons. On pages with a large number of comments, this might cause some slowdown, but is generally manageable.

### Hide new comment button
Hides the buttons that come up if new comments are posted while you're reading.

### Hide user comments
Hides comments by the listed users, and all child comments of their comment. Usernames can be given in a comma separated list.

# Keyboard shortcuts

### Allow keyboard shortcuts
Allows various navigation between comments with keyboard shortcuts, which can be either a single key or key combo with shift, control, option, and meta.

### Smooth scroll
When moving between comments, smoothly scrolls to the end location. If disabled, it will jump directly to the comment instead.

### Jump to previous comment
Jumps to the previous comment on the screen. If the top of the screen is currently in the middle of a comment, goes to the top of that comment. If the top of a comment is already at the top of the screen, goes to the comment before that one. If above all the comments, wraps around to the bottom.

### Jump to next comment
Jumps to the next comment on the screen. If the top of the screen is currently in the middle of a comment, goes to the next comment. If the top of a comment is already at the top of the screen, also goes to the comment before that one. If below all the comments, wraps around to the top.

### Jump to previous unread
Same behavior as jumping to the previous comment, but only jumps to unread comments. On wrap around, jumps to the last unread comment. Does nothing if there are no unread comments.

### Jump to next unread
Same behavior as jumping to the next comment, but only jumps to unread comments. On wrap around, jumps to the first unread comment. Does nothing if there are no unread comments.

### Jump to parent comment
If the top of the screen is in the middle of a comment, jumps to the top of that comment. If already at the top of a comment, jumps to the top of the parent comment. Does nothing if at a top level comment.

# Advanced

See the [Customization](https://github.com/Pycea/ACX-tweaks/wiki/Customization) page for examples.

### Custom CSS
Applies the given custom CSS to the page.

### Custom onStart JS
Runs the custom JS when the extension is first loaded. If "Load new pages dynamically" is turned on, this runs only once when you first navigate to ACX, but not when you click on a different post.

### Custom onPageChange JS
Run the custom JS when a new page is navigated to. This runs at the same time as onLoad, unless "Load new pages dynamically" is turn on in which case it also runs each time you navigate to a new post.

### Custom onLoad JS
Run the custom JS when the DOM is loaded. If "Load new pages dynamically" is turned on, this runs at some point after onPageChange, even though the DOM is technically only loaded once.

### Debug
Prints out debugging info the the console if the debug handle matches the string in the field. You can specify multiple handles separated by commas, and glob notation is supported, e.g. `option*,mutationType` matches any debug handle starting with `option` as well as the handle `mutationType`.

Debug handles:
```
option*
    optionInitial: initial option values
    optionGet: receive option change
    optionSet: setting option value
processComment: each comment processed
mutation*
    mutationType: known types of mutation
    mutationOther: other mutations
keyPress*
    keyPress: each key press
    keyPressBinary: binary search internals
updateCheck: related to update checks
pageLoadFsm: related to page loading events
func*
    func_<func_name>: function calls that are called a lot and probably not too useful
    funcs_<func_name>: other function calls
```

# If you're having issues

### Load new pages dynamically
By default, Substack doesn't go to links like a normal website, it just switches out the content underneath you and fakes a URL change. For technical reasons, the extension forces a page load whenever you click a link. This may take a little longer to load, although the difference usually isn't too noticeable. If you want to reduce load times, you can enable this option, but the comments may be out of order (due to a Substack issue), and things may occasionally break.

### Reset all data
Deletes all local data the extension has and reset the options to defaults. Use this if something breaks and refreshing doesn't fix it. Note that this will delete data about which comments have been seen.