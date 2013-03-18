# Getting started with X-Tags in your application

**Requirements:**

[Nodejs and NPM](http://nodejs.org/)

[Bower Package Manager](http://twitter.github.com/bower/)

[Gruntjs ](http://gruntjs.com/)

## Adding X-Tag to your project

X-Tag uses [Bower Package Manager](http://twitter.github.com/bower/) and [Gruntjs ](http://gruntjs.com/) to download and build the script dependencies.  Everything will be downloaded to your Bower components location, which by default is ./components/

Using NPM, you can download and install the following tools and dependencies by running:
```javascript
$ npm install bower -g   // install globally since you'll probably be using this tool in more than one project
$ npm install grunt-cli -g  // install globally too, it's that cool!
$ npm install grunt --save-dev -g  //  save to devDependencies and global
$ npm install grunt-smush-components --save-dev   // This is our grunt helper that builds all of your components and smushes them into one file that you can place into your ./public/js and ./public/css folders
$ npm install grunt-contrib-concat --save-dev  // Concatenation tool
$ npm install grunt-contrib-jshint --save-dev  // Keep your code lint free
```

Now that you're armed with these tools, lets add X-Tag to your project.

```shell
$ bower install x-tag-core    // this will download our core library and the document.register polyfill library.
```

Bower downloads these libraries to ./components/ and while you *could* make that entire directory public on your website and reference them, it's messy and probably not a good idea.  So lets build x-tag-core and place it in a reasonable location within your application.

In this case, I'm going to assume that you have a ./public/ directory where you host your js/css/img and other static assets from.

Lets use the Grunt library `grunt-smush-components` to build these dependencies.

Inside your ./Gruntfile.js add the following.

```javascript
grunt.initConfig({
 'smush-components':{
  options:{
   fileMap:{
    js: './public/js/x-tag-components.js',
    css: './public/css/x-tag-components.css'
   }
  }
 }
});
grunt.loadNpmTasks('grunt-smush-components');
```

`smush-components` will crawl **all** of your installed components (not just x-tag related) and append those scripts and css to the targets defined within the fileMap.  Note: It does not minify or use requirejs.

Next, inside your application add js and css references to those files in the ```<head>``` of your index.html or main template.  That is it! 

Yes, this is a lot of boiler plate for now, but we are actively working to streamline this process and create an X-Tag application template that will have everything setup for you. 


## How do I add a new component?

If you followed the steps above, then you all you have to do is find a component that you would like to use and run the following commands:

```shell
$ bower install x-tag-accordion  // downloads x-accordion to ./components/
$ grunt smush-components       // rebuilds the components files including x-accordion
```

## How do I find more X-Tag components?

Use Bower search:
```shell
$ bower search x-tag   // lists all x-tag components
```
**OR**

Checkout our official [X-Tag Registry](http://registry.x-tags.org/)