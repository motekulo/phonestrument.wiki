Making some decisions around the system to use for data storage.

# What type of data does the app have?

* preference information

    Single values for things like tempo, number of bars, number of beats per bar, number of pulses per beat, mixer values
* array data

    There are a bunch of arrays (probably about 20 in final version) containing the note information for each pulse of each instrument. A single array, then, for 16 pulses per bar, for 100 bars, contains 1600 values. 

# Android data storage options

## Shared preferences

Good for smaller amounts of data. We have too much array info to store here -
also lots of songs, not just one.

## Sqlite

Could have a database. The array table would get pretty big. Would query it for
a particular song, then feed relevant array info to the app via PdBase.

Pros: Wouldn't have to worry about directory structure, as all song data is in
a single SQL database.

Cons: Unwieldy array table; need a class to send data through to arrays via
PdBase; importing and exporting songs would need a dedicated class.

## Text files

Pd has the capability of reading in array data from text files; also writes
data to text files. A song directory could contain a text file for each array.
That would be a fair few text files (20 or so?) per directory, but getting that
data into Pd would be trivial.

Pros: easy to get data in and out of Pd; easy to share songs

Cons: Need to organise a directory structure for different songs; lots of text
files (unless we zip them) in each directory


