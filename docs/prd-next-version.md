# AquaMates web: next version PRD

Dec 2, 2026 · TP

Source: [PRD doc](https://claude.ai/artifact/4FSDLjTadeGQ41pzXL3GAF) · [Clickable prototype](https://claude.ai/artifact/RrgkkH9i6MGF6H9wfUAcbA)

## Summary

The next version of the T-MEN web app opens it to everyone, adds a swim tracklog and a community leaderboard, and makes Aqua Splash the primary colour. It ships as one release, on web and iOS, in English and Vietnamese.

The [clickable prototype](https://claude.ai/artifact/RrgkkH9i6MGF6H9wfUAcbA) is the reference for look, layout and flows. TP approved it on 2 December 2026; where this PRD and the prototype differ, this PRD wins.

## Problem

The live app (aquamates-web.pages.dev) serves one club behind a club code. People who swim with the club but never got the code cannot join, and nobody can record how far they swam. Without logs there is nothing to compare, so the dashboard only counts events and money.

## What changes

| Area | Today | Next version |
| --- | --- | --- |
| Joining | Club code required | Anyone who signs in is a member |
| Sessions | Swimming and beer social, one-off | Same two types; swimming can repeat weekly; place with address and map link; comments |
| RSVP | Going / not going | Unchanged |
| Swim logs | None | Date, metres, optional Strava link; visible to all members |
| Dashboard | Personal totals | "Me" plus a community leaderboard and feed |
| Primary colour | Gold | Aqua Splash (Pantone 14-4812 TCX, #85CED1) |
| Moderation | Admin removes members | Admin also deletes any session, log or comment, and can restore a removed user |
| Fonts | Baloo 2 titles, Plus Jakarta Sans body | Nunito titles, Be Vietnam Pro body |
| Profile | Name only | Avatar for every user (default drawn avatar, customisable or a photo) and a short status |
| Motion | Little or none | Hover, press and selection animations; off when the device asks for reduced motion |

## Users

The roles stay the same, and there are no groups and no friends: everyone shares one open community.

| Role | Who | Can do |
| --- | --- | --- |
| Member | Anyone who signs in | RSVP, log swims, comment, cheer, see the dashboard, set their avatar and status; create a session and become its organizer |
| Organizer | The member who created a session | Edit, cancel and set costs for that session; delete comments on it |
| Admin | Set by an existing admin | Everything above, plus remove and restore users and delete any session, log or comment |

## Behaviours

**Open community.** The club code screen is removed. A person who signs in for the first time becomes a member straight away and lands on home. Everyone sees every session, every swim log and the community dashboard. Only the landing page is public; every other page needs sign-in.

**Existing data.** The T-MEN club's members, events, RSVPs, expenses and history carry over into the community unchanged. The data stays in the same Supabase project, which the iOS app also uses.

**Sessions.** There are two session types: swimming and beer social (the get-together). Any member can create a session and becomes its organizer. A session has a title, type, date and time, a place name, an address and an optional map link.

**Weekly recurrence.** A swimming session can repeat weekly. The organizer picks the weekdays and the start time, for example Monday, Wednesday and Friday at 5:15 AM. Each occurrence is its own session with its own RSVPs and comments. The organizer can cancel one occurrence or end the series. Beer socials do not repeat.

**RSVP.** Each member answers "going" or "not going". The session shows who is going.

**Comments.** Members can comment on a session. There is no live chat. A comment's author can delete it, and so can the session's organizer and any admin.

**Costs and bank QR.** These are unchanged: the organizer sets the total cost, members see the equal split, and the organizer uploads a bank QR image.

**Swim log (tracklog).** A member logs a swim with a date, the distance in metres and an optional Strava link. Logs are typed in by hand; nothing is imported. After a swimming session the member marked "going" has started, the app asks "Log your swim?" and links the log to that session. A member can also log a swim that is not linked to any session. Every member can see every log. Only the owner can edit or delete their log, at any time.

**Totals and streak.** Each member has a weekly total, a monthly total and a streak. A streak counts consecutive weeks with at least one logged swim. Weeks start on Monday, in the Asia/Saigon time zone.

**Cheers.** Any member can give a log a one-tap cheer, and tap again to take it back. A log shows its cheer count. Logs have no comments.

**Dashboard.** The dashboard has two tabs:

- **Me:** the current personal dashboard (events attended, participation over time, money spent), plus the member's own swim totals and streak.
- **Community:** a leaderboard of metres swum, each member's weekly and monthly totals and streak, and a feed of recent logs, newest first. The leaderboard has three ranges: this week, this month and all time.

**Moderation.** Because anyone can sign in, admins can remove a user and delete any session, log or comment. A removed user is signed out and cannot sign back in until an admin restores them. A restored user can sign in again.

**Sign-in.** Facebook and the email magic link stay. Sign in with Apple on web stays a later ticket. Google is not added.

**Look.** The T-MEN name and logo stay. The colour system is generated with UI Color Palette (LCH, Tailwind stops 50 to 950) from four sources: Aqua Splash `#85CED1`, coral `#F2896B`, T-MEN gold `#FAC618` and green `#1E7F62`, plus a neutral on the aqua hue. Aqua Splash fills primary buttons, selected chips, the active tab, the header and swimming sessions, always with dark text. Coral is the warm accent for cheers, streaks and your own row. Gold stays only for beer social. Errors get their own red, added by hand at the same lightness steps as the generated scales (6.6:1 on white, 6.5:1 on the dark page), so they never look like a cheer. The cream and teal-navy themes are replaced by the tokens below.

| Token | Light | Dark | Used for |
| --- | --- | --- | --- |
| Background | neutral-50 `#EFF5F5` | neutral-950 `#252829` | Page |
| Card | white `#FFFFFF` | neutral-900 `#363A3A` | Cards, inputs |
| Border | neutral-200 `#C2C8C8` | neutral-800 `#474C4C` | Card and input borders |
| Text | aqua-950 `#002E30` | neutral-50 `#EFF5F5` | Body text |
| Muted text | neutral-700 `#5A5F60` | neutral-300 `#ACB2B2` | Dates, hints |
| Primary fill | Aqua Splash `#85CED1` | Aqua Splash `#85CED1` | Buttons, chips, header; text on it is aqua-950 |
| Primary text | aqua-700 `#1F686B` | aqua-300 `#79BCBF` | Links, active states |
| Focus | aqua-500 `#4A9194` | aqua-500 `#4A9194` | Focus ring |
| Accent | coral-400 `#E48063` | coral-300 `#FA9679` | Cheers, streak dot |
| Success | green-700 `#086B51` | green-300 `#6DC0A2` | "You're going" |
| Danger | red-700 `#B42318` | red-300 `#FF8A80` | Errors, delete |
| Beer social | gold `#FAC618`, text gold-700 `#7B5A00` | gold `#FAC618`, text gold-200 `#F0C034` | Beer social date and pill |

**Fonts.** Titles use Nunito (800 to 900), which is rounded and friendly. Everything else uses Be Vietnam Pro (400 to 700), which is drawn for Vietnamese diacritics. Both replace Baloo 2 and Plus Jakarta Sans.

**Motion.** Cards and buttons lift on hover, controls shrink slightly when pressed, and a newly selected option pops. Screens fade up when they open, leaderboard and weekly bars grow in, the cheer hand waves, and form errors shake. All motion is off when the device asks for reduced motion.

**Avatars.** Every user always has an avatar. A user who signs in with Facebook gets their Facebook profile photo as their avatar automatically. A user who signs in by email gets a drawn default avatar (face, hair, skin, top and background colour), so no one ever shows a blank circle. The editor offers "Use Facebook photo" to Facebook users who have switched away from it, and reset to default returns them to their Facebook photo. On Me, tapping the avatar opens the avatar editor, where the user can upload a photo (PNG, JPG or WebP, up to 2 MB), restyle the drawn avatar (hair or swim cap, skin, hair or cap colour, top, background, goggles or glasses), go back to the drawn avatar, or reset to the default. Avatars show on the leaderboard, the feed, who is going, comments, the header and Me.

**Status.** A user can set a short status of up to 60 characters on Me, for example "Aiming for 5 km this week". It shows under their name on the leaderboard. They can edit or clear it at any time.

**Languages.** Every new string exists in English and Vietnamese.

**Platform.** Web and iOS ship together. The iOS app matches the prototype now: the same features, rules and look as web, with no club code. It is built in its own repo.

## Acceptance criteria

**Open community**

- AC-1: A new user who signs in with Facebook or a magic link lands on home with no club code screen, and the club code screen no longer exists.
- AC-2: Existing T-MEN members, events, RSVPs, expenses and history are all still there after the release.
- AC-3: Signed out, only the landing page loads; every other route redirects to sign-in.

**Sessions**

- AC-4: Any member creates a swimming or beer social session and is its organizer.
- AC-5: A session shows its place name and address, and a map link when one was given.
- AC-6: An organizer creates a weekly swimming series on chosen weekdays and time (e.g. Mon, Wed, Fri at 5:15 AM). Each occurrence appears on home with its own RSVPs, and the organizer can cancel one occurrence or end the series.
- AC-7: A member RSVPs "going" or "not going" and can change their answer; the session lists who is going.
- AC-8: Members comment on a session. The author, the session's organizer and admins can delete a comment.
- AC-9: Cost split and bank QR upload work as before.

**Swim log**

- AC-10: A member logs a swim with a date and metres, plus an optional Strava link; a link that is not a valid URL is rejected.
- AC-11: After a swimming session they marked "going" has started, the member is asked "Log your swim?" and the saved log is linked to that session.
- AC-12: A member logs a solo swim not linked to any session.
- AC-13: Every member can see every log. Only the owner can edit or delete it, and that is enforced in the database, not only in the UI.
- AC-14: A member gives a log a cheer and can take it back; the log shows the cheer count.

**Dashboard**

- AC-15: "Me" shows the existing personal stats plus the member's weekly total, monthly total and streak.
- AC-16: "Community" shows a leaderboard of metres for this week, this month and all time, each member's weekly and monthly totals and streak, and a feed of recent logs, newest first.
- AC-17: Weeks start on Monday in Asia/Saigon time, and a streak is the count of consecutive weeks with at least one log.

**Moderation**

- AC-18: An admin removes a user, who is signed out and cannot sign back in.
- AC-19: An admin deletes any session, log or comment.
- AC-31: An admin restores a removed user, who can then sign in again.

**Profile**

- AC-28: Every user, new or existing, shows an avatar everywhere their name appears; a user who has never set one shows their Facebook profile photo if they signed in with Facebook, otherwise a drawn default avatar.
- AC-29: On Me, tapping the avatar opens the editor. The user can upload a PNG, JPG or WebP photo up to 2 MB (other files are rejected with a message), restyle the drawn avatar, switch back to the drawn avatar, or reset to the default; saving updates the avatar everywhere.
- AC-30: A user sets, edits or clears a status of up to 60 characters on Me, and it shows under their name on the leaderboard.

**Look and quality**

- AC-20: The colour tokens in the Look table are used in light and dark themes: primary buttons, selected chips, the active tab, the header and swimming sessions use Aqua Splash #85CED1 with aqua-950 text; coral marks cheers and streaks; gold remains only for beer social.
- AC-21: The contrast test passes at WCAG AA in both themes with the new colour.
- AC-22: Every new string is in English and Vietnamese.
- AC-23: The new screens have no overlap or clipping at 375, 768 and 1280 px in Chromium, Firefox and WebKit.
- AC-24: Playwright tests cover create session, weekly series, RSVP, log a swim, cheer and the community dashboard, and run in CI.
- AC-25: Lighthouse performance on the landing page stays at 90 or above.
- AC-26: Titles render in Nunito and all other text in Be Vietnam Pro, with Vietnamese diacritics correct on every screen.
- AC-27: Cards, buttons, chips and tabs animate on hover, press and selection as in the prototype, and every animation is off when the device asks for reduced motion.
- AC-32: The iOS app ships in the same release with the same features, rules and look as the web app and the prototype, and has no club code screen.

## Success metrics

The release works if, by 31 March 2027, both targets hold. There is no analytics, so both are counted from the database.

| Metric | Target | How it is measured |
| --- | --- | --- |
| Weekly swimmers | 30 members log at least one swim each week | Distinct log owners per Monday-to-Sunday week |
| Logged sessions | 80% of swimming sessions have at least one linked log | Past swimming sessions with a linked log, divided by all past swimming sessions |

## Out of scope

- Groups, friends, friend requests and blocking
- Push and email reminders
- Importing swims from Strava, Garmin or Apple Health (a Strava link is only a link)
- Goals and personal bests
- Live chat, and comments on logs
- A "maybe" RSVP, guests and attendance caps
- Google sign-in; Sign in with Apple on web stays a later ticket
- New languages beyond English and Vietnamese

## Decisions

All were decided by TP on 2 December 2026.

| Decision | Why |
| --- | --- |
| Next version of the live app, not a new product | Keeps the existing members, data and screens |
| Remove the club code; one open community with no groups or friends | Anyone who swims should be able to join without a code |
| No new roles | Member, organizer and admin cover it |
| Keep T-MEN; Aqua Splash replaces gold as primary, with dark text; gold stays for beer social | Keeps the brand while giving it a water colour; the colour is too light for white text |
| Web and iOS together; the iOS app matches the prototype now | Members get the same app on every device, and nobody is left on the club code |
| Swimming and beer social only; weekly recurrence for swimming | The club swims Mon, Wed, Fri at 5:15 AM |
| RSVP stays going / not going | Simple enough for the group |
| Place name, address and optional map link; comments but no live chat | People need to find the pool; chat is out of scope |
| Costs and bank QR unchanged | They already work |
| Any member can create a session | Open community |
| Log is date, metres and an optional Strava link, entered by hand | Keeps logging fast; imports can come later |
| Logs link to a session optionally, via a prompt; solo swims allowed | Feeds the logged-sessions metric without forcing it |
| Logs visible to every member | It is one community |
| Weekly and monthly totals plus a streak; no goals or personal bests | Enough to motivate for now |
| One-tap cheers on logs | Light social feedback without comment threads |
| Facebook and magic link; Apple later; no Google | No change to sign-in setup |
| Admins remove users and delete any content | Open sign-up lets strangers in |
| English and Vietnamese | Same as today |
| One release | TP's choice |
| The clickable prototype is the reference for look and flows | TP reviewed and approved it |
| Colour tokens come from UI Color Palette scales built on Aqua Splash #85CED1, with coral as the accent | One harmonious system with checked contrast; coral is close to Aqua Splash's complement |
| Nunito titles and Be Vietnam Pro body | Rounded titles suit the water theme; the body font is drawn for Vietnamese |
| Every user has an avatar, a drawn default they can change or replace with a photo | No blank faces in an open community |
| A short status on Me, shown on the leaderboard | Replaces a separate "Change avatar" link; adds a light personal touch |
| Hover, press and selection animations | The app should feel alive and responsive |
| Errors use their own red, not dark coral | Errors must not look like a cheer or a streak |
| Facebook profile photo is the default avatar for Facebook sign-ins | Members recognise each other by face; email users still get a drawn avatar |
| An admin can restore a removed user | A removal made by mistake can be undone |

## Open questions

- [x] Decided 2 December 2026: an admin can restore a removed user (AC-31).
- [x] Decided 2 December 2026: the iOS app matches the prototype now, in the same release, with no club code (AC-32).
- [x] Decided 2 December 2026: errors get their own red (red-700 #B42318 light, red-300 #FF8A80 dark).
- [x] Decided 2 December 2026: the dark theme stays neutral charcoal (neutral-950 #252829); deep aqua was tried and reverted.
- [x] Decided 2 December 2026: a Facebook user's profile photo becomes their avatar automatically; email users get the drawn avatar.
