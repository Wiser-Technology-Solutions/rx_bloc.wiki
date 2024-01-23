* Create a PR from develop to the master branch.
* Take notes, which packages need to be released, based on the package change log files shown in the PR.
* Merge the PR.
* Create a [release](https://github.com/Prime-Holding/rx_bloc/releases/new) for each package based on the notes
  * Set the tag name in the **Choose a tag** field, following the established pattern.
    * Pattern: `{packageName}-v{major}.{minor}.{patch}`
    * Example: `rx_bloc_cli-v3.3.1`
  * Set the **master** branch in the **Target** field.
  * Set the release title (the same as the tag name).
  * Set the release notes based on the package change log.
  * Submit the form by through the **Publish release** button.
* Review and approve the **pending deployment** Github workflow pipelines