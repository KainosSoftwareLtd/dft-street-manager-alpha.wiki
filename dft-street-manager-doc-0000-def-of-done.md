# Definition of done

This is the definition of done for Alpha.

## Before acceptance by PO

* The following in all affected repositories (code, DB, infrastructure) on feature branch:
    * Code and unit tests
    * Integration tests (if appropriate)
    * Selenium test (or example available on how would be tested)
* If not pairing, team code review done
* Any screens have been tested and passed against WCAG AA standards

## Acceptance by PO

Off a fresh deployment plus a single test data load script (for non-UX stories).
No magic allowed.

## After accepted by PO

For each affected repo X:
* Squash commits and check commit comment includes JIRA ticket ID and is publishable
* Check on slack that nobody is in the middle of their own merge to master
* Rebase feature branch to master
* Announce to slack channel “merging <rebased commit hash> to X”
* Create a merge request
* Merge to master and check Jenkins green
* If all gone well, announce to slack channel “merged <rebased commit hash> to X”
* If all not gone well, revert master
