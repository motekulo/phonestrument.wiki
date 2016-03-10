Shared preferences in the Android app should be for application level information.

Preferences stored in an array in each project directory is specific to each project (so tempo, number of bars, and so on).

That means that the sample information, which is currently held in the shared preferences is in the wrong place... Need to fix this once changing samples within projects is implemented.
