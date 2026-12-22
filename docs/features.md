# Features (Phase 1)

What the app and the website can do today. The app (iPhone / Android) and the website have the same
features unless a row says otherwise. Who may do what is in [project-overview.md](project-overview.md#who-uses-it).

## For everyone (no login needed)

| Feature | Where | Notes |
|---|---|---|
| Feed | Home | **All India** or **one district** (pick a district or use location). The district view adds the district association's posts. Official announcements are pinned with a blue band |
| Post page | Tap a post | Photos, YouTube video, likes, comments and replies (load page by page), link previews on the website |
| Clubs | Clubs tab / `/clubs` | **List** and **Map** of clubs and courts, with weekly practice hours and directions |
| Club page | Tap a club | About, members, posts, practice timings, association badge if affiliated |
| Association page | Tap an association | About, team, office bearers, Media / Legacy records, official posts |
| Profile page | Tap a name | Player details, clubs, posts, Creator badge |
| Share | Share button on public posts | Share link opens the post on the website |

Trying to like, comment, follow or join without logging in shows a "log in first" prompt.

## For members (logged in)

| Feature | Notes |
|---|---|
| Sign up | Name, email, phone, date of birth, password, home district. Under 18: parent's name and email, then browse only until the parent confirms |
| Log in | Email or phone + password |
| Forgot password | Email link only |
| New post | Text, up to several photos, a YouTube link; visibility: public / members only / club page only. Allowed for current or past club members and staff |
| Edit / delete own post | Shows "Edited" after a change |
| Like, comment, reply | One like per person; replies under a comment |
| Report | Report a post, comment or person to the moderators |
| Follow | Follow clubs, associations and people |
| Join a club | Ask to join; withdraw the request; leave the club |
| Register a club | New clubs wait for Basky team approval |
| Suggest a court | Waits for Basky team approval |
| Alerts (🔔) | One inbox: announcements for you and replies to your comments. Push alerts on the phone (Phase D) |
| Profile settings | Photo, bio, position, district… |
| Change password | |
| Creator badge | Ask for it from settings; the Basky team decides |

## For club owners and admins

| Feature | Owner | Admin |
|---|---|---|
| Edit club details and logo | ✓ | ✓ |
| Accept / reject join requests | ✓ | ✓ |
| Members: remove, mark as player, set position | ✓ | ✓ |
| Choose / remove the captain | ✓ | ✓ |
| Make / remove admins | ✓ | |
| Hand the club over to another member | ✓ | |
| Practice timings (shown on the map) | ✓ | ✓ |
| Send an announcement to club members or followers | ✓ | ✓ |

## For association teams

| Feature | Member | Admin / owner |
|---|---|---|
| Post officially for the association | ✓ | ✓ |
| Send announcements (club owners/admins in the area, members of affiliated clubs, everyone in the district, followers) | ✓ | ✓ |
| Edit the page (logo, about, contact) | | ✓ |
| Team: add / remove members (only the owner adds admins) | | ✓ |
| Office bearers with terms (current / past) | | ✓ |
| Media / Legacy records (tournaments, champions, history) | | ✓ |

## For BaskyCLub staff

| Feature | Moderator | Basky team | Super admin |
|---|---|---|---|
| Review queue: approve / hide / remove reported posts and comments | ✓ | ✓ | ✓ |
| Approve / suspend / reinstate clubs | | ✓ | ✓ |
| Approve suggested courts | | ✓ | ✓ |
| Give / take badges; decide Creator requests | | ✓ | ✓ |
| Users: search, limit, suspend, restore, delete (with a reason) | | ✓ | ✓ |
| Manage any club or association; publish association pages | | ✓ | ✓ |
| CSV upload of office bearers and Media / Legacy (**website only**) | | ✓ | ✓ |
| Staff roles (give / end moderator, Basky team, super admin) | | | ✓ |
| Change history (who changed what) | | | ✓ |
| Associations list | | | ✓ |
| Edit places (districts, zones) | | ✓ | ✓ |

## Built but switched off

- **Club-to-association link requests** (PRD §5). Screens and API exist; turned on later. Until then the
  Basky team sets affiliations.

## Not in Phase 1 yet (Phase D)

Real emails (today they print in the API terminal), push alerts on real phones, photo storage in the cloud,
live website address, store apps. See [phase-d-checklist.md](phase-d-checklist.md).

---

# Tester guide

Run the project first: [setup.md](setup.md). Website: http://localhost:3001. App: iOS Simulator, Android
emulator or Expo Go.

## Test accounts

All passwords: **`Basky@123`**. The login screens of the app and the website list these for one-tap login
(local only). Full list: [apps/api/README.md](../apps/api/README.md#test-accounts-local--testing-only).

| Email | Use it to test |
|---|---|
| player@test.baskyclub.in | Normal member in a club: post, like, comment, alerts |
| user@test.baskyclub.in | Past member, no club: posts personally only |
| joiner@test.baskyclub.in | Has a pending join request |
| creator@test.baskyclub.in | Creator badge |
| minor.pending@test.baskyclub.in | Under 18 waiting for parent: browse only |
| minor.player@test.baskyclub.in | Under 18, parent confirmed: normal member |
| suspended@test.baskyclub.in | Cannot log in |
| club.owner@test.baskyclub.in | Owner of Vellore Hoopers |
| club.admin@test.baskyclub.in | Admin of Vellore Hoopers |
| captain@test.baskyclub.in | Captain of Vellore Hoopers |
| pending.owner@test.baskyclub.in | Owner of Katpadi Ballers (club waiting for approval) |
| vellore.admin@test.baskyclub.in | Vellore DBA owner |
| vellore.member@test.baskyclub.in | Vellore DBA member |
| moderator@test.baskyclub.in | Review queue |
| baskyteam@test.baskyclub.in | Basky team admin tools |
| superadmin@test.baskyclub.in | Everything |

Test data: clubs Vellore Hoopers (approved, affiliated), Vellore Basketball Academy (approved),
Katpadi Ballers (pending); associations BFI → TNBA → Vellore DBA and Chennai DBA; sample posts, likes and follows.

## Checks (expected result in brackets)

**Visitor**
- [ ] Switch All India ↔ a district (feed changes; district shows the association's posts)
- [ ] Open a post, read comments and replies (loads more on scroll)
- [ ] Clubs: List ↔ Map, open a club (practice hours shown)
- [ ] Tap Like (asked to log in)

**Sign up and login**
- [ ] Sign up as an adult (logged in, can browse)
- [ ] Sign up with a date of birth under 18 (parent name + email required; account browse only)
- [ ] Sign up with a future date of birth or an existing email (clear error)
- [ ] Parent's email same as the child's (refused)
- [ ] Log in with email, then with phone number (both work)
- [ ] Wrong password (same error as an unknown account)
- [ ] `suspended@` logs in (refused: account suspended)
- [ ] Forgot password → copy the link from the API terminal → set a new password → log in

**Member**
- [ ] `player@`: new post with photo and YouTube link (shows in the feed)
- [ ] Members-only post (not visible when logged out)
- [ ] Like / unlike, comment, reply, edit own post ("Edited")
- [ ] Report a post (it appears in the moderator's queue)
- [ ] Follow a club; ask to join another club; withdraw the request
- [ ] Alerts inbox shows announcements and replies
- [ ] `user@` (no club): can post personally only
- [ ] `minor.pending@`: cannot post, comment or like

**Club staff**
- [ ] `club.owner@`: accept `joiner@`'s request (joiner becomes a member)
- [ ] Make a member admin; choose a captain; remove a member
- [ ] Add a practice timing (shows on the club page and map)
- [ ] Send an announcement to club members (in members' Alerts)
- [ ] `club.admin@` tries to make an admin (refused)

**Association**
- [ ] `vellore.admin@`: official post, announcement with "also show in feed" (pinned Official card)
- [ ] Add / end an office bearer term; add a Legacy record
- [ ] `vellore.member@`: can post officially, cannot edit the page

**Staff**
- [ ] `moderator@`: hide a reported post (author still sees it, others don't); approve it back; remove a comment (gone for all)
- [ ] `moderator@` opens the users page (refused)
- [ ] `baskyteam@`: approve Katpadi Ballers (appears in the clubs list)
- [ ] Approve a suggested court; give a badge; decide a Creator request
- [ ] Limit a user (that user can only browse), restore them
- [ ] Website CSV upload: Check a file with a bad row (row errors, nothing saved), then a good file (imported); upload it again (duplicates refused)
- [ ] `superadmin@`: give and end a staff role; open History (the changes above are listed)

**Website only**
- [ ] Phone width: no sideways scrolling
- [ ] Dark mode readable
- [ ] Unknown page shows the 404 page

Report a bug with: account used, app or website (and device), steps, what you expected, what happened, screenshot.
