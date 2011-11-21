If you don't want to install the switcher addon, you can still clear your local snippet cache in order to see the latest snippets on production:

1. Open about:home
2. Open the Web Console with Ctrl-Shift-K or Cmd-Shift-K (or through the menu via Tools -> Web Developer -> Web Console)
3. In the text line at the bottom of the console, enter `localStorage['snippets-last-update'] = 0;` and hit Enter.
4. Refresh about:home and you should see the latest snippets (the Web Console will have an entry showing that your browser downloaded the latest snippets).