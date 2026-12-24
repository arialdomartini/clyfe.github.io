---
title:  "Preview-tab configuration"
description: Using and configuring the preview-tab package.
date:   2026-12-24 12:00:00 +0200
categories: emacs
tags: emacs
---
[Preview tab](https://github.com/ismd/preview-tab.el) is a rather new package that emulates VS Code's preview tab in Emacs.

Often times I open a lot of buffers just for reading the code a bit, but then they either stay open forever or I have to put in effort to manually clean them up. This is where preview tab comes in: a file opened by browsing goes into a single italicised tab, the next such file replaces it, and it only becomes a real tab once you edit it.

I have a few improvements over the default experience. First, given I use [single click]({% post_url 2026-12-24-treemacs-ergonomics %}#single-click) to open files in Treemacs (and this will open it in preview tab mode if you use the package), I repurpouse double click to open the file for good.

```elisp
(defun clyfe/open-and-keep (&optional arg)
  "Open the file at point, then call `preview-tab-keep'."
  (interactive "P")
  (treemacs-visit-node-no-split arg)
  (preview-tab-keep))

(when (modulep! :ui treemacs)
  (map! :after treemacs
        :map treemacs-mode-map
        [double-mouse-1] 'clyfe/open-and-keep))
```

Secondly when I double click the centaur tab of a preview tab mode buffer, I want it to be kept:

```elisp
(when (modulep! :ui tabs)
  (map! :after centaur-tabs
        :map centaur-tabs-mode-map
        [tab-line double-mouse-1] 'preview-tab-keep))
```
