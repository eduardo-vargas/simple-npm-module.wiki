Hello! In this wiki I'll share some insights relevant to publishing your own library; the goal is to cover common pitfalls or gotcha's that might make publishing your own library not a super fun experience as it should be 😉.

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
Since we are developing for developers, we want to focus and optimize the dev experience, typescript will be a starting point.

We first want to enable `declaration` within our compiler options to ensure types are exported for our project. We also want to add a declaration directory, typescript by default will consume all types that live in a `@types` directory ([TS docs here](https://www.typescriptlang.org/tsconfig#types)), to make our library consumption experience smooth, we want to follow this pattern - in the example below I've used `"./lib/@types/"` since in the Webpack config I listed our output path as `lib` but this could be changed to `dist` or any folder name as along as all other instances are changed accordingly.

```javascript
// tsconfig.json
{
  "compilerOptions": {
    ...
    "declaration": true,
    "declarationDir": "./lib/@types/",
    ...
  }
}
``` 

## Package.json
As Bon Jovi once said, _"we're half way there"_

We're now done with the bundling aspect of our library, lets switch gears to the publishing part! Our `package.json` will need some slightly different configurations from non-library projects. 

### General configuration
`main` - this will be the entry point to the library, it should match the `output filename` of our Webpack config - this informs the consumer how to access our library ([npm docs here](https://docs.npmjs.com/cli/v9/configuring-npm/package-json#main)).

`module` - while this is technically still in [proposal stage](https://github.com/rollup/rollup/wiki/pkg.module) (has been for years) we want to leverage it to optimize tree-shaking for projects consuming it as a module ([webpack docs example](https://webpack.js.org/guides/author-libraries/#final-steps)).

`types` - we pass the entry file for our types, should match the path we passed to the `declarationDir` in the tsconfig. This allows Typescript projects to find the types related to the library. ([TS docs here](https://www.typescriptlang.org/docs/handbook/declaration-files/publishing.html#including-declarations-in-your-npm-package))


`files` - we pass the same output directory we passed to our webpack output config.

Our additions to the package.json should look something like this: 
```javascript
// package.json
{ 
  ...
  "main": "./lib/index.js",
  "module": "./lib/index.js",
  "types": "./lib/@types/index.d.ts",
  "files": [
    "lib/"
  ],
  ...
}
```
**Note: ** all of these are technically optional and the library _could_ work without them, we want to pass them to ensure our library is as robust as possible.




### publishConfig

### peerDependencies


## JSDocs for functions

## Docs for storybook + link storybook to gh-pages

## Dummy repo that consumes the exported library 
- Link to yarn link + npm link 

