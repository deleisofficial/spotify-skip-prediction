# Will I skip this song?

Predicting, at the moment a song starts, the chance that I will press forward. Built from my own Spotify Extended streaming history. It follows on from [my listening analysis](https://github.com/deleisofficial/spotify-listening-analysis).

## Result

Tested once on July to 24 December 2026 (7,549 plays the model had not seen).

| Method | ROC AUC | Average precision |
| --- | --- | --- |
| Same guess for every play | 0.500 | 0.279 |
| Shuffle on/off only | 0.556 | 0.319 |
| Logistic regression | **0.775** | **0.603** |

Of the 10% of plays the model rated riskiest, I skipped **75.1%**, compared with 27.9% of all test plays (about 2.7 times as often).

![Actual skip rate by predicted risk](skip-by-tenth.png)

## Method

- **Target:** a skip means the play ended because I pressed forward.
- **Features:** hour, weekday, shuffle, how the song started, position in the session, earlier plays of the song and artist, the song's earlier skip rate, and the skip rate of my last 20 plays.
- **No leakage:** play length and end reason are not features. Play length is used only to estimate start times, and history counts earlier plays only.
- **Split by time:** training 2023 to 2025, validation January to June 2026, test July 2026 onwards. The final model was retrained on 2023 to June 2026 before the test.
- **Excluded:** plays with an "unknown" start reason (2,125 before the split), none of which was recorded as a skip.

## How it was tested

The model learned from past plays; models were compared in later months, and the chosen one was scored once on the newest months against two simple guesses. I also kept out inputs that would reveal the answer, such as play length.

Not checked: whether the predicted probabilities are accurate, or how stable the scores are across other periods.

## Model choice (validation set)

| Model | ROC AUC | Average precision |
| --- | --- | --- |
| Logistic regression | 0.799 | 0.575 |
| Random forest | 0.802 | 0.574 |
| Random forest without start reason | 0.770 | 0.518 |

The two models were practically tied, so I kept logistic regression because it performed about the same and is simpler to explain.

## What I learned

- Pressing forward to reach a song goes with a higher chance of skipping it too.
- How a song started and my recent skip rate carried most of the random forest's signal.
- ROC AUC fell from 0.799 in validation to 0.775 in the test. Average precision is not directly comparable across the two periods, because I skipped more in the test period.

## Limitations

- One listener, so the results do not apply to people in general.
- Associations, not causes.
- Start times are estimates, because pauses are not recorded in play length.
- No genre, tempo or mood data.

## Run it

1. Request your Extended streaming history from Spotify.
2. Put the JSON files in a private Google Drive folder.
3. Open the notebook in Google Colab, mount Drive and run the cells in order.


The split dates assume a history that runs to late 2026. Raw data is not included because it contains personal information.
