Previous: [[Usage]]

------

## Options

- [enabled](#enabled)
- [outputDir](#outputdir)
- [outputFileName](#outputfilename)
- [useSelfClosingTags](#useselfclosingtags)
- [wrapScriptsInFunction](#wrapscriptsinfunction)
- [concat](#concat) (extension specific)
- [contentFor](#contentfor) (extension specific)
- [footer](#footer) (extension specific)
- [header](#header) (extension specific)
- [preserveOriginal](#preserveoriginal) (extension specific)

### enabled

- Default: `true`
- Type: Boolean

Whether or not the addon should be enabled regardless or whether it's installed.

### outputDir

- Default: `'assets'`
- Type: String

The directory to place asset files into.

### outputFileName

- Default: `'app'`
- Type: String

The name of the file in the `outputDir` directory to save concatenated files as.

### useSelfClosingTags

- Default: `false`
- Type: Boolean

Whether or not to use self closing tags for `<link rel="stylesheet" />`.

### wrapScriptsInFunction

- Default: `false`
- Type: Boolean

Whether or not to wrap the content of script files in a function.

### concat

**Extension specific (css.concat or js.concat)**

- CSS Default: `false`
- JS Default: `false`
- Type: Boolean

Whether or not to concatenate the `app-name` and `vendor` files into a single file at `<outputDir>/<outputFileName>.<extension>`.

### contentFor

**Extension specific (css.contentFor or js.contentFor)**

- CSS Default: `'concat-css'`
- JS Default: `'concat-js'`
- Type: String

The `{{content-for}}` hook in `app/index.html` to place the style or script tags.

### footer

**Extension specific (css.footer or js.footer)**

- CSS Default: `null`
- JS Default: `null`
- Type: String

A string to append to the start of each the concatenated file for the extension. Most likely you would use this for a comment containing copyright or owner info.

### header

**Extension specific (css.header or js.header)**

- CSS Default: `null`
- JS Default: `null`
- Type: String

A string to append to the end of each the concatenated file for the extension. Most likely you would use this for a comment containing copyright or owner info.

### preserveOriginal

**Extension specific (css.preserveOriginal or js.preserveOriginal)**

- CSS Default: `true`
- JS Default: `true`
- Type: Boolean

Whether or not to keep the original `vendor` and `app-name` file for each extension regardless of whether or not they are concatenated. This option is useful if you would like to concatenate files in a development environment but want to use the `/tests` route for Ember testing.

------

Previous: [[Usage]]