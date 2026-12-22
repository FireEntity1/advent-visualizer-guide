# make your own tune in Bosca Ceoil

## intro

OKAY, we've made a super cool audio visualizer to view our favourite songs, but... what if you could view your *own* songs?

personally, i (@fireentity) am a HUGE fan of music composition and production. i've been at it for two years and it's a looong process. i can't even begin to fathom how terrible my first songs were. even after two years, i'm nowhere near a professional level yet. that's the beauty of music composition! you can always improve, try new things and express your feelings in many, many ways.

so let's get started with the absolute basics of composition. we'll be using Bosca Ceoil Blue, a free, open-source music sequencer you can run in your browser. i'm assuming you have zero experience with music composition or production.

by the end, you'll have a little loop with a melody, bass and drums that you can play in your visualizer!

## setup

for this, we don't need GitHub or Hackatime. open [Bosca Ceoil Blue in your browser](https://humnom.net/apps/boscaceoil/beta/). if it doesn't work, try Chrome or Firefox, or [download the desktop version](https://yurisizov.itch.io/boscaceoil-blue).

you should see something like this!

![Bosca Ceoil Blue with an empty blue piano roll and Grand Piano selected](images/piano-roll.png)

that big grid is the **piano roll**. left-click to place a note, right-click to remove it! the higher up you place a note, the higher it'll sound.

try placing a few notes around and hit the play triangle in the `File` tab. see that little line moving across the screen? the editor plays your notes from left to right. try moving a note up a few rows and listen to what changes.

## melody

a melody is the main tune you hear in a song. the vocals in most songs follow a melody. a guitar solo plays a melody. basically, it's the part you catch yourself humming three hours later.

i'd recommend sticking to the lighter coloured rows for now. those are the notes without a `#` next to them, and together they give you the notes of the C major scale. you can absolutely use the other notes too, but this gives you a place to start.

try making a little melody with the piano roll! it doesn't have to sound good. i can guarantee my first song was miles worse.

if you're stuck, clear your test notes and try this on `Grand Piano`.

`A - A - A - A | A - B - C - D | B - B - B - B | B - C - D - E`

with the default settings, you've got **16 columns**. put one note in each column, starting on the far left. each `|` lines up with a thick vertical line every four columns. the dashes just separate the letters, so don't leave empty boxes between them!

start on an A near the middle of the grid. when you go from B to C, use the C just above B. hit play and listen to your first pattern!

## bass

as we learned in the visualizer workshop, the bass is the low, rumbly end of music. let's give our melody something to sit on.

1. head over to the `Instrument` tab and click `Add New Instrument`.
2. leave the first dropdown on `MIDI`. in the second dropdown, pick something from the bass category. i'm using `Acoustic Bass`.
3. add a third instrument and set the first dropdown to `Drumkit`. choose `Simple Drumkit` in the second dropdown. we'll use it later!
4. click `Acoustic Bass` again so it's selected.

![Instrument list with Grand Piano, Acoustic Bass selected in red, and Simple Drumkit](images/bass-instrument.png)

now open the `Arrangement` tab. a **pattern** is a little chunk of music, like the melody you just made. the **arrangement** tells Bosca when to play each pattern.

click `Add New` on the right to make pattern 2. it should match the colour of your bass. if it doesn't, select pattern 2 and use the instrument dropdown at the bottom left of the piano roll to pick your bass.

drag pattern 2 from the list on the right into the box **directly underneath pattern 1** on the left. stacking them in the same column makes them play together!

![Red bass pattern 2 directly below blue melody pattern 1 in the first arrangement column](images/bass-arrangement.png)

select pattern 2 and scroll down in the piano roll. try finding an A one octave below your melody. that's the next A down from the one you started on.

if you used my melody, try this bassline. play A for the first eight boxes, then move down to G for the last eight.

`A - A - A - A | A - A - A - A | G - G - G - G | G - G - G - G`

hit play! listen for the moment the bass drops to G and the piano starts repeating B.

## drums

let's add some percussion! head back to `Instrument`, select instrument 3 (`Simple Drumkit`) and you're ready to make a beat.

go back to `Arrangement`, click `Add New` and place pattern 3 underneath the other two, just like we did with the bass. select pattern 3. you should see drum names where the piano notes used to be!

try putting a kick (bass drum) at the start of each group of four, a snare on top of the second and fourth kicks, and a closed hi-hat in between. count from **1** on the far left.

| drum row | columns to click |
| --- | --- |
| Bass Drum | 1, 5, 9, 13 |
| Snare Drum | 5, 13 |
| Closed Hi-Hat | 3, 7, 11, 15 |

![Simple Drumkit grid with four kicks, two snares and four offbeat closed hi-hats](images/drum-pattern.png)

hit play, then try adding a hi-hat halfway between each pair of hi-hats. hear how the beat feels faster even though you haven't touched the tempo? the beauty of composition <3

## debugging

hitting play should play all three instruments at once. if something sounds off, here's what to check.

### are the instruments taking turns?

check the top left of the arrangement. all three patterns should be stacked in the first column. if one is off to the right, move it underneath the others.

![Completed arrangement with all three patterns stacked and the example piano melody open](images/melody-check.png)

### is the bass missing or hard to hear?

select pattern 2. check that the bottom left says `Acoustic Bass` if you're following my example. make sure your notes are lower than the melody and that you've filled all 16 boxes.

![Acoustic Bass pattern with eight A notes followed by eight lower G notes](images/bass-check.png)

### do your drum rows look different?

check the second dropdown for instrument 3. it's really easy to leave it on `MIDI Drumkit`. here's what the finished setup should look like.

![Instrument tab showing Grand Piano, Acoustic Bass and Simple Drumkit with instrument 3 selected](images/instrument-check.png)

## exporting

all done? perfect!

if you want to come back and edit your song later, click `File` → `Save` to keep a copy of your project.

now click `File` → `Export`, choose **WAV** as the audio format and click `Export` again. your browser should download a `.wav` file.

go back to your visualizer project and upload that `.wav` file. you can now see your music's frequencies come to life!! watching my own songs on a visualizer is always so fun.

## i want to do more!

great!! here are some things you can try out independently.

- make your loop longer by placing the same patterns in the next column. try leaving the drums out of the first column so they come in later!
- layer a second instrument over your melody.
- add chords underneath the melody. try stacking A, C and E in the same column on a new piano pattern.
- try more unique drum patterns. what happens if you remove every other kick?
- go wild! experimentation is the fun of making music :)

## outro

thank you so much for participating in the entire workshop!! i'm so happy to have been able to make this for everyone and i really hope you enjoyed it.

oh, one last thing! don't forget to include your song file in your submission :)

fireentity out! <3
