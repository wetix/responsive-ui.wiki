Note: one other way to publish to npm is by editing the package.json files then executing the commands:

`npm login`

then after logging in with an npm account that has write permissions:

`npm publish --access public`

1. After you're done with the development run ``` npm run gitcommit ```
2. Push your changes
3. Go to https://github.com/wetix/responsive-ui/releases and draft a new release creating the correct git tag and selecting main branch
Note: you can create a new tag by typting a new unique tag name, and pressing on "Create new tag on publish"
<img width="1352" alt="image" src="https://github.com/wetix/responsive-ui/assets/18162964/936eaa6a-d183-4853-9a90-c1bfe5dfb1c6">

4. On release creation, a github workflow will kick in to publish the latest version of the components