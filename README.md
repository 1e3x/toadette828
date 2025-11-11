Welcome! This is the documentation for my [@toadette828](https://twitch.tv/toadette828) chatbot on Twitch! Here, you will find all her commands and features that are available on my stream.
Currently, she is run via Streamer.Bot. She use to run on Lioranboard since 2021, which later evolved to SAMMI. Late 2024 was when I decided to look into another possible program for Twitch chatbots, and stumbled on Streamer.bot and have been using it since! No AI is used. Just random coding shenanigans I came up with.

The Toadette character was created late 2020, as a spinoff like the Toad. 2021 was when I tied a username to the character, which is an ode to my original Twitch username before changing it to the name I go by everywhere else.

# Syntax
Here is the syntax that will be used throughout the documentation.
## Fields
- '@' represents a user
- '#' represents an integer
- '$' represents a number
## Arguments
- Arguments in [brackets] are **required**.
- Arguments in (parentheses) are *optional*.
- Arguments with slashes means there are multiple variations.
## Examples
- `!test` takes no arguments. This command will not trigger if arguments are provided.
- `!test2 [@]` requires a user and won't trigger otherwise.
- `!test3 ($)` can take a number, but it will trigger if one isn't provided.
- `!test4/test5` mean this command has aliases. `!test4` and `!test5` will trigger the same command.

Alright, I hope that makes sense. Now let's dive into all the things she is capable of!

# Commands
These are basic commands that return a response.
- `!lurk (...)` You can provide optional reasoning on the lurk, but you don't have to.
- `!unlurk`
-----
- `!bot`
- `!motto`
- `!popular`
-----
- `!dgr`
- `!getyou`
- `!nugget`
- `!son`
- `!voice`
- `!whopper`
- `!worst`
-----
- `!friendship/fr (@)`
  > This command is based on the Compatibility Tester from the Tomodachi series. Leaving the argument blank will give you help on how to use the command. Also, it won't work on yourself.
- `!hug (@)`
  > You can't hug yourself. Toadette will hug you instead if you try to hug yourself.
## Socials
- `!bluesky`
- `!discord`
- `!fc`
- `!youtube/yt`
## Sounds
- `!1000xd/1000x`
- `!toadsong/toad`
- `!daisy`

Time
Most chat users are not in the same timezone as me. So, I created a feature that lets you see what time it is for you or for another viewer.

Command
Description
Example(s)
!time (@)
Returns the current time for you or a given user. 
!time
!time @1_000x
!time add/set [$]*
Add your time to the database. The number you would use would be the hourly difference between your time and my time. I am in CT/Chicago time.
!time add 1
!time set -1
!time delete/remove
Remove your time from the database.
N/A
!24time (@)
Like the !time command, except in 24-hour time.
!24time
!24time @1_000x


* Instead of using a number, you can use the following presets instead:
Pacific/PT/P 
Mountain/MT/M
Central/CT/C
Eastern/ET/E
Atlantic/AT/A
WesternEuropean/WET/WE
CentralEuropean/CET/CE
(Case insensitive, Space sensitive)
Birthday
Celebrate your birthday! You’ll have a different message if your birthday is within two weeks instead of the greeting and an even more special message on your actual birthday. I know this is rare.

Command
Description
Example(s)
!birthday (@)
Returns how many days until your birthday or a given user.
!birthday
!birthday @1_000x
!birthday add/set [Month] [Date]
Add your birthday to the database. Put the date in the formats used in the example.
!birthday add January 1
!birthday set 1/1
!birthday delete/remove
Remove your birthday from the database.
N/A

Convert
Convert units of one form into another. Primarily imperial and metric units. The most common and probably most useful one used is converting temperature.

Command
Description
Example(s)
!c [$]
Converts a temperature in °F to °C.
!c 0(°F) → -17.8°C 
!f [$]
Converts a temperature in °C to °F.
!f 0(°C) → 32°F
!k [$]
Converts a temperature in °C to °K.
!k 0(°C) → 273.15°K

Music
With music being a strong passion of mine, I’ve added some totally not nerdy music commands.

Command
Description
Example(s)
!scale [Scale]1
Get info about a music scale such as notes, and key signature.
!scale C major
!scale F# minor
!scale Ab dorian
!chord [Chord]2
Get info about a musical chord similar to the scale command above.
!chord C major
!chord D minor
!chord E 7
!bpm [#]
Get a lot of unnecessary info about a BPM marking. Might be useful for the beat timer.
!bpm 120


1 The following scales are available:
Major
Minor, Harmonic minor, Melodic minor.
All the modes.
2 The following chords are available:
Triads:
Major (M)
Minor (m)
Augmented (A)
Diminished (d)
Seventh Chords:
Major 7 (M7)
Dominant 7 (7)
Minor 7 (m7)
Augmented 7 (A7)
Half/Half-Diminished (h7)
Diminished/Fully-Diminished (d7)
Math
I am a math nerd, and so I have incorporated a lot of math related features. You decide if you find them useful or not.

Command
Description
Example(s)
!sqrt [#]
!squareroot [#]
Returns the square root of an integer (and simplifies). Yes, you can use negative numbers.
!sqrt 25 → 5 
!sqrt 50 → 5√2 
!hypotenuse [#] [#]
!pythagorean [#] [#]
Returns the Pythagorean Theorem given two numbers.
!hypotenuse 3 4 → 5
!pythagorean 7 9 → √130
!roman [#]
!roman [Numeral]
Returns the roman numeral of a positive integer if a number is provided, or the value of a numeral is provided instead.
!roman 50 → L
!roman IX → 9


!fraction C.T(R)*
!fraction C.TRR…


Returns a fraction given a decimal. You can provide a terminating decimal, a repeating decimal, or both. Denote the repeating decimal in parentheses or with “…” at the end. 
!fraction .5 →  1/2
!fraction .(3) → 1/3
!fraction 1.33… → 4/3
!fraction .1(6) → 1/6
!fraction 1.166… → 7/6
!algebra ($)x($)=[$]
!solve ($)x($)=[$]
Yes, you can do algebra in a Twitch chat. Currently only accepts linear equations in the form “Ax+B=C”. It does not accept fractions, but does accept decimals. Do not use spaces. You can also use a different variable aside from x.
!algebra x+5=9
!solve -3x=9
!algebra 0.5x+3.9x=-6.9

* C denotes coefficient, T denotes terminating portion, R denotes repeating portion.
Compatibility
One of my favorite games of all-time is Tomodachi Life, a quirky life simulator created by Nintendo. This feature is basically the Compatibility Tester from said game where you can see the rating of how you and another islander match. This only tests friendship ratings. Romance ratings would be hard to setup and a bit weird.

Command
Description
Example(s)
!friendship [@]
!fr [@]
Tests the friendship rating of you and another user. You can omit the user to receive help on the command. You cannot test it on yourself. 
!friendship @1_000x

States/Provinces
If users are comfortable, they can add their state (or province) and Toadette will share some info about your state if you have added one.
Currently this only allows US states and Canadian provinces.

Command
Description
Example(s)
!state/province
Gives info about your state/province if you have added one. 
N/A
!state/province add/set [State]
Add your state/province to the database. Currently the allowed input is the two letter abbreviation.
!state add CA
!province add ON
!state/province delete/remove
Remove your state/province from the database.
N/A
!state/province [State]
Gives info about a state/province inputted.
!state CA
!province ON

Give
Thanks to @smez86, you can now “give” things to other users in chat. For simplicity reasons, users can only receive one item at a time.

Command
Description
Example(s)
!give[Item] [@]
Attempt to give an item to another user. Do not put a space between !give and the item you want to give. Concat it all in one word. 
!giveitem @1_000x
!take
Accepts an item when given one.
N/A
!refuse
Refuses an item when given one.
N/A
!items
View the list of items you were given and taken.
N/A

Stream Interactions
Podium
At the start of a stream, you can aim to be the first chatter. At first, it started as a reward for being first, but then turned into a podium style where you can be the first three chatters with a score system. This is like @plaidcat0’s first redeems except you don’t redeem anything.

The score is as follows:
3 points for 1st. You can earn additional points if you can keep a streak.
2 points for 2nd.
1 point for 3rd.

Command
Description
!first
View how many times you’ve been the first chatter.
!score/second/third
View your podium score which is a combined total of your placements on the podium. Since I don’t track second or thirds, the latter two will show score instead.
!streak
View your highest streak of being the first chatter.
