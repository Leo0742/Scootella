# Relay

Relay moves shared scooters from areas with too many to areas that need more. It plans the van routes. You can watch the vans move and close a road to see the new routes.

This project was made for the Week 14 AI hackathon. The interface is in English.

![Example city map with zones, van routes and fleet progress](docs/images/city-map.png)

## Start the app

You need **Node.js 22.12 or newer**. No account, API key or database is needed.

1. Download and extract the project.
2. Open a terminal in the project folder — the folder containing `package.json`.

In that terminal, run:

```sh
npm ci
npm run dev
```

Open the local address printed in the terminal, usually `http://127.0.0.1:5173`.

Keep the terminal open while using the app. Press **Ctrl+C** there to stop it.

## Try a short demonstration

1. Open **Scenario setup**. Select **Standard**, **Morning**, **3 vans**, **180 scooters** and **Normal** traffic. Press **Apply changes**.
2. Open **Operations**. The map and routes appear automatically.
3. Click a van to see its stops: where to pick up scooters, where to drop them off and how many to carry.
4. Press **Start simulation**. Keep the speed at **60×** while trying the road controls. The vans move and the zone stocks change.
5. While the vans are moving, select an open road and press **Close road**. The simulation pauses while new routes are calculated. Press **Start simulation** again to continue.
6. Press **Reopen all roads**, then **Start simulation** again. Choose **600×** to finish quickly. The run is complete when **Zones balanced** reaches **12/12**.

You can also select a road directly on the map using **Choose on map**. Selecting a road only highlights it; the **Close road** or **Reopen road** button applies the change.

<details>
<summary>See the settings screen and a van route</summary>

<p><strong>Scenario setup:</strong> choose the settings and edit the number of scooters in each zone.</p>
<img src="docs/images/scenario-setup.png" alt="Scenario setup with time, traffic, vans and zone stocks">

<p><strong>Van route:</strong> see each stop, the action, the arrival time and the load after the stop.</p>
<img src="docs/images/van-route.png" alt="A van route with pickup and delivery stops">

</details>

## Map points: n0 to n29

Each point on the map has an ID, from `n0` to `n29`. This is the point's name in the data, not the number of scooters.

- **Green points** are the 12 scooter zones. Vans pick up or drop off scooters there.
- **White points** are road junctions. Vans can travel through them.
- **Lines** are roads between the points. This picture shows all roads open.

For example, `n0` is **North homes**, and `n13` is a road junction. Vans can start at either type of point. These IDs also appear in route exports and the van starting-position list.

![Riverton map with all 30 node IDs, 12 scooter zones and 46 roads](docs/images/node-reference.png)

## What the numbers mean

| Label                             | Meaning                                                                |
| --------------------------------- | ---------------------------------------------------------------------- |
| Current stock                     | Scooters currently in a zone.                                          |
| Target stock                      | Scooters that the zone needs.                                          |
| Surplus / Shortage                | How many scooters should leave or arrive.                              |
| Total scooters                    | All scooters in the scenario, including those that do not need moving. |
| Scooters to move                  | Scooters still needed by zones with a shortage.                        |
| Elapsed time / Distance travelled | Time and distance used so far. Both start at zero.                     |
| Est. finish / Planned distance    | Time and distance expected for the current plan.                       |
| Zones balanced                    | Zones whose current stock equals their target.                         |

**Reset simulation** restores the starting stock and clears progress. It keeps the current settings and road closures. To open every road, use **Reopen all roads**.

**Export plan** downloads all van routes. The CSV button inside a van's route window downloads that van's route only. Scenario import and export are in **Scenario setup**.

## Benchmarks

A benchmark is a set of test tasks. We use **two separate sets**. They have different maps and rules, so their results must stay separate.

### 1. Our city tests

These tests use the same city graph as the app: 12 zones and 46 roads. They check van capacity, scooter counts, travel time, traffic and road closures.

There are six cases. We run each case three times, with random seeds 14, 41 and 73. A seed makes the random search repeatable. **All 18 runs follow the rules and finish on time.**

The table shows the average of three runs. The **simple plan** is the first greedy plan, before the search tries to improve it. Lower distance is better. Finish time is the time when the last van finishes, in simulated minutes.

| Case         | Simple plan (km) | Relay plan (km) | Finish time (min) |
| ------------ | ---------------: | --------------: | ----------------: |
| Easy         |            22.41 |           14.43 |             31.74 |
| Morning      |            66.04 |           53.16 |             80.45 |
| Closed roads |            75.52 |           55.98 |             64.28 |
| Daytime      |            66.08 |           52.29 |             84.58 |
| Night        |            33.46 |           19.27 |             31.42 |
| Live closure |            81.15 |           68.97 |            107.07 |

![Average distance of the simple plan and the Relay plan in six city tests](docs/images/city-benchmarks.png)

Run the city tests:

```sh
npm run benchmark
```

New results go to `reports/benchmarks/`. [Saved city results (CSV)](docs/benchmarks/city-results.csv) are also included here.

### 2. The provided benchmarks.zip

This is a separate set of **1,000 tasks**. It has easy, medium, hard and special cases. It is not an official test set from the teacher.

It uses straight-line distances, different van capacities and rules for collecting scooters with low batteries. It does not have city roads, traffic or road closures. A separate test tool follows the rules of this ZIP.

| Result   | Cases | Meaning                                                                  |
| -------- | ----: | ------------------------------------------------------------------------ |
| Valid    | 1,000 | The routes follow the rules of the ZIP.                                  |
| Complete |   386 | No zone has a shortage. All required low-battery scooters are collected. |
| Partial  |   614 | The routes are valid, but some work is still left.                       |

Complete and partial results are both part of the 1,000 valid results. **Partial is not a full pass.** Some tasks do not have enough scooters to reach every target. We have not proved that all partial tasks are impossible.

![Complete and partial results for easy, medium, hard and special external tasks](docs/images/external-benchmarks.png)

To run this set, put the provided `benchmarks.zip` in the project folder, then run:

```sh
npm run benchmark:zip -- benchmarks.zip
```

New results go to `reports/imported/`. [Saved external results (CSV)](docs/benchmarks/external-results.csv) show all 1,000 tasks. You can read them without running the ZIP again.

These two sets check different things. Passing a ZIP task does not prove that city traffic or road closures work. Benchmarks run outside the app; there is no benchmark screen in the interface.

### Other checks

| Command                      | What it checks                                                          |
| ---------------------------- | ----------------------------------------------------------------------- |
| `npm test`                   | Planning, simulation, data checks and imports.                          |
| `npm run audit:requirements` | All 864 built-in settings combinations, road events and shortest paths. |

The 864-case check is wider than the six city benchmarks above. All 864 cases finish with the right scooter counts, but **13 finish late**. The app shows a warning. The search does not guarantee the best possible plan.

The saved results were checked on **2 December 2026**. See [verification notes](docs/verification.md) for browser tests and other limits. [Summary data](docs/benchmarks/summary.json) is included with the charts.

## Find your way around the code

| Folder            | Contents                                    |
| ----------------- | ------------------------------------------- |
| `src/components/` | The two screens, map and controls.          |
| `src/engine/`     | Route planning, simulation and data checks. |
| `tests/`          | Automated tests.                            |
| `scripts/`        | Benchmark and browser test commands.        |

The app uses React and Vite. A* finds paths through the road graph. Simulated annealing tries changes to improve the van plans. [Algorithm notes](docs/algorithms.md) explain the steps in more detail.

Development used Codex assistance. The course requirement for a GitLab link in the final presentation still applies to this GitHub copy.
