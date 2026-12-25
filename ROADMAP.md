# Mirrormere roadmap

> **See what lies beneath the surface.**
> Know how it breaks before it does.

Status: planning finished, nothing built yet. This file is written so that a new
development session can start from it with no other context.

## 1. What we are building

Some outages do not end when their cause does. A short spike makes requests time
out, clients retry, and the retries keep the service overloaded after normal
traffic returns. This is called a **metastable failure**. In this file we call it
a **collapse**.

A new release can pass every test, answer correctly and be just as fast on a calm
day, yet need a much smaller spike to collapse. Mirrormere finds that out before
the release:

1. It records the traffic pattern of a live HTTP service.
2. It runs the live build and the candidate build in an isolated **mirror**.
3. It uses the calm logs to work out which shocks are worth trying.
4. It applies those shocks in the mirror and watches whether each build recovers.
5. It reports one of three verdicts:
   - **Collapses sooner:** "the candidate collapses at a spike 22% smaller than
     the live build (range 14 to 29%, 8 paired runs)", or "the candidate collapses
     at 2.4x normal load; the live build survived everything up to 20x".
   - **No sooner than the margin:** "any loss is smaller than 10%", or "neither
     build collapsed up to 20x".
   - **Cannot tell:** and what would settle it.

The name comes from Tolkien's lake that shows the stars in daylight: what is
really there, hidden by the glare, and shown to those who look into still water.

### The headline measurement

**Breaking point:** the spike size, as a multiple of normal load, at which the
service has a 50% chance of collapsing. It is always stated with the spike length,
the normal load and the client retry policy. Spike length matters: a short spike has to be
bigger to do the same harm.

**No breaking point found.** Some builds never collapse. If a build survives the
largest spike tried (20x by default), record "above 20x", not a number. If the
collapse rate does not cross 50% cleanly as spikes grow, the answer is `cannot tell`.

**Maximum throughput** is a different number, reported separately: correct answers
completed per second (a 503 does not count), with retries off, whether or not the
client had already timed out. Both builds are offered the same load, 120% of the live
build's capacity, for 30 seconds. In the lab, capacity is slots divided by mean work
time. Elsewhere, raise the load in steps until correct answers per second stop rising.
Two builds can match on this while only one recovers from a shock.

**Goodput** is the share of new user requests that got a correct answer within the
client's timeout on any attempt. Group requests by their scheduled arrival, in
5-second bins, and divide by the number scheduled, so that random arrivals do not
add noise. Compare each bin with the level before the spike, which is the goodput over
the whole warm-up.

### How a run is labelled

After the spike, new requests return to normal load. That is checked against the
generator's schedule, not the observed count, which varies by chance. Then watch
the **hold window**:

| Label | Meaning |
|---|---|
| `recovered` | The last two bins are at or above 95% of the level before the spike |
| `stuck` | Every bin is below 80% of that level. An interim label: retries are then switched off as a check |
| `collapsed` | Stuck, and the retries-off check brought it back, so the retries were the cause |
| `undecided` | Anything else, including stuck runs that switching retries off did not rescue |

**Hold window:** the longest of 60 seconds, 20 x the client timeout, and 5 x the drain
time, rounded up to whole bins. Its first bin starts when the spike ends. Lab services
may use 20 seconds in place of 60, once milestone 1 has shown it gives the same labels.
Both builds in a comparison use the longer of their two windows.

**Drain time:** the waiting-line limit divided by (capacity minus normal load). If the
limit is unknown, use the number of unanswered attempts when the spike ends.

**Retries-off check:** after the hold window, start no new retries and keep normal load
running for the drain time plus two bins, and at least 15 seconds. It passes if its last
two bins are at or above 95% of the level before the spike.

## 2. What is new and what is not

Checked in December 2026 with a limited search. Repeat it before any public claim.

