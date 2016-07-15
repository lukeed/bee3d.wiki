## Requirements

You must have [**Node**](http://nodejs.org/download) installed. The latest (6.x) is recommended, but anything other Node v4 will work great.

To check what version of Node you're using, run: 

```bash
node -v
```


## Installation

As noted in your download's `Documentation.txt`, getting started is very easy. You only need to do this once (per install).

Navigate to your Bee3D folder & then install dependencies.

```bash
cd ~/path/to/bee3D/folder
npm install
```

> *Note:* You may have to run `sudo npm install` depending on your install config.

## Usage

With all dependencies in order, you may now begin running different tasks to develop or compile changes.

**Default** -- build development files & recompile on file changes

```bash
npm run fly  
```

**Watch** -- build development files & start a server. Recompiles & refreshes server on file changes. Alias for `default` task.

```bash
npm run watch
```

**Build** -- build production-ready assets

```bash
npm run build
```

**Serve** -- build production-ready assets & start a server

```bash
npm run serve
```

**Test** -- run the JavaScript linter

```bash
npm run test
```