To publish to npm is by edit the package.json files then executing the commands:

1. Make sure you have access rights to the NPM organizations related, namely:

a. `https://www.npmjs.com/settings/responsive-ui/packages`

b. `https://www.npmjs.com/settings/wetix/packages`

Note: we're working on moving responsive-ui package into responsive-ui orgnisations.

2. After you're done with the development run ``` npm run bump ``` then ``` npm run gitcommit ```

3. Push your changes


4. `npm login` to log in with your npm account that has write permissions and enter authenticator pin if needed

5. `npm publish --access public`

6. Check the results on your terminal