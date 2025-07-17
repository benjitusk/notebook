---
title: Getting Started with NeoVim
tags:
    - Computer Science
    - IDE
    - Terminal
---
Hello, this was written in nvim!

# Learning Vim - A Journey

I set out to learn vim for a few reasons:

1. Performance

    I've heard and seen that when taken full advantage of, vim can offer a much more powerful and efficient editing experience.

2. Customizability
    
    The plugin world for vim (or more specifically, neovim) is diverse and popular. There are plugins for just about anything
    you'd want in a IDE, plus you can write your own plugins in lua if you need something custom. While VSCode may be on par with
    neovim in the extension market, I still feel like neovim is built to be more open and extendable than VSCode.

3. Nerd Cred
    
    I mean, come on. Seeing someone throw open vim and fly around the editor lickity-split is so coooool, I want to learn how to do it.


This whole notebook is actually just an excuse to practice vim! I'm not sure how much I'll be maintaining the notebook as I get more proficient with vim, but I'll definitely give it a shot.

## Navigating Vim
The first thing I wanted to know in vim is how to get out of vim. Turns out there's a whole bunch of ways to do this:

- Regular quitting - `:q`

    If you have unsaved changes, vim will not let you exit, otherwise, vim will close.

- Force quitting - `:q!`

    Vim will not warn you about unsaved changes and will immediately close.

- Save and quit - `:wq` or `:x`

    Vim will write your changes to disk and then close.


`:wq` seems to be a composition of `:q` (quit) and `:w` (write).

### Vim Modes
#### Normal Mode
When vim launches, you are put into normal mode. This is where the poweruser-features live. Most complex text manipulations happen here, although standard text input does not.
Any command in the format of `:<command>` is used in normal mode.

There are a **lot** of ways to navigate the document in normal mode, here are the basic movements:

- `h` `j` `k` `l` moves the cursor in the left, down, up, and right directions, respectively.

- `CTRL`+`U`/`CTRL`+`D` moves the cursor a half a page `U`p or `D`own. 
