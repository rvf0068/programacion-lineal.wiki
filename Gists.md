(org-defkey org-cdlatex-mode-map (kbd "#") #'cdlatex-math-symbol)

(setq termux-p
      (string-equal system-configuration "arm-unknown-linux-androideabi"))

(if (not termux-p)
      (display-battery-mode))

https://github.com/jakevdp/PythonDataScienceHandbook