# Tools

86 tools: 44 are marked read-only and 42 can change something. Counted from the server's tool list on 31 December 2026.

“Writes” means the tool is not marked read-only: it may change data in the service or in Garmin, or only refresh or prepare something. Which tools you see depends on your account and the service's settings.

## Basics and reference lists (5)

| Tool | What it does | Access |
|---|---|---|
| `ping` | Checks that the connection works. | Reads |
| `list_sports` | Lists the sports the service knows. | Reads |
| `list_measures` | Lists every figure the service can track. | Reads |
| `sync_vocabularies` | Refreshes Garmin's lists of activity and workout types. | Writes |
| `list_workout_vocabularies` | Lists the step types, targets and exercises a workout can use. | Reads |

## Account (4)

| Tool | What it does | Access |
|---|---|---|
| `whoami` | Says which account you are signed in as. | Reads |
| `list_athletes` | Lists the accounts you may read. | Reads |
| `get_athlete_profile` | Gives gender, birth date, height and other profile facts from Garmin. | Reads |
| `get_usage` | Shows how much of the built-in assistant you have used. | Reads |

## Preferences (3)

| Tool | What it does | Access |
|---|---|---|
| `get_preferences` | Shows your language, units, time format and time zone. | Reads |
| `propose_preferences` | Shows a change to those preferences without applying it. | Writes |
| `confirm_preferences` | Applies a proposed change once you agree. | Writes |

## Activities (8)

| Tool | What it does | Access |
|---|---|---|
| `list_activities` | Lists your recorded activities for a period. | Reads |
| `get_activity` | Gives one activity with laps, zones, strength sets and weather. | Reads |
| `get_activity_streams` | Gives heart rate, pace, power and other curves of an activity. | Reads |
| `summarise_activities` | Adds up your activities by sport, week or month. | Reads |
| `exclude_activity` | Hides a mistaken recording from totals, and can bring it back. | Writes |
| `delete_activity` | Deletes an activity from Garmin for good. | Writes |
| `sync_now` | Fetches your newest data from Garmin now. | Writes |
| `get_latest_session` | Fetches your newest activity and sets it beside the plan. | Writes |

## Days, fitness and measurements (11)

| Tool | What it does | Access |
|---|---|---|
| `refresh_from_garmin` | Refreshes chosen facts for today and yesterday. | Writes |
| `list_days` | Lists your days with sleep, heart rate, HRV, stress and steps. | Reads |
| `get_day` | Gives one day in depth. | Reads |
| `get_day_series` | Gives the curves of a day, such as heart rate and Body Battery. | Reads |
| `summarise_days` | Averages your days by week or month. | Reads |
| `get_fitness_metrics` | Gives VO2max, FTP, race predictions and other fitness figures. | Reads |
| `get_heart_rate_zones` | Gives your heart-rate zones by sport. | Reads |
| `get_body_measurements` | Reads weigh-ins and blood pressure stored from Garmin. | Reads |
| `record_weight` | Records a weight in your Garmin account. | Writes |
| `record_blood_pressure` | Records a blood pressure in your Garmin account. | Writes |
| `get_raw_metrics` | Gives Garmin's figures that the service does not decode yet. | Reads |

## Workouts (9)

| Tool | What it does | Access |
|---|---|---|
| `list_workouts` | Lists your workout library. | Reads |
| `get_workout` | Gives one workout step by step. | Reads |
| `create_workout` | Creates a workout in your Garmin library. | Writes |
| `preview_workout` | Shows a workout as the watch will show it, without saving. | Reads |
| `list_premade_workouts` | Searches Garmin's ready-made workouts. | Reads |
| `get_premade_workout` | Gives one ready-made workout in full. | Reads |
| `add_premade_workout` | Saves a ready-made workout to your library. | Writes |
| `update_workout` | Replaces the content of a workout. | Writes |
| `delete_workout` | Deletes a workout from your library for good. | Writes |

## Calendar (8)

