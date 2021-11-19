# Watershed Workflow Wiki

This is for both users and developers...

## FAQ

Q: When I run jupyter lab in the docker container, my tokens aren't recognized and I get prompted for a password or token.

A: For some reason, it seems that having jupyter lab servers open on the local system before starting the docker container can break the token processing.  Try closing any jupyter lab/notebook servers on the local system before starting the docker container's jupyter lab.

## Developer Notes

### How to Release

Note that tasks with the same number can be done simultaneously.

First, ensure environments are up to date:
1. Rebuild documentation
2. Run scripts to get the environments: `environments/create_linux_envs.sh` and `environments/create_osx_envs.sh`
3. Run tests to make sure new environments don't break the build.
4. Push to master / do pull request on master.
5. Kick the documentation
6. Manually launch actions to build the CI-Env and User-Env docker containers, tagged as latest.

Cut the branch:
1. Create a new branch, vMAJOR.MINOR
2. Update .github/workflows/*.yml files to point to vMAJOR.MINOR instead of latest.
3. Commit and push the new branch.
4. Manually launch actions to build the CI-Env and User-Env docker containers, tagged as vMAJOR.MINOR
5. Create new release and add tag watershed-workflow-MAJOR.MINOR.0 as release version.

