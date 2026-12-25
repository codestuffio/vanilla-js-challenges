# vanilla-js-challenges

A scratch repo for JavaScript coding challenges, each solved as a plain function with a Jest test. It holds one challenge: `findMedian` in `src/median.js`, which returns the median of an array of numbers.

## Status

Dormant since 2020-08-19 (checked 2026-12-25). All commits were made that day and only the first challenge was written. There are no open issues, no CI and nothing is deployed or published from this repo.

It is kept, unchanged, because another codestuffio project uses it as a test case for a repository whose default branch is `master`. Do not rename the default branch, archive or delete the repo without checking with the owner first.

Resuming it as a challenges repo would involve:

- Updating the 2020 toolchain (Babel 7.11, Jest 26, Parcel 1) and regenerating `yarn.lock`. Parcel is installed but no script uses it.
- Deciding whether to merge the `loop-through-test-data` branch (one commit, 2020-08-19), which adds a `jest.config.js` with coverage and turns the test into a table of cases.
- Pointing the `repository`, `bugs` and `homepage` URLs in `package.json` at the codestuffio organisation; they still name the account the repo was transferred from.
- Adding the next challenge as `src/<name>.js` with a matching `src/tests/<name>.spec.js`.

## Layout

```
src/median.js             findMedian(numbers)
src/tests/median.spec.js  Jest tests for findMedian
.babelrc                  @babel/preset-env, so Jest can load ES modules
package.json              test scripts and devDependencies
```

## Setup

```bash
yarn
```

## Testing

```bash
yarn test
```

or, to re-run on change:

```bash
yarn test:watch
```

These are the scripts in `package.json`. They were not run in the 2026-12-25 review, and the repo has no CI, so whether they still pass on a current Node version is unknown.
