# loop-evals

The trunk eval repository for the agentic loop: a change is implemented against `main` as one
pull request, and its issue closes when that lands.

Whether a pull request merges unattended or waits for a person is set stage by stage in
`.agentic/profile.yml` (`branching.autoMerge`). Here it is off, so each pull request waits for
a person.
