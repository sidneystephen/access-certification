# I set up and ran a scheduled access certification for a group in a lab identity provider

Put a group on a review schedule, decide who still belongs in it, act on what you find and leave a record that survives the next audit.

![Finance review marked Reviewed with my note](screenshots/26-lifecycle-reviewed.png)

## Scope

**What was reviewed:** the Finance group in Authentik. It had 3 members: Dana Okonkwo, Marcus Reyes and Priya Shah.

**How often:** every 90 days (quarterly).

**Who reviewed it:** akadmin, as a member of the Finance Managers group. At least 1 user from Finance Managers has to approve the review.

**How long they had:** a 14-day grace period. The review opened on 12/17/2026 and the grace period ran until 12/31/2026.

### Setting up akadmin as the reviewer

At the start, Finance has 3 members and Finance Managers has 0.

![Groups before the review](screenshots/01-groups-before.png)

I opened the Finance Managers group. It had no users yet.

![Finance Managers has no users](screenshots/02-finance-managers-empty.png)

I picked akadmin from the user list.

![Selecting akadmin](screenshots/03-select-akadmin.png)

Then I assigned akadmin to the group.

![Assigning akadmin](screenshots/04-assign-akadmin.png)

Akadmin is now a user of the Finance Managers group.

![akadmin in Finance Managers](screenshots/05-akadmin-in-finance-managers.png)

### Creating the rule

Now let's create the rule. Lifecycle Rules is empty to start.

![No lifecycle rules yet](screenshots/06-lifecycle-rules-empty.png)

I named the rule "Finance quarterly certification", set the object type to Group, the object to Finance, and the interval to `days=90`.

![Rule name, object and interval](screenshots/07-rule-name-and-interval.png)

We selected Finance because that's the group our user is in, and we only want one reviewer. Finance Managers is the reviewer group, with minimum reviewers set to 1.

![Finance Managers as the reviewer group](screenshots/08-reviewer-group.png)

I didn't add any individual reviewers. The reviewer comes from the Finance Managers group.

![No individual reviewers selected](screenshots/09-no-individual-reviewers.png)

For notifications I picked `default-local-transport`, so the alert shows up in the Authentik notification bell.

![Notification transport](screenshots/10-notification-transport.png)

Our lifecycle rule has been created.

![Rule created](screenshots/11-rule-created.png)

Interval is how often a new review opens: every 90 days is quarterly. Grace period is how long the reviewer has before the review counts as overdue.

### Finding the review it opened

The rule opened a review right away. It shows as Pending review on the Reviews page, with the grace period ending 12/31/2026.

![Open review for Finance](screenshots/12-open-review.png)

The same review shows on the Finance group's Lifecycle tab, with no reviews yet.

![Finance Lifecycle tab, pending](screenshots/13-finance-review-pending.png)

### What happens when the review is missed

The schedule matters because people miss it. To see it happen, I made a second rule, "Finance Monthly Spot Check", with a 1-minute grace period.

![Spot check rule with a 1-minute grace period](screenshots/34-spot-check-rule.png)

The review shows its grace period is in the past, but it still says Pending.

![Spot check still pending](screenshots/35-spot-check-pending.png)

After saving the changes to update the rule, it now shows Overdue.

![Spot check overdue](screenshots/36-spot-check-overdue.png)

The event log has a "Review overdue" event for it.

![Review overdue event](screenshots/37-overdue-event.png)

Each review has its own card on the Lifecycle tab.

![Spot check card under the quarterly review](screenshots/38-spot-check-card.png)

I confirmed the spot check late, with a note saying why.

![Spot check reviewed](screenshots/39-spot-check-reviewed.png)

Then I deleted the Finance Monthly Spot Check rule.

![Deleting the spot check rule](screenshots/40-delete-spot-check.png)

## Decision log

| Member | User ID | HR status | Account status | Decision | Reason | Reviewer | Date |
|---|---|---|---|---|---|---|---|
| dana.okonkwo | 6 | Contract ended | Active | Remove | Her contract ended last month, and her account is still active | akadmin | 12/17/2026 7:51 PM |
| marcus.reyes | 7 | Moved to Sales | Active | Remove | Moved to Sales | akadmin | 12/17/2026 7:59 PM |
| priya.shah | 5 | Employed | Active | Keep | Still employed | akadmin | 12/17/2026 |

The review is only as good as what the reviewer checked. I started with the groups list.

![Groups list](screenshots/14-groups-list.png)

These are the 3 members of Finance I checked against HR.

![Finance members](screenshots/15-finance-members.png)

## Actions taken

A decision nobody carries out is a finding, not a control.

**1. Removed Dana from Finance at 7:51 PM.**

Let's remove Dana.

![Selecting Dana](screenshots/16-select-dana.png)

![Confirming Dana's removal](screenshots/17-remove-dana.png)

Although we removed Dana, we only removed her from the Finance group.

![Finance after removing Dana](screenshots/18-finance-after-dana.png)

Dana still shows as a user, and her account is still active. This should be escalated to IT to disable her account.

![Dana's account is still active](screenshots/19-dana-still-active.png)

**2. Removed Marcus from Finance at 7:59 PM.**

Now let's remove Marcus.

![Confirming Marcus's removal](screenshots/20-remove-marcus.png)

Priya is the only member left in Finance.

![Finance after removing Marcus](screenshots/21-finance-after-marcus.png)

**3. Escalated Dana.** Removing her from Finance didn't disable her account, so I escalated it to IT to disable it. I wrote this in the review note.

## Sign-off

Since we removed the users who no longer needed access, let's go back to the Lifecycle tab to confirm our review.

![Lifecycle tab before confirming](screenshots/22-lifecycle-before-confirm.png)

I wrote my review note and clicked Confirm Review.

![Confirm Review with my note](screenshots/23-confirm-review-note.png)

The review state changed to Reviewed at 12/17/2026 8:13:41 PM, with authentik Default Admin as the reviewer and my note.

![Review completed](screenshots/24-review-completed.png)

The notifications show "Review initiated" when the review opened and "Review completed" when I confirmed it.

![Notifications](screenshots/25-notifications.png)

The Lifecycle tab now shows the review as Reviewed, with my note, and the next review date: 3/17/2027.

![Lifecycle tab showing Reviewed](screenshots/26-lifecycle-reviewed.png)

## Evidence

The lifecycle review tells us the day and time it was reviewed, the reviewer, and why the decision was made.

In our event logs, it doesn't tell why they were removed, only the date/time they were removed and where they were removed from.

Dana's removal: Finance group, `Removed ID 6`, 7:51:40 PM.

![Event log: Dana removed](screenshots/27-event-dana-removed.png)

Marcus's removal: Finance group, `Removed ID 7`, 7:59:09 PM.

![Event log: Marcus removed](screenshots/28-event-marcus-removed.png)

Here it shows when the review was made and the note on why.

![Event log: review created with note](screenshots/29-event-review-note.png)

![Event log: Review completed details](screenshots/30-event-review-completed.png)

The review state changed from `PENDING` to `REVIEWED`.

![Event log: state changed to REVIEWED](screenshots/31-event-state-reviewed.png)

I exported the events.

![Exporting events](screenshots/32-export-events.png)

![Data export finished](screenshots/33-data-export-finished.png)

## Where I built it

In a personal lab environment, not in production.
