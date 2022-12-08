Hello! In this wiki I'll share some insights relevant to publishing your own library; the goal is to cover common pitfalls or gotcha's that might make publishing not a super fun experience as it should be 😉.

## Webpack config
First, when bundling we want to have the [library target / library type](https://webpack.js.org/configuration/output/#librarytarget-umd) set to `umd` (this will make your module accessible for projects through `require` and through `import`). In tandem to this, you will also want to set [globalObject: 'this'](https://webpack.js.org/configuration/output/#outputglobalobject), exposing your library as a global object for consumption.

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

## TSConfig
Since we are developing for developers, we want to focus and optimize the dev experience, typescript will be a starting point.

We first want to enable `declaration` within our compiler options to ensure types are exported for our project. We also want to add a declaration directory, typescript by default will consume all types that live in a `@types` directory ([TS docs here](https://www.typescriptlang.org/tsconfig#types)), we want to follow this pattern to make our library consumption experience smooth - in the example below I've used `"./lib/@types/"` since in the Webpack config I listed our output path as `lib` but this could be changed to `dist` or any folder name as along as all other instances are changed accordingly.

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

We're now done with the bundling aspect of our library, let's switch gears to the publishing part! Our `package.json` will need some slightly different configurations from non-library projects. 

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
If we are publishing to a private artifactory, we will want to pass a publishConfig, otherwise it will default to the public npm registry. Each private artifactory will have it's own url, but it will most likely look something like this:

```javascript
// package.json
{
  ...
    "publishConfig": {
      "registry": "https://artifactory.company.com/artifactory/api/npm/npm-LIBRAY-NAME-release/"
  },
  ...
}
```

### Dependencies!
Now that we're developing something projects will consume, we actually have to care about our dependencies structure! 😱

If there are things we absolutely need for our module to work, we should include them as dependencies, but we often don't want to limit the consumers to a specific version, so we do version ranges, for example: 

```javascript 
// package.json
{ 
  ... 
  "dependencies": {
    "library":  "minVersion-we-need - latest", // i.e.: "1.0.0 - latest"
  }
  ...
}
```

[TS docs dependencies example](https://docs.npmjs.com/cli/v9/configuring-npm/package-json#dependencies)

[NPM - different semvers accepted](https://docs.npmjs.com/cli/v9/configuring-npm/package-json#dependencies)

If there are things that the consumer **_doesn't need to have_** for it to run successfully but are definitely **_nice to haves_**, we move those to **peerDependencies**. These are not automatically added but they alert the developer that package X lists Y as a peerDependency. For example a types library that you leverage locally and potentially re-export, the user doesn't need it but it would definitely be convenient if they installed it.

Everything else should go into `devDependencies`.

### Testing the library
At this point, our library should be pretty much ready to be shipped, but we don't want to be publishing over and over to ensure things are working as expected, so

- We create a dummy repo that consumes our library, it can be super generic, but we want to be test several things 
  - Importing and using the different functions
  - Importing types
  - IntelliSense
  - The project builds

- Leverage **linking** in this dummy repo - with linking you're able to tap into the new library directly without needing to publish it every time, once you're satisfied with the experience of the library as a consumer, then you can publish it.
  - if using yarn, [docs here](https://classic.yarnpkg.com/lang/en/docs/cli/link/)
  - if using npm, [docs here](https://docs.npmjs.com/cli/v8/commands/npm-link)
  
```bash
 yarn build
 cp package.json /dist
 cd dist
// if it was already link you must `yarn unlink` first before linking
 yarn link
```


-----
# OMG WE DID IT - _technically_ -

Your library should be ready to roll! _But,_ there are some more nice-to-haves we can include to further improve the dev experience of our users. 


## JSDocs
Even though we are (should be) using typescript, we can add JSDocs to our methods to feed the IntelliSense / Code Introspection tools of the IDE, for example: 

```javascript 
/**
 * This method does something really cool and you should definitely use it.
 */
export const customMethod = () =>  {
    // ...
};
```

When the developer consumes it, if they hover over the method, our information will appear in the helper dialog.

[Here are some more examples of useful JSDocs](https://jsdoc.app/tags-param.html#parameters-with-properties) - since we are using TS, we don't need include JSDocs for all the params/props since the TS interfaces and types will be used to populate that information, but it's useful to include a quick explanation for methods that will play an important role. 

## Storybook
If your library is shipping presentational components, leverage [Storybook](https://storybook.js.org/) + [Storybook Docs Addon](https://storybook.js.org/addons/storybook-addon-docs-tabs)

Once you have a robust Storybook that showcases what your library can do, you can add [@storybook-deployer](https://www.npmjs.com/package/@storybook/storybook-deployer#getting-started) to your project and publish your built Storybook to [gh-pages](https://pages.github.com/) where everyone can access it and view how it works (if you're developing in a corporate GitHub instance, gh-pages will inherit the same security the corporate instance has since they share the same server). 

