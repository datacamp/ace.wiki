# Why 4 repos ?

- `datacamp/ace` is the fork of the ace editor, this is the sources of ace itself
- `datacamp/ace-builds` is the `/build` folder of `datacamp/ace`. It contains the packaged version of `datacamp/ace`.
- `datacamp/brace` is a the browser compatible version of `datacamp/ace`. It relies on `datacamp/ace-builds` and browserifies it.
- `datacamp/react-ace` is a react wrapper around `datacamp/brace`. It simply wraps brace into a react component.

## Branches
- The four repos above are forked, in order to be able to bring up update from the upstream, the master branch is left unchanged. 
- `datacamp/ace`, `datacamp/ace-builds`, `datacamp/brace` all have a branch `master-dc` that contains our custom version of ace. 
- When we want to bring up the latest version of we can just rebase our `master-dc` into the updated `master`

## How to build

1. Make your changes on `datacamp/ace`, bump the version number, commit and tag.
2. Build your new version with `make build`
    - This will build your version into `./build`.
    - This folder is a git submodule that should be configured to point to `datacamp/ace-builds`.
    - Commit the changes in `./build` to `datacamp/ace-builds`
    - Bump the version number in the `./build` folder and commit to `datacamp/ace-builds.
    - Make a release of `datacamp/ace-builds`.
3. Update `datacamp/brace` by running `npm run update`, this will pull the latest `datacamp/ace-builds` and browserify it
    - bump version number, commit and tag.
4. Update `datacamp/react-ace` to use the latest `datacamp/brace`