| Tool | What it does | Access |
|---|---|---|
| `get_calendar` | Shows planned and recorded sessions day by day. | Reads |
| `propose_matches` | Suggests which recorded activity was which planned workout. | Reads |
| `confirm_match` | Confirms a suggested match. | Writes |
| `dismiss_match` | Declines a suggested match. | Writes |
| `compare_scheduled_workout` | Compares planned steps with the laps you did. | Reads |
| `schedule_workout` | Puts a workout on a date in your calendar. | Writes |
| `unschedule_workout` | Takes a workout off the calendar. | Writes |
| `reschedule_workout` | Moves a planned workout to another date. | Writes |

## Memory (5)

| Tool | What it does | Access |
|---|---|---|
| `remember` | Saves a note to use in later conversations. | Writes |
| `recall` | Reads the saved notes. | Reads |
| `forget` | Marks a note as forgotten. | Writes |
| `update_memory` | Changes the text of a note. | Writes |
| `confirm_memory` | Marks a note as confirmed by you. | Writes |

## Records (1)

| Tool | What it does | Access |
|---|---|---|
| `list_records` | Lists your personal bests. | Reads |

## Goals (5)

| Tool | What it does | Access |
|---|---|---|
| `list_goals` | Lists your goals and their progress. | Reads |
| `get_goal` | Gives one goal in detail. | Reads |
| `create_goal` | Creates a goal in the service. | Writes |
| `update_goal` | Changes a goal made in the service. | Writes |
| `delete_goal` | Deletes a goal made in the service. | Writes |

## Feedback (1)

| Tool | What it does | Access |
|---|---|---|
| `report_bug` | Sends a problem or suggestion to the developer. | Writes |

## Guidance (2)

| Tool | What it does | Access |
|---|---|---|
| `get_guidance` | Reads the service's notes on how to use its tools. | Reads |
| `propose_guidance` | Suggests a new note for the owner to review. | Writes |

## Reviews and hypotheses (8)

| Tool | What it does | Access |
|---|---|---|
| `log_session_review` | Saves a review of a finished session. | Writes |
| `confirm_session_review` | Records that you agree with a review. | Writes |
| `list_session_reviews` | Reads reviews of your sessions. | Reads |
| `summarise_session_reviews` | Sums up review figures by week or month. | Reads |
| `record_hypothesis` | Saves a claim about your training to be tested. | Writes |
| `list_hypotheses` | Lists the claims and their verdicts. | Reads |
| `confirm_hypothesis` | Accepts a proposed claim as yours. | Writes |
| `retire_hypothesis` | Stops testing a claim. | Writes |

## Coaching (5)

| Tool | What it does | Access |
|---|---|---|
| `list_coaching` | Lists whom you coach and who coaches you. | Reads |
| `get_coaching_overview` | Compares each athlete's recent load and missed sessions. | Reads |
| `get_squad_summary` | Sums up training and recovery for your squads. | Reads |
| `get_squad_response` | Shows how a squad took an assigned workout. | Reads |
| `assign_to_squad` | Puts one workout in the calendar of every squad member. | Writes |

## Health diary and own figures (11)

| Tool | What it does | Access |
|---|---|---|
| `log_symptom` | Writes down how you feel in your diary. | Writes |
| `update_symptom` | Changes, closes or corrects a diary entry. | Writes |
| `log_medicine_taken` | Writes down that you took a medicine. | Writes |
| `log_blood_pressure` | Writes a blood pressure in your diary; nothing goes to Garmin. | Writes |
| `get_health_diary` | Reads your health diary. | Reads |
| `open_health_diary` | Opens the diary as a screen in the chat. | Reads |
| `open_day_check` | Opens the three questions about your day. | Reads |
| `log_day_check` | Saves your vigour, mood and whether something bothers you. | Writes |
| `propose_figures` | Shows your figures as they would be saved, without saving them. | Writes |
| `save_figures` | Saves the proposed figures in your diary. | Writes |
| `undo_figures` | Takes back one saved record of figures. | Writes |
