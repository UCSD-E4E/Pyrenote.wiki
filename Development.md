# Releases
Once an issue is resolved via a pull request, release notes should be updated with a summary of the changes made. The version/tag number of the release has the following format:

```v[major].[minor].[patch]```

major is bumped when a large feature request is merged. minor is bumped when a small feature request is merged. patch is bumped when an existing feature request is updated.

Each set of release notes should follow the following format:

```
## Notable Changes
- [Description for the first change made] (#[issue number])
- [Description for the second change made] (#[issue number])
- [Description for the third change made] (#[issue number])
- ...
```

# Pull Requests and Deployment Pipeline
All new changes must be made **on their own branch**. Each branch must then be made into a pull request onto the `main` branch. **Each PR currently requires 1 reviewer** to review and approve the changes, as well as all status checks passing before it can be merged into `main`. 

_**Before merging, make sure you have "Squash and Merge" selected, and not "Merge pull request". This will help us clean up the git history!**_

After merging, go to the "Releases" page on the right sidebar and update the latest release with your changes! The proper format to do this is shown in the [Releases](#releases) section. 

# Running Development Builds
See the readme for first step up assistance. (editor note: should I expand this if I wrote this in readme?) 