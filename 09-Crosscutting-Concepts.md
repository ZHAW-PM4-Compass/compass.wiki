## 1. Domain / Data Model

Based on the high-level requirements identified through kick-off conversations with Stadtmuur representatives, we have decided to model the work time and mood tracking of the participants. For each working day, a daily timesheet (daysheet) will be created for every participant. This daysheet will link entry and exit timestamps, aswell as ratings and events that occurred during the day.

![Domain Model](https://raw.githubusercontent.com/wiki/ZHAW-PM4-Compass/compass/assets/Compass-Data-Model.drawio.png)

Any report generated will collect the daily timesheets and their associated data from the relevant period.