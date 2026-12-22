# Project overview

## What BaskyCLub is

BaskyCLub is a basketball community for India. It brings players, clubs, academies, courts and the
official district and state basketball associations into one place:

- a **feed** of posts from players, clubs and associations, for All India or one district;
- **clubs and courts** on a list and a map, with weekly practice hours;
- **association pages** with their team, office bearers, history (Media / Legacy) and official announcements;
- **alerts** for announcements and replies;
- tools for the **BaskyCLub team** to approve clubs and courts, moderate posts and manage accounts.

It runs as an **iPhone / Android app** and a **website** with the same features, both powered by one backend.

**Phase 1** is the Vellore (Tamil Nadu) launch. Everything for it is built; going live is Phase D
([phase-d-checklist.md](phase-d-checklist.md)).

## Who uses it

| User | Who they are | Main things they do |
|---|---|---|
| **Visitor** | Not logged in | Browse the feed, posts, clubs, map, association and profile pages |
| **Member (player / fan)** | Any logged-in adult | Post (if in a club), like, comment, share, report, follow, join clubs, get alerts, edit profile, ask for the Creator badge |
| **Under-18 member** | Under 18 at sign-up | Browse only until a parent confirms by email; then like a normal member |
| **Creator** | Member with the Creator badge | Same as a member, with a ✦ Creator badge on their name and posts |
| **Club captain** | Club role | Shown as captain on the club page |
| **Club admin** | Club role (given by the owner) | Manage the club: details, join requests, members, practice timings, choose the captain, member announcements |
| **Club owner** | Club role (the person who registered the club) | Everything a club admin does, plus make or remove admins and hand the club over to someone else |
| **Association member** | Association team, access "member" | Post officially for the association and send announcements |
| **Association admin / owner** | Association team, access "admin" or "owner" | Also edit the association page, team, office bearers, Media / Legacy and club affiliations. Only the owner adds admins; only the Basky team makes an owner or publishes the page |
| **Moderator** | BaskyCLub staff | Review queue: approve, hide or remove reported posts and comments |
| **Basky team (basky admin)** | BaskyCLub staff | Moderation, plus approve clubs and courts, badges, Creator requests, manage users, manage any club or association, CSV upload |
| **Super admin** | BaskyCLub staff | Everything, plus give staff roles, see the change history, manage the associations list |

### Rules worth knowing

- **Who can post:** current or past members of an approved club or academy, BaskyCLub staff, and
  association team members (for their association). Past members can still post, but only personally.
  The Creator badge alone does not allow posting.
- **Post visibility:** public, members only (the club's members), or club page only.
- **Moderation is manual and after the fact:** posts go live straight away; people report, moderators decide.
  Hide is reversible (only the author still sees it); remove is final.
- **Accounts** are active, limited (browse only) or suspended (cannot log in). The Basky team can limit,
  suspend, restore or delete an account with a reason; every change is recorded in the change history.
- **Under-18:** sign-up needs a parent's name and email (different from the child's). The parent gets
  a link; until they confirm, the account is limited.
- **Password reset** is by email link only (rate-limited). There is no recovery by phone number.
- **Clubs** start as "pending" and appear once the Basky team approves them. Club kinds: community club,
  academy, creator group, franchise.
- **Joining a club:** ask to join → club staff accept or reject → member. Leaving or being removed keeps the history.
- **Announcements** go to the Alerts inbox and can also be pinned in the feed as an "Official" card.
  - Association team → club owners/admins in the area, members of affiliated clubs, everyone in the district, followers
  - Club owner/admin → club members, followers
  - Basky team → everyone, or everyone in a district
- **Club-to-association link requests** are built but switched off for Phase 1 (PRD §5). Until then the
  Basky team sets affiliations.

## Phase status

| Phase | What | Status |
|---|---|---|
| A | Backend (API, database, rules, tests) | Done |
| B | App (iOS / Android) on the shared API | Done |
| C | Website with every app feature plus admin tools | Done |
| D | Launch: hosting, database, domain, email, photo storage, push, store builds | Waiting for accounts, see [phase-d-checklist.md](phase-d-checklist.md) |

## Repositories

- **`BaskyClub-server`** (this repo) is the only place where work happens: backend, website and app.
- `BaskyClub_App` is the old app-only repo. Its full history was imported into `apps/mobile` here; it gets no new work.
