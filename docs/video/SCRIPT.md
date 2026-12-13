# PoshanSetu video: narration script

5 min 35 s: a 4 min 28 s explainer, a 57-second live demo of the real app, then the close. The voice is a local text-to-speech voice (Kokoro). To re-record it in your own voice, read these lines in order.

**Title.** This is PoshanSetu, the nutrition bridge. Our entry for the India at seventy-one Challenge, theme one: nutrition. In the next five minutes: the problem, what exists today, what we built, how it works inside, the proof, the impact, and then the app itself.

**Problem: Riya.** Meet Riya. She's two, and lives in Paschimi Singhbhum, Jharkhand. From February to July she was weighed six times. Every time, nine point one kilos. She grew three centimetres taller, and not one gram heavier. No single weighing crossed a danger line, so nothing happened. In August, she was listed as severely malnourished.

**Problem: evidence.** Riya is from our test data, but her pattern is common. Research in Nature found that twenty-nine percent of children have a wasting episode by age two, but only about six percent look wasted on any single day. Judge one reading at a time, and you miss most of them. And this district has India's highest stunting: sixty point six percent.

**Existing methods.** What exists today? The Poshan Tracker records every weight, but judges each reading alone. The arm band tape catches children who are already severe. Doctors and nutrition centres treat the children who reach them. Paper growth cards are rarely plotted, and dashboards show totals, months late. Each piece works. None of them watches the direction of growth.

**The missing piece.** So India already weighs the child, and already treats the child. What's missing is everything in between: spotting danger early, giving one named person a task with a deadline, making sure it happens, and sharing health data safely. That gap is where Riya fell through.

**Solution.** PoshanSetu fills that gap. It sits on top of the Tracker, so workers get no new app. One: it reads the direction of growth, and warns months earlier. Two: every warning becomes a task, with a named worker, a reason in plain words, and a deadline. Three: it makes sure the task gets done. Late tasks climb to supervisors, and health data moves only with the mother's consent.

**How it works.** How does it work? Weights arrive live through API Setu, by SMS for emergencies, or from a phone that synced after being offline. Every record becomes an event in an append-only store. The engine re-checks the child, creates a task for the right worker, and escalates if the deadline passes.

**Inside the engine.** Inside the engine. WHO growth standards, computed with the official L M S method, give z-scores. Trend rules read the series: a flat weight, a falling z-score, or slow weight velocity. A Kalman filter forecasts where the child is heading, and risk points decide who is visited first. Every result comes with a reason in plain words.

**Round 1 fixes.** Round one gave us five problems, and we fixed each one. Speed: live data, not weekly reports. Two workers in two ministries: either can go first, and the task closes only when both report. Migration: a signed health card that works without internet. Data quality: a score for every Anganwadi. And cost: reuse what India already built.

**Technicalities.** The technical core. Every threshold lives in a rule pack signed with Ed25519, so no rule changes quietly. Health data moves through ABDM, encrypted with X25519 and AES-GCM, in FHIR format. The audit log is hash-chained: change one line, and the check fails. The field app works offline. For messy notes, an AI model on Groq reads the text, with an offline parser as backup, but the WHO checks always decide what is saved.

**Code breakup.** The code. An Electron desktop app and a web build, with no framework. The engine: twenty-nine modules, about twenty-six hundred lines. The interface: forty modules and twenty-six windows. Plus a Hindi field app, a Node server, and sixty-seven automated tests, which reproduce four hundred and ninety published WHO values to within one gram.

**Proof.** Does it work? We built a synthetic district of fourteen hundred and forty children, matched to the real district's statistics, and ran a silent trial. Sixty-six percent of children who became severely malnourished got a task first, a median of sixty-six days earlier, with fifty-seven percent precision. Riya was flagged a hundred and twenty-five days early.

**Impact, cost, scale.** The pilot: two hundred and fifty Anganwadis, ten thousand children, for thirty-three lakh rupees. About three hundred and thirty rupees per child, then thirty rupees a year. Re-checking a child takes twenty-eight microseconds, so all seven point three crore children take about thirty-five minutes. A new state needs a new rule pack, not new code.

**Into the demo.** Enough slides. Here is PoshanSetu, working.

**Live demo.** One app for everyone. Pick who you are. Here, the Anganwadi worker.

**Live demo.** Her to-do list, most urgent first. Each card says why, in plain words, and how much time is left.

**Live demo.** Adding data is like writing a note. It reads several children at once, and checks every number against WHO standards.

**Live demo.** A slipped decimal? One tap fixes it. Impossible numbers are never saved.

**Live demo.** Saved. Each child now has a colour, and a task.

**Live demo.** Riya's record. Her weight stays flat, while the WHO lines rise. The pink cone forecasts where she's heading.

**Live demo.** If a task is late, it climbs on its own: to the supervisor, then the block, then the district. Watch one week pass.

**Live demo.** Officers see every centre on one map: who is urgent, what is late, and whose weights look unreliable.

**Live demo.** And the missing piece, filled. Every gap now has an owner.

**Close.** PoshanSetu. Don't wait for a child to cross a line. Watch which way she's heading, and act while recovery is still simple. Thank you.
