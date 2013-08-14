# Install some tools

**Requirements:**

[Nodejs and NPM](http://nodejs.org/)

[Bower Package Manager](http://twitter.github.com/bower/)

[Gruntjs ](http://gruntjs.com/)


**Start by using our Custom Element Stub Repository**

```shell

// Clone the stub repo
$ git clone git://github.com/x-tag/web-component-stub.git

// Make of copy
$ cp -r web-component-stub [your-component]

$ cd [your-component]

// You need a place to store your new component, so goto Github.com and create a new repository for it
// Once you're finished, you'll need to add that remote url to this repo.

// First remove the old origin
$ git remote rm origin

// replace it with the repo you just created
$ git remote add origin git@github.com:[you]/[your-component].git

// Install dependencies
$ npm install
$ bower install
$ grunt build
```

## Write your component

### Best Practices
 etc.. etc..

### Updating .json files
Once you finish coding your component, don't forget to update the .json files.  Yes, there are three of them, yes it sucks.  We will create a grunt task soon to streamline it.

`package.json` is used by NPM to manage dependencies like Bower, Grunt and grunt related plugins.

`component.json` is used by Bower to download other components your component may rely on.  For example, `x-tag-core`.

`xtag.json` is used by [X-Tag Registry](http://registry.x-tags.org).


### Tag it
We have a special grunt task just for this.
```shell
// This will increment the version number in all .json files by 0.0.1, create a tag and a commit.
// The tag is in this format `xtag-vX.X.X`.  X-Tag Registry only acts on tags in this format.
$ grunt bump:patch

// Update the code
$ git push origin master
```

## Share

### Bower
Once you've created a component, the next step is to share it with other developers or include it in your own projects.  To do this, you'll need to register it with Bower.

```shell
// Bower requires a unique component name and the git read-only url of the component.
$ bower registry [unique-component-name] git://github.com/[you]/[your-component].git
```
Once it's published to Bower, you can use it your other projects by running
```shell
$ bower install [unique-component-name]
```
See [this link](https://github.com/x-tag/core/wiki/Using-X-Tag-Components-in-your-application) for more details.

### X-Tag Registry

To list your component in the X-Tag Registry you'll need to add a Github.com POST-COMMIT hook.

Read the top section on [Adding a Hook](https://help.github.com/articles/post-receive-hooks)

Add this `http://registry.x-tags.org/customtag` URL as a WebHook

The registry only responds to tags in the following format xtag-vX.X.X.  This means that if you're updating master or other branches the registry will ignore it.  If you want to tell the registry to update its information about your component, you have to use that tag format.  We also have a Grunt task that will automatically bump the version and create an appropriate tag.

```shell
// Bump version and create a tag
$ grunt bump:patch

// Push the tags and the registry will update.
$ git push --tags
```









