# Posting to the Work Board

The Work Board (`interns.html`) is where Carlos, Nick and Kenneth post tasks for the people who work in the Kings Highway Teen Tech Center. Any Claude or app that sends a task there follows this page. The live board is at https://lavezzari57.github.io/studio-signin/interns.html

## Decide two things before the task leaves

Every task needs a **who** and a **time** before it is posted. Make the call yourself from the task text. Don't ask the person unless the task is truly unclear.

### Who can do it (`who`)

- **`intern`**: the teens who work here (LOTs and Teen Techies). Hands-on jobs with nothing sensitive in them: making or updating flyers, cleaning or resetting a room, laminating, printing, labeling, restocking supplies, charging devices, organizing a shelf, sorting lost and found.
- **`both`**: running the space and its programs, where an intern or a TRS can do it. Setting up or breaking down for a program or event (karaoke, the music studio, open mic, a workshop), getting gear ready, helping at the front during a program, taking photos at an event.
- **`trs`**: the adult BPL staff (Technology Resource Specialists). Anything above a teen's responsibility: filing or shredding papers, scanning documents with personal or sensitive information, anything with teen or family contact info, drafting emails or proposals to funders and partners, planning outreach, scheduling meetings, taking inventory of equipment, anything involving money, purchases, keys or reports.

When it's between `intern` and `both`, pick `both`. When it's between `both` and `trs`, or anything sensitive is involved, pick `trs`.

### How long it takes (`minutes`)

- **`10 min`**: one quick action in one spot (charge the iPads, grab a box, wipe a table).
- **`30 min`**: a few steps or one room (reset the podcast room, restock a shelf, set up a small program).
- **`1 hour+`**: multi-step, creative or writing work (a flyer, a draft email or proposal, inventory, setup for a big event).

When it's between two sizes, round up.

### Kind (`category`, optional)

One of `Space`, `Tech`, `Creative`, `Front desk`, `Admin`, `Other`.

## How to post

Use the `post_work_task` function in the Supabase project `ieieslzgxmdmflykuafl`. It checks the values, and posting the same `source` + `source_ref` again updates the task instead of making a duplicate.

With the Supabase connector (`execute_sql`):

```sql
select * from post_work_task(
  p_title      => 'Laminate the studio rules sign',
  p_owner      => 'Nick',            -- Carlos, Nick or Kenneth
  p_who        => 'intern',          -- intern, both or trs
  p_minutes    => '10 min',          -- 10 min, 30 min or 1 hour+
  p_details    => 'Two copies. Laminator is in the back office.',
  p_category   => 'Creative',
  p_due        => '2026-12-18',      -- or null
  p_priority   => false,
  p_repeatable => false,             -- true for a chore that comes back
  p_source     => 'todo-nick',       -- todo-carlos, todo-nick, or another app name
  p_source_ref => 'the task id in your own app'
);
```

Or over plain HTTPS (any app that can make a web request):

```
POST https://ieieslzgxmdmflykuafl.supabase.co/rest/v1/rpc/post_work_task
apikey: <the publishable key in config.js>
Content-Type: application/json

{"p_title":"Laminate the studio rules sign","p_owner":"Nick","p_who":"intern","p_minutes":"10 min","p_source":"todo-nick","p_source_ref":"abc123"}
```

It returns the board task's `id`, `status` and `taken_by`. Keep the `id` with your own task.

## Reading it back

To see what happened to your tasks, read `intern_tasks` where `owner` is you: `status` is `open`, `taken` or `done`, with `taken_by`, `done_by`, `done_at` and `done_note`. `archived = true` means a staff member took it off the board. To clear one you finished yourself, set `status='done'`, `done_by`, `done_at=now()`; to pull one, set `archived=true`.
