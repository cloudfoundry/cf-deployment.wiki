# Before you begin
As a PM, you should have already completed acceptance on delivered stories from the backlog. If you haven't, pause and go to [Acceptance Testing](), else continue. 

# Brief
The goal of this guide is to help you create a new CF-Depolyment public release. Please free to suggest changes based on your experience with the guide.

### CF-Deployment
**CF-Deployment** contains a canonical BOSH deployment manifest for deploying the Cloud Foundry Application Runtime by relying individual component releases. More info here [CF-Deployment Repo](https://github.com/cloudfoundry/cf-deployment).

# Release Process
Component teams (aka feature teams) make changes to either the main manifest file or feature manifest files (also called **ops file**). Component teams submit PRs, which are reviewed by RelInt team. Once the changes are merged, it is run through [CF-D pipeline](https://release-integration.ci.cf-app.com/teams/main/pipelines/cf-deployment). Once they are successful, they become eligible for a release.

> :bulb: Each change is pushed to top of the release-candidate branch

## Release cadence
RelInt publishes a new release (with a release note) every other week, assuming there are new changes for a release.

## Overview

After completing these steps, you will have the following:

1. A published release note with version #.
2. Master tagged with release version #.

> :point_right: Please ensure you have full access to CF-Deployment [repository](https://github.com/cloudfoundry/cf-deployment/). If not, please check with the team anchor.

## Step 1
In this step we will check if we have new changes to release.

1. Goto CF-Deployment [releases repo](https://github.com/cloudfoundry/cf-deployment/releases) and click on **Draft New Release**.
2. In a separate tab, goto CF-Deployment [concourse pipeline](https://release-integration.ci.cf-app.com/teams/main/pipelines/cf-deployment) and search for `release-notes-template` job and then click on the green tile (also called `job`).
2. Click on `generate-cf-deployment-release-notes-template` tile (also called `task`), which should expand and print out a release note template. See screen shot below.
3. Select and copy everything from line that starts with `## Notices` to the bottom of the screen into the **Description** field of the release form that we opened in the first step. We will make edits to the description field through the guide.
4. Leave the **Tag version** and **Release Title** fields empty. We will fill them in the last step. Click on **Save Draft** (and NOT **Publish release**. we will publish in the last step).

> :bulb: The task `release-notes-template` looks at the commit history and prints out a markdown version all the changes that made it through to release-candidate e.g. new ops files or updated ops files, stemcell bumps etc. Nice, huh!

<kbd>
[[relint-rel-note-task-details.png]]
</kbd>


## Step 2

1. Goto [compare master to release](https://github.com/cloudfoundry/cf-deployment/compare/master...release-candidate) view. The goal is to review the new commits in release-candidate that will be merged into `master`.

Look for PRs that change `cf-deployment.yml` and ops files changes.

> ### Special note on commits
> Most commits are associated with a PR, which contain detailed information from the PR author such as what is the change, why the change was made and most importantly how they want it to be described in the release note e.g. [PR](https://github.com/cloudfoundry/cf-deployment/pull/724).

2. Read through each commit, find out their corresponding PRs and try to summarize the changes in the release notes. It is critical that we highlight changes to ops files.

> :warning: Step 2.1 is to only view the differences and not actually create a PR in GitHub. Our jobs will automatically do the merge and tagging.

## Step 3
In this step, we will decide on the type of version change.  More details on what we consider major, minor and patch changes are [here](https://github.com/cloudfoundry/cf-deployment/blob/master/texts/versioning.md).

> ### Special note on versioning
> Please read [semantic versioning](https://semver.org) if you're aren't familiar with semantic versioning. A semantic version includes 3 parts - major.minor.patch e.g. 2.1.0. If the new changes **aren't** compatible with previous versions, then we bump the major version e.g. 2.1.0 => 3.0.0. If the new changes **are** compatible with the previous versions, then we bump the minor version only e.g. 2.1.0 => 2.2.0. We don't usually bump patch versions.

### **Examples of breaking changes:**
Listed below are scenarios that are considered as a breaking change. Review each commit/PR against the list.

- Changed name of a job or instance group,
- Moved a job to a different instance group,
- Deleted a job or instance group,
- Changed the name of a credential,
- Requires out-of-band manual intervention on the part of the operator,
- Removed Ops-file (e.g. from `./operations/` or `./operations/experimental` folders).

| Commits      | Version change | Next step |
| ------------ | -------------- |---------- |
| Have one or more breaking changes       |  Increments major version e.g.`<major+1>.0.0`  | Follow **Major Release** section in Step 4                            |
| do not have breaking changes    | Increments minor version e.g.`<major>.<minor+1>.0`           | Follow **Minor Release** section in Step 4                    |


## Step 4
In this step we will assign a new version # to the release.

### Verify the release using pm acceptance

`relint-envs/environments/pm/acceptance`

`cf api --skip-ssl-validation https://api.relint-acceptance.cf-app.com`

### Major Release
If there are breaking changes, then,

1. Goto [CF-D concourse task](https://release-integration.ci.cf-app.com/teams/main/pipelines/cf-deployment).
2. Search and click on the job `ship-it-major`.
3. Click on **+** on the top right and watch the build execute.
4. Once successfully completed, note down the version # it prints out e.g. 7.0.0 (see screen shot below).

> :warning: Major and minor release are mutually exclusive. So if you have completed a major version release, then ignore the `Minor Release` section below.

<kbd>
[[ship-it-minor-sc.png]]
</kbd>

### Minor Release
If there are no breaking changes, then

1. Goto [CF-D concourse task](https://release-integration.ci.cf-app.com/teams/main/pipelines/cf-deployment).
2. Search and click on the job `ship-it-minor`.
3. Click on **+** on the top right and watch the build execute.
4. Once successfully completed, note down the version # it prints out e.g. 6.8.0.

## Step 5
In this step, we will finally publish the release note.

1. Goto [releases section](https://github.com/cloudfoundry/cf-deployment/releases) of the CF-Deployment repo. You should see your draft release note that was created in Step 1.
2. Copy the version from Step 4 into **Tag version** and **Tag release**.
3. Finally, click on the **Publish Release** button.

4. Post a notice in `#cf-deployment, #release-integration` in Cloudfoundry slack workspace and `#cf-relint, cf-deployment and #cf-eng` in Pivotal slack workspace. Use the message below to get started and feel free to use emojis!!
   ``` 
     CF-Deployment vX has been released.
     Please refer to the release notes for breaking changes: https://github.com/cloudfoundry/cf- 
     deployment/releases/tag/vX.0.0
   ```


Congrats on your release! Go get a cronut with caramel topping!!!


# Resources used in this guide

* [CF Tracker](https://www.pivotaltracker.com/n/projects/1382120)
* [CF-Deployment Repo](https://github.com/cloudfoundry/cf-deployment)
* [CF-D concourse](https://release-integration.ci.cf-app.com/teams/main/pipelines/cf-deployment)
* [Semantic Version](https://semver.org)

 
 