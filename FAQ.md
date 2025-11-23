# Frequently Asked Questions

## 1. Can the same GIT repository be deployed twice (or more times) by the same (or different) BeamUp user?

- ~~No, BeamUp relies on a project's GIT history and will give an error if the same GIT repository is deployed twice, by either the same user or a different one. In order to do this successfully, you will need to remove the `.git` folder of the project and run `beamup` again to initiate a new GIT history. (this will remove all previous GIT history)~~ 
- Yes, but you would need to run `git remote rm beamup` and delete `beamup.json`. then deploy again and it would prompt you to enter a new name. but we do not recommend the same user to deploy the same project twice and they can run `beamup delete` to delete the old instance of the addon before redeploying it under a different name.
***


## 2. Can I rename a project?

- No, you cannot rename a project by either editing the `beamup.json` file from your project, or any other means. This is for the same reason as highlighted in the answer to #1: The same GIT repository cannot be deployed twice on BeamUp.

## 3. Can I remove a project?

- Yes, you can run `beamup delete` or use the beamup panel to remove your project.

## 4. I get “access denied” / “Could not read from remote repository” when deploying.

* This can happen due to an old BeamUp issue that created duplicate SSH key hashes. To fix it, run:

NOTE: replace `YourBeamupHost` with the host you used to configure the beamup cli and `YourGithubUsername` with your actual github username
  ```bash
  ssh -T dokku@YourBeamupHost
  beamup config YourBeamupHost YourGithubUsername
  ssh -T dokku@YourBeamupHost
  ```

  If the hash shown by the server changes after running `beamup config`, then that was the issue and your deploy should work normally.

---

