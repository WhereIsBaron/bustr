BUSTR: Jail Bust Assistant + PDA (Baron)
========================================

BUSTR helps you win the busting game before you ever click a prisoner. It shows
you how many jail busts you can safely make right now, and which prisoners are
the easiest to bust, so your nerve goes into busts that actually land instead of
landing you in jail.

Install: https://greasyfork.org/en/scripts/585973-bustr-jail-bust-assistant-pda-baron
Supports desktop and Torn PDA.


WHAT IT DOES
------------
- Reads only your own Torn data (level and perks) plus the jail page already open
  in front of you. It never touches anyone else's data.
- Adds a hardness score and a live success percentage to every prisoner on the
  jail page, so your real odds are right there at a glance.
- Tracks your bust penalty, the hidden cooldown that builds up as you bust, and
  estimates how many busts you have left before your success rate drops off.
- Learns from your own results to fine-tune its predictions to you. This
  adaptive calibration starts from your perks and follows your own results more
  and more as they build up, from your very first logged bust. It is fully
  passive and reads only the bust-result text Torn already shows you.
- A bust history in Settings: the busts you attempted and the odds BUSTR showed
  you, for today, the last 7 days or all time, grouped by day. Landed busts BUSTR
  missed are filled in from Torn's own bust log, so history and Bust stats agree.
  Captive names stay on your device and are never uploaded.
- Bust stats on the jail bar: a calendar of your busting - tap any day for its
  busts, landed, failed, arrests, success rate against the odds BUSTR showed,
  plus your best streak and best day. Read-only, from your own logged busts.
- Optional Quick Bust / Quick Bail (off by default): relabels Torn's own
  bust/bail link so your single click skips the "are you sure?" step. Quick Bust
  sits on the jail bar; Quick Bail is switched on in Settings.
- Optional Easy Bust / Easy Bail (off by default, behind a consent prompt): a
  one-tap button on the jail header that sends one request for the single best
  shown target - bust picks the highest success %, bail the cheapest. Strictly
  one tap = one request; see the rules note below.
- A jail-list refresh button that reloads just the captive list in place, with no
  full page reload. Your busts left and penalty % sit at the right-hand end of the same bar.
- Puts its settings button in Torn's sidebar right under TornTools, styled to
  look like a native row. An "Active on" setting lets you keep BUSTR everywhere
  or confine it to the jail page only (where it then hides itself completely off
  the jail page).
- On PDA, press and hold the Jail button for a small card with your busts left,
  your penalty % and the BUSTR settings button, so the nav bar stays clear. Off by
  default; switch on "Hold Jail for details" to use it.
- Text size (Normal / Large / Extra large) and Theme (Auto / Light / Dark)
  settings under General: bigger, bolder numbers, and a light look for
  BUSTR's windows that follows Torn's light mode.


YOUR PRIVACY AND YOUR ACCOUNT COME FIRST
----------------------------------------
- BUSTR never automates anything: no bots, no loops, no timers, and it never acts
  on its own or walks the target list. By default it is fully read-only - it
  reads the page and shows you numbers and colours. Two opt-in helpers (off by
  default) go further only on your command: Quick Bust relabels your own click to
  skip Torn's confirm step, and Easy Bust (behind a consent prompt) sends one
  bust request for one chosen target per tap of its button. Both stay strictly
  one deliberate tap = one request, same page, never more. The full statement
  lives in the COMPLIANCE NOTE at the top of the script, and it is a hard rule.
- Your API key is stored in your browser and used for Torn's own official API.
  If you turn on cloud sync, it is also sent once to BUSTR's sign-in server,
  which checks it with Torn to confirm your Torn ID and then discards it. It is
  never stored or shared.
- By default everything BUSTR stores stays on your device, through your userscript
  manager or localStorage on PDA. The only exception is the optional cloud sync
  below, which is off unless you turn it on.
- Optional cloud sync (opt-in, off by default): you can choose to back up your
  bust history so it follows you across your devices - desktop and Torn PDA both,
  so your phone and computer share one history. It asks for explicit consent the
  first time you enable it, and uploads your bust history along with the context
  behind your predictions - your bust perks, level, calibration, BUSTR settings
  and script version - all so the success model can be improved. If a job perk
  makes Torn show you its own success chance, that number is stored too, with
  the captive's level and time left (no names). The upload is
  tied to your verified Torn player ID so your history follows you across devices;
  the uploaded data itself never includes your API key, your name or faction, or
  the names of the players you bust. It can be turned off and its cloud copy
  deleted at any time from the settings panel. Leave it off and BUSTR is fully
  local, exactly as before. When it is on it is deliberately lightweight: a whole
  busting session is saved in a single upload and it only checks for changes from
  your other devices about once an hour, so it adds no noticeable overhead.


