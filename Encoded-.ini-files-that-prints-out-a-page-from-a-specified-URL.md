You can print any site you throw at it (provided the website isn't too intensive on the hosting hardware) by making a custom .ini like text file.

# Example config:
```
# Prints out rendered website contents instead of the ini file contents
[htmlrender]

url=https://example.com
```
`[htmlrender]` - header of the HTML print file
`url=https://example.com` - specify a url to visit which site you want

# Instructions on how to use it:

### Upload the file on the WebGUI and click upload, everything else (this includes the chromium based renderer over puppeteer) is handled by the the backend.