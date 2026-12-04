# Catching up a project that has fallen behind

A project falls behind when the work keeps moving and the plan in Penroe doesn't. Tasks sit past their dates, some of them long finished, and the person who knows where things stand would have to open every one to say so. That cost is what keeps the project stale. Your job is to make catching up cheap: the person can say only "get this project up to date", and you do the finding, the matching and the typing.

Everything in SKILL.md still applies: propose first, cite each change, and apply only after a yes. This file changes how you gather and sort the changes, not whether you confirm them.

The person doesn't have to tell you where things stand. If they do, in their own words or with pasted notes, use it as one more source and cite it. If they don't, work from the project and its shared record, and don't ask for it first.

## 1. Size the drift and find what is likely out of date

Read the project with `get_project`, then count before you read. Call `list_tasks` with the project, counting by due bucket instead of listing, so you can tell the person the size of the problem ("38 open tasks are past their date") without paging through them. Then list the overdue open tasks with `list_tasks`, filtered to due on or before yesterday, following the cursor until the list says there is no more. Never judge from the first page.

Tasks are only one part of the plan. Read the rest of the schedule the same way, with `list_deliverables`, `list_milestones` and `list_phases`, following each cursor, and count what is past its date in each. Then check the project's own start and end dates against everything else. A project whose end date has passed with work still open, whose start date is later than work that has plainly begun, or whose end date no longer fits the work left, is out of date at the top, and every item under it is read against that.

Look for each of these too, and put what you find on the same list:

- Tasks marked in progress that haven't moved in weeks.
- A deliverable past its due date, a milestone past its target, or a phase past its end, with or without work that shows it landed.
- A deliverable, milestone or phase that is still open although everything under it is done, or one marked done while tasks under it are still open. `get_project` shows the slip.
- A phase whose dates no longer cover the tasks inside it, or that began or ended on a different day than planned.
- The project's start or end date, when the checks above show it no longer matches the work.
- Work marked blocked whose blocker may have cleared (`list_dependencies`).
- Risks that have gone quiet or may have happened (`list_risks`).
- Open tasks with no owner.
- A status update (`list_status_updates`) that is older than the work since.

These are suspects, not findings. Each still needs evidence or the person's word before you propose a change.

## 2. Fix the record gap before reading the record

A project that needed this much catching up usually had a record gap too: the mail and meetings that would have closed the tasks never reached the project. Fix that first, because what you bring in becomes evidence for everything below.

- Call `list_sharing_rules` for the project. Follow [sharing-rules.md](sharing-rules.md): the project should keep its parity rule, and a project with a client account should have one rule for anyone at that account.
- If you can see `list_review_queue`, call it for this project (follow the cursor to the end) and count what is waiting. Titles and reasons are enough. Group the items by who they came from: people at the client account, other outside domains, and the team's own addresses. A backlog is evidence of a missing rule, most of all a large group from one account, or the person's own private mail with the client. Tell the person the numbers ("31 items are waiting on this project, 27 of them with people at Northwind").
- If the account rule is missing, recommend it, with the earlier mail it adds. Saving a rule also adds the person's own matching mail and meetings from the last 90 days and settles the waiting items it matches, so one rule beats sharing items one at a time. Show the rule in plain words and wait for a clear yes before `save_sharing_rule`. Set the audience to team, as sharing-rules.md says. When it is saved, tell the person how many items were added and how many are still waiting, and which members still have to approve it for their own mail, so a thin record isn't mistaken for a broken rule.
- If the person says no, go on with the record as it is, and say that more tasks will end up unclear.
- Recommend a keep-out rule only for a specific problem the person names, such as an automated sender filling the queue.
- If the review queue tools are missing, say once that the Review queue option adds them when the person reconnects Penroe, and use the sharing rules alone.
- Don't share, hold or file waiting items yourself in this job. Sharing reaches the whole team, so each such step is its own decision for the person, and the rule is the lasting fix.

Say what a rule can't do: it works forward and on what is already waiting, and it never changes an item someone has already shared, held or declined. A task whose evidence was declined stays unclear until the person says what happened.

## 3. Read the shared record

Read it after the rule is saved, so the earlier mail counts. For the suspects from step 1, look for evidence:

- `list_activities` for the project, starting from the earliest overdue date, following the cursor. It returns only email, meetings and messages shared with the project, and each carries what it says about the items it mentions.
- `list_activities` with the task as the item, to read what was said about one task.
- `list_status_updates` for what people have already posted.

