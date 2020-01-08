We organize all of our work around JIRA tasks. This allows us to organize and track what is happening on a project, and also provides a durable, replicable record of the work for future reference.

Every task has a reporter (the person who created it) and one or more assignees (the person(s) who will execute it). The reporter chooses the assignee when the task is created.

## Scope

A task is a discrete, well-defined unit of work on a project. Normally this means that a task should not be more than a couple of weeks' worth of work, and should not be open for more than a month or two.

Tasks are too broad if they become open-ended and end up mixing multiple work threads. "Write the follow-up paper" or "Do the analysis" are usually not good tasks (unless the project is very small). Sometimes a task that started with a manageable scope will grow as the project expands or new questions arise. At this point, it is a good idea to carve off subparts into separate tasks and close the original task with an interim summary.

Tasks should not be opened until the assignee is ready to work on them actively (or will be soon). To-do items that we plan to work on in the future should be placed on a project outline in a special JIRA task.

If work stops on a task for any reason and is not expected to resume soon, the task should be closed with an interim summary. If we plan to continue work later this can be noted on the project outline along with a link to the original task.

## Title

The task title should be descriptive enough that somebody looking back at it later will be able to understand what the purpose of the task was and how it fits into the larger context. It should use the imperative mood, and not end in a period ("Revise main figure") not ("main figure.").  [This post](https://chris.beams.io/posts/git-commit/) by Chris Beams has an excellent discussion of what makes a good Git commit message; the same principles apply to good task titles as well.

Good titles: 
* Revise abstract 
* Add 2016 data to main robustness figure 
* Run bootstrap for IV regressions 

Bad titles:
* abstract 
* Robustness 
* Incorrect inputs causing error. 

## Description

The task description should state the goals of the task clearly. Like the title, it should usually be written in imperative mode. The description should be precise enough that a third party can judge whether the task was completed or not. It should include enough explanation and context that someone who is not intimately familiar with the other work going on at that moment can understand it clearly -- remember that we will often be returning to these tasks many months or even years later and trying to understand what was going on. If a task relates directly to one or more other issues, this should be stated in the description with a link to the other issue(s), which JIRA provides a way to handle.

The same principles regarding hyperlinks, @-references, etc. in the discussion of [comments](https://github.com/ttecon/ra_manual/wiki/JIRA-Tasks#comments) below apply to issue descriptions as well.

Good description:
```
Following [TASK 22], re-run the analysis on the Sherlock cluster to see if that improves performance.
* Run a minimal version of the base model on the Sherlock node `alpha`
* Test the subsampling procedure on the `alpha` node
* Run a minimal version of the base model on Sherlock's actual computing nodes.
* Test the subsampling procedure on Sherlock's actual computing nodes

Document necessary code changes to implement politext code on Sherlock and potential bottlenecks. 
In the long term we want to migrate politext computing to Sherlock and this issue is a first step toward that.
```

Bad description
```
Redoing everything on Sherlock including the subsampling. Remember we want alpha not only the regular nodes.
```

## Comments

Comments in JIRA task threads are the main way we communicate about our work. 

You can add comments to the thread in a browser or by replying to a notification email about the issue. 

You (the assignee) should post comments regularly summarizing progress. The comment threads are your real estate and you are free to include updates as often as you find useful. Preliminary output, "notes to self," etc. are fine. *No issue should be left for more than two weeks without a comment updating the status*, even if the comment only says: "Have not done any work on this issue in the last week".

If you have a question that requires input or attention from another lab member that is not the task reporter, you should write a comment, including an '@' reference, that makes clear exactly what input is needed. E.g., '@linhto, Where would you like me to store the data files?' Users should keep email notifications for '@' references turned on. Anyone who is not the assignee of a task will assume by default that comments not @-referencing them do not require their attention.

It is up to the you to judge the optimal time to request feedback from the reporter (or PIs on the project, etc.). You should usually not send results until you have spent some time making sure they are correct and make sense. When you do request feedback, you should provide a clear and concise summary making clear the situation and exactly what input you need. At the same time, you should not feel shy about requesting feedback when you are confident it will be efficient and valuable.

If you have an important interaction about a task outside JIRA -- in person, over video chat, etc. -- add a comment to briefly summarize the content of that interaction and the conclusions reached. 

Any reference to a JIRA task in a comment thread, email, etc. should be hyperlinked to the task itself. Within JIRA, JIRA automatically converts a task reference by PROJECTKEY-# to a hyperlink to the # task in the right project.

Any reference to a file, directory, paper, or webpage should be hyperlinked to a permanent URL. [This page](https://help.github.com/articles/getting-permanent-links-to-files/) has instructions for getting permanent URLs for files in Github repositories. Links to Dropbox files and directories can be copied from the web or desktop client.


## Deliverable

*Every task must conclude with a reproducible deliverable*

It is up to you (the assignee) to judge when the objectives in the task description plus any issues that have come up in the comment stream have been resolved. As a rule, you do not need to request confirmation of this from the reporter (or PIs on the project).

Each task should have a final deliverable containing all relevant results. The form of the deliverable may be any combination of:
  - Content added to the draft, slides, etc. in the repository
  - A PDF or markdown file
  - A summary in the final comment in the issue thread


The final comment at the time a task is closed should include a clear, revision-stable pointer to the deliverable -- usually a link along with additional information if needed (e.g., relevant page / table / figure numbers in the draft).

The deliverable must be self-contained. It should usually begin with a concise summary of the task goal and the conclusions (e.g., answer to an empirical question), followed by supporting detail. A user should be able to learn all relevant results from the deliverable without looking back at the comment thread or task description. 

By default, we produce PDF / markdown deliverables inside the repository following the same rules we use to produce papers, slides, etc. Code and documents that are specific to the issue and that we will not want to carry forward in the repository after the issue is complete can be created in the issue [branch](https://github.com/ttecon/ra_manual/wiki/Workflow#branch) and then deleted before merging back to master. Such files are normally placed in a separate subdirectory called `/issue/` at the top level of the repository. [Permanent links](https://help.github.com/articles/getting-permanent-links-to-files/) to deliverables in the `/issue/` subdirectory will continue to work even after the directory is deleted.

The deliverable must contain enough information that another user could replicate its results. For figures, tables, or other results produced by code, a user should be able to identify the relevant code and reproduce the output. This will usually be automatic when the output is produced inside the repository. For output produced by hand (e.g., literature reviews, manual calculations) the deliverable should include enough information about the steps performed that a user could have a decent shot at repeating them.

## JIRA Workflow

- Account creation: After setting up a username from the invitation email, please visit this [JIRA link](https://ttecon.atlassian.net/secure/ViewProfile.jspa?name=<username>), replacing <username> with your username, and upload an avatar. You can either use any picture of your choice or use a letter avatar from [this Dropbox folder](https://www.dropbox.com/sh/9q3h2ro710kvg5p/AABHjLE7-QVJJLzcEgLUG1-Ra?dl=0).

- Task roles in the workflow:
-- The Assignee is responsible for ensuring the completion of the task. The Assignee should hit the "Start" button at the top of a task page when work on a task begins to move the status of the task from "Open" to "In Progress." The Assignee should hit the “Submit” button at the top of the page when a task is ready to be "Under Review." 
-- The Reporter is responsible for making the decision to close (“Accept”) or re-open (“Revise and Resubmit”) a task. The Reporter is expected to leave a comment to explain what revisions are necessary for the task to be completed. The Reporter may also choose to leave a comment when closing a task.
–- The "Shelve" option is used to when a task is temporarily on hold, by moving a task that is “In Progress” back to the status "Open."

- The Assignee is expected to use the Time tracking function to log their working hours regularly.

- For each day that the Assignee does work on a task, it is required that they update Jira. This should be in the form of both task comments and time-tracking work logs.
