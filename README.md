# intro
hi everynyan!! i'm fireentity, your host for today's workshop! 

have you ever seen those super cool audio visualizers and thought, "wow, what if i could make my own?" well now you can! as it turns out, the scary-looking math can be dumbed down into a few simple functions and put into a simple HTML/JS website. cool eh?

this project can be as complex as you want it. little to no prior knowledge with JS? no problem! been using javascript since age 3? also no problem! you can make your own fourier transform algorithms (dont worry we won't be doing that here) or just use built in APIs (we *will* be doing this!) to make your favourite tracks come to life.
# okayyy so what am i making?
an audio visualizer is a program that can take any audio file and display its frequencies in a graphical way. the fun part comes with *how* you display frequency data. it can be simple bars, a continuous wave, a pulsing circle, or something more physical like a synthwave sunset that glows to the beat.

![Audio visualizer built in C using a custom FFT](./images/visualizer-demo.gif)

> An audio visualizer I made in C with a custom FFT algorithm!

# prerequisites
- **Visual Studio Code:** if you don't have this already, please download it from [https://code.visualstudio.com](https://code.visualstudio.com)
- **Hackatime:** Hack Club's time tracking software! Install for VS Code through the hackatime docs [https://hackatime.hackclub.com/docs/editors/vs-code](https://hackatime.hackclub.com/docs/editors/vs-code)
- **A Song:** Preferably as an MP3 or any other web-supported format your heart desires. 
- **GitHub account:** So you can save your progress to the web and show everyone in the whole wide world! Make one here: [https://github.com/](https://github.com/)
All done? Let's get started!
# so how does this work?
in a simplified way, a slice of your song is converted into a range of frequencies! this slice is a window that moves as your song plays, getting the most recent slice of your song and keeping the visualizer reactive and on-beat. javascript handles all the complex (quite literally complex numbers) math for you so you can focus on learning and building! let's get started :)

<hr>

# stage 1: setting up (10 minutes)
in VS Code, open a folder and name it whatever your heart desires. something like "my-audio-visualizer" works! to keep things simple, we'll keep everything in a single, `index.html` file, so go ahead and create that!

let's start with a super basic boilerplate! a boilerplate is like a basic framework for a project. it helps you get started quickly without having to focus on setting random stuff up. put this into your `index.html` file.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Audio Visualizer</title>
</head>
<body>
    <input type="file" id="file" accept="audio/*">
    <audio id="audio" controls></audio>
    <canvas id="canvas" width="800" height="300"></canvas>

    <script>
        // javascript goes here later!
    </script>
</body>
</html>
```

so what does everything do?
- `<!DOCTYPE html>` tells the browser it's an HTML file.
- `<title>Audio Visualizer</title>` sets the tab title
- `<meta charset="UTF-8">` and `<html lang="en">` are just basic metadata tags that are generally included in every HTML file.
- `<input type="file" id="file" accept="audio/*">` this will let you upload audio!
- `<audio id="audio" controls></audio>` to play back the audio you've uploaded into your visualizer
- `<canvas id="canvas" width="800" height="300"></canvas>` to help us draw the visualizer onto the screen
- `<script> </script>` all of our javascript code for handling audio and visualization goes here
Now, you can use the LiveServer extension on VS Code (found in the extension marketplace) or just open the HTML file like you would any other image on your computer and you should see this:

![File picker and audio controls before a song is loaded](./images/audio-controls.png)

you should be able to upload an audio file. it should not play or do anything other than show its name. the play button should also do nothing! that's fine, we'll add that functionality later.

want to save your progress on GitHub? open **Source Control** in VS Code and use **Publish to GitHub** for your new project. once it’s published, commit your changes and push them whenever you want to update the repo!

![Source Control in VS Code](./images/vscode-source-control.png)

<hr>

# stage 2: javascript (30-45 minutes)

![How audio reaches the speakers and the visualizer](./images/audio-flow-diagram.png)

> an overview of how our system will work
## handling audio
first, we have to select our HTML elements in order to extract or write data to them! start by taking this code and putting it in between your `<script>` and `</script>` tags! the comments next to the line explain what it selects in your HTML file.
```js
const file = document.getElementById("file"); // file uploader
const audio = document.getElementById("audio"); // you play audio through this
const canvas = document.getElementById("canvas"); // the tag we draw our visualizer to
const ctx = canvas.getContext("2d"); // allows us to draw to the canvas
```

now, the file picker has to do something! this code will let your script access the song you upload:
```js
file.onchange = () => { // makes the function run whenever you upload a file
    if (!file.files.length) return; // only run if a file was selected

    audio.src = URL.createObjectURL(file.files[0]); // turn your audio into usable data for your script
};
```

when a file is selected, we're creating a temporary URL that points to the audio file and assign it to the little play button. the browser can now play the file! try uploading a song and clicking play, you should be able to hear it!

<hr> 

## analyzing the spectrum
congratulations! you've made slightly worse spotify (slightly might be pushing it here). but how can we turn that boring old audio file into a beautiful spectrum? your browser's web audio api has our back!

sooo what are frequencies?

all songs are made of frequencies! it's the rate at which a wave oscillates, measured in hertz (cycles per second). low frequencies are associated with basses and kick drums. medium frequencies contain most of the sound, including vocals and most instruments. the high frequencies are cymbals, high notes, etc. keep in mind sounds are not limited to their respective frequencies, but their strongest amplitudes tend to live around a peak.

our browser's built in code is able to split the audio up into slices of frequency called "bands" and tell us how strong each band is! we (thankfully) do not need to deal with imaginary and complex numbers to make this happen.

let's start working! first, we declare variables:
```js
let audioCtx; // lets us interact with the browser's audio
let analyzer; // the audio analyzer!
let data; // frequency data
```

names are self explanatory enough. now for the hard part:
```js
audio.onplay = () => { // upon playing the song
    if (!audioCtx) { // make sure everything is only initialized once
        audioCtx = new AudioContext(); // if the browser-audio connection doesn't exist, create it!

        const source = audioCtx.createMediaElementSource(audio); // audio source
        analyzer = audioCtx.createAnalyser();

        source.connect(analyzer); // connect analyzer to the audio 
        analyzer.connect(audioCtx.destination); // send to your speakers

        analyzer.fftSize = 128; // scary fast fourier transform, the math that lets this happen

        data = new Uint8Array(analyzer.frequencyBinCount); // array of frequencies!

        console.log(data);
    }

    audioCtx.resume();
};
```

woah. that's a lot. let's take a step back and *analyze* (get it) this.

this function is called whenever the user plays the audio. then, the analyzer intercepts the audio and sends it through your browser's fourier transform, turning it into the frequency slices we talked about earlier! the code looks a lot more complex than it actually is :). we split the audio up into an array (a series of values) of 64 frequency bins. we get 64 bins even though we wrote down 128 because the analyzer returns half of the FFT size. each value is between 0 and 255, representing the strength of that frequency band (aka just how loud it is). 

try playing your song again and open inspect element (F12 or Cmd + Opt + I on Mac). head over to the "console" tab and you should see an array of 64 values! expect it to be a whole lotta zeroes right now, we've allocated the array but haven't actually done anything with it. onto the next step!

we use `!audioCtx` in the `if` statement because we want to ensure we only initialize everything if we haven't already done so. it's like checking if a car is started before blindly putting the keys in.

## drawing the visualizer
try and add this at the bottom of your script, outside of all the functions we've defined: `ctx.fillRect(0,0,50,100);` , do you see a black rectangle? if so, we're on the right track! the fillRect function takes four arguments: x position, y position, width, and height. remember that canvas coordinates start at the top left, so increasing x moves you right, while increasing y moves you **down** (different from what you've heard in math, i know)

![A black test rectangle on the canvas](./images/canvas-test-rectangle.png)

say goodbye to our little bar friend and remove his code. replace him with even more friends!
```js
function draw() { // define a function called 'draw'
    analyzer.getByteFrequencyData(data);

    ctx.clearRect(0, 0, canvas.width, canvas.height); // clear any other rectangles

    const barWidth = canvas.width / data.length; // define a bar width

    for (let i = 0; i < data.length; i++) { // loop through all frequencies in our data
        const height = data[i];

        ctx.fillRect(
            i * barWidth,
            canvas.height - height,
            barWidth - 1,
            height
        ); // create one bar!
    }
}
```

let's break it down!
- `analyzer.getByteFrequencyData(data);` updates the array with current frequency values
- `ctx.clearRect(0, 0, canvas.width, canvas.height);` clears the canvas before drawing again
- `const barWidth = canvas.width / data.length;` automatically gets the width of each bar based on canvas dimensions you set
for each bar, we draw a rectangle with its height being determined by the value in the array (which is equal to intensity at that frequency). one pixel of width is subtracted so the bars have space between them! (*styling!*)

this function exists, buuttttt it doesn't do anything right now it just sorta sits there.

## make it move!
at the end of the `draw()` function, add this: `requestAnimationFrame(draw);` it will tell the browser to repeatedly call the bar-drawing function around your screen's refresh rate! thank javascript for making everything easy :)

now, go back to the `audio.onplay` function we defined earlier and replace `console.log(data)` with `draw();`

now we're getting somewhere :)

![Frequency bars during playback](./images/frequency-bars.png)

congratulations! you've made a very basic audio visualizer! this is quite the feat, you should be very proud of yourself for making it this far!! at this point, it's definitely not the prettiest thing you've seen, but the hard part is out of the way! now for the best part...

# stage 3: styling (15-25 minutes)
now that the basic functionality is done, you can do anything you'd like! if you're stuck or new to programming, here's a few basic changes you can try:

## Change the colour
in `draw()` before the `for` loop, try this code: `ctx.fillStyle = "purple";`
any CSS colour, hex code, or HSL value should work here! this will change the colour of the bars.

## Frequency colours
what if each frequency could be a different colour? if only.... oh wait... it can
*inside* of your `for` loop, before you draw the rectangle, try something like this:
```js
ctx.fillStyle = `hsl(${i / data.length * 360 + 5}, 80%, 60%)`;
```
rainbow music galore! try playing around with all of the numbers in that line and see what it does.

## Change the bar height
try changing `const height = data[i];` to something like `const height = (data[i] / 255) * canvas.height;`
this will scale the bars to fit the canvas' height. you can multiply it by any value to scale it up or down as you please. maybe there's a way to have the low bass end be taller than the higher treble end? if you're looking for a challenge, try that! hint: look into using `i` in your for loop.

## Change the number of bars
try setting `analyzer.fftSize` to any power of two (e.g. 256, 512, 1024) within the range 32 and 32768 inclusive and see what happens! with more bars, you might need to get rid of the gap in `barWidth - 1` 

## Responsiveness
you can change how much the analyzer smooths the frequency data over time. try this after setting `fftSize`: `analyzer.smoothingTimeConstant = 0.5;`

try values between 0 and 1. lower values will look more jittery but respond better, while higher values will make the bars move more slowly

# Want to do more?
take a look at some of these and try to implement it yourself! (+ a hint if you're stuck)
- draw mirrored bars (position bars at vertical centre)
- change the colour of each bar depending on its amplitude (try using the amplitude value in the `for` loop to modify a colour)
- draw a waveform instead of bars (`analyzer.getByteTimeDomainData`)
- make it circular (use sine/cosine to distribute bars in a circle)
- add particles that react to music (give each particle a position and velocity, then manipulate it with frequency data)
# Something broke?
- **Page loads, buttons do nothing:** Open the console and check for JavaScript errors.
- **I can't hear anything:** Check your volume, file format, and the connection from the analyzer to the destination
- **The music plays but the canvas is blank:** Make sure `draw()` is called after the analyzer and array are initialized
- **The bars aren't moving:** Make sure `requestAnimationFrame(draw)` is inside the drawing function
- **Bars being drawn over each other:** Make sure the canvas is clearing before you draw the next frame 
# Reference Code
- if you're *really* stuck or something is truly broken, here's a basic implementation you can refer to. **do not copy this and submit it,** make your own project and make it yours!
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Audio Visualizer</title>
</head>
<body>
    <input type="file" id="file" accept="audio/*">
    <audio id="audio" controls></audio>
    <canvas id="canvas" width="800" height="300"></canvas>

    <script>
        const file = document.getElementById("file");
        const audio = document.getElementById("audio");
        const canvas = document.getElementById("canvas");
        const ctx = canvas.getContext("2d");

        file.onchange = () => {
            if (!file.files.length) return;

            audio.src = URL.createObjectURL(file.files[0]);
        };

        let audioCtx;
        let analyzer;
        let data;

        audio.onplay = () => {
            if (!audioCtx) {
                audioCtx = new AudioContext();

                const source = audioCtx.createMediaElementSource(audio);
                analyzer = audioCtx.createAnalyser();

                source.connect(analyzer);
                analyzer.connect(audioCtx.destination);

                analyzer.fftSize = 128;

                data = new Uint8Array(analyzer.frequencyBinCount);

                draw();
            }

            audioCtx.resume();
        };

        function draw() {
            analyzer.getByteFrequencyData(data);

            ctx.clearRect(0, 0, canvas.width, canvas.height);

            const barWidth = canvas.width / data.length;

            for (let i = 0; i < data.length; i++) {
                const height = data[i];

                ctx.fillRect(
                    i * barWidth,
                    canvas.height - height,
                    barWidth - 1,
                    height
                );
            }

            requestAnimationFrame(draw);
        }
    </script>
</body>
</html>
```
