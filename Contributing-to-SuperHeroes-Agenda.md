Contributing to SuperHeroes-Agenda
So you're interested in giving us a hand? That's awesome! We've put together some brief guidelines that should help you get started quickly and easily.

There are lots and lots of ways to get involved, this document covers:

* raising issues
* * bug reports
* * feature requests
* * change requests
* working on Popcorn Time core
* submitting pull requests
* translation
Report a bug
If you're about to raise an issue because think you've found a problem with SuperHeroes-Agenda, or you'd like to make a request for a new feature in the codebase, or any other reason… please read this first.

The GitHub issue tracker is the preferred channel for bug reports, feature requests, change requests and submitting pull requests, but please respect the following restrictions:

Please search for existing issues. Help us keep duplicate issues to a minimum by checking to see if someone has already reported your problem or requested your idea.

Please do not use the issue tracker for personal support requests.

Please do not troll issues. Keep the discussion on topic and respect the opinions of others.

Bug Reports
A bug is a demonstrable problem that is caused by the code in the repository. Good bug reports are extremely helpful - thank you!

Guidelines for bug reports:

Use the GitHub issue search — check if the issue has already been reported.

Check if the issue has been fixed — try to reproduce it using the latest master or look for closed issues.

Include a screencast if relevant - Is your issue about a design or front end feature or bug? The most helpful thing in the world is if we can see what you're talking about. Use LICEcap to quickly and easily record a short screencast (24fps) and save it as an animated gif! 

Use the Bug Report template below to start creating a bug report with the template automatically
A good bug report shouldn't leave others needing to chase you up for more information. Be sure to include the details of your environment.

Template Example :

Short and descriptive example bug report summary (title)

### Environment

The OS environment in which the issue occurs. Android's version and what device are you using: smartphone, tablet, android Tv. Make and model of the device

### Steps to Reproduce
If suitable, include the steps required to reproduce the bug.

1. This is the first step
2. This is the second step
3. Further steps, etc.

Any other information you want to share that is relevant to the issue being reported. Especially, why do you consider this to be a bug? What do you expect to happen instead?

### Technical details:

* SuperHeroes-Agenda Version: stable 0.X.X
* Downloaded from: xxxxxxxx
* OS: ANDROID 4.3

Feature Requests
Feature requests are welcome. Before you submit one be sure to have:

Read the Roadmap and Planned Features listing, use the search and check the feature hasn't already been requested.

Please provide as much detail and context as possible, this means explaining the use case and why it is likely to be common.

Change Requests
Change requests cover both architectural and functional changes to how SuperHeroes-Agenda works. If you have an idea for a new or different dependency, a refactor, or an improvement to a feature, etc - please be sure to:

Use the GitLab search and check someone else didn't get there first
Take a moment to think about the best way to make a case for, and explain what you're thinking. Are you sure this shouldn't really be a bug report or a feature request? Is it really one idea or is it many? What's the context? What problem are you solving? Why is what you are suggesting better than what's already there? Does it fit with the Roadmap?
Submitting Pull Requests
Pull requests are awesome. If you're looking to raise a PR for something which doesn't have an open issue, please think carefully about raising an issue which your PR can close, especially if you're fixing a bug. This makes it more likely that there will be enough information available for your PR to be properly tested and merged. To make sure your PR is accepted as quickly as possible, you should be sure to have read all the guidelines on:

code standards
commit messages
cleaning-up history
not breaking the build
Need Help?

If you're not completely clear on how to submit / update / do Pull Requests, please check out our in depth Git Workflow guide for Popcorn Time.

Translation
For translations please go to: Transifex

Working on Popcorn Time Core
Pre-requisites:

Node 0.10.x
Installation / Setup Instructions
Check you have the pre-requisites listed above!
Clone the git repo
cd into the project folder
Run npm install -g grunt-cli bower - to make it possible to run grunt commands
complete documentation.

Updating with the latest changes
Pulling down the latest changes from master will often require more than just a pull, you may also need to do one or more of the following:

npm install - fetch any new dependencies
grunt stylus - rebuild the css files
Key Branches & Tags
0.4.0 is the bleeding edge development branch. All work on the next release is here.
Contributor License Agreement
By contributing your code to Popcorn Time you grant the Popcorn Time Foundation a non-exclusive, irrevocable, worldwide, royalty-free, sublicenseable, transferable license under all of Your relevant intellectual property rights (including copyright, patent, and any other rights), to use, copy, prepare derivative works of, distribute and publicly perform and display the Contributions on any licensing terms, including without limitation: (a) open source licenses like the MIT license; and (b) binary, proprietary, or commercial licenses. Except for the licenses granted herein, You reserve all right, title, and interest in and to the Contribution.

You confirm that you are able to grant us these rights. You represent that You are legally entitled to grant the above license. If Your employer has rights to intellectual property that You create, You represent that You have received permission to make the Contributions on behalf of that employer, or that Your employer has waived such rights for the Contributions.

You represent that the Contributions are Your original works of authorship, and to Your knowledge, no other person claims, or has the right to claim, any right in any invention or patent related to the Contributions. You also represent that You are not legally obligated, whether by entering into an agreement or otherwise, in any way that conflicts with the terms of this license.

The Popcorn Time Foundation acknowledges that, except as explicitly described in this Agreement, any Contribution which you provide is on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING, WITHOUT LIMITATION, ANY WARRANTIES OR CONDITIONS OF TITLE, NON-INFRINGEMENT, MERCHANTABILITY, OR FITNESS FOR A PARTICULAR PURPOSE.