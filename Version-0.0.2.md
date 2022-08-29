# 2022.0.0.2

## **`URL` redirects changed**

Now url redirectors will work with the `.editorconfig` file, not in code. Also, the related links have been fixed and will now work more stable. HTTPS and HTTP connections are also included in this file

New Code:
```py
    if any(v in url for v in url):
```