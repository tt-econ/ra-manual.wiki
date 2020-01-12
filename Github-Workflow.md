By default, we follow the [Github Flow](https://guides.github.com/introduction/flow/) workflow model. All work on a task happens in a separate repository *branch*. When work is done, the assignee issues a *pull request* which may include a request for peer review. Once review (if any) is complete, the changes are *merged* back to the master branch and the final comment / deliverable are posted.

In some cases, we may use simpler workflows -- for example skipping the branch/merge steps and just committing directly to `master`. See the [Exceptions](https://github.com/ttecon/ra_manual/wiki/Github-Workflow#exceptions-to-standard-workflow) section below.

## Branch

The assignee should create a new branch using `git branch` or `git checkout -b` on the command line, by clicking the "add branch" icon in the Github desktop client, or by creating the branch on the repository's Github page.

The task branch should be named `TASK-XXX-description`, where `TASK` is the JIRA project key and `XXX` is the JIRA task number and `description` is a version of the task title (e.g., `PROJ-123-update-appx-figures`). The description can be more compact than the task title itself but should be descriptive enough that other team members can understand what is being worked on in the branch.

For complex tasks, additional branches can be made off of the main task branch. These should be named `TASK-XXX-description/sub-branch-description` (e.g., `PROJ-123-update-appx-figures/refactor`) These sub-task branches should be merged into the main task branch before the main task branch is merged back to the master branch.

## Commit

All commits related to a task should be made to the task branch(es).

Commits should normally involve changes to code in only one [module](https://github.com/ttecon/template/wiki/Repository-Structure#modules). 

Any commit that involves changes to code should happen immediately after running a directory's build script (`make.py`). If you do not wish to run all components of a directory you can comment out those components in `make.py` before running it. Exceptions to this rule can be made for minor edits that do not affect the substance of the code (e.g., editing a comment) or in cases where you wish to commit work in progress that is not ready to run; in these cases, your commit message should indicate that the build script was not run (e.g., "make.py not run on this commit"). 

Commits of the following types must follow complete runs of `make.py` with nothing commented out: (i) anything merged to `master`; (ii) any commit that defines a final task deliverable; (iii) the final commit before a pull request.

Every commit must have a commit message whose first line has the form `TASK-X: Description of commit` where `TASK` is the JIRA project key and `X` is the task number (e.g., "PROJ-123: Add first appendix figure"). All our Github projects are synced with JIRA, which means that TASK-X in JIRA will pick up the commit in the `Development` section.

Crafting good commit messages is crucial to the history of work on a project being clear and readable. They should describe the purpose of the commit, and not be redundant with what Git is already recording ("Update code" or "Modify slides.lyx" are redundant; "Refactor estimate() function" and "Add robustness figure to slides" are better). They should be written in sentence caps, use the imperative mood, and not end in a period ("PROJ-123: Revise abstract") not ("PROJ-123: abstract."). [This post](https://chris.beams.io/posts/git-commit/) by Chris Beams has an excellent discussion of what makes a good commit message.

## Pull Request

When work on a task is complete, the assignee should create a pull request by selecting the task branch on the `code` tab of the repository's Github page then clicking `New Pull Request`. 

The title of the pull request should be `PR for TASK-X: original_task_title` where `TASK` is the JIRA project key and `X` is the task number (e.g., "PR for PROJ-123: Update appendix figures").

If a task requires peer review, the assignee should select the reviewer's from the pull request page on Github.

The description / first comment of the pull request should begin with a line that says `#Submit TASK-X` where `X` is the number the Github task number (e.g., "#Submit PROJ-123"). Subsequent lines of the description can be used to provide instructions (if any) to the peer reviewer.

The pull request should be assigned to the assignee of the original task.

## Peer Review

Any task that involves substantial changes to code should be peer-reviewed by at least one other team member, typically an RA. It is ultimately up to the assignee's discretion whether or not to send the task for peer review.

The pull request description should @-reference the peer reviewer and provide instructions that define the scope of the peer review along with any information the reviewer will need to execute it efficiently.

The job of the peer reviewer is to verify that:
   *  The deliverable is clear, complete, and conforms to the standards
   *  Files committed to the repository conform to our organizational and code style rules 
   *  Empirical and theoretical results are clear and appear correct

It is not typically the job of the peer reviewer to go over every detail of the output and every line of code. While commenting on fine points of code style from time to time is fine, for example, this should not be the primary content of the peer review. When requesting peer review the assignee can request feedback in addition to the above: e.g., particular code or results that need a careful check. 

All peer review comments should be made on the pull request itself, not on the original task. Revision to the code and other files in the repository as part of the peer-review process shall be made in the original task branch (`TASK-XXX_description`). The pull request will automatically track changes made in the branch.

## Merge

When peer review is complete, the output is finalized, and task-specific content like the `/task/` subdirectory has been deleted, the task branch should be merged back to `master` using a [__squash__ merge](https://help.github.com/articles/about-pull-request-merge-squashing/). You can normally perform this merge automatically from the pull request page on Github.

Once the merge is complete, you should delete the task branch. 

## Exceptions to Standard Workflow

**No task branch:** It is permissible to skip the step of creating a task branch and commit changes directly to `master` when all of the following are true:
- The task is small in scope and will involve no more than a few commits
- No one else is likely to be working on the same content at the same time
- All commits follow complete runs of `make.py`

Separately, for some projects / repositories, we may decide to use a simplified workflow where we commit everything to `master` by default. This could happen, for example, if some co-authors are unfamiliar with `git` and prefer the simpler workflow. In such cases, we need to pay attention to avoid cases where many people will be working on the same content at the same time. We also impose a strict rule that all commits follow complete runs of `make.py`.

**No pull request:** It is permissible to skip the step of creating a pull request if a task does not require pull review and no changes will be merged back to the master branch.

**No peer review:** It is permissible to skip the peer review step when the assignee is confident the output is correct and the task involves no changes or only minor changes to code that is being merged back to the repository.
