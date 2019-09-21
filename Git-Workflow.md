The general process for working with Polly is:

1. [Fork](http://help.github.com/forking/) on GitHub
1. Make sure your line endings are [[correctly configured|Fix your line endings!]]
1. Clone your fork locally
1. Configure the upstream repo (`git remote add upstream git://github.com/App-vNext/Polly`)
1. Switch to the latest development branch (eg vX_Y_Z, using `git checkout vX_Y_Z`)
1. Create a local branch from that (`git checkout -b myBranch`). 
1. Work on your feature
1. Rebase if required (see below)
1. Push the branch up to GitHub (`git push origin myBranch`)
1. Send a Pull Request on GitHub - the PR should target (have as base branch) the latest development branch (eg `vX_Y_Z`) rather than `master`.

You should **never** work on a clone of master, and you should **never** send a pull request from master - always from a branch. The reasons for this are detailed below.

## Learning Git Workflow
For an introduction to Git, check out [GitHub Guides](https://guides.github.com/). For more information about GitHub Flow, please head over to the [Understanding the GitHub Flow](https://guides.github.com/introduction/flow/index.html) illustrated guide, both by the awesome people at GitHub.

## Handling Updates from Upstream/vX_Y_Z

While you're working away in your branch, it's quite possible that the upstream target branch may be updated. If this happens you should:

1. [Stash](http://git-scm.com/book/en/v2/Git-Tools-Stashing-and-Cleaning) any un-committed changes you need to
1. `git checkout vX_Y_Z`
1. `git pull upstream vX_Y_Z`
1. `git rebase vX_Y_Z myBranch`
1. `git push origin vX_Y_Z` - (optional) this this makes sure your remote vX_Y_Z is up to date

This ensures that your history is "clean" i.e. you have one branch off from `vX_Y_Z` followed by your changes in a straight line. Failing to do this ends up with several "messy" merges in your history, which we don't want. This is the reason why you should always work in a branch and you should never be working in, or sending pull requests from, `master` or `vX_Y_Z`.

Rebasing public commits is [pure evil](http://git-scm.com/book/ch3-6.html#The-Perils-of-Rebasing), which is why we require you to rebase any updates from `upstream/vX_Y_Z`.

If you're working on a long running feature then you may want to do this quite often, rather than run the risk of potential merge issues further down the line.

## Sending a Pull Request

While working on your feature you may well create several branches, which is fine, but before you send a pull request you should ensure that you have rebased back to a single "Feature branch" - we care about your commits, and we care about your feature branch; but we don't care about how many or which branches you created while you were working on it :-)

When you're ready to go you should confirm that you are up to date and rebased with upstream (see "Handling Updates from Upstream/vX_Y_Z" above), and then:

1. `git push origin myBranch`
1. Send a descriptive [Pull Request](http://help.github.com/pull-requests/) on GitHub - making sure you have selected the correct branch in the GitHub UI!

For more information on the merits of this workflow please see RobertTheGrey's [excellent post](https://groups.google.com/forum/#!msg/fubumvc-devel/olH11f_mbk4/pGV6MqFfBSQJ) on the [Fubu MVC Development Group](https://groups.google.com/forum/#!msg/fubumvc-devel/olH11f_mbk4/pGV6MqFfBSQJ).