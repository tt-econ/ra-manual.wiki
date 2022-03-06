## General principles

- All Qualtrics surveys should aim to be clear but concise, free of typos, and use simple language. This requires multiple rounds of editing. 

- We want to maximize the response quality and therefore always add all appropriate checkpoints (see below).

- The Preview feature should be used extensively when editing a survey. One can preview a Block, or a question individually to see how they may look, but it is important to preview the whole survey to see if embedded Javascript and other features work correctly.

- It is important to take the survey multiple times yourself to catch any quality concerns.

- See some suggestions from [GitLab](https://about.gitlab.com/handbook/engineering/ux/qualtrics/), some of which are covered below.


## Components required

All Qualtrics surveys should have the following components:

- A Captcha block at the beginning of the survey

- A Consent block:
  - In the Consent question, "I do not consent" is presented first, and "I consent" is presented second.
  - In this block, also include a "Meta info" question to record the user's browser info. Call this question `browser_info`.

- A [honeypot](https://about.gitlab.com/handbook/engineering/ux/qualtrics/)

- All questions should have "Force response" on
  - One possible exception is when we ask an end-of-survey feedback open-ended question.

- All questions should have a clear name (not `Q[XX]`)

- A timer for every page: The timer should be named `timer_[page name]` to connect it to the appropriate page.

## Security features

- Enable all [fraud detection features](https://www.qualtrics.com/support/survey-platform/survey-module/survey-checker/fraud-detection/): Prevent multiple submissions, Bot detection, Security scan monitor, and RelevantID.

- Add a *required* choice question that checks respondent's attention and logic. For example, directly state which answer they should choose or ask which year it is.

- Add illogical options to multiple-choice questions. For example, in the question “Which of these tools do you use for code review?” add an illogical option like `[ ] Tanuki Code`.

- Ask the same *required* question at two separate points of the survey. Try to use a simple multiple-choice question that people can easily answer. For example, their job title or their team size.

- Use the [Response Quality feature](https://www.qualtrics.com/support/survey-platform/data-and-analysis-module/data/response-quality-functionality/) which automatically flags responses based on a number of criteria. The results are in the [Response Quality report](https://www.qualtrics.com/support/survey-platform/data-and-analysis-module/data/response-quality-functionality/#ViewingResponseQuality).
