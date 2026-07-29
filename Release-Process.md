# Release Process

This page describes how to cut releases of Watershed Workflow, including both
minor/major releases (new release branches) and patch releases (bug fixes on
an existing release branch).

Versions follow `MAJOR.MINOR.PATCH` and are tracked via git tags of the form
`watershed-workflow-MAJOR.MINOR.PATCH`, read automatically by
[versioneer](https://github.com/python-versioneer/python-versioneer) from git
history — there is no hardcoded version string anywhere in the source tree.

**Important consequence of how versioneer works:** it computes a version by
walking a branch's *own* ancestry for the nearest tag (`git describe --tags`).
It has no cross-branch awareness. A tag created on a release branch that is
never merged back into `master` is invisible to `master` (and to any other
branch) — `git describe` on `master` will keep counting commits from whatever
older tag *is* its ancestor. This is expected, not a bug, but it means the
placement of tags relative to `master` matters, and is why the steps below
call out explicitly when a branch does or does not need to be reconciled with
`master`.

---

## Minor/Major releases (`MAJOR.MINOR.0`)

Minor and major releases are cut from `master` and get their own long-lived
release branch, `vMAJOR.MINOR`. This branch is the home for all future patch
releases in that series.  Documentation is also by minor release -- patches 
may not change the API, and so do not change documentation meaningfully.

1. Ensure environments are up to date:
   - Create environments (here assumes OSX): 
     ```
     DEV_ENV_NAME="watershed_workflow_DEV-`date +%F`"
     python environments/create_envs.py --OS=OSX --env-type=DEV ${DEV_ENV_NAME}
     conda run -n ${DEV_ENV_NAME} python -m ipykernel install \
          --name ${DEV_ENV_NAME} --display-name "Python3 ${DEV_ENV_NAME}"
     conda env export -n ${DEV_ENV_NAME} --no-builds > environments/environment-DEV-OSX.yml
     ```

   - Locally run tests against the freshly built environment to confirm it doesn't
     break the build:
     ```
     conda activate ${DEV_ENV_NAME}
     pip install -e .
     pytest watershed_workflow
     ```

2. Rebuild documentation for the release:
   - Edit docs/source/conf.py with the new release's version number.
   - Edit docs/source/_static/versions.json, renaming the old stable with the 
     old version number and adding a new entry for the new release, now calling
     it stable.
   - Build the docs: `cd docs; make html` and clean as needed.
   - Check the docs by looking at the local build in docs/build in a web browser
   - Commit and push these changes to the `master` branch.
   - Build the docs one last time: `make html`. The Sphinx version switcher loads its list of
     versions from `_static/versions.json` as it exists on `master`, not from the local working
     copy — so the first build (above) has a stale/incorrect switcher, and changes to
     `_static/versions.json` must be pushed before this final build for the switcher to be correct
     in the HTML that gets deployed.

3. Deploy new documentation
   - Move the old stable docs to its new location: `cd deploy/html; git mv stable vOLD_MAJOR.OLD_MINOR`
   - Copy the freshly built docs into the stable location (`deploy/html/stable/`): `cd ../..; make deploy_stable`
   - Presuming the new stable docs will be the same as the new dev docs, copy them into the dev
     location too (`deploy/html/dev/`): `make deploy_master`
   - Commit and push `deploy/html` (a `gh-pages` worktree) to publish both: `make deploy`
   - Check that docs look right live on the website. If not, fix the source and repeat the
     build-and-deploy cycle: rebuilding the docs (step 2) and copying/pushing them
     (`make deploy_stable`, `make deploy_master`, `make deploy` above) — the `git mv` of the old
     stable docs at the top of this step is a one-time rename and should not be repeated.

4. Manually launch the CI-Env docker container build action, tagged as `master`.  Manually
   launch CI on master via the GitHub Action as well, and confirm it passes before proceeding.
   CI runs across multiple platforms (amd64/arm64), while local testing in step 1 only covers
   one, so they do not always agree — do not cut the branch or tag until CI on master is green.

5. Tag the release:
   - With CI green on master, create and push the tag at the tip of master:
     ```
     cd ..; git checkout master
     git pull
     git tag watershed-workflow-MAJOR.MINOR.0
     git push origin watershed-workflow-MAJOR.MINOR.0
     ```
   - Note: this tag does *not* need to be created through the GitHub release draft UI —
     it can be created and pushed via git directly, as above.

6. Cut the branch:
   - Create a new branch `vMAJOR.MINOR` from the same commit as the tag: `git checkout -b vMAJOR.MINOR`
   - Push the new branch: `git push -u origin vMAJOR.MINOR`
   - Manually launch the CI-Env docker container build action,
     tagged as `vMAJOR.MINOR`, on the new branch.
   - Write release notes that include a "What's Changed" section and a link to the
     complete set of change notes.  Note that AI is good at providing a starting point for this.
   - Create a new GitHub release pointing at the `watershed-workflow-MAJOR.MINOR.0` tag
     created in step 5, and attach the release notes.

7. Update master branch to continue on in new development.
   - Make sure you are on master again:  `git checkout master`
   - Edit `docs/source/conf.py` to change version back to dev.
   - Commit and push to master.
   - Manually create USER containers for both vMAJOR.MINOR and master branches.
