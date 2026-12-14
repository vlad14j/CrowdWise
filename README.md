<p align="center">
  <img src="frontend/public/crowdwise-favicon.svg" alt="CrowdWise logo" width="88">
</p>

<h1 align="center">CrowdWise</h1>

<p align="center">
  <b>See the crowd before it forms.</b><br>
  Crowd prediction for the NIBIRU festival park in Costinești: one app for visitors, one for organizers.
</p>

<p align="center">
  <a href="https://crowdwise-nibiru.vercel.app"><b>Phone app</b></a> ·
  <a href="https://crowdwise-nibiru.vercel.app/organizator"><b>Command Center</b></a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#run-it-locally">Run it locally</a> ·
  <a href="shared/contract.md">API contract</a>
</p>

<p align="center">
  <img alt="Python 3.13" src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB">
  <img alt="three.js" src="https://img.shields.io/badge/three.js-000000?logo=threedotjs&logoColor=white">
</p>

![Command Center: the park in 3D, with Nibiru Arena predicted to go from 64% to 114% full in 15 minutes](docs/images/command-center.jpg)

Built in 24 hours by a team of five at [hackstage.ai](https://hackstage.ai).

> [!NOTE]
> **The crowd data is simulated.** No festival in Romania publishes visitor counts per zone. The map and the headline acts are real; the counts and set times are ours. See [About the data](#about-the-data).

## The problem

At a festival with tens of thousands of visitors a day, people find out that a place is full only when they get there. Organizers see a crowd when it has already formed, and by then there is little time to react.

CrowdWise predicts how full each of the 17 zones of the park will be in **15, 30 and 60 minutes**:

- **Visitors** find food with less waiting and a route around the crowd.
- **Organizers** learn what is about to fill up, why, and what to prepare.

We do not push crowds from one place to another. We anticipate, and the crew prepares.

## For visitors: the phone app

| Ask | Choose | Go |
|:---:|:---:|:---:|
| <img src="docs/images/phone-home.jpg" width="250" alt="Phone app home screen with the crowd forecast"> | <img src="docs/images/phone-food.jpg" width="250" alt="Food stands sorted by queue plus walking time"> | <img src="docs/images/phone-navigation.jpg" width="250" alt="3D walking navigation to the chosen stand"> |
| The map now and up to an hour ahead | Stands sorted by queue **plus** walking time | 3D walking navigation around crowded zones |

It also shows alerts and rain, works in Romanian and English, and falls back to a 2D map on devices without WebGL.

## For organizers: the Command Center

**1. Know what is coming.** The decision engine explains which zone fills up, the likely cause, when it passes 80% and 100%, how much extra crew it needs and at which accesses.

**2. Prepare, then check.** The crew ticks off the steps. After 15 minutes the app compares its own prediction with what the data shows, including how far off it was.

![A prepared plan: 64% at the start, 114% predicted, 112% in the data](docs/images/check-after-15-min.jpg)

**3. Test a change before making it.** Move a show or close a gate and compare the evening with the current plan. Here, starting DJ Snake 20 minutes later makes things worse.

![Simulator: moving a show 20 minutes later fills other zones](docs/images/simulator.jpg)

**4. Plan an evacuation.** The plan avoids the incident zone, splits people between the gates and estimates how long it takes until everyone is out.

![Evacuation simulation with the routes to the two gates](docs/images/evacuation.jpg)

## How it works

```mermaid
flowchart LR
    data[("Simulated season<br/>history.csv")] --> state
    subgraph server["FastAPI server"]
        state["Crowd state<br/>now, +15, +30, +60 min"] --> route["Routes and queues"]
        state --> evac["Evacuation plan"]
        state --> engine["Decision engine"]
        state --> whatif["What-if simulator"]
    end
    route --> phone["Phone app<br/>visitors"]
    evac --> pc["Command Center<br/>organizers"]
    engine --> pc
    whatif --> pc
```

The server does all the calculations and both apps display the same numbers. Every formula can be explained:

| Part | Method | Code |
|---|---|---|
| **Prediction** | One gradient boosting model per horizon, using the typical day, the current trend and the line-up | [`prediction/`](prediction/) |
| **Routes** | Dijkstra over the park graph. Walking time is multiplied by `1 + 2 × density²`, so crowded zones cost more | [`backend/routing.py`](backend/routing.py) |
| **Decision engine** | Finds when a zone reaches 80% and 100%. Extra crew: one person for every 250 more visitors (our assumption) | [`backend/command.py`](backend/command.py) |
| **What-if simulator** | Recalculates the evening with the moved show or the closed gate | [`backend/whatif.py`](backend/whatif.py) |
| **Evacuation** | Walking time plus waiting time at the gate. The biggest crowds are assigned first, to the gate where they get out fastest | [`prediction/evacuation.py`](prediction/evacuation.py) |

The decision engine is not a chatbot: its advice comes from the predictions and the rules above, so the same situation always gives the same answer.

### How good is the prediction?

Average error in people per zone, on two festival days the model never saw in training:

| Horizon | Assuming nothing changes | CrowdWise | Error reduced by | Full zones: precision / recall |
|---|---:|---:|---:|---:|
| +15 min | 175 | **102** | 41% | 93% / 92% |
| +30 min | 288 | **133** | 54% | 94% / 93% |
| +60 min | 475 | **159** | 66% | 93% / 89% |

These results are on simulated data. They show that the method works, not how accurate it would be in the real park. Details: [prediction/README.md](prediction/README.md).

## About the data

| Real | Simulated or estimated |
|---|---|
| The official NIBIRU map, with 17 zones and 182 stands | The number of people in each zone |
| About 70,000 visitors a day at GALAXIA, as reported in the press | Zone capacities |
| The GALAXIA and NEBULA X headliners | Set times and the smaller shows |
| Opening hours | Queues at the stands, rain during the demo |

The app replays the evening of 17 July 2026 ten times faster, in a loop. Because it is a replay, starting a plan does not change the crowd, and the app says so.

**How would it get real counts?** From cameras. As a separate demo, YOLO11 counts people in crowd videos. It is not connected to the app. More in [detection/README.md](detection/README.md).

<img src="docs/images/detection.jpg" alt="YOLO11 detecting 28 people in a frame of a crowded street at night" width="640">

## Run it locally

You need **Python 3.13** and **Node 20.19+ or 22.12+**.

**1. Start the server**, from the repo root:

```bash
python3 -m venv backend/.venv
backend/.venv/bin/pip install -r backend/requirements.txt
backend/.venv/bin/uvicorn backend.main:app --port 8000
```

On Windows, use `backend\.venv\Scripts\` instead of `backend/.venv/bin/`.

**2. Start the apps**, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

**3. Open them:**

| | Local | Live |
|---|---|---|
| Phone app | http://localhost:5173 | [crowdwise-nibiru.vercel.app](https://crowdwise-nibiru.vercel.app) |
| Command Center | http://localhost:5173/command.html | [crowdwise-nibiru.vercel.app/organizator](https://crowdwise-nibiru.vercel.app/organizator) |
| API docs | http://localhost:8000/docs | |

Locally, the phone app starts with sample data. To connect it to the server, set `USE_MOCK = false` in [`frontend/src/api.js`](frontend/src/api.js).

**Try this first:** in the Command Center, click the clock, choose **22:05** and open *Nibiru Arena: filling up*.

### Tests

```bash
backend/.venv/bin/python -m pytest backend prediction
```

96 tests cover the API, the predictions, the routes, the rain and the evacuation plan.

## Repository

| Folder | What is inside |
|---|---|
| [`backend/`](backend/) | FastAPI server: replay, crowd state, routes, decision engine, simulator |
| [`prediction/`](prediction/) | Prediction model, its evaluation, evacuation and rain |
| [`frontend/`](frontend/) | React apps: phone (`src/ui`, `src/map`) and Command Center (`src/desktop`) |
| [`detection/`](detection/) | YOLO11 people counting on video |
| [`shared/`](shared/) | [API contract](shared/contract.md), zones, stands and the park graph |
| [`nibiru/`](nibiru/) | Simulated data and its generator, official map, 3D model source |

**Built with:** Python, FastAPI, NetworkX, pandas and scikit-learn; React, Vite, Tailwind CSS, Leaflet and three.js; Ultralytics YOLO11. Hosted on Vercel.

## Team

| | Worked on |
|---|---|
| **Alex** | Team lead, backend, integration, Command Center |
| **Vlad** | Prediction, evacuation, decision engine |
| **Ada** | People detection on video |
| **Alexia** | Map and navigation |
| **Maria** | Phone interface, Romanian and English |

## My part

I was responsible for the prediction (Person 2 in the team): everything that turns the crowd history into "how full will this zone be in 15, 30 and 60 minutes", plus the evacuation plan and the effect of rain.

### Crowd prediction ([`prediction/`](prediction/))

- **`predict(zone_id, history, minutes_ahead)`**: a plain Python function that the FastAPI server imports directly. It returns the expected number of people in a zone 15, 30 or 60 minutes ahead. No separate service, no network.
- **Features** ([`features.py`](prediction/features.py)):
  - the typical day of each zone at each time, with festival evenings and normal evenings kept apart;
  - the counts and the trend of the last hour;
  - the line-up ([`lineup.csv`](prediction/lineup.csv)): who is on stage, when, and how popular they are, so the model knows a headliner is about to start before the crowd arrives.
- **Model** ([`train.py`](prediction/train.py)): one gradient boosting model per horizon (scikit-learn). I chose it because it is fast enough to run for all 17 zones every refresh and can be explained feature by feature.
- **Honest evaluation** ([`metrics.json`](prediction/metrics.json), [`eval_chart.png`](prediction/eval_chart.png)):
  - tested on festival days the model never saw in training;
  - compared against two baselines, "nothing changes" and "a typical day";
  - checked again on a second simulated season with a different seed;
  - the results are in the [How good is the prediction?](#how-good-is-the-prediction) table.
- **`explain()`**: says why a value was predicted (the act on stage, the trend, how different tonight is from a typical evening). The decision engine uses it to name the likely cause.
- **Safe fallback**: if the model file cannot be loaded, the server switches to the typical-day profile, so the demo never breaks.

### Evacuation plan ([`prediction/evacuation.py`](prediction/evacuation.py))

- Given an incident zone, it tells each zone which gate to use, which way to walk and how long it takes until everyone is out:
  - routes come from Dijkstra over the park graph and **never pass through the incident zone**; people inside it can still leave;
  - walking is slower through crowded zones;
  - the biggest crowds are assigned first, to the gate where they get out fastest, so one gate is not overloaded while the other stays empty;
  - total time = walking time + waiting time at the gate (estimated flow per metre of gate width; the assumptions sit at the top of the file).
- It works on the predictions too: "how long would an evacuation take if the incident happened in 30 minutes?"
- Example from the data: during a headliner, with about 34,000 people in the park, everyone is out in about 15 minutes. If one gate is blocked, it takes about 29.

### Rain ([`prediction/weather.py`](prediction/weather.py))

- The effect of rain on each zone is **measured from the data**, not guessed: open-air zones drop to about a quarter of their usual crowd, while Food Court and Beer Garden fill up.
- When a rain window is known, the prediction is corrected for it, and the server raises a "this zone will fill up because of the rain" alert.
- On an unseen season, predicting into a storm with the rain layer cut the error by 27% to 58%, depending on the horizon. After the rain stops, the plain model is used, because it already returns to normal on its own.

### Decision engine ([`backend/command.py`](backend/command.py))

- I moved the Command Center from "send people elsewhere" to **"anticipate and prepare"**. For every zone that fills up, the engine computes:
  - its pace (people per minute);
  - when it passes 80% and 100%;
  - how much extra crew it needs;
  - at which accesses that crew should stand.
- The formulas are shown in the app, next to each recommendation.

### Tests

Pytest tests for the prediction, the evacuation and the rain, for example:
- no evacuation route ever crosses the incident zone;
- the gates stay balanced;
- rain moves people towards covered zones.

We used Claude Code as an AI assistant during the build.

The official map and the NIBIRU name belong to their owners.
