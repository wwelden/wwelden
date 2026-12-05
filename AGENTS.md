# Maintaining this profile README

`README.md`, `assets/` and `data/` are generated. Change the profile by editing `profile.yaml`
only. The Build README workflow regenerates everything when the change reaches `main`.

- Engine: https://github.com/wwelden/README-Builder (its README documents every field)
- Schema: https://raw.githubusercontent.com/wwelden/README-Builder/main/schema/profile.schema.json

## Weekly update

1. Install the engine next to this repo:

   ```sh
   git clone --depth 1 https://github.com/wwelden/README-Builder ../README-Builder
   (cd ../README-Builder && bun install)
   ```

2. See what changed in the last 10 days:

   ```sh
   bun ../README-Builder/src/cli.ts activity --config profile.yaml --days 10
   ```

   `active` lists repos pushed or created recently; `inProfile` is null for repos the profile
   doesn't list. `archived` lists profile repos archived on GitHub. `notPublic` lists profile
   repos that aren't public: Artus, JobAppTracker, MyInvoice and Commit are private on purpose
   (marked `# private`), so ignore them there.

3. For each candidate change, read the evidence before writing anything: the repo's README, recent
   commit messages (`gh api repos/<repo>/commits?per_page=20`), and its homepage if it has one.

4. Edit `profile.yaml` following the rules below.

5. Validate, then render to a scratch folder so the PR only touches `profile.yaml`:

   ```sh
   bun ../README-Builder/src/cli.ts check --config profile.yaml --strict
   bun ../README-Builder/src/cli.ts build --config profile.yaml --out /tmp/readme-preview --preview
   git checkout -- data   # the build refreshes the data cache; don't commit it
   ```

   Fix every error and warning. If `check` fails you can't open the PR.

6. Open one PR from a branch named `readme/weekly-YYYY-MM-DD`, titled
   `README: weekly update (YYYY-MM-DD)`, changing only `profile.yaml`. In the body, list each
   change with the evidence that justifies it (commit, README section, live URL). If nothing
   clears the bar, open no PR and stop.

## What to change

- **New project:** a public repo with substance (a real README, a homepage, or sustained commits)
  that isn't a fork, coursework dump or this repo goes in the `more` tier, in the category that
  fits. Write its `summary` from the README. If no category fits, propose one in the PR body
  instead of inventing it.
- **Launch or big push:** for a new homepage, a release, or a burst of meaningful commits,
  update `summary`, `description`, `links` or `details` to match. Consider promoting the project
  to `featured`.
- **Featured set:** keep 5 to 8 featured projects, ordered strongest first. When you promote
  one, demote the featured project with the oldest meaningful activity, and say so in the PR.
- **Archived:** move archived repos to `more`, or remove them if the owner never featured them.
- **`details` drawer:** 2 to 4 short bullets of concrete, checkable facts (what it does, how it's
  built, a notable result). No "coming soon" unless the repo says so.

## Never

- Claim anything you can't point to in the repo, its README or its live site. No invented
  features, metrics, users, employers or dates.
- Change `name`, `headline`, `status`, `meta`, `links`, `stats`, `skills` or `guestbook` unless
  the owner asked. Suggest those in the PR body instead.
- Remove a private project because GitHub can't see it.
- Edit `README.md`, `assets/`, `data/` or workflows, or push to `main`.

## Voice

Plain and specific, in the owner's voice, with no hype words ("revolutionary", "blazing fast",
"cutting-edge"). A `summary` is one sentence of at most 110 characters; a `description` is at
most 260. Match the existing entries' style.