| Already exists | Example |
|---|---|
| Copying live traffic to a second system | Envoy, Istio, GoReplay |
| Comparing answers between builds | Diffy, which also compares the old build with itself to cancel noise |
| Comparing speed and errors between builds | [Kayenta](https://cloud.google.com/blog/products/gcp/introducing-kayenta-an-open-automated-canary-analysis-tool-from-google-and-netflix) |
| Comparing **maximum throughput** between builds | [LinkedIn Redliner](https://www.linkedin.com/blog/engineering/archive/redliner-how-linkedin-determines-the-capacity-limits-of-its-ser) |
| Predicting heavy load from light-load logs | [Sutton and Jordan, 2010](https://proceedings.mlr.press/v9/sutton10a/sutton10a.pdf) |
| Finding bottlenecks from tiny pile-ups | [Wang et al., 2013](https://csc.lsu.edu/~qywang/papers/ICDCS13Wang.pdf) |
| Modelling collapse, then stress testing the real service | [Analyzing Metastable Failures, HotOS 2025](https://cdn.amazon.science/a4/ff/894a054e485f9d80936e796fbd07/analyzing-metastable-failures.pdf) |
| Predicting collapse with models and simulation | [Formal Analysis, 2025](https://arxiv.org/html/2510.03551v1), [Characterizing Metastable Faults, 2026](https://arxiv.org/html/2606.00942v1) |

**What we did not find:** a public tool that says, before release, that a new
build needs a smaller shock to get stuck in collapse. We also found nobody who
reads the needed limits from calm logs of a real service, says "cannot tell" when
the logs do not show them, and then runs the experiment that settles it.

The HotOS 2025 authors name automatically generated stress tests in testing
pipelines as future work, so someone else may get there.

**Never claim:** first to compare breaking points, first to predict collapse,
"zero overhead", "exactly what will happen", or an absolute production limit.

## 3. What we know so far

A throwaway pilot ran six small local HTTP servers. Each had a hidden limit on how
many requests it worked on at once, and random work times averaging 25 to 60 ms.
The method saw 38 seconds of calm traffic. Then each server was overloaded to
measure the truth.

| Normal load | True limit | Inferred | Range given | Capacity error | Simple queue formula error |
|---|---|---|---|---|---|
| 30% | 3 | 3 | 3 to 3 | 1% | 36% |
| 30% | 5 | 5 | 5 to 36 | 8% | 51% |
| 45% | 5 | 5 | 5 to 5 | 6% | 33% |
| 35% | 8 | 8 | 8 to 39 | 11% | 52% |
| 40% | 12 | 12 | 12 to 38 | 10% | 52% |
| 15% | 12 | **8, wrong** | 8 to 39 | 36% | 76% |

What this supports, and what it does not:

- Calm traffic can reveal a hidden limit **if the traffic sometimes reaches it**.
  In the wrong case it never did.
- Ranges were often far too wide, and forecasts of the slowest responses were poor.
- This was one run per server, on toy servers.
- **No collapse was tested on a real server.** That is why milestone 1 comes first.

A separate toy simulation (4 workers, 40 ms average work, 1 s timeout, 50% load,
4x spike for 5 s, 5 seeds per case) showed why calm logs are not enough. With no limit
on the waiting line, the service always recovered without retries and always stayed
stuck with 3 retries. With 3 retries and a limit on the waiting line, a limit of 100 or
less recovered and 150 or more collapsed.
**All of these look identical on a calm day.**

A second simulation tested the pair of builds planned for milestone 1, which differ
only in how many requests may wait (settings in milestone 1, 100 seeds per cell):

| 5-second spike | 2x | 2.5x | 3x | 4x to 20x |
|---|---|---|---|---|
| Up to 35 waiting: collapsed | 0% | 0% | 0% | 0% |
| Up to 150 waiting: collapsed | 0% | 81% | 100% | 100% |

In a separate set of 200 runs per build at 6x, switching
retries off rescued every collapsed run. Maximum throughput was
the same for both builds. The waiting-line limit acts as a switch, not a dial: it
decides **whether** a build can collapse much more than **how big** a spike it
takes. These are queue simulations, not real servers.

Calm logs also lose their power quickly as services get bigger. Chance that a
request finds every slot busy at 30% load, with ordinary random traffic:

| Slots | 4 | 8 | 16 | 32 |
|---|---|---|---|---|
| Chance | 3.7% | 0.35% | 0.0045% | about 1 in 100 million |

These facts lead to the two rules at the heart of the design:

1. **The verdict comes from collapse observed in the mirror.** The forecast only
   chooses which shocks to try. It never blocks a release by itself.
2. **The client retry policy is a declared input.** If it is missing, Mirrormere
   tries a grid of policies and reports the boundary, such as "collapses if
   clients retry twice or more". It never prints a plain "safe".

## 4. Scope of version 1

**In:** HTTP/1.1 services on Linux; one service at a time plus its database;
collapse caused by retries; read requests by default; comparison of two builds.

**Out:** HTTP/2 replay, WebSockets and streaming; cloning live databases; chains of
several services; collapse from other causes such as cache loss or garbage
collection; differences smaller than 10%; absolute production limits; a hosted
service; a general dashboard. Absolute limits are out because a mirror on other
hardware breaks at a different point; only the comparison is claimed.

### Feature names

| Name | What it is in version 1 |
|---|---|
| **Still Water** | Thin recorder and isolated mirror, with a measured and published overhead |
| **Stars at Midday** | Reads hidden limits from calm logs, or says it cannot |
| **No Ripples** | Replays traffic and applies shocks, only ever in the mirror |
| **Crown of Durin** | Side-by-side report: answers, speed, maximum throughput, breaking point |

## 5. How it fits together

```
 live clients -> recorder (Go) -> live service
                     |
                     v
              timing log (file) ----> inference and forecast (Python)
                     |                          |
                     v                          v  which shocks to try
              load and shock generator (Go) <---+
                     |
        +------------+-------------+
        v                          v
   live build                 candidate build      (isolated mirror, run in turn)
        +------------+-------------+
                     v
              results (file) -> report
```

- **Go** for anything that touches traffic: one small program, low overhead.
- **Python** (NumPy, SciPy) for inference, statistics and the report's numbers. It
  never runs while a measurement is running.
- The two halves talk only through versioned files, so either can be replaced.

**Timing log**, one JSON object per line. This is the default recording and holds
no bodies, headers, full paths or query strings:

```json
{"v":1,"arrive_ns":0,"finish_ns":25113000,"method":"GET","route":"/items/{id}","status":200,"req_bytes":412,"resp_bytes":1830,"client":"keyed-hash","conn":17,"attempt":null}
```

Lost records are written as `{"v":1,"lost":N,"from_ns":...,"to_ns":...}`.

**Retry policy**, declared by the user:

```yaml
timeout_ms: 1000
max_attempts: 4          # first try included
backoff: {type: exponential, base_ms: 100, max_ms: 2000, jitter: full}
retry_on: [timeout, 502, 503, 504]
server_cancels_abandoned_work: false
```

Suggested layout:

```
cmd/mirrormere/   command-line entry point (Go)
internal/         recorder, generator, retrying clients, mirror control (Go)
lab/              test services with known, settable truth
analysis/         Python package: labels, limits, forecast, statistics, report
benchmarks/       sealed predictions and published results
docs/             method, limits, decisions
```

## 6. Method notes

### Load and shocks

- New requests follow a schedule fixed before the run: random (Poisson) arrivals
  from a saved seed in the lab, recorded times in a replay. It never slows down when
  the service does. A generator that waits for answers hides both slowness and collapse.
- Simulated clients create retries by reacting to timeouts under the declared
  policy. Remove recorded retries from the replay, or they are counted twice.
- Measure latency from the **intended** send time.
- Reject a run if the generator was late by more than 5 ms at the 99th percentile,
  or if it ran out of connections. Otherwise we would measure our own limit.
- On 4 cores: 1 for generator and recorder, 2 for the service, 1 for the database
  and the system.

### Finding the breaking point

Near the boundary the outcome is partly luck, so plain bisection is unreliable. Use an
adaptive staircase aimed at the 50% point, with a fixed spike length (5 seconds by
default) and 20 shots:

- Start every shot from the same state with a new saved seed. Both builds in a pair use
  the same list of seeds.
- Start at 4x. Until the outcome first changes, multiply the spike by 1.5 after
  `recovered` and divide it by 1.5 after `collapsed`. After that, use steps of 1.15.
  Stay between 1x and 20x.
- The breaking point is the geometric mean of the spike sizes used from the second
  change of outcome onwards.
- Repeat an `undecided` or rejected shot at the same size with a new seed. Undecided
  shots count towards the 20; rejected ones do not.
- If the first 5 shots at 20x all recover, stop and record "above 20x".
- The answer is `cannot tell` if the outcome changed fewer than 4 times, or if more than
  4 shots were undecided.

If a build breaks only just above the spike that fills its spare capacity (2x at 50%
load), use a shorter spike, such as 1 second, for both builds. Otherwise there is no
room to see a smaller breaking point.

We simulated this staircase with the comparison rules below, assuming a breaking point
of 4.4x and 6 pairs. Repeated measurements varied by 3.2%. In 2,000 comparisons per
case, identical builds were never called "sooner" and a true 10% loss was found 97% of
the time. Real servers will be noisier, which is what milestones 2 and 3 measure.

**Time cost:** a lab shot takes about 50 seconds (10 warm-up, 5 spike, 20 hold, 15
retries-off check), so one breaking point takes about 17 minutes and a comparison
with 6 pairs about 3.5 hours. Stop a shot as soon as its label is certain.

### Comparing builds

- One sample is one **fresh start of both builds**, in random order. Requests
  inside a run are not independent and must not be counted as samples.
- Statistic: log ratio of the two breaking points, with a paired interval across
  runs. Say "sooner" only when the 95% interval lies wholly on that side. Its
  false alarm rate for "sooner" should then be about 2.5%.
- Fix the number of pairs in advance from the measured variation, never fewer
  than 6. Aim for 90% power so that the 80% gate is not a coin flip. Rough guide for
  a 10% drop at only 80% power: 6 pairs if runs vary by 5%, 17 if they vary by 10%.
- Say "no sooner than the margin" when the whole interval shows a loss smaller than
  10%, or a gain. Check this rule first: an interval of 2 to 8% loss is "no sooner",
  because smaller differences are out of scope.
- If neither rule applies, the answer is `cannot tell`.
- When a breaking point is "above 20x" there is no ratio. If that is true of the
  live build in every pair and of the candidate in none, say "collapses sooner" and
  give no percentage. If it is true of the candidate in every pair, say "no sooner".
  Any other mix is `cannot tell`, and so is a
  comparison in which any single measurement was `cannot tell`.

### Reading a hidden limit from calm logs

This is the approach that worked in the pilot. It assumes first come, first served
and one shared limit; real services may break both assumptions.

1. Sort requests by arrival. For each, count how many earlier ones are unfinished.
2. Requests that arrive at an empty service show the true work time. Fit a smooth
   density to the logarithm of those times.
3. For each candidate limit `c`, work out when each request must have started: its
   arrival time, or, if later, the `c`-th largest finish time among the requests
   before it. Work time is finish minus start.
4. Score `c` by how well all work times fit the density from step 2. Convert the
   density back from log time by dividing by the time.
5. Mix in a small constant density for outliers, **uniform in time, not in log
   time**, and give impossible (zero or negative) work times a much lower one. The
   pilot first got this wrong and always answered 1.
6. Turn scores into a range. If too few requests ever had to wait, answer "at
   least N". The highest limit tried must never be reported as an upper bound.

### Forecasting a shock

Run an event-by-event simulation with the measured work times, the inferred limit,
the declared retry policy and the waiting-line limit, over every setting the logs
allow. Do not use a memoryless formula. The waiting-line limit never shows in calm
logs, so it stays unknown until a pile-up in the mirror reveals it. If work gets
slower as the line grows, flag `outside model`.

## 7. Safety rules

These apply from the first line of code that touches traffic.

- **Live traffic comes first.** The recorder never waits for the mirror. If it
  cannot keep up it drops copies, counts every one, and marks the gap.
- **The mirror cannot reach the outside world.** Outgoing traffic is blocked by
  default. A check before each start refuses to run if a live host is reachable.
  External services are replaced by stubs with realistic delays.
- **Shocks go only to the mirror.** There is no option to shock a live service.
- **Reads only by default.** Writes need an explicit choice and a private database
  snapshot.
- **No personal data by default.** Recording bodies is opt-in, limited to listed
  fields, encrypted and deleted after 7 days. Credentials are removed in memory,
  before anything reaches the disk.

## 8. Milestones

Work in order. A **gate** can stop or reshape the project: do not go past a failed
gate, and do not loosen its numbers after seeing results. The numbers are our own
targets, not published standards.

| # | Milestone | Status |
|---|---|---|
| 0 | Foundations and second originality check | not started |
| 1 | **Gate A:** make a real service collapse, twice as expected | not started |
| 2 | **Gate B:** measure the breaking point reliably | not started |
| 3 | **Gate C:** compare two builds without false alarms | not started |
| 4 | Read limits from calm logs, or refuse | not started |
| 5 | **Gate D:** does the forecast earn its place? | not started |
| 6 | Still Water: recorder and safe mirror | not started |
| 7 | Crown of Durin: the report | not started |
| 8 | A real application, end to end | not started |
| 9 | Open benchmark and launch | not started |

### Milestone 0: foundations and second originality check

- Repeat the search from section 2. Include vendor features, follow-ups to the
  HotOS 2025 paper and, where access allows, open source retry-storm tools.
- Set up the layout, formatting, tests and continuous integration for Go and Python.
- Pin versions: Go 1.27, Python 3.13, NumPy and SciPy (SciPy is not preinstalled).
  Use GitHub Actions for continuous integration.
- Write `docs/decisions.md` and record each design decision there with its reason.

**Done when** one command runs all checks, continuous integration passes, and the
search terms and findings are written down.
**Stop if** a public tool already compares recovery from shocks between builds. The
owner decides, from the written findings.

### Milestone 1, Gate A: make a real service collapse

The whole project rests on this effect being real and repeatable on 4 cores.

- Build a lab HTTP service with settable truth: number of slots, waiting-line
  limit, work-time distribution, and whether abandoned work is cancelled. Work is
  sleeping, so slots are the bottleneck and not the processor.
- Build the generator, the retrying clients, the labeller, core pinning and run
  rejection (section 6).
- Make two builds that differ only in the waiting-line limit: 35 against 150.

Starting settings, which worked in simulation:

| Setting | Value |
|---|---|
| Service | 4 slots; lognormal work, mean 40 ms, sigma 0.5; capacity 100 per second |
| Full waiting line | Answers 503 at once, which clients retry |
| Load | 50 new requests per second, Poisson, saved seed |
| Client | 1 s timeout per attempt, 4 attempts, backoff as in section 5 |
| After a timeout | The client closes the connection; the server still does the work |
| Run | 10 s warm-up, then a 6x spike for 5 s |

**Done when**

- the two builds give the same answers, with maximum throughput and calm 99th
  percentile latency within 5% of each other. Measure latency for at least 10
  minutes per build with the same seeds: shorter runs differ by chance;
- under the same spike, one recovers in at least 19 of 20 runs and the other gets
  stuck in at least 19 of 20;
- switching off retries rescues at least 19 of 20 stuck runs;
- the labeller makes at most 2 errors on 50 runs of each build. The truth comes from
  the lab service's own log, which the labeller never reads: a run truly recovered if
  the waiting line was empty at some moment in the last 5 seconds of the hold window,
  and was truly stuck if not. Made-up traces for every label, including `undecided`,
  must also be labelled correctly;
- 20-second and 60-second hold windows agree on at least 19 of 20 runs.

**Stop if** no such pair can be found after a reasonable sweep.

### Milestone 2, Gate B: measure the breaking point reliably

- Implement the staircase. Between shots, restart the lab service and wait for the
  warm-up. Database snapshots come later, in milestone 6.
- Use the 150-waiting build. Its breaking point was about 2.4x in simulation with a
  5-second spike and 4.4x with a 1-second spike. Measure with the 1-second spike.
- Freeze the service for 1 second under load and confirm the recorded latency
  shows the full wait, to prove slowness is not hidden.

**Done when** the same build measured 20 times varies by at most 5% (standard
deviation divided by mean; aim for 4%, because a true 5% passes only half the time),
and runs limited by the generator's own connections
are flagged in 20 of 20 trials. The 20 measurements take about 6 hours.
**If** variation is between 5% and 10%, continue but raise the number of pairs.
**Stop if** it stays above 10% after the rig has been fixed as far as we can.

### Milestone 3, Gate C: compare two builds without false alarms

- Implement the paired comparison and all three verdicts.
- Test the statistics in simulation first, using the variation from milestone 2:
  at least 1,000 identical pairs of builds and 1,000 with a true 10% loss.
- Then run 20 real comparisons on lab services: 10 of a build with itself and 10
  with a true loss. With 6 pairs each this takes about 3 days, so run it in the
  background, save after every shot and make it resumable.
- Use two kinds of true loss, 5 comparisons each:
  - **Switch:** 35 against 150 waiting, 5-second spike. One build never collapses.
    This is the kind that latency and throughput comparisons should miss.
  - **Dial:** the 150-waiting build against the same build with work 1.25x slower
    once 30 requests wait, 1-second spike. In simulation the breaking point fell
    from about 4.4x to 3.5x, a 20% loss. A throughput test sees this one too.
- Compare with three simple rivals, with their rules fixed in advance:
  - **Calm latency:** alarm if the candidate's 99th percentile is more than 5% higher,
    over at least 10 minutes per build with the same seeds.
  - **Maximum throughput:** alarm if the candidate's is more than 5% lower.
  - **One fixed spike:** 4x, with the spike length used for that kind of loss, 10 shots
    per build with the same seeds. Alarm if at least 5 more of the 10 shots collapse
    the candidate than collapse the live build.
- A rival misses a kind of loss if it raises an alarm in at most 1 of its 5
  comparisons. The fixed spike "does just as well" if, on each kind, it finds at least
  as many losses as Mirrormere with no more false alarms.

**Done when**

- simulated false alarms are at most 5% and a true 10% loss is found at least 80%
  of the time;
- real runs give at most 1 false alarm in 10 and find at least 8 of 10 losses;
- Mirrormere finds the switch losses, and the latency and throughput comparisons
  miss them.

**Stop if** false alarms cannot be brought under 5% in simulation.
**If** the single fixed spike does just as well on both kinds, use it: drop the
staircase and simplify the product. This is a real possibility for switch losses.

### Milestone 4: read limits from calm logs, or refuse

- Implement section 6 with honest ranges and refusal.
- Test limits of 2, 4, 8, 16 and 32 at loads of 20, 40, 60 and 80%, 20 seeds each,
  with both random and bursty traffic. Use simulation for the full grid and real lab
  services for a sample.
- Build **twin pairs**: services with identical calm logs and different hidden
  limits. A method that answers confidently on a twin pair is wrong by design.
- Add the pile-up in the mirror that settles a "cannot tell".

**Done when**

- ranges with a stated 95% confidence contain the truth at least 93% of the time;
- at least 95% of twin pairs get "cannot tell" from calm logs alone;
- after the pile-up, at least 38 of 40 limits are correct.

**If it fails,** ship without it and use the pile-up every time. Milestones 6 to 9
do not depend on this one.

### Milestone 5, Gate D: does the forecast earn its place?

- Implement the simulation forecast and use it to choose the first shocks.
- Before running each experiment, commit the prediction to `benchmarks/`, so that
  anyone can check it was made first.
- Forecast one shock on each of 100 held-out lab services (about 2 hours of runs).
  Count shots saved on 20 of them, with and without the forecast (about 12 hours).
- Rivals: the staircase with no forecast, and the simple rule "collapse is possible
  if load x attempts is greater than capacity".

**Done when**

- at least 90% of "will collapse" and of "will recover" answers are right;
- it answers at least 60% of cases;
- it beats the simple rule by at least 10 percentage points in accuracy on the
  cases it answers, and cuts the number of shots by at least 30%.

**If it fails,** drop the forecast and publish that result. The comparison from
milestone 3 is still a useful tool.

### Milestone 6: Still Water, the recorder and safe mirror

- Recorder as a small reverse proxy, plus import of existing timing logs.
- Mirror control: start a build, restore a snapshot, block outgoing traffic, stub
  external services.
- Keep timing records apart from bodies, so bodies can be dropped first.

**Done when**

- with the mirror frozen for 60 seconds at 2,000 requests per second, live requests
  see under 1 ms extra at the 99th percentile, none fail, and every dropped copy is
  counted;
- no packet leaves the mirror during 1,000 write requests aimed at web, mail and
  DNS targets;
- none of 50 kinds of planted secrets reach the disk in the default mode;
- stretches with more than 0.1% lost timings are refused for inference.

The recorder and its overhead must be tested on real sockets, not only in unit tests.

### Milestone 7: Crown of Durin, the report

- Command line first: `record`, `check` and `compare`. `check` is quick:
  it fires 20 shots, about 17 minutes in the lab, at a spike 10% smaller than the live
  build's known breaking point (or at 20x if that is "above 20x"). `compare` is the full
  measurement. For `check`, at most 5 collapses means it passes, at least 15 means it
  fails, and anything else is `cannot tell`.
- Exit codes for pipelines: 0 no sooner than the margin, 1 collapses sooner,
  2 cannot tell, 3 could not run.
- One self-contained HTML report: the verdict in one sentence, then answers, speed,
  maximum throughput and breaking point side by side, then the retry policy, every
  assumption and the raw runs.
- Compare answers by running the live build against itself first, and mask fields
  that differ between identical runs.

**Done when**

- on 10,000 answers from the live build compared with itself, at most 0.1% still
  differ after masking, and at least 19 of 20 planted answer changes are found;
- `check` finishes in under 30 minutes on the lab service;
- someone new to the project can say what the verdict means from the first screen.

**Look and feel:** still, glassy and unhurried. Deep mirror-indigo and glacial
slate-black, starlight-white text, small touches of frost-cyan. No neon and no
aggressive reds, so verdicts must be clear from words and shape, not colour alone.
Airy sans-serif for text, monospace for data. Mark: a thin horizontal waterline
with a geometric crown or star reflected below it. Meet WCAG AA contrast.

### Milestone 8: a real application, end to end

- Choose an unmodified open source web application with a database. Check that its
  licence allows this use.
- Make a realistic candidate change that keeps the answers the same, such as a
  larger connection pool queue or a longer timeout.

**Done when** the answers match, calm 99th percentile latency is within 5%, and
Mirrormere correctly reports either that the candidate collapses at least 20% sooner
or that it can collapse while the live build cannot. The result must be
confirmed by an independent longer run.
**If** no realistic change shows this, say so publicly and reconsider the launch.

### Milestone 9: open benchmark and launch

- Publish the lab services, twin pairs, calm logs, sealed predictions and results,
  including the failures.
- Write the README, a five-minute quick start, a method page and a limits page.
- Repeat the originality check and word every claim to match it.

**Done when** the quick start works on a clean machine, and one command reproduces
a small version of the published results.

### Later, not promised

HTTP/2; services in a chain; collapse from cold caches; a proof of what calm logs
can and cannot show; suggested fixes, such as the largest safe waiting line; a
pull request check.

## 9. Main risks

| Risk | What we do about it | Where |
|---|---|---|
| Collapse is not repeatable on 4 cores | Test it before anything else | 1 |
| Runs vary too much | Pinning, resets, paired runs, stop rule | 2 |
| Two identical builds look different | Compare a build with itself for every measure | 3 |
| Comparisons take too long | Shot budget, early stopping, quick `check` | 2, 3, 7 |
| The simple spike test is just as good | Use it as a rival and accept the result | 3 |
| Calm logs rarely show the limit | Refuse, then create the pile-up in the mirror | 4 |
| The mirror behaves unlike production | Claim only the comparison between builds | all |
| Unknown retry policy | Declared input, or a grid with the boundary | 3, 5 |
| Copied requests cause real effects | Block outgoing traffic, reads only by default | 6 |
| Another team publishes first | Narrow claim, open benchmark, repeat checks | 0, 9 |

## 10. Open decisions

Each has a default, so work never has to wait.

| Decision | Default | Decide by |
|---|---|---|
| How to isolate the mirror | Linux network namespaces; containers if simpler | 6 |
| Which real application to use | Small, common stack, permissive licence | 8 |
| Package names and publishing | Do not publish until launch; check that the name is free | 9 |

## 11. Picking this up in a new session

1. Read this file, then `docs/decisions.md` if it exists.
2. Take the first milestone in section 8 that is not finished.
3. Large milestones may take several sessions. Leave the work tested and committed
   at the end of each, and note what is next under the milestone.
4. When a milestone ends, update its status and record the measured numbers next to
   its targets, including failures.
5. If a gate fails, stop and talk to the owner before changing direction.

A prompt to start with:

> Read ROADMAP.md and start the next unfinished milestone. Follow its "Done when"
> list, report measured numbers honestly, and stop at a failed gate.

Working rules:

- Every claim in the README needs a test or a published result behind it.
- Save long measurements as they run, so an interrupted session loses nothing.
- Code is MIT licensed. Check the licence of anything added.
