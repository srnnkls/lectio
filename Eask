;; -*- mode: eask; lexical-binding: t -*-

(package "lectio"
         "0.1.0"
         "Read markdown as the text shr draws from it")

(website-url "https://github.com/srnnkls/lectio")
(license "GPL-3.0-or-later")

(keywords "text" "hypermedia")

(package-file "lectio.el")

(source 'gnu)
(source 'nongnu)
(source 'melpa)

(depends-on "emacs" "29.1")

(load-paths ".")

(files "lectio*.el"
       "LICENSE"
       '(:exclude "lectio-tests.el"))

(defconst lectio-test-file-spec
  '("lectio-tests.el")
  "File spec for ERT suites excluded from the package files.")

(load (expand-file-name ".loqui/elisp/strict.el"
                        (file-name-directory load-file-name))
      nil t)

(script "test" (loqui-eask-command "eask test ert" lectio-test-file-spec))
