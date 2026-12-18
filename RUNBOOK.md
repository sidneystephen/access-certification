# RUNBOOK: Quarterly access certification for the Finance group

**What it does:** Puts the Finance group on a review schedule, decides who still belongs in it, acts on what you find, and leaves a record that survives the next audit.

**When to run it:** In this lab, once. For a real company, every 90 days. If the reviewer misses the grace period, the review shows as Overdue and the event log records a "Review overdue" event. The review can still be confirmed late, with a note saying why.

**Before you run it:** Get the HR status of every member of Finance. In this lab: Dana Okonkwo's contract ended, Marcus Reyes moved to Sales, and Priya Shah is still employed.

**Run order:**
1. Decide: fill in the decision log for every member (keep or remove, reason, reviewer, date).
2. Remove: take out the members who no longer need access (Finance group > Users > select > Remove).
3. Confirm the review: Finance group > Lifecycle > Confirm Review, with a note that says who was removed and why.

Why in that order: a decision nobody carries out is a finding, not a control. The removals happen first, so that when you confirm the review, the note describes what was actually done.

**How you know it worked:**
- Lifecycle tab: the review state shows Reviewed, with the reviewer, the time, your note, and the next review date.
- Event log: a "Model updated" event for each removal (`Removed ID 6`, `Removed ID 7`), a "Review completed" event, and the review state changing from `PENDING` to `REVIEWED`.
