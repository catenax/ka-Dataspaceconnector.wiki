This is how the patch branches work.

On a workspace connected to product-edc (origin) and ka-product-edc (patch), do

git pull -r patch
git fetch origin

git checkout "branch_to_patch"
git checkout -b "patch_branch"

git cherry-pick "any-patch-commit"

Adapt repository urls and version numbers to the new patch number

mvn versions:set -DnewVersion="patch_version"

Finally, perform the deployment

./gradlew --continue clean build publish -x test