What you can't see isn't evidence of nothing. A member's own unshared mail and meetings don't appear here, so an absence means "not shared with the project", never "didn't happen". If items from the backfill are still waiting, say the record may fill in and that more tasks may stay unclear until it does.

## 4. Sort every suspect into one group

- **Done.** A shared record says it is finished, in its own words about that task, or the person said so. Cite the quote.
- **Under way.** Begun and not finished, by a record or the person's words. Part of the whole item being done counts as begun. Move it to in progress. Starting isn't finishing.
- **Dropped.** The person says it is no longer needed. Cancel only on their word.
- **Still to do, now late.** It is open and the date has passed. Leave it open. Change nothing about its date unless the person gives a new one. A new expected date with no re-plan is a forecast note on the task (`post_item_update`); a re-planned date changes the working date with `save_task`, after `preview_schedule_change`. Never change a Committed date here.
- **Unclear.** No word and no record. Leave it alone for now and bucket it (step 5). Don't guess from the date, the title, or the fact that its neighbours are done.

The groups apply to deliverables, milestones and phases as well as tasks. A deliverable is done when its delivery is on record, such as the sent email or the meeting where it was handed over, or when the person says so. A milestone is reached when the work it marks is done. A phase is complete when its tasks are done. Close an item in the schedule on the same kind of evidence you would use for a task, and never only because the tasks under it are done: a deliverable can still be waiting on the client. Project start and end dates change only on the person's word or a clear record, such as a signed change order or the client's confirmation, because they are what the client was promised. A new expected date with no re-plan is a forecast note; a re-planned date changes the working date, after `preview_schedule_change`. A Committed date changes only when the person says the client agreed, as SKILL.md says.

Rules that decide the close calls:

- Overdue isn't done, and silence isn't done.
- A task that repeats or involves several parties stays open until the last instance has happened.
- If the person's words and a shared record disagree, show both and ask.
- A session or event task closes on a record of the event, such as the invite, a recap or a recording, dated on or after the task's date. A reminder or a plan to hold the event doesn't close it.
- A reminder or pre-work task closes on the message that is the reminder, not on the session it reminds about.

## 5. Bucket the unclear ones, don't ask one by one

Past a handful, never ask about unclear tasks one at a time. Group them so one answer settles many. Choose the grouping that fits the project: by phase or workstream, by age ("due before October"), by owner, or by kind of work. A bucket reads "17 tasks in Training, all due before October 15, nothing in the shared record", with the item keys listed underneath.

Ask one question per bucket, with the answers ready to give in a word:

- Still to do: leave them open.
- Done: close them all.
- Dropped: cancel them all.
- Mixed: "show me these one by one" or "all but KEY-12 and KEY-15".
- New date: only if the person gives one.

Order the buckets by size, largest first. Leaving a bucket alone is a fine answer. Small groups of up to five can be listed as plain questions.

## 6. Propose quick actions

Show one table per group, not one question per task: item key, title, date, the proposed move, and the quote or record behind it. Give deliverables, milestones and phases their own tables, and the project's start and end dates their own line, each with the evidence behind it. Include the other suspects from step 1 in their own tables, such as a blocker that has cleared. Close each table with the reply that approves it ("Reply 'mark the done ones' to close these 12"), and tell the person they can say "all of them", or strike rows. The bucket questions come last.

Closing, cancelling and re-owning each need their own clear yes, per group. Apply approved moves with `apply_bulk_change`, at most 50 items per call, naming each item with its own new value, with a reason and the source. Split larger sets into calls and say so. Use `save_task` for a single task.

When everything is applied, report counts by group, the tasks still open and why, and the buckets left. Say which sharing rule was added and what it will keep doing. Then offer to post one short status update on the project (`post_status_update`) saying the project was brought up to date, drafted from what actually changed. Post it only after the person approves the draft.

## 7. Don't

- Don't close a task because it is old, or because tasks near it are done.
- Don't move a date to make a task stop looking overdue. A date changes when the person gives a new one.
- Don't make the person describe the whole project before you start. Read first, then ask only what the record can't settle.
- Don't write a status update that says everything is on track because the overdue count is now low. Judge status from the project's own read, with [judging-status-and-risk.md](judging-status-and-risk.md).
