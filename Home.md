Welcome to the scheduler-2 wiki!


This is a backend project to try to solve scheduling problem for a team of Realtors.

The idea is to be able to present a proposition of a week schedule.

Each person in the team will need to work in a place for each shift.

**Hard Constraints:**

A shift is Morning/Afternoon/Night. -> This isto enable the team to set the shift hours.

A Place has a limit of person from that team to be allocated for each shift.

Each person may choose the days, shift that they can work. As Example:
>  The _Person A_ has gym all Thursdays Morning, so in Thursdays Morning it will be impossible for _Person A_ to be working.

**Soft Constraints:**

Soft Constraint are constraint that the person prefer not to do it, for personal reasons.

Each Person can choose a few constraints:
* _Person A_ don't like to work in the _Place A_.
* _Person A_ don't like to  work in the Mornings.
* _Person A_ don't like to work on Mondays.
