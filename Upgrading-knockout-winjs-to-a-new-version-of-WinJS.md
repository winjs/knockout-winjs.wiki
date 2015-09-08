1. Product. Update [`knockout-winjs.js`](/winjs/knockout-winjs/blob/19263b5674a7ebb565a3682e5aaa3621df46b22a/js/knockout-winjs.js) based on any API changes that occurred in WinJS. Diffing `winjs.d.ts` files is a useful technique for figuring out what changed between versions.

2. Tests. Update the [unit tests](/winjs/knockout-winjs/tree/master/tests) based on any changes that were made to the product code.

3. [`package.json`](/winjs/knockout-winjs/blob/master/package.json). Update the [version number of WinJS](/winjs/knockout-winjs/blob/19263b5674a7ebb565a3682e5aaa3621df46b22a/package.json#L38) in `devDependencies` in the [`package.json`](/winjs/knockout-winjs/blob/master/package.json) file.

4. Documentation. Update the documentation in [`README.md`](/winjs/knockout-winjs/blob/master/README.md).