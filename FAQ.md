# Frequently Asked Questions

1. Can the same GIT repository be deployed twice (or more times) by the same (or different) BeamUp user?

- No, BeamUp relies on a project's GIT history and will give an error if the same GIT repository is deployed twice, by either the same user or a different one. In order to do this successfully, you will need to remove the `.git` folder of the project and run `beamup` again to initiate a new GIT history. (this will remove all previous GIT history)

2. Can I rename a project?

- No, you cannot rename a project by either editing the `beamup.json` file from your project, or any other means. This is for the same reason as highlighted in the answer to #1: The same GIT repository cannot be deployed twice on BeamUp.

3. Can I remove a project?

- There is currently no built-in way of removing a project. If you need your project removed from BeamUp, please create an issue for it [on this page](https://github.com/Stremio/stremio-beamup/issues).