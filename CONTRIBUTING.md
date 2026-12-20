# Contributing to CivicLens

## Reproduce the problem

Use the [local setup](README.md#local-development-setup) with fictional residents, addresses and reports. Pick one role to start with and describe what the next person in the workflow should see.

## Check the change

For dashboard or mobile changes, run `npm test -- --runInBand` in `civiclens-admin` or `civiclens-mobile` after installing dependencies. For a reporting change, create a sample issue and check the resident timeline after a field update. Record which roles and network conditions you tested.

## Open a pull request

Keep each change focused on one outcome. Fold temporary logging and retry commits into the change before review. Keep independent fixes separate.

Give the commit a short action title such as **Keep a queued report when sync times out**. Explain why the old behavior caused problems and how you verified the change. Include any checks you could not run.

Remove credentials and identifying data from examples, screenshots and logs. Report suspected secrets privately to the maintainer.
