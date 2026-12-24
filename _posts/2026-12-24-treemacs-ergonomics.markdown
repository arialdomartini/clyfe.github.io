---
title:  "Treemacs ergonomics improvements"
description: Making Treemacs in Emacs behave a bit more like VSCodium's Explorer.
date:   2026-12-24 11:00:00 +0200
categories: emacs
tags: emacs
---
[Treemacs](https://github.com/Alexander-Miller/treemacs), a tree layout file explorer for Emacs, is probably the best of it's kind. After using the [Explorer](https://code.visualstudio.com/docs/editing/getting-started/userinterface#_explorer-view) in [VSCodium](https://vscodium.com/) I built some muscle memory on more ergnomic ineractions.

## Single click

By default Treemacs expands or opens a node with double click. I find single click to be more ergonomic.

```elisp
(when (modulep! :ui treemacs)
  (map! :after treemacs
        :map treemacs-mode-map
        [mouse-1] 'treemacs-single-click-expand-action))
```

## Left and right navigation

This one is hard to explain. I want left and right arrows to expand, close, or move up or down in the file tree. This makes for a very efficient exploration of the files tree based only on left/right arrows. Right drills down while left moves up.

```elisp
(defun clyfe/treemacs-right-expand-or-down ()
  "Expand the current treemacs node if it's collapsed.
If it's already expanded (or is a leaf), move to the next line."
  (interactive)
  (let ((state (treemacs-button-get (treemacs-current-button) :state)))
    (pcase state
      ((or 'dir-node-closed 'file-node-closed 'tag-node-closed
           'root-node-closed)
       (treemacs-TAB-action))
      (_ (treemacs-next-line 1)))))

(defun clyfe/treemacs-left-collapse-or-up ()
  "Collapse the current treemacs node if it is open.
If it is already closed (or is a leaf), move to parent."
  (interactive)
  (let ((state (treemacs-button-get (treemacs-current-button) :state)))
    (pcase state
      ((or 'dir-node-open 'file-node-open 'tag-node-open 'root-node-open)
       (treemacs-TAB-action))
      (_ (treemacs-goto-parent-node)))))

(when (modulep! :ui treemacs)
  (map! :after treemacs
        :map treemacs-mode-map
        "<left>" 'clyfe/treemacs-left-collapse-or-up
        "<right>" 'clyfe/treemacs-right-expand-or-down))
```

Try it out, you won't be able to edit without it.
