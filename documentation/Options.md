Previous: [[Usage]]

------

Several options are made available for you to customize the addon. They can be set in your app's Brocfile as follows (default options shown below):

```js
// Brocfile.js
var app = new EmberApp({
  emberCliConcat: {
    enabled: true,
    footer: null,
    forceConcatination: false,
    header: null,
    outputDir: 'assets',
    outputFileName: 'app',
    scriptsContentFor: 'body-footer',
    stylesContentFor: 'head-footer',
    useSelfClosingTags: false,
    wrapScriptsInFunction: true
  }
});
```

## enabled

Disables concatenation of files no matter what other options are set (e.g. `forceConcatination: true`). Useful for debugging purposes.

Property | Value
---------|--------
name     | enabled
type     | Boolean
default  | true


## footer

The string to add to the end of all concatenated files. Usually this is a comment. For example:

```js
string: '// Copyright © I Am Devloper 2014'
```

Property | Value
---------|--------
name     | footer
type     | String
default  | null


## forceConcatination

An override the developer can utilize to concatenate regardless of the environment. Useful for debugging purposes.

Property | Value
---------|--------
name     | forceConcatination
type     | Boolean
default  | false


## header

The string to add to the start of all concatenated files. Usually this is a comment. For example:

```js
string: '// Author: I Am Devloper'
```

Property | Value
---------|--------
name     | header
type     | String
default  | null


## outputDir

The output directory that the concatenated files will be saved to. Define it as a relative path with no opening or closing slashes. For example:

`outputDir` is combined with `outputFileName` to determine the full file path for saving concatenated files.

```js
outputDir: 'assets'
// or
outputDir: 'assets/public'
```

Property | Value
---------|--------
name     | outputDir
type     | String
default  | 'assets'


## outputFileName

The name of the concatenated file that will hold the styles or script for your project. Define it as a string with no file extention. This addon will automatically append the require file extentions. For example:

```js
outputFileName: 'app' // Results in app.css and app.js being created
```

The full file path is determine by `outputFileName` and `outputDir`. For example:

```js
outputDir: 'assets',
outputFileName: 'app'
// Results in assets/app.css and assets/app.js being created
```

Property | Value
---------|--------
name     | outputFileName
type     | String
default  | 'app'


## scriptsContentFor

The name of the Ember CLI content-for hook to use to add scripts to your app. The content-for hooks are generally found in index.html files.

If you're using an Ember CLI version **below** 1.4.0 you should set this value to `body`:

```js
// Ember CLI less than v1.4.0
var app = new EmberApp({
  emberCliConcat: {
    scriptsContentFor: 'body'
  }
});
```

Property | Value
---------|--------
name     | scriptsContentFor
type     | String
default  | 'body-footer'


## stylesContentFor

The name of the Ember CLI content-for hook to use to add styles to your app. The content-for hooks are generally found in index.html files.

If you're using an Ember CLI version **below** 1.4.0 you should set this value to `head`:

```js
// Ember CLI less than v1.4.0
var app = new EmberApp({
  emberCliConcat: {
    stylesContentFor: 'head'
  }
});
```

Property | Value
---------|--------
name     | stylesContentFor
type     | String
default  | 'head-footer'


## useSelfClosingTags

Whether or not to use self closing HTML tags for the `<style>` and `<link>` tags to be compatible with certain (outdated :p) templating engines.

For example, if you set `useSelfClosingTags` to `true`:

```html
<link href="assets/app.css">
<!-- Becomes... -->
<link href="assets/app.css" />
```

Property | Value
---------|--------
name     | useSelfClosingTags
type     | Boolean
default  | false


## wrapScriptsInFunction

Whether or not to wrap the concatenated javascript in an eval statement.

Property | Value
---------|--------
name     | wrapScriptsInFunction
type     | Boolean
default  | true
------

Previous: [[Usage]]
