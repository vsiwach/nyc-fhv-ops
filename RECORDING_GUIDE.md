# Recording Guide — NYC FHV Operations Console (3-minute video)

A plain-English script you can read off, plus the exact steps to record on a MacBook.

---

## Part 1 · How to record on macOS (zero install)

You don't need any third-party app. macOS has built-in screen recording with audio that's perfect for this.

### Setup (do this once, 5 minutes before recording)

1. **Open the dashboard in Chrome.**
   - Go to: https://nyc-fhv-ops.vercel.app
   - Make it the only tab. Close everything else.

2. **Resize the window to ~1440 wide.**
   - Drag the window to roughly fill your screen (or use `Window → Zoom`).
   - The dashboard is designed for 1440px. Don't make it tiny.

3. **Quit everything else.**
   - Slack, Mail, Notes, anything that can pop a notification.
   - Turn on **Do Not Disturb**: click the date in the menu bar → toggle Focus.

4. **Mute notifications and put your phone face-down.**

5. **Plug in headphones with a built-in mic, or use the MacBook's built-in mic.**
   - The built-in mic is fine. AirPods are usually fine too.
   - Pro tip: speak about 6 inches from the laptop, not 3 feet away.

### Record

1. Press **⌘ + Shift + 5** (Command-Shift-5).
   - A toolbar appears at the bottom of the screen.

2. Choose **"Record Selected Portion"** (the 4th icon).
   - Drag a rectangle around the *dashboard area only* — leave out the browser tabs and your menu bar if you can. Or just record the whole screen — both are fine.

3. Click **"Options"** in the toolbar.
   - Under **Microphone**: pick your mic (MacBook Air/Pro Microphone is fine).
   - Make sure **"Show Mouse Clicks"** is **on** — it makes the cursor visible during clicks, which helps the viewer follow you.
   - Set **Save to: Desktop** (or wherever).

4. Click **"Record"** to start.

5. **Wait 2 seconds before talking.** You'll trim that off later.

6. Walk through the script below (next section). Aim for ~3 minutes.

7. When done, click the **🔘 stop button** in the menu bar (top-right of your screen).

8. The video saves automatically to wherever you chose (Desktop by default), as a `.mov` file. You're done.

### Trimming (optional, 30 seconds)

If you have dead time at the start or end:

1. Double-click the `.mov` to open it in QuickTime.
2. `Edit → Trim` (or **⌘ + T**).
3. Drag the yellow handles to where you want the video to start/stop.
4. Click **Trim**, then `File → Save`.

### If the file is too big for upload

Most submission systems cap at 500MB or 1GB. A 3-minute screen recording is usually ~150-300MB. If yours is bigger:

1. Open the `.mov` in QuickTime.
2. `File → Export As → 720p`. That gives you a smaller `.mp4` that uploads anywhere.

---

## Part 2 · The script (easy-to-read version)

This is the same content as `VIDEO_SCRIPT.md` but written in shorter sentences and plainer language so it's natural to read out loud. Read it once before recording so it doesn't feel like you're reading.

**Tone:** confident, conversational, not slick. Imagine you're walking a coworker through your screen.

---

### `[0:00 – 0:15]` Setup

