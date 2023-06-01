Before we put a new repository into use:

* The repository should be in the GSA organization
* The repository should have a reasonable name. If the repo is forked from an upstream partner, keep it the same name.
* [Add LICENSE, CONTRIBUTING, and README files](https://github.com/18F/open-source-policy/blob/master/practice.md#how-to-license-18f-repos) (to support open source reuse of our work).
* Configure a [protected main branch](https://help.github.com/articles/about-protected-branches/) (CM-9).
* Enable "Require pull request reviews before merging"
* Enable "Require status checks to pass before merging"
* Enable "Require branches to be up to date before merging"
* Enable "Include administrators"
* Configure permissions (main) (CM-3):
    * Admin for [@fac-admins](https://github.com/orgs/GSA-TTS/teams/fac-admins).
    * Admin for [@fac-maintainers](https://github.com/orgs/GSA-TTS/teams/fac-admins).
    * Write for [@fac-team](https://github.com/orgs/GSA-TTS/teams/fac-team).
* Avoid granting permissions to individuals whenever possible so that team changes are reflected across all of our repositories.
* Set up CI/CD for changes (CM-3)