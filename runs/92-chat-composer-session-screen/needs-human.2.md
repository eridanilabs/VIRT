## Needs human

Reason: CI checks did not finish within the 15-minute wait window.

Evidence: At the final check, `test` was `IN_PROGRESS`, CodeQL was `QUEUED`, and Analyze (actions) had passed. No merge was attempted.

Next: Wait for all checks to complete successfully, then run `/factory approve 92` to continue the approved merge. If checks fail, fix the cause and use `/factory revise 92 "<instructions>"`, or close the PR unmerged with `/factory reject 92 "<reason>"`.