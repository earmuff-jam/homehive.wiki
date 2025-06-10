
1. Trigger an RC build with branch master (main).
![image](https://github.com/user-attachments/assets/14f7acae-6a51-4f7c-aac5-85fccb4de3d1)

2. Build should run normally and pipeline should be built.
![image](https://github.com/user-attachments/assets/29396a79-3531-43c5-9f6c-06eaabdb99cf)

3. Visit deployed URL to ensure everything is running smoothly. 

The deployed URL should support the provisioned branch. Currently that is `main` branch.

4. Please wait for the RC to pass all the automatic and manual regression testing.

5. Trigger the workflow `Prepare Release Docs` from the CI pipeline. This is a manual process. This ensures that the changelog
is populated in the public folder under `src`. This allows the users to view what's new in the system in the new version.

![image](https://github.com/user-attachments/assets/79941e31-ed88-430c-a7f2-1d1fabe45585)

- Fill in the correct Deployment Tag. 
- Fill in the correct notes. If you do not have the notes then refer to the Release page, to fetch the notes. The RC build should already have had the notes.
- Put the correct date.
- **Run the workflow. It should update main branch with some release notes. <--- THIS STEP IS A MUST.**

![image](https://github.com/user-attachments/assets/cc6f122c-35da-4ab0-9a18-791667c6ba1c)

![image](https://github.com/user-attachments/assets/5554674e-bddd-4f74-9682-254286fe7a08)

6. After all of this steps completed, we only have to now create a tag, let github create a release from that tag and keep `main` clean. If you would like, you can check its deployment status from netlify as well.

7. If everything is correct, the new version should be deployed in the web. Learn more about git tag and versioning from [here](https://github.com/earmuff-jam/invoicer/blob/main/dev/README.md#deployment-and-git-tag)
