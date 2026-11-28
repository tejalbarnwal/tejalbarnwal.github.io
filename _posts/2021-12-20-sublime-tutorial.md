---
title: Sublime and Tmux Shortcuts
category: engineering
image: /imgs/thumbs/sublime-tmux-shortcuts.svg
tags: [Software Development]
style: fill
color: dark
description: Everyday key shortcuts that I use
---

## Sublime Text

<div class="ktable" markdown="1">

| Shortcut | What it does |
|:--|:--|
| <kbd>Ctrl</kbd> + right-click | add another cursor (multiple cursors) |
| <kbd>Ctrl</kbd> + <kbd>D</kbd> | select the next occurrence of the word you selected |
| select one thing, hold <kbd>Ctrl</kbd>, select another | now you can copy and paste several selections at once |
| <kbd>Ctrl</kbd> + <kbd>P</kbd> | Go to Anything: preview the files you visited earlier |
| <kbd>Ctrl</kbd> + <kbd>P</kbd>, then type <kbd>:</kbd> | jump to a line number |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> | Command Palette, e.g. to set the syntax of the file |
| <kbd>F3</kbd> | find next |
| <kbd>Shift</kbd> + <kbd>F3</kbd> | find previous |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> | find in files |

</div>

More short notes:

* [Sublime Text split screen](https://w3codemasters.in/sublime-text-split-screen/)
* [Sublime Text 3 tips, tricks and shortcuts](https://generalassemb.ly/blog/sublime-text-3-tips-tricks-shortcuts/#:~:text=If%20you%20want%20to%20split,new%20group%20inside%20a%20pane.)

## Tmux (based on my `~/.tmux.conf`)

The prefix I use is <kbd>Ctrl</kbd> + <kbd>A</kbd> (`C-a`). "Prefix, then <kbd>c</kbd>" means: press <kbd>Ctrl</kbd> + <kbd>A</kbd>, let go, then press <kbd>c</kbd>.

### Sessions

<div class="ktable" markdown="1">

| Command | What it does |
|:--|:--|
| `tmux new -s myname` | start a new session named *myname* |
| `tmux a -t myname` | attach to the session named *myname* |
| `tmux ls` | list sessions |
| `tmux kill-session -t myname` | kill a session |

</div>

### Windows (prefix, then…)

<div class="ktable" markdown="1">

| Key | What it does |
|:--|:--|
| <kbd>c</kbd> | create a window |
| <kbd>w</kbd> | list windows |
| <kbd>n</kbd> | next window |
| <kbd>p</kbd> | previous window |
| <kbd>f</kbd> | find a window |
| <kbd>,</kbd> | rename the window |
| <kbd>&amp;</kbd> | kill the window |

</div>

### Panes

<div class="ktable" markdown="1">

| Key | What it does |
|:--|:--|
| prefix, then <kbd>&#124;</kbd> | vertical split |
| prefix, then <kbd>_</kbd> | horizontal split |
| <kbd>Alt</kbd> + arrow keys | switch between panes |

</div>

<div class="kbox" markdown="1">
<p class="kbox-title" markdown="span">Tip</p>
In case you face an incompatibility between the agnoster theme and tmux, use `tmux -u` to start tmux.
</div>

### Resources

* [tmux shortcuts & cheatsheet](https://gist.github.com/MohamedAlaa/2961058) (GitHub gist)
* [Tmux cheat sheet & quick reference](https://tmuxcheatsheet.com/)
* [A guide to customizing your tmux.conf](https://www.hamvocke.com/blog/a-guide-to-customizing-your-tmux-conf/) (Ham Vocke)
* [Oh my tmux! `.tmux.conf`](https://github.com/gpakosz/.tmux/blob/master/.tmux.conf) (gpakosz on GitHub)
