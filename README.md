# first-pr-practice

A tiny toy library, created so you can practice the full GitHub pull request workflow: branch, commit, push, open PR, merge.

## What's here

`src/stringUtils.js` exports a few small string helper functions:

- `capitalize(str)` – uppercases the first letter
- `reverse(str)` – reverses a string
- `isPalindrome(str)` – checks if a string reads the same forwards and backwards

## Tests

Plain assertion-based tests live in `test/stringUtils.test.js`. Run them with:

```bash
node test/stringUtils.test.js
```

## Contributing

1. Create a branch: `git checkout -b my-fix`
2. Make a small, focused change
3. Commit and push: `git push -u origin my-fix`
4. Open a pull request
