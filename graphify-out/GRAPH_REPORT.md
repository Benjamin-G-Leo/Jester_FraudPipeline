# Graph Report - Jester_FraudPipeline  (2026-10-22)

## Corpus Check
- 22 files · ~27,361 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: .example 1, (none) 1, .toml 1)

## Summary
- 282 nodes · 643 edges · 13 communities (10 shown, 3 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 43 edges (avg confidence: 0.87)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `99979e0d`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- MemoryStore
- common.py
- app.py
- common.py
- UserState
- password_ok
- Real-time Fraud Detection
- load_dotenv
- test_retry.py
- Collector
- test_collector.py

## God Nodes (most connected - your core abstractions)
1. `UserState` - 31 edges
2. `tx()` - 19 edges
3. `MemoryStore` - 15 edges
4. `Collector` - 14 edges
5. `handle()` - 13 edges
6. `Real-time Fraud Detection` - 13 edges
7. `RedisStore` - 12 edges
8. `Fake` - 12 edges
9. `connect_kafka()` - 11 edges
10. `run()` - 11 edges

## Surprising Connections (you probably didn't know these)
- `test_redis_matches_memory()` --uses--> `MemoryStore`  [INFERRED]
  tests/test_state.py → fraud/state.py
- `test_redis_matches_memory_when_events_are_far_out_of_order()` --uses--> `MemoryStore`  [INFERRED]
  tests/test_state.py → fraud/state.py
- `require_login()` --calls--> `failure_delay()`  [EXTRACTED]
  dashboard/app.py → fraud/auth.py
- `require_login()` --calls--> `password_ok()`  [EXTRACTED]
  dashboard/app.py → fraud/auth.py
- `collector()` --uses--> `Collector`  [INFERRED]
  dashboard/app.py → fraud/collector.py

## Import Cycles
- None detected.

## Communities (13 total, 3 thin omitted)

### Community 0 - "MemoryStore"
Cohesion: 0.23
Nodes (10): handle(), MemoryStore, raw(), test_a_bad_message_does_not_stop_the_next_good_ones(), test_good_message_is_processed(), test_infrastructure_errors_are_not_swallowed(), test_message_with_no_value_is_rejected_not_raised(), test_nan_amount_is_rejected() (+2 more)

### Community 1 - "common.py"
Cohesion: 0.08
Nodes (26): _is_number(), dumps(), loads(), main(), on_send_error(), _stop(), amount_spike(), impossible_travel() (+18 more)

### Community 2 - "app.py"
Cohesion: 0.08
Nodes (25): ago(), alert_columns(), alert_key(), badge(), badges_html(), banner_html(), clear_selection(), detail_dialog() (+17 more)

### Community 3 - "common.py"
Cohesion: 0.13
Nodes (11): _alert(), evaluate(), RedisStore, client(), stream(), test_redis_matches_memory(), test_redis_matches_memory_when_events_are_far_out_of_order(), test_replayed_message_is_not_double_counted() (+3 more)

### Community 4 - "UserState"
Cohesion: 0.15
Nodes (25): UserState, validate(), rules(), test_a_stored_city_we_do_not_know_heals_instead_of_crashing(), test_amount_alert_carries_typical_and_multiple(), test_amount_spike(), test_future_dated_swipe_is_not_counted_in_the_window(), test_impossible_travel_india_to_new_york_in_5_min() (+17 more)

### Community 5 - "password_ok"
Cohesion: 0.22
Nodes (7): failure_delay(), password_ok(), test_delay_grows_then_caps(), test_no_password_set_never_matches(), test_non_ascii_passwords_work(), test_right_password_passes(), test_wrong_or_odd_input_fails()

### Community 6 - "Real-time Fraud Detection"
Cohesion: 0.14
Nodes (13): Limits worth knowing, Real-time Fraud Detection, Run it yourself, Run the tests, The three things it catches, Under the hood (for the curious), What is going on, in plain words, What it looks like (+5 more)

### Community 7 - "load_dotenv"
Cohesion: 0.48
Nodes (5): load_dotenv(), test_missing_file_is_fine(), test_reads_key_value_lines(), test_real_environment_wins(), test_value_may_contain_an_equals_sign()

### Community 10 - "test_retry.py"
Cohesion: 0.16
Nodes (15): haversine_km(), test_antipodal_points_do_not_blow_up(), test_crossing_the_date_line_takes_the_short_way(), test_matches_known_distances(), test_same_point_and_symmetry(), Fake, flaky(), run() (+7 more)

### Community 13 - "test_collector.py"
Cohesion: 0.19
Nodes (18): parse_alert(), alert(), make(), raw(), test_active_alerts_only_counts_the_last_minute(), test_alert_missing_a_field_is_rejected(), test_bad_alerts_are_rejected_not_raised(), test_draining_twice_does_not_duplicate() (+10 more)

## Knowledge Gaps
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `UserState` connect `UserState` to `MemoryStore`, `common.py`, `common.py`?**
  _High betweenness centrality (0.104) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `UserState` (e.g. with `MemoryStore` and `RedisStore`) actually correct?**
  _`UserState` has 3 INFERRED edges - model-reasoned connections that need verification._
- **Should `common.py` be split into smaller, more focused modules?**
  _Cohesion score 0.08022598870056497 - nodes in this community are weakly interconnected._
- **Why does `Collector` connect `Collector` to `common.py`, `app.py`, `test_collector.py`?**
  _High betweenness centrality (0.067) - this node is a cross-community bridge._
- **Are the 4 inferred relationships involving `MemoryStore` (e.g. with `UserState` and `test_unreadable_messages_are_rejected_not_raised()`) actually correct?**
  _`MemoryStore` has 4 INFERRED edges - model-reasoned connections that need verification._
- **Should `app.py` be split into smaller, more focused modules?**
  _Cohesion score 0.08350951374207188 - nodes in this community are weakly interconnected._
- **Why does `MemoryStore` connect `MemoryStore` to `common.py`, `common.py`, `UserState`?**
  _High betweenness centrality (0.031) - this node is a cross-community bridge._