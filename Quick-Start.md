# Quick Start

In this quick start guide, we will illustrate how to use FourVoices to generate music.

In particular, we will ask FourVoices to generate music for the following popular chord progression: Dmin7 - G7 - C.

## The Interface

Open FourVoices by running `main.py`. The following window should pop up:

<a href="imgs/quick_start/001.png" alt="001">
   <img src="imgs/quick_start/001.png">
</a>

This is FourVoices. 
We will add our chord progression to the score, and then ask FourVoices to **automatically generate music** that follows the chord progression.

## Adding Chords

To add a chord to the score, we click the **Add Chord** button, which brings up a new window:

![002](imgs/quick_start/002.png)

In this window, we will create the first chord -- Dmin7 -- by filling in each field as follows:

* **Chord Root**: D
* **Modifiers**: Minor, 7
* **Harmonic Function**: Predominant

### Modifiers

To fill in the **Modifiers** field, we click the **Insert Modifier..** button, which brings up a new window.
Select the **minor** and **7** (minor seventh) modifiers, then click **OK**.

![003](imgs/quick_start/003.png)

### Harmonic Function

Next, we need to tell FourVoices the harmonic function of the chord.
In FourVoices, there are three possible choices: **tonic**, **predominant**, and **dominant**.

In this chord progression -- Dmin7 - G7 - C -- the Dmin7 serves a predominant role, as it precedes the dominant G7 which then cadences into the tonic C.

First, we click the **Insert Function...** button:

![004a](imgs/quick_start/004a.png)

This opens up a new window, allowing us to select either **Tonic**, **Predominant**, or **Dominant**.
Since Dmin7 is a predominant chord, we click the **Predominant** button, and click **OK**.

![004](imgs/quick_start/004.png)

Now that we have fully described the Dmin7 chord, we click **OK** to add it to the current score.

![005](imgs/quick_start/005.png)

## Add Remaining Chords

To finish setting up the score, we add the remaining chords (G7, C) to the score.

The G7 chord should be defined as:
* **Chord Root**: G
* **Modifiers**: Major, 7
* **Harmonic Function**: Dominant

The C chord should be defined as:
* **Chord Root**: C
* **Modifiers**: Major
* **Harmonic Function**: Tonic

![006](imgs/quick_start/006.png)

Each chord shows up in the score as text as they are added (Blue arrow):

![007](imgs/quick_start/007.png)

## Generate Music

Now that we have added the chord progression, let's generate some music!

To ask FourVoices to **automatically generate music** for the chord progression, click the **Solve...** button:

![008](imgs/quick_start/008.png)

FourVoices will then generate parts for the soprano, alto, tenor, and bass voices.
In particular, these parts are guaranteed to follow the rules of **four-part writing**.
Here is a quick reference for four-part writing rules: [Four-Part Writing Rules](http://web.utk.edu/~mtheory/courses/murphy/documents/PartWritingRules.pdf)

_Note_: This step may take anywhere a few seconds, depending on how powerful your computer is. If you find that a particular chord progression is taking too long, feel free to inform the creator (eric.kim.cs@gmail.com).

To listen to the music, click the **Play solution** button.

_Note_: Playback requires Mingus and Fluidsynth. See the Prerequisites section of the README.md file for more information.

![009](imgs/quick_start/009.png)

FourVoices will generate **multiple harmonizations** for the given chord progression: click the **Next solution...** and **Previous solution..** buttons to browse through the different harmonizations:

![010](imgs/quick_start/010.png)

## Conclusion

We have successfully generated four-part harmonizations of the Dmin7 - G7 - C chord progression.
Now that you know how to use FourVoices, try out your favorite chord progression!
