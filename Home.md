This is for both users and developers...

# FAQ

**Q:** _When I run jupyter lab in the docker container, my tokens aren't recognized and I get prompted for a password or token._

**A:** For some reason, it seems that having jupyter lab servers open on the local system before starting the docker container can break the token processing.  Try closing any jupyter lab/notebook servers on the local system before starting the docker container's jupyter lab.

**Q:** _All of my downloads are failing with self-signed certificate errors._

**A:** First, try updating your `certifi` package via `mamba update certifi`.  If that doesn't work, it is likely you are a lab employee and your lab is managing certificates for you.  Frequently this does not play nicely with python-based packages, which don't detect the certificates.  First you have to find the certificates, which is likely OS and tool specific.  ORNL, for instance, uses Netskope, which places certificates in `/Library/Application\ Support/Netskope/STAgent/data/nscacert.pem`.  When you find the relevant pem file, place it in the following environment variables:

    export SSL_CERT_FILE=/Library/Application\ Support/Netskope/STAgent/data/nscacert.pem
    export REQUESTS_CA_BUNDLE=/Library/Application\ Support/Netskope/STAgent/data/nscacert.pem

Hopefully this does the trick!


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

## Minor/Major releases (`vX.Y.0`)

Minor and major releases are cut from `master` and get their own long-lived
release branch, `vMAJOR.MINOR`. This branch is the home for all future patch
releases in that series.

1. **Ensure environments are up to date:**
   - Rebuild documentation: `cd docs; make html`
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

2. Open and rebase/squash a pull request on `master` with the above changes.
3. Check that docs are properly updated and published on GitHub.
4. Manually launch the CI-Env and User-Env docker container build actions,
   tagged as `master`.
5. **Cut the branch:**
   - Create a new branch `vMAJOR.MINOR` from `master`.
   - Commit and push the new branch.
   - Manually launch the CI-Env and User-Env docker container build actions,
     tagged as `vMAJOR.MINOR`, on the new branch.
   - Create a new GitHub release and add the tag
     `watershed-workflow-MAJOR.MINOR.0`, pointing at the tip of the new
     branch.

---

## Patch-level releases (`vX.Y.Z`, Z > 0)

Patch-level releases are intended for bug fixes on an existing minor release.
**Typically these are done only on the latest minor release** — we don't
generally backport bug fixes to older minor releases.

1. Fix the bug on a branch cut from the release branch, e.g.
   `user/vX_Y_bugfix_xxx`.
2. Open a PR targeting the minor branch (`vX.Y`), not `master`.
3. Once the PR is merged, create the patch release `vX.Y.Z` on the `vX.Y`
   branch (tag `watershed-workflow-X.Y.Z`), following the same tagging /
   container-build steps as the branch-cut process above, applied to the
   existing `vX.Y` branch instead of cutting a new one.
4. **Decide whether this fix applies to `master`:**
   - If the buggy code path still exists on `master` (even if it has been
     refactored since the branch diverged), cherry-pick the fix commit into
     a `user/master_backport_xxx` branch and open a PR targeting `master`:
     ```
     git checkout master
     git pull
     git checkout -b user/master_backport_bugfix_xxx
     git cherry-pick <sha-from-vX.Y-branch>
     # resolve conflicts if any -- this is expected when master has
     # diverged, and is not a sign anything is wrong. Resolve by
     # re-applying the fix's *intent* to the current code shape, not by
     # forcing the original diff to apply verbatim.
     git push -u origin user/master_backport_bugfix_xxx
     # open PR targeting master
     ```
   - If the code has been superseded (e.g. by a major refactor) such that
     the bug can no longer occur on `master`, **do not** force a cherry-pick
     or an empty/no-op commit just to make versioneer's output look
     consistent. Instead, note this explicitly in the patch release notes,
     e.g. *"Not applicable to master — superseded by #NNN (refactor of
     X)."* This keeps a record of the triage decision without polluting
     history with a no-op commit.



