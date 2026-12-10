# Decisions

What was decided in this repo, why, and what was not done.

## Constraints
- The code runs on the homelab server, in `~/git/shelly-automation`. It is deployed from the homelab repo with `./deploy.sh -s shelly`.
- The Shelly device (Shelly 2L Gen3) sits behind an outdoor light sensor. In daylight the sensor cuts its power, so the device is not reachable.
- The device gets its power at dusk, about 15 to 20 minutes after sunset. The exact time depends on the weather.
- Settings are in `config.yaml`, which is not tracked in git. `config.yaml.example` shows every key.
- Python dependencies are installed with `uv sync --frozen --no-dev`. The server venv has no pip.

## Schedule one `at` job per switch time, every day
- **Chosen:** Cron runs `run_scheduler.sh` daily at 00:01. It calculates today's times and creates one `at` job for each. At each time, `switch_control.py` sends the command to the device.
- **Chosen:** A time that has already passed is skipped with a warning.
- **Chosen:** Sunrise and sunset are calculated with `astral`, with an optional offset in minutes.
- **Not chosen:** Recurring schedules stored on the Shelly device. An earlier version created them there.
- **Status:** active. It superseded the on-device schedules.

## Retry and verify every switch command
- **Chosen:** The script reads the switch state first. If it is already right, it does nothing. Otherwise it sends the command, reads the state again, and retries. The number of tries and the wait are `max_retries` and `retry_wait` in `config.yaml`.
- **Chosen:** Exit codes are 0 for switched, 1 for already in the state, 2 for failed.
- **Status:** active

## The scheduler uses a lock file with stale lock detection
- **Chosen:** `run_scheduler.sh` writes its PID to a lock file. A second run exits. A lock whose process no longer runs is removed.
- **Status:** active

## Dependencies and deploy
- **Chosen:** uv with `pyproject.toml` and a committed `uv.lock`. Python is pinned to the minor version 3.12.
- **Not chosen:** `requirements.txt` and `.envrc`. They were removed.
- **Chosen:** The repo lives in `~/git`, not `/opt`.
- **Chosen:** `deploy.sh` copies `config.yaml` to the server with mode 600, installs `atd` if missing, and adds the cron entry only if it is not there yet.
- **Status:** active

## Evening lights come from the Shelly power-on state
- **Chosen:** The device setting `initial_state` is `on`, set on the device itself, not in this repo. When the sensor gives power at dusk, the Shelly boots and turns the lights on. There is no evening job in `config.yaml`. The morning on job and the sunrise off job stay.
- **Not chosen:** The evening job at sunset plus 15 minutes with `initial_state` set to `match_input`. Why: the job ran before the sensor gave power, so it timed out, logged an error, and monit sent an email. The retry 5 minutes later worked. It happened on several days, and the job came closer to the sensor time as sunset got earlier.
- **Not chosen:** Keeping that job and logging a failed first attempt as a warning, and an error only after all retries. Why: the lights could be up to 5 minutes late.
- **Not chosen:** A later offset, for example sunset plus 25 minutes. Why: it hides the race, but the sensor time changes with the weather.
- **Cost:** After the manual off at night, a power loss (or the sensor reacting to a bright light such as car headlights) makes the lights come on again when power returns. The evening time is now the sensor time, so on cloudy days it can be some minutes earlier than before.
- **Undo:** Set `initial_state` back to `match_input` with `Switch.SetConfig` on the device, and add the evening job back to `config.yaml`.
- **Status:** active
