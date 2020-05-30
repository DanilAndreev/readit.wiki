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
  * [index.html]()
  * [.htaccess](#htaccess)
* [.env.development]()
* [.env.production]()
* [package.json]()

## build
In this folder is the builded version of the client, made by **npm** with  
### ```npm run build -p```

## public
```
public 
├── .htaccess  
├── favicon.png  
├── index.html  
├── manifest.json  
└── robots.txt  
```

#### .htaccess
This file tells apache web server how to redirect pages and load pages to client and another config information.

#### favicon.png
Favicon.png is a logo of app, which displayed in the browser tab.

#### robots.txt
A robots.txt file tells search engine crawlers which pages or files the crawler can or can't request from web application.

