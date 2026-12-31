# @npmcli/query

Parser and tools for `npm query`.

## parser(str)

The `parser` method receives a query `string` and parses that string using
[`postcss-selector-parser`](https://www.npmjs.com/package/postcss-selector-parser),
it then modifies the returned ast to include information that is then essential
to translate that structure into navigating
[Arborist](https://github.com/npm/cli/tree/latest/workspaces/arborist).

## Testing

Run `npm test` to execute the tests with Node.js's built-in test runner and lint
the code. Run `npm run test:cover` to enforce 100% line, branch, and function
coverage.

After an intentional change to parser output, run `npm run snap` to update the
snapshots in `test/index.js.snapshot`. Review the snapshot changes before
committing them.

## LICENSE

[ISC](./LICENSE)
