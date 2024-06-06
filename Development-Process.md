main dev work is done on feature branches
Branches must be prefixed according to their nature:

feature/* - for implementing user stories
fix/* - for fixing bugs that appeared in the main branch
chore/* - any small change without any impact on the software
Branch Name:

MUST contain : Issue ID in the format #XXX
MUST contain: Subject of issue (Abbreviation of JIRA summary without using spaces / use "-" to connect) 

## Good practices

```` 
feature/#999-arc42-documentation
 
chore/#563-preparation-moving-repository-to-tractus-x
 
fix/#666-fix-npe-in-processing
````

## HOTFIX / FIX : Creating a hotfix/fix for previously released versions

* To create a fix for an already release version, proceed as following:
* Create a branch from the tag you want to provide the fix for. (Use the branch naming convention mentioned above)
** Implement your fix on a separate branch (Branch has prefix fix/)
* Create a GitHub Release with
** target is your fix branch
** tag is the new fix version (e.g. when creating a fix for 2.0.0, tag will be 2.0.1)
** Title is the new version
** add changelog entry in CHANGELOG.md
* Create a PR from your hotfix branch to main

## Changelog 
* Best practice https://keepachangelog.com/en/1.0.0/[keepachangelog.com]
* Add release notes for new version in [CHANGELOG.md](http://changelog.md/)     
* Features of your product(s) or component(s), available for market entry
* Please provide minimum 5 to maximum 10 key feature descriptions
* Use category “ADDED” as per good practice
* Known knowns as of the baseline of our recent Gate4 reviews
(for example these can be unresolved bugs (also medium ones) or SEC weaknesses etc.)
* Put yourself into the position of an “external” customer/user of your software and focus on what is worth mentioning
(if anything)
* Create a category „KNOWN KNOWNS“ if applicable
* Make sure, your [Changelog.md](http://changelog.md/) fully correlates to your market-entry version

## Release Numbering

IRS using semantic versioning three-part version number. https://semver.org/
![image](https://github.com/eclipse-tractusx/item-relationship-service/assets/100209308/ab45fde7-2daf-43ca-b124-6cfdc6ffe87e)

### Major Release

* If there are any incompatible API changes.
* Changes with high impact 
* Contains new features and changes with critical business impact.
* Full regression tests are covered. 

### Minor Release

* Add functionality in a backwards compatible manner
* Features (backwards compatible has to be ensured)
* Minor release does not add features or changes with critical business impact.
* Regression impact should be low. 
* No training effort necessary 
* INT Test environment should be stable. No changes on depending on systems required. No changes on consumer side necessary. 
* Operational risks should be low. 

### Bug fix / Patch Release

* Backwards compatible bug fixes
* Bug fixes and Hotfixes
* Covers Bug fixes and changes with no critical business impact. 
* No changes on depending on or consuming systems required. 
* INT Test environment should be stable. No changes on depending on systems required. No changes on consumer side necessary. 

### Tag 

* Defined software state. 

## Release process steps
(each step relies on the successful execution of its predecessor)

| | Step | Description | Action | 
|---|---|---|---|
| 1 | Add release notes for new version in [CHANGELOG.md](http://changelog.md/) | Format: https://keepachangelog.com/en/1.0.0/ 
This will then be used by the release workflow to fill the GitHub release description as well as calculate the Helm version to be released.| Manual | 
| 2 | Create Git tag | This is what triggers the whole automated process. Naming convention: semantic versioned, major.minor.bugfix, e.g. 1.2.3   | Manual |   
| 2.1 | Build application, execute unit tests and push Docker image | https://github.com/eclipse-tractusx/item-relationship-service/actions | Automated| 
| 2.2 | Create GitHub release | Use the information from CHANGELOG.md to fill in the GitHub release description | Automated | 
| 2.3 | Release Helm charts | A PR is automatically prepared to increase the Helm chart version and use the newly released IRS version. For this step, it is necessary that the new Helm chart version is already defined in the CHANGELOG.md. | Automated | 
| 3 | Accept and merge PR for Helm release | This will trigger the next workflows and release the Helm chart. | Manual | 