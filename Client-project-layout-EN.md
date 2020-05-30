# Client project layout  
### Subdirectories:
* [build](#build)  
* [public](#public)
* [sources](#sources)
* [src](#src)
  * [Pages](#Pages)  
  * [Themes](#Themes)  
  * [Utilities](#Utilities)  
### Files:
* src
  * [App.js]()
  * [index.js]()
* public
  * [index.html](#indexhtml)
  * [.htaccess](#htaccess)
* [.env.development]()
* [.env.production]()
* [package.json](#packagejson)

## build
In this folder is the builded version of the client, made by **npm** with  
### ```npm run build -p```

## public
#### Structure:
```
public 
├── .htaccess  
├── favicon.png  
├── index.html  
├── manifest.json  
└── robots.txt  
```
---
#### .htaccess
This file tells apache web server how to redirect pages and load pages to client and another config information.
```
Options -MultiViews
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^ index.html [QSA,L]
```

#### favicon.png
Favicon.png is a logo of app, which displayed in the browser tab.  
![favicon.png](/DanilAndreev/starscream_project/blob/master/web/public/favicon.png)

#### index.html
This page - is a start point of the app, here scripts are connected and metadata is registered. Also here will be mounted **React**.
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <!-- Defining charset as utf-8 unicode -->
    <meta charset="utf-8" />
    <!-- Adding favicon -->
    <link rel="icon" href="%PUBLIC_URL%/favicon.png" />
    <!-- More metadata -->
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#000000" />
    <meta
      name="description"
      content="Web site created using create-react-app"
    />
    <link rel="apple-touch-icon" href="%PUBLIC_URL%/favicon.png" />
    <link 
        rel="stylesheet" 
        href="https://fonts.googleapis.com/css?family=Roboto:300,400,500,700&display=swap" 
    />
    <link rel="manifest" href="%PUBLIC_URL%/manifest.json" />
    <title>Readit</title>
  </head>
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <!-- Here will be mounted React and in this block will be React components -->
    <div id="root"></div>
  </body>
</html>
```

#

#### robots.txt
A robots.txt file tells search engine crawlers which pages or files the crawler can or can't request from web application.

