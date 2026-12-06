# SIS 4 — Performance Testing

## Target and workload

I increased `WORKERS` from 5 to 8 in the practice server. Each request still takes 50 ms of simulated work. The server runs locally and returns a small, fixed JSON response for each of two routes. There is no database or external dataset.

The workload follows the practice handout. Locust task weights target approximately 70% `GET /items` and 30% `GET /items/42`. Each user pauses for a random interval of 0.5 to 1.5 seconds between requests, with a mean of 1 second.

## Prediction before testing

- Theoretical server capacity: 8 concurrent requests / 0.05 seconds = 160 requests/s.
- Expected request rate per user at low load: 1 / (1 + 0.05) ≈ 0.95 requests/s.
- Predicted saturation point: about 168 concurrent users.
- Planned load levels: 50, 100, 150, 175, and 225 concurrent users.

## Performance requirement

With 100 concurrent users following the workload above, `GET /items` must sustain p95 below 150 ms, p99 below 300 ms, and an error rate below 1% for 60 seconds after ramp-up. The server and Locust run on the same Windows computer over `127.0.0.1`. The data consists of two fixed JSON responses, with no database.

## Results

Each load level ran separately. Locust reset its statistics at the end of ramp-up and collected results for approximately 60 seconds. The table uses the `Aggregated` row in each run's statistics CSV. Concurrent users are the configured load. Requests per second are the measured throughput.

| Concurrent users | Throughput (requests/s) | p50 (ms) | p95 (ms) | p99 (ms) | Error rate |
|---:|---:|---:|---:|---:|---:|
| 50 | 47.44 | 53 | 55 | 57 | 0% |
| 100 | 95.07 | 53 | 65 | 86 | 0% |
| 150 | 139.86 | 61 | 110 | 140 | 0% |
| 175 | 155.32 | 120 | 190 | 250 | 0% |
| 225 | 155.66 | 430 | 510 | 680 | 0% |

### Requirement check

At 100 concurrent users, `GET /items` recorded a p95 of 65 ms, a p99 of 86 ms, and zero errors out of 4,007 requests. The run met all three thresholds.

## Conclusion

The knee appeared between 150 and 175 concurrent users, which includes the prediction of 168 users. From 175 to 225 users, throughput rose from 155.32 to 155.66 requests/s, while p95 increased from 190 to 510 ms. The highest observed throughput was about 2.7% below the theoretical capacity of 160 requests/s. HTTP handling, thread scheduling, and resource contention between the server and Locust may account for the gap.

I would measure how long each request waits for a worker and how long it spends being processed. That would show whether queueing accounts for most of the latency increase after saturation.

## Test environment

| Component | Configuration |
|---|---|
| CPU | AMD Ryzen 5 7640HS |
| RAM | 16 GB installed, 15.2 GB usable by Windows |
| Operating system | Windows 11 Pro 26H2, build 26300 |
| Python | 3.14.6 |
| Locust | 2.48.0 |
| Network | Local loopback, server and load generator on the same computer |

## Reproducing the test

From the folder containing `target.py`, start the server in PowerShell.

```powershell
python target.py
```

Open a second PowerShell window in the same folder and run:

```powershell
python -m pip install locust==2.48.0

foreach ($users in 50, 100, 150, 175, 225) {
    $spawnRate = $users / 5
    python -m locust -f locustfile.py --host http://127.0.0.1:8000 --headless --users $users --spawn-rate $spawnRate --run-time 65s --reset-stats --csv "results_$users"
}
```

Each run lasts 65 seconds, including approximately five seconds of ramp-up. Final statistics are in `results_<users>_stats.csv` and the time series is in `results_<users>_stats_history.csv`. Press Ctrl+C in the server window after the last run.

See [Prompt_SIS4.md](Prompt_SIS4.md) for the AI-use disclosure.


