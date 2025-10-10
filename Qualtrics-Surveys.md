## General principles

- All Qualtrics surveys should aim to be clear but concise, free of typos, and use simple language. This requires multiple rounds of editing. 

- We want to maximize the response quality and therefore always add all appropriate checkpoints (see below).

- The Preview feature should be used extensively when editing a survey. One can preview a Block, or a question individually to see how they may look, but it is important to preview the whole survey to see if embedded Javascript and other features work correctly.

- It is important to take the survey multiple times yourself to catch any quality concerns.

- Variable names and variable values should be sensible, and consistent, to ensure the code does not have to change.

- See some suggestions from [GitLab](https://handbook.gitlab.com/handbook/product/ux/ux-research/surveys/qualtrics/), some of which are covered below.


## Components required

All Qualtrics surveys should have the following components:

- A Captcha block at the beginning of the survey

- A Consent block:
  - In the Consent question, "I do not consent" is presented first, and "I consent" is presented second.
  - In this block, also include a "Meta info" question to record the user's browser info. Call this question `browser_info`.

- A [honeypot](https://handbook.gitlab.com/handbook/product/ux/ux-research/surveys/qualtrics/)

- All questions should have "Force response" on.
  - One possible exception is when we ask an end-of-survey feedback open-ended question.

- All questions should have a clear name (not `Q[XX]`).
  - Recall that this name will be the variable name when we process the data
  - Make sure to check that there's no typo, or we will be stuck with typos in variable names in the code

- Recoded values should be sensible. 
  - When a value is added or removed, the recoded values may no longer go in order.
  - One should [reset the recoded values](https://www.qualtrics.com/support/survey-platform/survey-module/question-options/recode-values/#ResetRecodeValues) at the end of an edit and go over all of them to check that they make sense.

- A timer for every page: The timer should be named `timer_[page name]` to connect it to the appropriate page. Note that a block may contain several pages, depending on where the "Page breaks" are allocated.

- Individually randomly generated Completion Code should all have the same format: For example, all start with "T7" and end with the letter T, with 7 digits in between.

## Security features

- Enable all [fraud detection features](https://www.qualtrics.com/support/survey-platform/survey-module/survey-checker/fraud-detection/): Prevent multiple submissions, Bot detection, Security scan monitor, and RelevantID.

- Add a **required** choice question that checks respondents' attention and logic. For example, directly state which answer they should choose or ask which year it is.

- Add illogical options to multiple-choice questions. For example, in the question “Which of these tools do you use for code review?” add an illogical option like `[ ] Tanuki Code`.

- Ask the same **required** question at two separate points of the survey. Try to use a simple multiple-choice question that people can easily answer. For example, their education or number of children.

- Use the [Response Quality feature](https://www.qualtrics.com/support/survey-platform/data-and-analysis-module/data/response-quality-functionality/) which automatically flags responses based on a number of criteria. The results are in the [Response Quality report](https://www.qualtrics.com/support/survey-platform/data-and-analysis-module/data/response-quality-functionality/#ViewingResponseQuality).

## Implementation resources

We usually distribute Qualtrics surveys through [MTurk](https://www.mturk.com) or [Prolific](https://www.prolific.co).

### MTurk:

- [How to Pay Bonuses in Bulk on Amazon Mechanical Turk (MTurk) for Mac Users](https://www.appstate.edu/~mcevoydm/BulkBonusMTurk.pdf)

- [Guide to running MTurk experiments](https://docs.google.com/document/d/17HgAWTeI6qZl8vzXzXXjQFKFTDcrR_ggbuP0eYqK2EE/edit)

- [Best practices for managing Workers in follow-up surveys or longitudinal studies](https://blog.mturk.com/tutorial-best-practices-for-managing-workers-in-follow-up-surveys-or-longitudinal-studies-4d0732a7319b)

### Prolific

Some of the above guides should apply to Prolific as well. Additionally, Prolific provides its own resources.

- [Improve data quality](https://blog.prolific.co/how-to-improve-your-data-quality/)

- [Qualtrics integration](https://researcher-help.prolific.co/hc/en-gb/articles/360009224113-Qualtrics-Integration-Guide)
  - Prolific suggests using their pre-generated code as Completion Code for all subjects in the same survey. However, this may cause subjects to share this information.
  - Instead, we will still use our own individually generated ID as the Completion Code (see above for an example of the format of our Completion Code).
  - This means that we want to go into the Survey Flow, choose the "End of Survey" box at the very end, choose Customize, select "Override Survey Options", and choose "Redirect to a URL ...". Paste the following URL in `https://app.prolific.co/submissions/complete?cc=${e://Field/RandomID}` to tell Prolific that the generated RandomID is going to be used as the completion code for that user.

- [Set up longitudinal/multi-part study](https://researcher-help.prolific.co/hc/en-gb/articles/360009222733-How-do-I-set-up-a-longitudinal-multi-part-study-)

- Prolific has its own guidelines for "fair" attention checks and explains its [policy](https://researcher-help.prolific.co/hc/en-gb/articles/360009223553-Prolific-s-Attention-and-Comprehension-Check-Policy) on its website.
  - Even when we do not remove users who violate other types of attention checks, we should be mindful to only use the ones that Prolific approves given the expectations of their subjects.
  - This includes making sure that attention checks that ask for demographic information should correspond to the exact wording in Prolific demographics questions, and that they should not span across two different screens.