---
title:  "Indenting and dedenting in Emacs"
description: Where I describe the default Emacs way of indenting and dedenting a block of code, but also some novel ways.
date:   2026-12-24 13:00:00 +0200
categories: emacs
tags: emacs
---
You selected a block of code and want to indent or dedent it? The default emacs experience is to press `C-x TAB` (`indent-rigidly`). After pressing it, use the left/right arrows to move one column at a time, or Shift + left/right to jump by tab stops. If CUA mode is enabled press `C-x` twice fast then `TAB` to achieve the same thing. That's a rather long ceremony.

I want the CUA common way to indent and dedent: `TAB` indents the selection with whatever `tab-width` configured spaces, while Shift + TAB dedents respectively.

```elisp
;; https://emacs.stackexchange.com/questions/36646/what-prevents-emacs-from-indenting-and-how-can-i-force-it-to

(defun clyfe/region-line-beg ()
  (if (region-active-p)
      (save-excursion (goto-char (region-beginning)) (line-beginning-position))
    (line-beginning-position)))

(defun clyfe/region-line-end ()
  (if (region-active-p)
      (save-excursion (goto-char (region-end)) (line-end-position))
    (line-end-position)))

(defun clyfe/keyboard-indent (&optional arg)
  (interactive)
  (if (region-active-p)
      (let ((deactivate-mark nil))  ; keep region
        (indent-rigidly (clyfe/region-line-beg)
                        (clyfe/region-line-end)
                        (* (or arg 1) tab-width)))
    (indent-for-tab-command)))

(defun clyfe/keyboard-unindent (&optional arg)
  (interactive)
  (newbie-codium/keyboard-indent (* -1 (or arg 1))))

(map! :map prog-mode-map
      "<tab>" 'newbie-codium/keyboard-indent
      "<backtab>" 'newbie-codium/keyboard-unindent)
```

Sometimes other modes keymaps may redefine tab or backtab, so you may need to configure further, for example:

```elisp
(map! :map python-mode-map
      "<backtab>" 'clyfe/keyboard-unindent)
(map! :map python-ts-mode-map
      "<backtab>" 'clyfe/keyboard-unindent)
```