PERFORMANCE
-----------
The refresh rate in Settings (default 30 seconds, down to a 15 second floor) only
changes how often the on-screen numbers redraw (your penalty itself counts down
every second, worked out on your device). It does not change how often BUSTR
calls the Torn API. Those calls happen only on the jail page: your bust log at
most once every 35 seconds, your level and perks at most once a day. Off the jail
page BUSTR makes no background API calls at all: your bust log can only change
when you bust (which happens on the jail page), so everywhere else the budget
badge is shown from cached data plus simple time-decay, with zero requests. The
one extra is a single check of your key's type when you open Settings. BUSTR
also pauses completely whenever its tab is in the background. The result is
negligible API, CPU, and battery use, even on lower-end devices.


HELPING IMPROVE BUSTR
---------------------
The settings panel has an optional "Copy debug export" button. It is opt-in and
one-way, with no import. It copies a JSON snapshot of your level, settings,
detected perks, current penalty, calibration, and logged bust history to your
clipboard, so you can share it with the maintainer if you want to help improve the
model. It never includes your API key, your Torn username or faction (the
script does not read or store those), or the names of the players you bust.
Your Torn player ID is read only if you turn on cloud sync, to identify your
cloud backup; even then it stays on your device and is kept out of both the
export and the uploaded data.


REQUIREMENTS
------------
A Torn API key with the basic, perks, and log selections, which is your level,
your bust perks, and your own bust history. Nothing else. You do not need to hand
over a Full Access key: the settings panel has a "Create a key for BUSTR" button
that opens Torn's API page with exactly those three boxes pre-ticked and nothing
else, so the key it makes cannot touch your money, your mail, or your faction.
Generate it there, paste it back in. It is stored on your device only and sent
nowhere except Torn's own API. When you open Settings, BUSTR also asks Torn once
what kind of key you saved (the key's own info, which any key can read, so no
extra box is needed); if it can do more than BUSTR needs, BUSTR tells you and
offers the Create button.


HOW THIS DIFFERS FROM THE ORIGINAL BUSTR
----------------------------------------
This build began as Adobi and Ironhydedragon's original BUSTR (forked at v1.0.11)
and has grown well past a simple bugfix branch. Alongside their hardness score and
penalty budget tracker, it adds a full per-target success prediction, built from
the community Advanced Jail Bust Guide and then fitted and cross-validated against
real logged bust outcomes: penalty is weighted at the strength the data actually
shows, and the displayed odds are calibrated so they mean what they say. Easy
targets read in the 90s, and the odds drop away fast on targets far harder than
you, because in the real outcome data almost nothing lands past about 12 times
your skill. Add adaptive calibration that keeps learning
from your own results, perk-aware calibration, a proper in-page settings panel,
and a dedicated nav button with your live numbers on both desktop and PDA. In
short, this one also tells you your odds, not just your hardness and budget
numbers.


CREDITS
-------
This is a fork of BUSTR v1.0.11 by Adobi and Ironhydedragon, published separately
with their blessing. The original is still maintained and worth a look if you want
the lighter version: search Greasy Fork for "BUSTR: Busting Reminder + PDA".

Everything here is built on their foundation. The hardness score, the penalty
budget model and the jail list integration are theirs. This build adds the
per-target success prediction and its calibration against real outcome data,
adaptive calibration, reliability and storage hardening, the settings panel, and
the PDA nav integration, by The_Baron [1467784].

Credit also to RussianRob and Nosy, whose corrected penalty decay curve landed in
the original's v1.1.0 and turns out to match the one derived here independently.


LICENSE
-------
Free, open source, MIT licensed - the same terms as the original BUSTR.
Copyright (c) Adobi and Ironhydedragon (original BUSTR) and The_Baron [1467784]
(this fork). You are free to use, copy, modify, and redistribute it under the MIT
License. See the LICENSE file for the full text.
