# Developer documenation 

## Handling of `package-lock.json` and versioning in JSONForms

* Use the guidlines outlined in [First time setup](https://github.com/eclipsesource/jsonforms#first-time-setup) to setup JSONForms.
* By default, the `package-lock.json` should not be modified
* If you need to update a specific version of a package, do so in an explicit commit and add the `package.json` and `package-lock.json` files
* From time to time, we might have commits that only update multiple packages, e.g. when using `npm audit`
