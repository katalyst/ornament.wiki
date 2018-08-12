### Develop branch

All new changes go in the `develop` branch. As changes are made they are logged in the `CHANGELOG.md` file.

### Releases

When it's time for a new release, the process is pretty simple.  

First, merge develop in master:  

1. `git checkout master`
1. `git merge develop`
1. `git push`

Then make a version bump commit:  

1. Open `core.js` and update the `Ornament.version` number
1. Open `version.rb` and update the version number there to match as well
1. `git add .`
1. `git commit -m 'vX.Y.Z release'`
1. `git push`
1. `git tag -a  'vX.Y.Z' -m 'vX.Y.Z Release'`
1. `git push origin vX.Y.Z`

Once the tag is pushed, head on over to [the releases/tags page](https://github.com/katalyst/ornament/tags), find the new tag and add release notes. The notes can be taken from the `CHANGELOG.md` file and pasted directly in. 

### Update the marketing website

You can find instructions for updating the ornament.katalyst.com.au website [over on it's wiki](https://github.com/katalyst/ornament-example/wiki/Updating-Ornament-Version).