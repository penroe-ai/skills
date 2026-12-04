# Catching up a project that has fallen behind

A project falls behind when the work keeps moving and the plan in Penroe doesn't. Tasks sit past their dates, some of them long finished, and the person who knows where things stand would have to open every one to say so. That cost is what keeps the project stale. Your job is to make catching up cheap: the person says where things stand once, in their own words, and you do the matching, the checking and the typing.

Everything in SKILL.md still applies: propose first, cite each change, and apply only after a yes. This file changes how you gather and sort the changes, not whether you confirm them.

## 1. Size the drift

Read the project with `get_project`, then count before you read. Call `list_tasks` with the project, counting by due bucket instead of listing, so you can tell the person the size of the problem ("38 open tasks are past their date") without paging through them. Then list the overdue open tasks with `list_tasks`, filtered to due on or before yesterday, following the cursor until the list says there is no more. Never judge from the first page.

Also read the phases, milestones and deliverables that are overdue (`get_project` shows their slip). A deliverable whose tasks are all done, or a milestone whose work is finished, is part of the same catch-up.

## 2. Ask for one brain dump

Before reading much more, ask for the update once, in one message:

"Tell me where this project stands in your own words: what's finished, what's under way, what you've dropped, and what's waiting on someone. Rough is fine, and you can paste notes or a transcript. I'll match it to the tasks."

Don't ask task by task. If the person can't give one, go on from the shared record alone and say that the unclear group will be bigger.

A statement can cover many tasks ("all the training prep is done", "everything on the data side is finished"). Match it to tasks by title and phase, and show the match in the proposal so the person can strike one that doesn't belong.

## 3. Check the shared record

For overdue tasks the brain dump doesn't settle, look for evidence:

- `list_activities` for the project, starting from the earliest overdue date, following the cursor. It returns only email, meetings and messages shared with the project, and each carries what it says about the items it mentions.
- `list_activities` with the task as the item, to read what was said about one task.
- `list_status_updates` for what people have already posted.

What you can't see isn't evidence of nothing. A member's own unshared mail and meetings don't appear here, so an absence means "not shared with the project", never "didn't happen". Say that plainly when a group of tasks has no record at all, and see section 6.

## 4. Sort every overdue task into one group

- **Done.** The person said it is finished, or a shared record says so in its own words about that task. Cite the quote.
- **Under way.** Begun and not finished, by the person's words or a record. Move it to in progress. Starting isn't finishing.
- **Dropped.** The person says it is no longer needed. Cancel only on their word.
- **Still to do, now late.** It is open and the date has passed. Leave it open. Change nothing about its date unless the person gives a new one. A new expected date with no re-plan is a forecast note on the task (`post_item_update`); a re-planned date changes the working date with `save_task`, after `preview_schedule_change`. Never change a Committed date here.
- **Unclear.** No word and no record. Leave it alone and list it. Don't guess from the date, the title, or the fact that its neighbours are done.

Rules that decide the close calls:

- Overdue isn't done, and silence isn't done.
- A task that repeats or involves several parties stays open until the last instance has happened.
- If the person's words and a shared record disagree, show both and ask.
- A session or event task closes on a record of the event, such as the invite, a recap or a recording, dated on or after the task's date. A reminder or a plan to hold the event doesn't close it.

## 5. Propose quick actions

Show one table per group, not one question per task: item key, title, date, the proposed move, and the quote or record behind it. Close each table with the reply that approves it ("Reply 'mark the done ones' to close these 12"), and tell the person they can say "all of them", or strike rows. The unclear group comes last as plain questions, with the oldest first, and leaving them is a fine answer.

Closing, cancelling and re-owning each need their own clear yes, per group. Apply approved moves with `apply_bulk_change`, at most 50 items per call, naming each item with its own new value, with a reason and the source. Split larger sets into calls and say so. Use `save_task` for a single task.

When everything is applied, report counts by group, the tasks still open and why, and the questions left. Then offer to post one short status update on the project (`post_status_update`) saying the project was brought up to date, drafted from what actually changed. Post it only after the person approves the draft.

## 6. Find out why it fell behind

A project that needed this much catching up usually had a record gap too: the mail and meetings that would have closed the tasks never reached the project. Check the sharing rules before you finish, because without a fix it will fall behind again.

- Call `list_sharing_rules` for the project. Follow [sharing-rules.md](sharing-rules.md): the project should keep its parity rule, and a project with a client account should have one rule for anyone at that account. If the account rule is missing, recommend it, and say it covers earlier mail from their own mailbox as well as new mail.
- If you can see `list_review_queue`, call it for this project (follow the cursor to the end) and count what is waiting. Titles and reasons are enough. Group the items by who they came from: people at the client account, other outside domains, and the team's own addresses. A large group of waiting items from one account, or the person's own private mail with the client, is the signal that an account rule is missing. Tell the person the numbers ("31 items are waiting on this project, 27 of them with people at Northwind") and recommend the rule rather than sharing items one at a time, because a rule settles the waiting items it matches and keeps settling new ones.
- Recommend a keep-out rule only for a specific problem the person names, such as an automated sender filling the queue.
- If the review queue tools are missing, say once that the Review queue option adds them when the person reconnects Penroe, and use the sharing rules alone.
- Don't share, hold or file waiting items yourself in this job. Sharing reaches the whole team, so each such step is its own decision for the person, and the rule is the lasting fix. Any rule you propose needs its own clear yes, as in SKILL.md.

Say what a rule can't do: it works forward and on what is already waiting, and it never changes an item someone has already shared, held or declined. A task whose evidence was declined stays in the unclear group until the person says what happened.

## 7. Don't

- Don't close a task because it is old, or because tasks near it are done.
- Don't move a date to make a task stop looking overdue. A date changes when the person gives a new one.
- Don't write a status update that says everything is on track because the overdue count is now low. Judge status from the project's own read, with [judging-status-and-risk.md](judging-status-and-risk.md).
