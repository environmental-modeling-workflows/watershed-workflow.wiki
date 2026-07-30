# Release Process

This page describes how to cut releases of Watershed Workflow, including both
minor/major releases (new release branches) and patch releases (bug fixes on
an existing release branch).

## Major vs Minor vs Patch releases

Major releases are done very infrequently, and should be a significant change 
in both the API and the functionality of the code.  The last major release
changed WW from using hand-rolled data structures to using geopandas and 
xarray -- everything changed.  A similarly intrusive set of changes would be
required for a next major release.

Minor releases may:
- change the API
- add new functionality
- break user workflows in backwards incompatible ways
- require a rebuild of the set of dependencies/conda environment.

Patch releases must:
- only add to the API via optional new arguments -- no backwards incompatible
  changes allowed; no API reduction
- not break conda environments built on the same minor release branch -- an 
  env built on MAJOR.MINOR.0 will work for all MAJOR.MINOR.PATCH.  
- may add support for newer releases of env libraries, but may not *require*
  the addition of any new libraries.

Patch-level releases are intended for bug fixes on an existing minor release.
**Typically these are done only on the latest minor release** — we don't
generally backport bug fixes to older minor releases.

## Versioning

Versions follow `MAJOR.MINOR.PATCH` and are tracked via git tags of the form
`watershed-workflow-MAJOR.MINOR.PATCH`, read automatically by
[versioneer](https://github.com/python-versioneer/python-versioneer) from git
history — there is no hardcoded version string anywhere in the source tree.

Versioneer computes a version by walking a branch's *own* ancestry for the 
nearest tag (`git describe --tags`). It has no cross-branch awareness. A tag
created on a release branch that is never merged back into `master` is 
invisible to `master` (and to any other branch) — `git describe` on `master`
will show as being developed from the last tag on that branch, which may not
include patch releases.  So, for example, getting the version on branch 
`v2.1` may show `2.1.3` while getting the version on master may show 
`2.1.0-dev`.

## Containers and Actions

The release process requires building a few containers, each of which are
done through a separate GitHub action.

1. CI_Env.  The Env container builds all dependencies of WW, including:
  - conda environment
  - pip installing additional non-conda packages
  - Seacas manual build

2. CI.  Building on the CI_Env, runs tests through pytest, including 
  notebooks

3. User container.  A container built on Jupyter for running WW in a docker
  container. 

4. ATS User Container.  Also includes an ATS installation -- mostly for 
  short courses.


---

## Minor/Major releases (`MAJOR.MINOR.0`)

Minor and major releases are cut from `master` and get their own long-lived
release branch, `vMAJOR.MINOR`. This branch is the home for all future patch
releases in that series.  Documentation is also by minor release -- patches 
may not change the API, and so do not change documentation meaningfully.

1. Ensure environments are up to date:
   - Create environments locally (here assumes OSX) -- you probably have already done this: 
     ```
     DEV_ENV_NAME="watershed_workflow_DEV-`date +%F`"
     python environments/create_envs.py --OS=OSX --env-type=DEV ${DEV_ENV_NAME}
     conda run -n ${DEV_ENV_NAME} python -m ipykernel install \
          --name ${DEV_ENV_NAME} --display-name "Python3 ${DEV_ENV_NAME}"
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
     it stable.  Note this file is very case/comma/quote-sensitive, but follow
     the existing pattern and it should be obvious.
   - Build the docs: `cd docs; make html` and clean up source as needed.
   - Check the docs by looking at the local build in docs/build in a web browser
   - Commit and push these changes to the `master` branch.
   - Build the docs one last time: `make html`. The Sphinx version switcher loads its list of
     versions from `_static/versions.json` as it exists on `master` on the GitHub repo, not 
     from the local working copy — so the first build (above) has a stale/incorrect switcher,
     and changes to `_static/versions.json` must be pushed before this final build for the 
     switcher to be correct in the HTML that gets deployed.

3. Deploy new documentation
   - Move the old stable docs to its new location: 
     ```
     cd deploy/html
     git mv stable vOLD_MAJOR.OLD_MINOR
     ```
   - Copy the freshly built docs into the stable location (`deploy/html/stable/`):
     ```
     cd ../..
     make deploy_stable
     ```
   - Presuming the new stable docs will be the same as the new dev docs, copy them into the dev
     location too (`deploy/html/dev/`): `make deploy_master`
   - Commit and push `deploy/html` (a `gh-pages` worktree) to publish both: `make deploy`
   - Check that docs look right live on the website. If not, fix the source and repeat the
     build-and-deploy cycle: rebuilding the docs (step 2) and copying/pushing them
     (`make deploy_stable`, `make deploy_master`, `make deploy` above) — the `git mv` of the old
     stable docs at the top of this step is a one-time rename and should not be repeated.

4. Manually launch the CI-Env docker container build action, tagged as `master`.  

5. Manually launch CI on master via the GitHub Action as well, and confirm it passes before proceeding.
   CI runs across multiple platforms (amd64/arm64), while local testing in step 1 only covers
   one, so they do not always agree — **do not cut the branch or tag until CI on master is green.**

6. Tag the release at the tip of master:
     ```
     cd ..
     git checkout master
     git pull
     git tag watershed-workflow-MAJOR.MINOR.0
     git push origin watershed-workflow-MAJOR.MINOR.0
     ```

7. Cut the branch:
   - Create a new branch `vMAJOR.MINOR` from the same commit as the tag: `git checkout -b vMAJOR.MINOR`
   - Push the new branch: `git push -u origin vMAJOR.MINOR`
   - Manually launch the CI-Env docker container build action,
     tagged as `vMAJOR.MINOR`, on the new branch.
   - You can manually launch the CI docker container here now, but it should not be different from 
     master's CI as there has been no opportunity for drift.
   - Write release notes that include a "What's Changed" section and a link to the
     complete set of change notes.  Note that AI is good at providing a starting point for this.
   - Create a new GitHub release pointing at the `watershed-workflow-MAJOR.MINOR.0` tag
     created in step 5, and attach the release notes.

8. Update master branch to continue on in new development.
   - Make sure you are on master again:  `git checkout master`
   - Edit `docs/source/conf.py` to change version back to dev.
   - Commit and push to master.
   - Manually create USER containers for both vMAJOR.MINOR and master branches.


## Patch-level releases (`MAJOR.MINOR.PATCH`, PATCH > 0)

1. Fix the bug on a branch cut from the release branch, e.g.
   `user/vMAJOR_MINOR_bugfix_xxx`.  Open a PR targeting the minor branch (`vMAJOR.MINOR`).
   Alternatively, if the fix needs to be made on master as well, make the change there 
   and, after the PR is merged, cherry-pick or fast-forward it to the release branch.  

3. Once the PR is merged, **manually launch CI on the `vMAJOR.MINOR` branch
   and confirm it passes before tagging.** Unlike `master`, CI does not
   auto-trigger on push/PR-merge for release branches (`main.yml`'s
   automatic triggers are scoped to `branches: [master]` only) — a merge
   into `vMAJOR.MINOR` will not run CI unless it is dispatched manually. (ETC NOTE: check this -- is this still true or can we fix this in CI?)

4. With CI green on `vMAJOR.MINOR`, cut the patch release. 
   Tag the release:
   ```
   git checkout vMAJOR.MINOR
   git pull
   git tag watershed-workflow-MAJOR.MINOR.PATCH
   git push origin watershed-workflow-MAJOR.MINOR.PATCH
   ```

5. If the fix (or anything else merged into `vMAJOR.MINOR` since the last
   release) changed documentation content, rebuild and redeploy docs:
   - `cd docs; make html`
   - `make deploy_stable`
   - `make deploy`

6. Write release notes that include a "What's Changed" section and a
   link to the complete set of change notes. Note that AI is good at
   providing a starting point for this. Create a new GitHub release 
   pointing at the `watershed-workflow-MAJOR.MINOR.PATCH` tag just 
   created, and attach the release notes.

7. Manually launch the USER container build action on the `vMAJOR.MINOR`
   branch, so the release USER container picks up the patch commit.
    

