
1. Trigger an RC build with branch master (main).
2. Build should run normally and pipeline should be built.
3. Visit deployed URL to ensure everything is running smoothly. 

The deployed URL should support the provisioned branch. Currently that is `main` branch.

4. Please wait for the RC to pass all the automatic and manual regression testing.

5. Trigger the workflow `Prepare Release Docs` from the CI pipeline. This is a manual process. This ensures that the changelog
is populated in the public folder under `src`. This allows the users to view what's new in the system in the new version.

6. Once everything is completed, you should follow the steps outlined [here](https://github.com/earmuff-jam/invoicer/blob/main/dev/README.md#deployment-and-git-tag)
