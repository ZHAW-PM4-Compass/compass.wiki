## 1. Domain / Data Model

Based on the high level requirements gleaned through kick-off conversations with Stadtmuur representatives we have decided to model the time and mood tracking of the participants on the timesheet used to track factory workers' shift times and tasks. Every participant is associated a daily timesheet entry that links all relevant entry and exit timestamps and ratings as well as any event that takes place on the day.

![Domain Model](https://raw.githubusercontent.com/wiki/ZHAW-PM4-Compass/compass/assets/Compass-Data-Model.drawio.png)

Any report generated will collect the timesheets and their associated data from the relevant period.