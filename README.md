# Baseball Swing Kinematics: Joint Angles from Foot Contact to Bat-Ball Contact

R analysis of full-body joint angles during the baseball swing. For each swing, the script extracts the joint angle at foot contact and the peak joint angle up to bat-ball contact, time-normalizes the swing to 101 points (0-100%), averages swings within each player, and summarizes across players.

## Data source

This project uses the **Driveline OpenBiomechanics Project (OBP)** baseball hitting data. The data are **not redistributed in this repository**.

- Source repository: **https://github.com/drivelineresearch/openbiomechanics**
- File used: `joint_angles.csv` (processed full-signal joint angles, baseball hitting)
- Please see the OBP repository for the current license, datasheet, and citation file (`CITATION.cff`).

> **License note:** As of this writing, the OBP data are released under CC BY-NC-SA 4.0 (non-commercial, share-alike), and the license excludes certain users such as employees of professional sports organizations. Read the terms in the OBP repository before using or sharing anything derived from the data. The results and figures produced here are derived from those data.


## Swing events

| Abbreviation | Event | Definition |
|---|---|---|
| FC | Foot Contact | Lead foot reaches 10% of body weight |
| WT | Weight Transfer | Lead foot reaches 100% of body weight |
| BC | Bat-Ball Contact | Moment of bat-ball contact |

## What the script does

1. Loads `data/joint_angles.csv` and selects the first 10 players and up to 5 swings per player.
2. **B1 (swing level):** for 15 joint angle signals, records the value at FC and the peak between FC and BC, and saves 7 figures per swing.
3. **B2 (player level):** normalizes FC to BC to 101 points with spline interpolation, averages each player's swings, and computes group mean and SD across players. Saves one figure per signal (player curves, group mean, and a +/-1 SD band).

Signals analyzed: pelvis rotation, torso rotation, X-factor (torso-pelvis separation), and lead/rear hip, knee, shoulder, elbow, wrist, and ankle angles (x-axis).

## How to run

1. Install R and RStudio, then install the packages:
   ```r
   install.packages(c("tidyverse", "writexl"))
   ```
2. Download `joint_angles.csv` from the OBP repository and place it in `data/`.
3. Open `JointAngles.Rproj` in RStudio.
4. Run `R/JointAngles.Rmd`.

Set `do_figure <- FALSE` at the top of the script to skip figures and only produce the tables.

## Outputs

Everything is written to `output/`:

- `Results_b1.xlsx`: per-swing initial and peak angles
- `Results_b2.xlsx`: group mean and SD across players
- `figures_b1/`: per-swing time series figures
- `figures_b2/`: per-signal player-average figures

## Repository structure

```
.
├── R/JointAngles.Rmd
├── data/            (place joint_angles.csv here; not tracked)
├── output/          (generated results and figures)
├── JointAngles.Rproj
├── LICENSE          (code license)
└── README.md
```

## Notes on interpretation

The sign of each angle follows the coordinate system and joint definitions used by the OBP dataset, so a negative value is not an error. Consult the OBP documentation for the exact definitions before interpreting individual signals.

## License

The code in this repository is released under the MIT License (see `LICENSE`). The data are governed by the license in the OBP repository linked above.

## Acknowledgments

Data: Driveline Baseball, OpenBiomechanics Project, https://github.com/drivelineresearch/openbiomechanics
