# Release
1. `npm login` with 'eclipsesource'
2. `npm run preparePublish`
3. `lerna publish`

# Post-Release
1. Check https://www.npmjs.com/search?q=%40jsonforms for the new release
2. Check https://github.com/eclipsesource/jsonforms/releases for the new release 
3. Update [jsonforms-react-seed](https://github.com/eclipsesource/jsonforms-react-seed)
4. Update [jsonforms2-website](https://github.com/eclipsesource/jsonforms2-website)
5. Add Release notes (see changes via Milestone)
6. Publish release on github