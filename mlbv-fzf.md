# Using mlbv-fzf

If you have [fzf](https://github.com/junegunn/fzf) installed you can run the mlbv-fzf wrapper, which provides a decent text-based UI for game selection.

Here's a quick demo

[![asciicast](https://asciinema.org/a/GxnHtsxuwYvy65LMriPP8WCUx.svg)](https://asciinema.org/a/GxnHtsxuwYvy65LMriPP8WCUx?autoplay=1)


This is mainly a UI aimed at launching games. You can pass in some arguments that make sense (date-based/feed/resolution). Some aren't supported. Also, you have to be using the simple game list (not --linescore). 

Use the --cmd option if you want it to just dump the mlbv command to stdout (for further processing).