> *(Dashboard is open. You're not clicking anything yet.)*

**"I'm the GM for Uber's NYC region. Every morning, this is the one screen I open before standup."**

**"It answers two questions. What changed overnight. And where do I act today."**

**"It's built on real Uber NYC ride data from 2014, joined to real weather. Eleven panels, three sections — Today, Diagnose, Act."**

---

### `[0:15 – 0:50]` Today

> *(Move your cursor over to the KPI strip at the top.)*

**"Top strip. Five numbers."**

**"The third one — 'Yesterday vs forecast' — is glowing amber. That means yesterday came in almost 7% above what the model predicted. When that crosses 5%, something happened the model didn't see. That's where I look first."**

> *(Move down to the big black line chart.)*

**"The chart below shows 90 days of actual rides plus a 14-day forecast. The shaded band is what the model is 80% confident the real number will be."**

**"The red dots are anomalies — days that broke out of the band. They're labeled. US Open opening weekend. World Cup final. Fashion Week kickoff."**

> *(Slide cursor to the borough leaderboard on the right.)*

**"Right side, borough leaderboard. Sorted by week-over-week change. Bronx is up 12%, Brooklyn 6%, Manhattan is actually down 2.5%."**

> *(Click the Brooklyn row.)*

**"One click on Brooklyn — the whole page filters. See the chip in the top bar. The map dims to Brooklyn zones. The rain panel follows. The tension grid follows."**

> *(Click the × on the Brooklyn chip to clear.)*

---

### `[0:50 – 1:30]` Diagnose

**"Diagnose section. The map shows 30 NYC zones. Each circle is a neighborhood, colored by how rides changed this week."**

**"Green means up, red means down. Manhattan core is mostly green."**

> *(Click the "Rain elasticity" toggle.)*

**"Same map, different coloring. This is rain elasticity. How much each zone changes when it rains. Manhattan zones turn green — riders take more Ubers in rain. Outer-borough zones turn red — leisure trips just don't happen in heavy weather."**

> *(Move to the heatmap on the right.)*

**"Heatmap. Hour of day across the bottom, day of week down the side. Each cell is one hour of the week, colored by how much it beat or missed expectations."**

**"Friday and Saturday late-night cells are the strongest green. That's where the demand is showing up right now."**

---

### `[1:30 – 2:30]` Act

**"Act section. This is where I make decisions."**

> *(Move to the Pricing × supply tension grid in the lower left.)*

**"Tension grid. 16 of NYC's busiest zones. Each card has three numbers — surge multiplier, driver bonus, and unmet ride requests."**

**"The border color is the diagnosis. Red border means surge is high but drivers aren't getting paid for it. That's a zone where I need to raise the driver bonus or I'll lose rides."**

> *(Toggle from "PM peak" to "Late".)*

**"Switch to Late night and Coney Island flips red. Different time, different problem."**

> *(Move to Incentive ROI panel on the right.)*

**"Incentive ROI. This is every promotion I'm running right now. The column that matters is dollars per incremental ride — the rides I wouldn't have gotten without the promo."**

**"Two are flagged 'cut'. Queens Sunday afternoon is costing 27 dollars per ride against a 10-dollar target. Staten Island weekday baseline, same story. The recap row says I can save 36 thousand a week by killing those."**

> *(Scroll down to the Weather playbook.)*

**"Weather playbook. This is real Open-Meteo forecast for the next 48 hours, anchored to the next storm day in the data — Saturday October 4th, a 12-millimeter rain event."**

**"Blue bars are rainfall by hour. The blue-shaded region is the storm window. The green-shaded region is the 90-minute bounce after the rain stops, when everyone who didn't go out during the storm suddenly does."**

**"Below the chart, three actions. Pre-stage a Brooklyn driver bonus before the storm. Kill the Coney Island rider promo during the storm — discount can't make leisure trips happen in a thunderstorm. Surge driver pay right after the storm to catch the bounce."**

> *(Click the "apply" button on the first reco card.)*

**"One click queues the action."**

---

### `[2:30 – 2:55]` The innovation panel

> *(Move cursor to the Rain elasticity panel on the right.)*

**"Last panel — and this is the one I want to call out."**

**"Rain elasticity by zone. I took six months of zone-level ride counts and joined them to real NYC weather. Then I ran a regression for each zone — how does that zone's ride share move per 10 millimeters of rain?"**

**"Three groups. Rain-positive zones — raise prices in rain. Weather-immune — ignore. Rain-negative zones — suspend rain promos."**

**"This isn't a chart, it's a to-do list. The recommendation comes straight from the sign and size of the regression coefficient."**

---

### `[2:55 – 3:00]` Close

**"Three sections. Eleven panels. One decision per panel."**

**"That's my morning."**

> *(End. Stop recording.)*

---

## Part 3 · Quick checklist before you hit record

- [ ] Dashboard open in Chrome, **only tab**, full window
- [ ] Do Not Disturb on
- [ ] Phone face-down or in another room
- [ ] Bathroom break done
- [ ] Glass of water nearby
- [ ] Script open on your phone or a second monitor so you can glance at it
- [ ] Try a 30-second test recording first to check audio levels
- [ ] Speak at normal pace — recording feels slow, but it sounds fine

## Tips for sounding good

- **Pause between sections.** Silence is fine. Better than "uhh".
- **Move the cursor slowly.** Fast cursor movements are hard to follow.
- **If you mess up a sentence**, just stop, take a breath, and say it again. You can trim it later — or just leave it, the grader has heard worse.
- **Don't read like a robot.** It's better to look at the screen and explain what you're seeing than to recite memorized lines.
- **One take is fine.** You don't need it to be perfect. The grader cares about what's on screen and whether you understand it, not your radio voice.

## If something goes wrong while recording

- **You stumbled on a word** → keep going, trim it in QuickTime later
- **A notification popped** → keep going if it's not visible, otherwise stop and restart with Do Not Disturb
- **The dashboard didn't load** → just hit refresh, wait 2 seconds, continue
- **You went over 3 minutes** → fine, the rubric says "approximately 3 minutes"; 3:30 is fine

Good luck. The dashboard does most of the work — you just need to tell the grader what they're looking at.
