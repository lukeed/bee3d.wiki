### Requirements

How to prepare for working with Bee3D's source files. 

[**Node**](http://nodejs.org/download)

Run the installer.

Then use node to install [**Gulp**](http://gulpjs.com/)

```bash
npm install -g gulp
```

*Note: You may need run the same command with admin privileges, eg: `sudo npm install -g gulp`*


### Preparation

If this is your first time, you must install the necessary NPM tools first.

Navigate to your Bee3D folder & then install our dependencies.

```bash
cd ~/path/to/bee3D/folder
npm install
```

*Note: You may have to run `sudo npm install` instead.*

### Gulp Tasks

These are all the available Gulp tasks
*Note: **Bold** task names are the main tasks you should be running.*

| Task  | Description |
| ----- | ----------- |
| browserify | Compiles the javascript files, using Browserify, into the build folder. |
| **default** | Your **MAIN** gulp task. Prepares & compiles all your files, then runs `gulp watch`. |
| fonts | Copies all your font files into the build folder. |
| images | Minifies your images into the build folder. |
| jsLibs | Minifies the javascript library files into the build folder. |
| markup | Clones all HTML view files into the build folder. |
| minifyCss | Minifies all CSS into the build folder, after SASS has been compiled. Used in `production` |
| **production** | Compile, minify, & prepare all development files for production. You should run this before uploading files to a production server. |
| sass | Compiles all SASS files into CSS. |
| serve | Starts a local server, serving your built files. Defaults to `localhost:3000` |
| uglifyJs | Minifies all javascript files. Used in `production` |
| watch | Watches all development files for changes. Automatically runs the appropriate task to handle changes. |

### Gulp Usage

```bash
# Run the 'default' task
gulp
```

When done developing, press `Control + C`

```bash
# Runs the 'production' task
gulp production
```

All files are now ready in: `path/to/bee3D/build`