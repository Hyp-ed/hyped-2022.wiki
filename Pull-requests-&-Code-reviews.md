# Pull request

This part explains how you should write your code and submit it in a PR.

## Feature branch

When you start working on a new feature (usually a [task](https://github.com/Hyp-ed/hyped-2020/wiki/Our-workflow#how-work-is-structured-and-defined) or set of [subtasks](https://github.com/Hyp-ed/hyped-2020/wiki/Our-workflow#how-work-is-structured-and-defined)), do the following:
1. Checkout the most recent version of the `develop` branch
2. Create your feature branch: `git checkout -b`[`<branch_name>`](#naming-your-feature-branch)
3. Modify code, commit, and push your changes
    - If multiple people work on the same feature, use `git pull --rebase` to avoid unnecessary merge commits that would result from normal `git pull`.
4. Once ready, open a PR for your feature to be merged to `develop`

### Naming your feature branch

Think of a very short name (1-3 words) that describes the feature. This should give everyone a hint as to what the branch is about. Take your time coming up with a good name. Prepend this name with a module abbreviation as follows:
* `mgt` - Management (Heads)
* `stm` - State Machine
* `nav` - Navigation
* `tlm` - Telemetry
* `lib` - Libraries
* `mot` - Motor Control
* `sns` - Sensors
* `qa` - Quality Assurance

## Opening the PR

When opening your pull request, take your time giving it a descriptive name and a useful description. The description should provide any relevant context and background for the PR (this will usually include a ClickUp link) so it is clear what you are trying to achieve with your new code and the reviewer can check that you are actually achieving that. Make sure to keep the size of your PR down, as nobody wants to read through a super long PR. Ideally the *maximum* is somewhere around 500 lines (rule of thumb); use your best judgement.

Once you open the PR, copy the link to it from your browser and go to slack to get everyone HYPED about your cool new feature and wanting to review it; a good place to ping is `#tech-soft-prs`. It is your responsibility to ensure that all the code you contribute is readable and maintainable. But since you have just wrote it, you are the only person in the universe unable to do that. Hence you need to ask someone else the review the code and make sure that your future self will be able to understand it (as well as anyone else on the team).

# Code review

The main purpose of a code review is to **make sure the code is readable and maintainable and it does what the specification says**. Until we have a testing framework up and running, you should also check for any bugs. Afterwards, you will need to check that the tests that come with the new code check all the most common edge cases. You can also suggest changes to implementation to improve performance or code quality.

## Who should review the code?

Anyone who did not work on it. Ideally, it would be someone who either worked on related things before or who will be using the new code. This is because this person already has good context so can more easily dig into and understand the new code. That said, at the very minimum, one needs to check that the code looks good enough so if they are asked to work on it in the future, it would be easy to pick it up. This can be done by anyone.

Multiple people can review the same or different parts of a PR. Either the PR creator or reviewer(s) can ask for more (specific) people to review the PR or some part of it. To put it simply, **use common sense to achieve the [main purpose](#code-review)** above.

## What to look for when reviewing?

### Coding style

* Any inconsistencies with the [style guide](https://hyp-ed.github.io/styleguide/)
* Difficult to understand variable (or other) names
* Grammatical (English) mistakes
* Lack of comments where the code is not (and can't be made) self-explanatory
* Redundant comments (e.g. `x += 2;  // Increase x by two`)
* Confusing formatting
* Anything else that makes your life hard when trying to read and understand the code

### Programming errors

Check for common errors like:
* Possible division by 0
* Accessing arrays out of bounds
* Conditionals that are always true or always false
* Errors from copy-pasting similar portions of code
We will soon hopefully  have automated tests checking these things. You will then need to check that any new tests check all the edge cases.

## Done reviewing?

Ping the author of the PR on Slack to let them know you are done and they need to respond to your comments or merge their PR (if approved, usually not the first time around).
