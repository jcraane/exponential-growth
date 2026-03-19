# The Exponential Growth Trap

An interactive visualization that demonstrates why exponential growth consistently fools human intuition — and why we almost always react too late.

## The Demo

A single bacterium doubles every minute in a jar. The jar fills completely in 60 minutes. Use the slider or auto-play to watch how the growth unfolds.

**Key moments:**
- **Minute 30** — Halfway through time, but only 0.0001% of the jar is full
- **Minute 50** — 83% of time is gone, the jar is only ~0.1% full
- **Minute 55** — 5 minutes left, over 96% of capacity remains — everything looks fine
- **Minute 58** — 25% full. It took 58 minutes to get here, but only 2 more to fill completely
- **Minute 59** — 50% full. One minute to go
- **Minute 60** — Full. The last 3 minutes filled 87.5% of all capacity

Click **"We found 3 more jars!"** to triple capacity. It only buys 2 extra minutes.

## What stops exponential growth in the real world?

### 1. Reduce the growth rate
- In biology: antibiotics kill bacteria, reducing reproduction
- In tech: rate limiting, throttling, circuit breakers
- In finance: raising interest rates to cool an overheating economy

### 2. Act early, not late
- At minute 55 everything looks fine, but the window to act is almost closed
- Pandemic response: lockdowns at 100 cases vs 10,000 are fundamentally different problems
- Forest fires: containment is only possible when small

### 3. Introduce negative feedback loops
- Predators in ecosystems (bacteria get eaten)
- Regulation in markets (antitrust, capital requirements)
- Resource constraints naturally cap growth (bacteria run out of food)

### 4. Change the exponent itself
- Vaccination doesn't just slow spread — it changes R0 from >1 to <1, flipping exponential growth into exponential *decay*
- This is the most powerful lever: turning the curve from convex to concave

### 5. Accept you can't add jars fast enough
- As the demo shows, tripling capacity only buys 2 minutes
- Scaling infrastructure linearly against exponential load (DDoS, viral traffic) always loses
- You must address the *rate*, not the *capacity*

## The meta-lesson

Humans think linearly. By the time exponential growth *feels* urgent, it's almost too late. The only winning move is to recognize the pattern early and act when it still looks like overreacting.

## Running

Open `exponential-growth.html` in any modern browser. No dependencies or build step required.
