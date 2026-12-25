---
title:  "You don't have to learn Emacs"
description: Instead of learning Emacs you can configure it to work just like your muscle memory.
date:   2026-12-24 10:00:00 +0200
categories: emacs
tags: emacs
---
Most people that want to use Emacs start by learning it's keybindings. Emacs keybindings predate [IBM's Common User Access (CUA)](https://en.wikipedia.org/wiki/IBM_Common_User_Access) and for a beginner seem rather alien. Instead of learning Emacs's default keybindings an alternative is to configure it with the keybindings you already have in your muscle memory. People have been [doing it](https://old.reddit.com/r/emacs/comments/lly7po/do_you_use_emacs_lisp_as_a_general_purpose/gnvzisy/) since at least the 90's. You will find there are a surprisingly small number of bindigs that need to be configured. Generally I want bindings similar to those in [VSCodium](https://vscodium.com/).

My config is based on [Doom Emacs](https://doomemacs.org/) as a starter configuration, but I'm not using it with [Evil](https://evil.readthedocs.io/en/latest/overview.html) nor with default Emacs keybindings, but with my own very custom ones that expand on [CUA mode](https://www.gnu.org/software/emacs/manual/html_node/emacs/CUA-Bindings.html), based on a variety of editors I used before like [Notepad++](https://notepad-plus-plus.org/), [NetBeans](https://netbeans.apache.org), [VSCodium](https://vscodium.com) and others.

Here are just enough [Doom Emacs keybindings](https://gist.github.com/hlissner/7c28034ebd8cf91a22ef9a6318dca1bd) to make it familiar to a VSCode refugee. Put these in a `~/.config/doom/+bindings.el` file and `(load! "+bindings")` it at the bottom of your doom's `~/.config/doom/config.el`.

## CUA mode

Start by enabling CUA mode. In CUA mode C-\<return\> is used for rectangle selection, but I want it for other purposes, so I move it onto `C-x r`. Also by default Emacs, unlike most other editors, deselects the region after a copy, so we configure that as well.

```elisp
(setopt cua-rectangle-mark-key (kbd "C-x r")) ; free C-<return> for other purposeses
(cua-mode +1)
(setopt cua-keep-region-after-copy t)
```

Now we can copy, cut and paste with `C-c`, `C-x` and `C-v` respectively.

## Bindings

### Escape

In Emacs, by default, the `Escape` key is used as an [alternative to Meta](https://emacsredux.com/blog/2025/03/03/the-role-of-the-escape-key-in-emacs/) (`Alt`), for old keyboards that don't have it, but all moderrn keyboards have a `Meta` key. I want it to have the role of [C-g](https://www.gnu.org/software/emacs/manual/html_node/emacs/Quitting.html), so we'll map it as follows:

```elisp
(map! [escape] 'doom/escape)
```

### Tabs

I am very used to managing web browser tabs using Ctrl + page up/down, so we will add the following to our config to do the same in Emacs:

```elisp
;; Tabs and buffers
(if (modulep! :ui tabs)
    (map! "C-<prior>" 'centaur-tabs-backward
          "C-<next>" 'centaur-tabs-forward
          "C-S-<prior>" 'centaur-tabs-move-current-tab-to-left
          "C-S-<next>" 'centaur-tabs-move-current-tab-to-right)
  (map! "C-<prior>" 'previous-buffer
        "C-<next>" 'next-buffer))
```

### Centering

In Emacs, [`C-l` recenters](https://www.gnu.org/software/emacs/manual/html_node/emacs/Recentering.html) the [buffer](https://www.gnu.org/software/emacs/manual/html_node/emacs/Buffers.html) on the line containing [the point](https://www.gnu.org/software/emacs/manual/html_node/emacs/Point.html), but I'm used to do my own centering using Ctrl + up/down, so let's configure that:

```elisp
(defun clyfe/scroll-down-in-place (n)
  "Scroll down keeping the point in place."
  (interactive "p")
  (save-excursion
    (scroll-up n)))

(defun clyfe/scroll-up-in-place (n)
  "Scroll up keeping the point in place."
  (interactive "p")
  (save-excursion
    (scroll-down n)))

(map! "C-<up>" 'clyfe/scroll-up-in-place
      "C-<down>" 'clyfe/scroll-down-in-place)
```

### Movement

For movement in the buffer instead of Emacs's historic `C-n`, `C-p` etc I use the arrow keys. For semantic movement (say, by word) I use Ctrl + arrow keys.

Emacs has dedicated commands for moving to the: 

* begginning of the line: `C-a`
* indent: `M-m`
* end of line: `C-e`
* last non comment: `mwim-end-of-code-or-line` via [mwim](https://github.com/alezost/mwim.el)

But, I am used to do these movements by toggling home/end, like in most other editors, so let's bind the Doom builtins:

```elisp
(map! "<home>" 'doom/backward-to-bol-or-indent
      "<end>" 'doom/forward-to-last-non-comment-or-eol)
```

### Selection

I do selection holding `Shift` while doing a movement command (we call this Shift selection), instead of [setting the mark](https://www.gnu.org/software/emacs/manual/html_node/emacs/Setting-Mark.html).

`C-a` selects the whole buffer in most CUA editors, so let's bind:

```elisp
(map! "C-a" 'mark-whole-buffer)
```

### Autocomplete

Emacs completes a word historically in a number of ways by `M-/` (`dabbrev-expand`) or `C-M-i` (`complete-symbol`), while `Ctrl + space` starts a [selection process](https://www.gnu.org/software/emacs/manual/html_node/emacs/Setting-Mark.html). Because I do selection via CUA's Shift + movement, and because in most other editors Ctrl + space triggers autocomplete, I have the following binding:

```elisp
(map! "C-SPC" 'completion-at-point)
```

### Undo/Redo

Emacs [has it's own undo/redo system](https://www.gnu.org/software/emacs/manual/html_node/emacs/Undo.html) that while powerful, works rather [differently](https://stackoverflow.com/questions/3527142/how-do-you-redo-changes-after-undo-with-emacs) than what I'm used to, and is bound to `C-_`. I want a normal undo back, so I use the following bindings:

```elisp
(map! "C-z" 'undo-fu-only-undo
      "C-S-z" 'undo-fu-only-redo)
```

### File management

By default in Emacs to open a file one types `C-x C-f`, and to save it `C-x C-s`. Let's define more common keybindings, inspired by [VSCodium](https://vscodium.com/):

```elisp
(map! "C-p" 'projectile-find-file
      "C-S-p" 'execute-extended-command
      "C-o" 'find-file
      "C-s" 'save-buffer
      "C-w" 'kill-current-buffer
      "C-r" 'projectile-switch-project)

(when (modulep! :ui tabs)
  (map! "C-n" 'centaur-tabs--create-new-empty-buffer))
```

#### Reopen closed file

I sometimes close a buffer with `C-w` but then I change my mind and want to reopen it with `C-S-t` (Ctrl + Shift + t). For that I have the following:

```elisp
;; https://emacs.stackexchange.com/questions/3330/how-to-reopen-just-killed-buffer-like-c-s-t-in-firefox-browser
(defvar clyfe/killed-file-list nil
  "List of recently killed files.")

(defun clyfe/add-file-to-killed-file-list ()
  "If buffer is associated with a file name, add that file to the
`killed-file-list' when killing the buffer."
  (when buffer-file-name
    (push buffer-file-name clyfe/killed-file-list)))

(defun clfye/reopen-killed-file ()
  "Reopen the most recently killed file, if one exists."
  (interactive)
  (when clyfe/killed-file-list
    (find-file (pop clyfe/killed-file-list))))

(add-hook 'kill-buffer-hook #'clyfe/add-file-to-killed-file-list)

(map! "C-S-t" 'clyfe/reopen-killed-file)
```

### Find

Since I use the Ctrl + arrow keys for semantic movement, I repourpouse `C-f` to search the buffer and `C-S-f` to search the project.

```elisp
(map! "C-f" '+default/search-buffer
      "C-S-f" '+default/search-project)
```

### Replace

Similarly `C-h` is used for find and replace in current buffer and `C-S-h` is used for find and replace in current project. Note that `C-h` is an important key prefix in Emacs, to bring up varius help items like `C-h k` (`helpful-key`). I use `F1` instead like `F1 k`.

```elisp
(map! "C-h" 'anzu-query-replace
      "C-S-h" 'projectile-replace)
```

### Comment

In Emacs by default, to comment a region, you have to select it and press `M-;`. I want commenting to work like in [Eclipse](https://eclipseide.org) so I have the following:

```elisp
(when (modulep! :emacs undo)
  (map! :after undo-fu
        :map undo-fu-mode-map
        ;; Free C-/ for commenting
        "C-/" nil))

;; https://www.emacswiki.org/emacs/CommentingCode
(defun clyfe/comment-dwim ()
  "Like `comment-dwim' but comments lines at beginning."
  (interactive)
  (let ((start (line-beginning-position))
        (end (line-end-position)))
    (when (or (not transient-mark-mode) (region-active-p))
      (setq start (save-excursion
                    (goto-char (region-beginning))
                    (beginning-of-line)
                    (point))
            end (save-excursion
                  (goto-char (region-end))
                  (end-of-line)
                  (point))))
    (comment-or-uncomment-region start end)))

(map! "C-/" 'clyfe/comment-dwim)
```

### Duplicate

I want `C-d` to duplicate the current line or the selection if any (like in [Notepad++](https://notepad-plus-plus.org/)), so I have the following:

```elisp
(defun clyfe/duplicate-thing (n)
  "Like `duplicate-thing' but maintains the cursor column."
  (interactive "P")
  (let ((col (current-column)))
    (duplicate-thing n)
    (forward-line -1)
    (goto-char (+ (point) col))
    (deactivate-mark)))

(map! "C-d" 'clyfe/duplicate-thing)
```

### Font size

I want to control the font size with bindings just like in a web browser. For that I have:

```elisp
(map! "C-=" 'doom/increase-font-size
      "C--" 'doom/decrease-font-size)
```

### Horizontal scroll

I want two fingers on the touchpad scrolling left or right to scroll the buffer under the mouse position left or right:

```elisp
(defun clyfe/scroll-right()
  (interactive)
  (save-selected-window
    (select-window (window-at (cadr (mouse-position))
                              (cddr (mouse-position))
                              (car (mouse-position))))
    (scroll-right 1)))

(defun clyfe/scroll-left()
  (interactive)
  (save-selected-window
    (select-window (window-at (cadr (mouse-position))
                              (cddr (mouse-position))
                              (car (mouse-position))))
    (scroll-left 1)))

(map! "<wheel-left>" 'clyfe/scroll-right
      "<wheel-right>" 'clyfe/scroll-left)
```


### Treemacs

I want to interact with Treemacs like in [VSCodium](https://vscodium.com/).

```elisp
(defun clyfe/treemacs-open-or-go-to-it ()
  "Open Treemacs and/or go to it."
  (interactive)
  (pcase (treemacs-current-visibility)
    (`visible (treemacs-select-window))
    (_ (+treemacs/toggle))))

(when (modulep! :ui treemacs)
  (map! "C-b" '+treemacs/toggle
        "C-S-e" 'clyfe/treemacs-open-or-go-to-it))
```

### Eglot

I want to rename the symbol under cursor with `F2` and format the buffer with `M-F`:

```elisp
(when (modulep! :tools lsp +eglot)
  (map! "<f2>" 'eglot-rename
        "M-F" 'eglot-format-buffer))
```

### More

```elisp
(map! "C-g" 'goto-line
      "C-\\" 'split-window-horizontally
      "C-," 'customize)
```

You generally get the picture. Start with [my config](https://github.com/clyfe/dot-doom2) and every time your eyes twitch change it a bit to fit your muscle memory. That, or learn the default Emacs keybindings. For me, wether I'm in Emacs, a browser, or whatever IDE, I want my keybindings to be similar, and I want them based on whatever muscle memory I already got.

Is your default editor as configurable as Emacs?

