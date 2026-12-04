# Drain Workers

![Black-capped chickadee](vendor/drain_workers/assets/logo.png)

Stop new admissions before draining the known count of active workers and terminating a deployment.

Reliability and delivery · framework · 0.1.3

Framework bird: Black-capped chickadee.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-drain-workers](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-drain-workers.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-drain-workers)

## Drive the workflow

Start with `drain_workers_start()`. For each event call `drain_workers_step(snapshot, event, value)`, persist the returned snapshot, and dispatch `drain_workers_command(snapshot)` to your application’s adapter. The host owns I/O, event ordering, duplicate detection and durable command delivery. A matching event produces one command. Rejected events retain the phase and saved quantity. An invalid snapshot yields an empty vector.

The snapshot contains phase ID, saved quantity and last command ID. Event values are whole numbers from zero through one billion. In the table, **x** is the event value and **r** is the saved quantity. Rules match in listed order. To validate a whole history without running effects use `drain_workers_replay(events, values)`. It returns the final snapshot or an empty vector on rejection.

| Current phase | Event | Guard | Next phase | Command | New quantity |
|---|---|---|---|---|---|
| idle | drain | always | draining | disable_admission | x |
| draining | finished | x>0 and x<=r | draining | release_workers | r-x |
| draining | stop | r=0 | done | terminate | 0 |
| draining | abort | always | idle | enable_admission | 0 |

Phase IDs in order from zero: idle, draining, done.

## Replay your own events

After installing the demo, run the following from its directory. Supply alternating event names and integer values. The command prints each requested action and exits with status 1 at the first rejected transition, or 2 for malformed arguments.

```sh
blyxc native-run main.blyx -- drain 3 finished 3 stop 0
```

## Run this checkout

Run `blyxc native-run main.blyx` to reproduce `expected.txt`. Run `blyxc native-run checks.blyx` and compare the complete output with `checks-expected.txt`.

## Try the published project

```sh
nest demo drain_workers@0.1.2
blyxc native-run drain_workers-demo/main.blyx
```

Install with `nest add drain_workers@0.1.2` and import `vendor::drain_workers::drain_workers`.

Maintained by Rahul Chaube. [Blyx](https://www.blyx-lang.space) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Sponsor](https://github.com/sponsors/Rahulchaube1)

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/drain_workers/verify_install.blyx
```

On success it prints `drain_workers: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the package's state transitions, rejected inputs and replay.

To call the 12 checks from your own Blyx test program, import `vendor::drain_workers::verification` and call `drain_workers_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `drain_workers_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Resume a partially accepted event batch

Import `vendor::drain_workers::batch`. Pass the current state, an event list and a parallel numeric vector to `drain_workers_replay_chunk(state, events, values)`. The receipt is `[status, accepted, phase, saved, prior_action]`. Status 0 means every event was accepted. Status 1 identifies the first rejected event at the zero-based index `accepted`. Call `drain_workers_resume(receipt)` to recover the last accepted checkpoint, correct the failed event and submit the remaining input. Unequal input lengths return `[2, 0]`. Invalid starting states return `[3, 0]`.

Run `blyxc native-run vendor/drain_workers/batch_example.blyx` from an extracted Nest package. It accepts the `drain` event, stops at an unknown event and resumes from the checkpoint through `stop`. The final command is `terminate`.

<!-- blyx-window-api -->
## Retry an overlapping event window

Import `vendor::drain_workers::window`. Start with `drain_workers_cursor()`, then pass the cursor, the first zero-based offset, the events and their values to `drain_workers_replay_window`. Store the returned cursor with your application checkpoint. Resending all or part of the same immutable stream skips every already accepted offset. Give each independent stream its own cursor.

The result contains status, the next absolute offset and the three fields of the framework's state. Status 0 accepts the window, 1 points to the first rejected event, 2 reports a gap and 3 reports an invalid range or unequal input lengths. Offsets fit exactly through 9,007,199,254,740,991. An invalid checkpoint yields an empty vector. The example replays 3 events twice and ends at offset 3 both times.
