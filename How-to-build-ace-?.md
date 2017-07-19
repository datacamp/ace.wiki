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

2. The `build` folder of `datacamp/ace` is a git submodule. Make sure it's properly set up. If it's not, do:

```
rm -rf build
git submodule add --push git@github.com:datacamp/ace-builds.git build
```

3. Build your new version with `make build`:

```
# checkout correct branch in submodule
cd build
git checkout master-dc

# build
cd ..
make build

# go back to submodule to commit and push
cd build
# update the version in the build folder (set it to same as ace)
git commit -am 'build ace version x.y.z-dc'
git submodule update --remote --rebase
git push origin master-dc
```

4. Update `datacamp/brace`:
   - Run `npm install` if you haven't yet
   - In `build/update.js`, update `aceTag` to the new version.
   - Run `npm run update`; this will pull the release you just specified, and browserify it. Bump version number, commit and tag.

5. Update `datacamp/react-ace` to use the latest `datacamp/brace`. Bump version number, commit and tag.

6. Update `package.json` in campus-app; bump versions of `brace` and `react-ace` according to the releases you set.