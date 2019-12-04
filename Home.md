# Dark Alias Quick Start

Dark Alias hides a depth of synthesis capabilities behind a very simple interface. With just four parameters, FM, FOLD, COMB, and LP, you may at first believe that it would only be capable of generating a limited subset of timbres associated with West Coast synthesis philosophies. While it is true that the sounds of Berkley, Stanford, and Haight Street are all crammed into this powerhouse of possibilities, with just a bit of clever patching you can find yourself in Hamburg, Hamamatsu, or even a club in Detroit.

Without further ado, let’s jump into the first patch example and show you how to start taming this oscillator by bending it in ways you and your listener will both enjoy.

**Before continuing, be sure to download the example patches!** [**Click Me!**](https://github.com/matthewfriedrichs/DarkAliasManual/blob/master/ExamplePatches/DarkAliasExamplePatches.zip "Click Me!")


## Patch 1: Big Deturned Saw Stack

<p align="center">
[[https://github.com/matthewfriedrichs/DarkAliasManual/blob/master/Pictures/EX01.png]]
</p>

Dark Alias is a procedural oscillator. In short, that means it maps out multiple paths from a sine wave, _one harmonic_, to noise, _**all of the harmonics**_. These multiple paths are chosen and blended from the four parameter sliders.

* **FM - Frequency Modulation**
  * FM takes the voltage source from the FM jack and then uses it to modulate the main oscillator harmonics that you hear on the OUT jack.
* **FOLD - A Wave Folder**
   * FOLD applies a wave folder to each individual harmonic of the main oscillator gradually.
* **COMB - A Way to Add Motion**
   * COMB is a mock comb filter that shuffles the available harmonics around in pleasing ways. It can be used to coax out realistic sounds like bells and water gently swishing in a pan or to make harsh Shepard Tones.
* **LP - An Ideal Low Pass Filter**
   * This filter will perfectly remove each harmonic one at a time. If a harmonic is removed from the LP filter, it will also filter it out from the COMB filter perfectly. The first harmonic can not be removed.

Now open up EX01DetunedSawStack. We will patch up a few different ways to transform this patch, but first just play around with it! If you make a sound you like, save it then come back to the rest of this tutorial. Do not overwrite the patch as we will use it as a base for further exploration.

There are a few things you should have noticed if you took the time to play around.

* The FM jack is in a feedback patch with the main output. This means that moving the FM slider past a certain point will result in harsh feedback noise.
* Moving all of the sliders to the top position will result in white noise.
* Turning the FM down and the FOLD up results in a separate set of timbres.
* The right two RATIO knobs and the two attenuverters below COMB and LP control the detuning of the saw waves.

At this point I will recommend turning on parameter tooltips in VCV Rack as we explore the parameters. At this time please save your current patch and reload the original EX01 patch.

## So what exactly are the RATIO knobs and what do they do?
The Ratio knobs control the pitch of four independent sine wave operators relative to the pitch of the main oscillator. These sine waves are available on the OUTPUT JACKS directly beneath the RATIO knobs. These outputs are normalized to the CV inputs below the four parameters and their attenuverters. The output of the first operator is also normalized to the FM jack input.

If you hover over the right two ratio knobs, you will see that they are very slightly offset from zero. These slight offsets generate the thick saw detuning. We can prove this by double clicking the two attenuverters in the bottom right of the panel to set them to zero. One you have done that, you will have a dull, static saw wave. Undo setting the attenuverters to zero and move the right two ratio knobs around. After experimenting, set RATIO 3 to about 12 semitones, and RATIO 4 to about 24 semitones. You will now have a very nice super saw type timbre.

## Filtering the saw waves
We will now filter this timbre using only the parameters provided on Dark Alias. First move both the FM and LP sliders to 0. Now hook the amp envelope out to the CV input of both the FM and LP sliders. Move the FM attenuverter to around .45 to .5. Now increase the attack of the ADSR envelope. You can now enjoy a smooth hovering style of bass. You can drastically alter the tone of the filtering by increasing or decreasing the amount of modulation of the LP slider. You can also “park” the COMB slider in different positions to get new patterns of detuning. This will let you achieve many variations on the classic detuned saw waves patch.

Needless to say this type of sound is very strongly associated with East Coast subtractive synthesis, but we were able to build it up using only West Coast synthesis concepts.

While this is a very pleasant patch, we are not done experimenting with this example! If you like the sound of the patch, please save it then reload the original EX01 patch.

## What do you mean it can generate wave tables too?
Before we continue, I think it is very important to point out that there are no wavetables contained in this oscillator. Everything you have currently heard is in fact procedurally generated with only SINE WAVES. What we are generating with these procedural algorithms are “standing waves” and by slightly offsetting the on board operators from an octave we get very slightly different wave shapes each time the oscillator cycles. Repeat this enough times, and you get detuned saw waves. Well, we are now going to use the SYNC input jack to reset the procedure and generate a static standing wave. These are often called “wave tables”; we just happen to be generating it in real time.

As you know, we are not using operator 2, so take its output and run it to the SYNC input. As operator 2 is running at the same frequency as the main oscillator, it will reset the other detuned operators and generate a true standing wave. Now move the parameter sliders around and listen to all of the different waveforms that were hiding in this patch. You can also generate whole new sets by changing the pitch of the operators with the RATIO knobs. Take particular note of the FM slider. While it was almost useless when swept up in the free-running detuned patch, it now outputs waveshapes that are similar to another West Coast oscillator some would describe as _Twisted_. 

* You may want to use an external CV adder to easily add together a CV sweep from an envelope or LFO and one of the onboard operators to then run back to the CV inputs.

Take your time experimenting with all of these potential waveshapes. When you are ready, we will explore a whole new section of timbres with Dark Alias. Yes, there are many, many, many more timbres and unique patches where that came from.

## What have we learned?
In this patch we learned that setting all of the parameter sliders to their maximum value is not the best way to generate pleasing timbres. We learned how to generate wavetables by feeding an unused operator into the SYNC input. We also learned that having the parameter tooltips on will let us type in exact values so we don’t have to spend forever fiddling with the knobs. Finally, we learned that once we do have a patch we like, we can endlessly experiment with it to generate new, related patches.

## Example 2: Discovering Realistic Motion with Metal Bells

<p align="center">
[[https://github.com/matthewfriedrichs/DarkAliasManual/blob/master/Pictures/EX02.png]]
</p>

The guided exploration in this patch will be much more striaght-forward. To get started, open up EX02MetalBells. This basic patch is just a saw LFO that will repeat and sweep the COMB and LP parameters. First experiment with the LP slider. Take note of how it has a pretty dramatic effect on the sound of the COMB filter being swept by the LFO. when you are done with that, set the LP slider to its original position.

I am sure you have noticed how strong the motion is in the bell timbre. This comes from the LFO sweeping the full range of the comb filter. Reduce the attenuverter and listen to how the motion of the bell is reduced. You can also listen to motion increase over time by setting the comb slider to the top position and inverting the LFO input with the attenuverter. When you are done experimenting with the comb filter, set it back to a reduced motion position you find pleasing. We are now going to make this bell very synthetic by introducing FM.

I have already set operator 1 to a fifth above the base note of the oscillator, so as you increase the level of FM with the FM slider, you will hear a clearly synthetic bell take the place of the believable bell we previously had. I would recommend parking the FM slider at .4. **This is at the third thick line on the panel behind the sliders.**

* This is a good time to remind you that operator one is normalized to the FM input jack as well as the FM CV jack at the bottom of the panel.

You can expand upon the current FM timbre by adjusting the attenuverter below the FM slider. This will also apply operator 1 to the position of the FM slider. We can even go one step more down the FM rabbit hole by using a second operator in the CV input below the FM slider. I have already tuned operator 2 to an interesting interval. Run the output of operator 2 to the FM CV input. You are now experiencing some kind of unholy 3 operator FM synthesis.

## What did we learn?
In this example, we learned how the comb filter and low pass filter interact to build believable motion into a patch. We also reinforced knowledge about how FM and the four separate operators work on Dark Alias.

## Example 3: FM and the “Double Sweep”

<p align="center">
[[https://github.com/matthewfriedrichs/DarkAliasManual/blob/master/Pictures/EX03.png]]
</p>

This patch explores a very important concept with Dark Alias, The Double Sweep. A double sweep is when you sweep the amplitude of an operator then use that output to sweep the CV inputs of Dark Alias. As you are sweeping both the operator amplitude and CV at the same time, it is a double sweep. You can make the patch very boring by running operator 2 directly to the CV input without first using the external VCA.
This patch is set up to be a pleasant, brassy lead tone. You can evolve the patch by moving RATIO 1 and 2 about to get different interactions between the operators. Again, the major take away from this example is the concept of using an external amp and envelope to modulate an operator you then use in a feedback patch with Dark Alias to build a more complex timbre. You can even experiment by using different envelopes or LFOs for the operator and output amp.

## What did we learn?
This patch is solely built up to teach you about the concept of a double sweep. You will want to experiment with mangling the operators via external modules to open up a whole world of dynamic modulations.

## Example 4: Dark Alias as a Seeded Random

<p align="center">
[[https://github.com/matthewfriedrichs/DarkAliasManual/blob/master/Pictures/EX04.png]]
</p>

I will admit this patch is pretty out there, but those who enjoy machine composition will find this one quite interesting. As Dark Alias is a procedural oscillator, it can also be used to generate procedural “random” signals. In short, you can make a repeatable random notes using a sample and hold module. In this patch I reset Dark Alias every four steps of sequence using clock dividers. As you will soon notice, Dark Alias does not always reset perfectly. This results in a slightly different 4 note sequence to play on occasion at random. This will generate repeatable random sequences that are less static. 

I would recommend experimenting with all of the sliders. I even have a feedback patch set up on the LP attenuverter. Small changes to LP and FM result in more related sequences while using FOLD and COMB will completely shuffle everything.

## Example 5: Dark Alias as drum voices!
<p align="center">
[[https://github.com/matthewfriedrichs/DarkAliasManual/blob/master/Pictures/EX05.png]]
</p>

Dark Alias is extremely responsive to envelopes. I have set up a drum pattern and envelope modulation in this patch. You can get rid of the envelope modulation by setting all of the attenuverters on the 8vert module to 0. You can use the mixer to isolate one drum sound at a time and experiment with the parameters.

This patch is here to allow you to easily discover variations on common drum patches. The kick and snare are both very fun to modify! The fold parameter is very useful when shaping the snare noise. The hi-hat/cymbal can be a bit difficult to tame, so you will want to save the patch when you get a sound you really like. You will want to try modulating each of the parameters with the envelopes one at a time. This is a great way to isolate and discover new kinds of percussive sounds.

When you are done playing with this patch, we will go on to the final example for this quick start.

## Example 6: Common Timbres Mapped Out
<p align="center">
[[https://github.com/matthewfriedrichs/DarkAliasManual/blob/master/Pictures/EX06.png]]
</p>

This final example patch has 4 wave shapes as they would be on a standard synthesizer. They are a sine wave, a triangle wave, a saw wave, and a square wave. You can isolate each one with the mixer to then begin experimenting and making your own unique waveshapes and sounds.

The sine wave is the default state of Dark Alias. From this initial starting point, you can shape the oscillator to generate every single sound you have heard so far.

The triangle wave is an approximation with the wave folder. We didn’t do too many experiments with the FOLD parameter in this quick start, so now is a good time to spend a little while with this parameter.

The saw wave is a very rich traditional wave shape. It is built with an FM feedback patch. To get it, set FM to .7 and LP to .15. I had no idea Dark Alias could generate a saw wave this bright and accurate until I found it. When I did find it, I immediately wrote down the parameter values!

Finally, the square wave. No it does not have PWM, Mr. Batt, but you may have noticed the COMB parameter is at the top. Why not sweep it down and listen to how the comb filter can change the timber of this square wave? If you do find PWM hiding in Dark Alias somewhere, please let me know!

That brings us to the end of the quick start! I know these last few examples were very open-ended, but that was the point. Dark Alias is built to be experimented with. Even I have no idea what all Dark Alias is capable of, and that is very exciting for me! My main goal with this quick start manual was to show you how to transform a patch you like, and to demonstrate a few common techniques you can use to build sounds that change over time. Also, be ready to save patches and take some notes of parameter values. Once you patch them up a few times, you will remember them, but you will forget them very quickly!

If you make a patch you would like to have featured in this manual, please let me know. I know that I personally haven’t even come close to scratching the surface of Dark Alias.


