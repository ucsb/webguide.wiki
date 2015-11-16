## As of 04-23-2015 the UCSB Web Standards Group has a github organization presence at https://github.com/ucsb-wsg

The ucsb-wsg is an Open Source organization allowing it to have no hosting cost fees. All subprojects must also be open source to be listed here (and Public repositories).

Initially the organization has associated with it a repository for the UCSB webguide whose legacy URL is/was http://www.ucsb.edu/webguide upon github repository creation.

## Organization, Repository Management between Co-Chairs

The github organization was created by David Gurba on 04-23-2015. Upon co-chairs vacating their position at the WSG group they must pass-on Ownership of the organization to the current WSG co-chairs.

* Github Organizations are described at https://github.com/blog/674-introducing-organizations
* The ucsb-wsg Organization settings, it's name, banner and other tweaks can modified on the org settings page https://github.com/organizations/ucsb-wsg/settings/profile
 * Orgs may also have People, Teams and Audit Logs

We invision the single ucsb-wsg organization eventually containing multiple subprojects. Co-Chairs may easily create child repositories after being affiliated with the Organization through their github user profile. To create new empty repositories for projects or Pages simply:

* For Pages simply follow these directions: https://pages.github.com/   (follow directions for "Organizations")
* for code repositories create a repository whose owner is "ucsb-wsg" and then your repository name from https://github.com/new

## Accepting Work/Changes from UCSB staff and the public

Changes to the webguide or project should be done on a Fork / Pull workflow. Only the co-chairs have access to accept changes requested on a repository.

If you simply want to **suggest a change** to the web guide, you only need to do the following:

1. Create a **new issue** describing the change (https://github.com/ucsb-wsg/ucsb-wsg.github.io/issues/)

This issue can be used to discuss the change and track work on the proposed change. Feel free to comment on other issues as well.

To actually **make a change** to the web guide:

1. Create a **new issue** describing the change (https://github.com/ucsb-wsg/ucsb-wsg.github.io/issues/)
2. Create a **fork** of the Web Guide repo (https://github.com/ucsb-wsg/ucsb-wsg.github.io)
3. On your own fork, create a **branch** with a name that references the issue (e.g. "responsive-redesign" or "broken-link-fix")
4. Do all of the work associated with the change on this branch
5. When you are finished, create a **pull request** from your branch to the master branch of the Web Guide Repo
 * Reference the issue number in the pull request title or description (e.g. "fixes #33")
6. A Co-Chair will accept the pull request

Make sure to keep your fork and the branches on your fork in sync with the Web Guide repo by continuously pulling in changes from the master branch of the main repo. This will ensure you can make cleaner merges and pull requests with few conflicts.

* In order to keep your local git repository in sync with the _upstream_** ucsb-web.github.io** repository you should follow these [Github Directions to create a remote repository for your Fork](https://help.github.com/articles/configuring-a-remote-for-a-fork/).
* Once an _upstream_ repository has been created you may _fetch_ the upstream repository to your local repository to a local branch called **upstream/master** which will mirror the live up-to-date upstream repository; which you may then _sync_ with your local master branch work, or local github issue branches. This workflow is described in the [Syncing a Fork Github Directions](https://help.github.com/articles/syncing-a-fork/).
* I forked the ucsb-web.github.io repository locally in Github. But to really test the site as work is done I created a new repository on my laptop (so I have 2 versions of the ucsb-web guide really). I sync these repositories using the above steps. You may _push_ your [laptop or desktop changes back to your github fork with a Push as described on this Github Directions page](https://help.github.com/articles/pushing-to-a-remote/).
* Lastly if you do work on a local computer for the project to test your changes. You will want to [install Jekyll using these directions from Jekyllrb](http://jekyllrb.com/).
* $ gem install jekyll; 
* $ cd my-ucsb-wsg-repo;
* $ jekyll serve;
* # => Now open a Browser window to http://localhost:4000 to see site and your changes.