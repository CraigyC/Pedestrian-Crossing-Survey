# Pedestrian Crossing Survey

A phone web app for counting the people who use a pedestrian crossing, and
working out PV² for the site. It is built the same way as the Saturation
Occupancy app: big buttons you tap at the roadside, results worked out for you.

## How to use

1. **Create a project.** Enter the site name and tap **Create project**. The site
   name is what the project is saved under, and it names the exported CSV file.
   Saved projects are listed on the home screen and can be reopened at any time
   to add more surveys.
2. **Pick the survey length:** 15 minutes, 30 minutes or 1 hour (the default).
3. **Start a survey.** Tap **Start a survey**, then **START** to set the clock
   running. The clock counts down and the survey ends by itself when time is up.
   - Tap the button for each person as they cross, under the direction they are
     walking: **Standard pedestrian**, **Children**, **Older adults** or
     **Disabled people**.
   - Tap **VEHICLE** for each vehicle, both directions. If a second person is
     counting vehicles, turn the button off and type their total in afterwards.
   - Before tapping a person, **Red man** or **Away from crossing** flags them.
     The flag applies to the next tap only.
   - **Undo last** removes the most recent tap, person or vehicle.
     **End survey** stops early (the hourly rates use the time actually
     surveyed) or discards the survey.
   - Buttons register on touch-down, and the screen stays awake. If the page is
     closed mid-survey, reopening the app carries on with the same survey.
4. **Review.** Each survey shows its PV², counts by type and direction, and a
   5-minute breakdown. Enter or correct the vehicle total there.
5. **Set up** (bottom of the project screen): rename, add or remove pedestrian
   types, give a type a PV² weight, turn the VEHICLE button on or off, and name
   the two directions or count both together.
6. **Export.** **Send** opens the share sheet (Mail, Messages, Save to Files) with
   a text summary and a CSV. **Download CSV** and **Copy results** are also there.

## The calculation (PV²)

For each survey, lasting `m` minutes:

- `P` = pedestrians per hour = (Σ count × weight for each type) × 60 / `m`.
  All weights are 1 by default, which gives plain PV². Change a type's weight,
  for example to 1.5, if your assessment weights vulnerable groups.
- `V` = two-way vehicles per hour = vehicles × 60 / `m`.
- `PV² = P × V²`.

For the site, the surveys are ranked by PV², and `P` and `V` are averaged over
the busiest four (or fewer, if fewer surveys have vehicle counts). The site
PV² is `P̄ × V̄²` from those averages: the usual "average of the four busiest
hours". Surveys with no vehicle count are left out of PV².

## Installing on an iPhone

`docs/` is the whole app. Host it on any HTTPS static host, for example GitHub
Pages (Settings → Pages → deploy from a branch, folder `/docs`; needs a public
repo or a paid GitHub plan) or Netlify Drop (drag the `docs` folder onto
app.netlify.com/drop). Open the address in Safari, then **Share → Add to Home
Screen**. It then opens full-screen, works without signal, and keeps projects on
the phone. Projects live in Safari's storage for that site, so send anything
important rather than relying on the phone alone.
