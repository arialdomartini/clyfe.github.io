---
title:  "Emacs run file commands"
description: Configure Emacs to run the current buffer program in a single button press.
date:   2026-12-23 19:39:33 +0200
categories: emacs
tags: emacs
---
Weather you do competitive programming or write one off scripts in Emacs, you may need a one-button-press to compile and run, if it's a compiled programming language, or to run if it's an interpreted one.

## Python

On Ubuntu python should already be installed but if it's not, just in case, one can run:

```bash
sudo apt update
sudo apt install python3
```

We are going to define a function that makes use of the `compile` [1] [2] function to launch a python interpreter and display the results in `comint-mode` (you can put this in your [Emacs init file](https://www.gnu.org/software/emacs/manual/html_node/emacs/Init-File.html)):

```elisp
(defun clyfe/run-python-file ()
  "Save the current buffer, run its file with Python, and focus the output."
  (interactive)
  (unless buffer-file-name
    (user-error "Buffer is not visiting a file"))
  (save-buffer)
  (let* ((file (shell-quote-argument buffer-file-name))
         (python (or (executable-find "python3")
                     (executable-find "python")
                     (user-error "No Python interpreter found")))
         (default-directory (file-name-directory buffer-file-name))
         (buf (compile (format "%s %s" (shell-quote-argument python) file) t)))
    (pop-to-buffer buf)))
```

In Emacs a small number of keys are reserved for user-defined bindings, among them F5 through F9 without modifiers. We will bind our run function to F5, by making use of Doom Emacs's [3] `map!` function, for users of both `python-mode` and `python-ts-mode`:

```elisp
(map! :map python-mode-map
      "<f5>" 'clyfe/run-python-file
      :map python-ts-mode-map
      "<f5>" 'clyfe/run-python-file)
```

As such when we are in a python file and we press the function key F5 we will see the following:

![Emacs F5]({{ '/assets/images/attachments/2026-12-23-emacs-f5.png' | relative_url }})

## C and C++

For these languages we will have to compile the program in a executable binary first. We make use of the GNU Compiler Collection (GCC), that on Ubuntu operating system can be installed as follows:

```bash
sudo apt update
sudo apt install gcc g++
```

Once we have it installed we can define a function that compiles the program and then runs it:

```elisp
(defun clyfe/compile-and-run-c-or-cpp ()
  "Compile and run the current C or C++ file, then focus the compilation buffer."
  (interactive)
  (unless buffer-file-name
    (user-error "Buffer is not visiting a file"))
  (save-buffer)
  (let* ((file (file-name-nondirectory buffer-file-name))
         (base (file-name-sans-extension file))
         (ext  (file-name-extension file))
         (compiler (cond ((member ext '("c"))
                          (or (getenv "CC") "gcc"))
                         ((member ext '("cpp" "cc" "cxx" "C"))
                          (or (getenv "CXX") "g++"))
                         (t (user-error "Not a C/C++ file: %s" file))))
         (flags (if (equal ext "c")
                    "-Wall -Wextra -g"
                  "-Wall -Wextra -g -std=c++17"))
         (out (concat "./" base))
         (cmd (format "%s %s %s -o %s && %s"
                      compiler flags
                      (shell-quote-argument file)
                      (shell-quote-argument base)
                      (shell-quote-argument out)))
         (default-directory (file-name-directory buffer-file-name))
         (buf (compile cmd t)))
    (pop-to-buffer buf)))
```

And similarly, bind it to F5:

```elisp
(map! :map c-mode-base-map
      "<f5>" 'clyfe/compile-and-run-c-or-cpp
      :map c++-ts-mode-map
      "<f5>" 'clyfe/compile-and-run-c-or-cpp)
```

## Java

Similarly for java, we compile to a class file using javac and then run it with java. To install a Java Development Kit (JDK) on Ubuntu run:

```bash
sudo apt update
sudo apt install default-jdk
```

Once we have a JDK installed we can define a function that compiles the program and then runs it:

```elisp
(defun clyfe/compile-and-run-java ()
  "Compile and run the Java file in the current buffer."
  (interactive)
  (unless buffer-file-name
    (user-error "Buffer is not visiting a file"))
  (save-buffer)
  (let* ((file (file-name-nondirectory buffer-file-name))
         (class (file-name-sans-extension file))
         (default-directory (file-name-directory buffer-file-name))
         (cmd (format "javac %s && java %s"
                      (shell-quote-argument file)
                      (shell-quote-argument class)))
         (buf (compile cmd t)))
    (pop-to-buffer buf)))
```

And similarly, bind it to F5:

```elisp
(map! :map java-mode-map
      "<f5>" 'clyfe/compile-and-run-java
      :map java-ts-mode-map
      "<f5>" 'clyfe/compile-and-run-java)
```

## One more thing

Once we run a file, to press F5 again to close <code>comint-mode</code> and return to editing we bind it to <code>doom/escape</code>. Again, assuming one uses Doom Emacs.

```elisp
(map! :map comint-mode-map
      "<f5>" 'doom/escape)
```
## References

\[1\] https://www.masteringemacs.org/article/compiling-running-scripts-emacs  
\[2\] https://emacsredux.com/blog/2026/03/06/mastering-compilation-mode  
\[3\] https://doomemacs.org  

