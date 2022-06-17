```elisp
  (with-eval-after-load 'dap-mode
    (dap-register-debug-provider
     "unity"
     (lambda (conf)
       (plist-put conf :path
                  (dap--path-to-server
                   (concat
                    (projectile-project-root)
                    (file-name-as-directory "Library")
                    "EditorInstance.json")))
       (plist-put conf :dap-server-path '("UnityDebug"))))
    (dap-register-debug-template
     "Unity Editor"
     (list :type "unity"
           :request "launch"
           :name "Unity Editor")))
```