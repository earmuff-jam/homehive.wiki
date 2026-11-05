
# Git tag and Deployment Setup

`Note`: Please ensure that we have the proper commit messages built. We need the commit
messages to be in the format of

```
[feature] - Added ability to add stamps to invoices by @mohit2530 in https://github.com/earmuff-jam/invoicer/pull/7

[bugfix] - 28: Add type to selected invoice by @mohit2530 in https://github.com/earmuff-jam/invoicer/pull/33

[maintenance] - 53: Added support for FAQ section and Whats' New Section by @mohit2530 in https://github.com/earmuff-jam/invoicer/pull/54

```

We only support `feature`, `maintenance`, or `bugfix` under the release notes section.
This rule should also be implemented over the github PR process as well.

Please follow the correct symantic tags for github. We tag the release, and we let github
do the versioning of the application. This keeps our effort uniform.

```
git tag <tagname> -a <!-- create new tag from here with description. -->
git push origin tags

```

## Before starting the deployment steps.

1. Navigate to releases `https://github.com/earmuff-jam/homehive/releases`
2. Draft a new release BUT DO NOT CREATE A NEW TAG.
3. Retrieve all the commit messages and create them in the above format.


## Steps to invoke the deployment

1. Navigate to the CI pipeline.

The main CI workflow - `https://github.com/earmuff-jam/invoicer/actions/workflows/main.yml`

The release note CI workflow - `https://github.com/earmuff-jam/invoicer/actions/workflows/prep-release-docs.yml`

3. Execute the Release docs workflow.

4. This should update the main branch with new release docs.

5. Verify release docs from `src/public` folder.

6. After this, run the git tag and execute release.

7. This is the format of the tag. `v<major>.<minor>.<patch>[-releaseCandidate]`

8. Run the git tag with -

```
git checkout main
git pull
git tag | grep <last_tag>
git tag -a v1.3.0-rc1 -m "RC and/or version 1.3.0-rc1
git push origin v1.3.0-rc1

```

9. Make PR and merge that PR into main.

10. Once merged, we get new SHA Sum for the commit msg. This is not the same 
as the commit one. Be careful to get the right one. You can also get it from 
main branch. Run it with -

```
git fetch --all
git checkout main
git pull
git log

```

11. Create test branch and gear for deployment.

Whereever we are targeting our fix to go in, we need to check that tag out. For eg, at this time of writing, we are trying to get
this patch into v1.3.0. We have a v1.3.0-rc1. Since we are targeting the release of v1.3.0 we should grep v1.3.0 tag.

```
git tag | grep v1.3

```

12. Checkout the latest release. Create a +1 branch from there.

```
git checkout v1.3.0-rc1
git checkout -b t1.3.0-rc2 <!-- creating new +1 tag -->
git push -u origin/t1.3.0-rc2

```

`Note:` Generally, we do not push to the RC, we just create a new RC. 
So the above is a demonstration only.

13. Create a hotfix branch from here.

```
git checkout -b hotfix-v1.3.0-rc2
git cherry-pick <commit hash - THIS IS THE SHA checksum hash>
git push -u origin hotfix-v1.3.0-rc2
```

14. Then create a PR. Your target is the tested branch above. NOT MASTER. 
Generally it should be like -

BASE : main

COMPARE : <test_branch created above>

15. Wait until the PR is merged. Get approvals and proceed with deployment. 
Run the following cmd after that is done.

```
git checkout t1.3.0-rc2
git pull
git tag -a v1.3.0-rc2 -m "Hotfix Version v1.3.0-rc2"
git push origin v1.3.0-rc2

```

16. The pipeline should be built and everything should be good to go.

17. Look into `README.md` for more details if necessary.