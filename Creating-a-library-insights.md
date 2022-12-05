Hello! In this wiki I'll share some insights relevant to publishing your own module / library. 

## Webpack config
First, when bundling we want to have the [library target / library type](https://webpack.js.org/configuration/output/#librarytarget-umd) set to `umd` (this will make your module accessible for other projects through `require` and through `import`). In tandem to this, you will also want to set [globalObject: 'this'](https://webpack.js.org/configuration/output/#outputglobalobject), exposing your library as a global object for consumption.

The output section should look something like this: 
```javascript 
// webpack.config.js
...
  output: {
    filename: 'index.js',
    path: path.resolve(__dirname, 'lib'),
    libraryTarget: 'umd',
    globalObject: 'this',
  },
...
```
**Nice to have:** since we are already making our library available for all types of JS projects, you could add a [https://webpack.js.org/configuration/output/#outputlibrary](library name) to the output section enabling users that import it through a CDN to access it easily by doing `libraryName.desiredMethod()`. But this is definitely not required, and if you check the `webpack.config` of this repo, I have not included that part. 

## TSConfig - declaration + declaration deer (link to greedy ts)
https://www.typescriptlang.org/tsconfig#types
 

## Package.json

### main, module, types, files

### publishConfig

### peerDependencies


## JSDocs for functions

## Docs for storybook + link storybook to gh-pages

## Dummy repo that consumes the exported library 
- Link to yarn link + npm link 

