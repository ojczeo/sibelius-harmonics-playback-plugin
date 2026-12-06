# Advanced Harmonics Playback

**Version 3.2.0** · Copyright Andrzej Ojczenasz 2026 · GNU General Public License v3.0

[Project repository](https://github.com/ojczeo/sibelius-harmonics-playback-plugin)

A standalone Sibelius ManuScript plug-in for natural and artificial string harmonics. For a natural harmonic, the diamond marks the touch position and a Technique text label identifies the open string. The plug-in keeps the written diamond and creates a hidden note for playback.

## Install

Close Sibelius. Copy `AdvancedHarmonicsPlayback.plg` into a category subfolder of your Sibelius user `Plugins` folder, then restart Sibelius. 

## Apply playback to a selection

Select a passage and run **Advanced Harmonics** once. The plug-in scans the selection for both kinds of written harmonics. A single diamond uses its Technique string label. A normal lower note with a diamond above it uses the lower note as the stopped pitch. The passage can mix instruments and touch intervals. Ordinary notes keep their playback. A successful pass through a selection closes silently. A summary appears if there are skipped harmonics or no matches.

A perfect-fifth touch produces the third partial, one octave and a fifth above the open or stopped pitch (+19 semitones). On violin, an E5 diamond marked `sul A` sounds **E6**. An A4–E5 stopped-note/diamond pair also sounds E6. To update playback created by version 3.1.0, select the passage and run the plug-in again. Keep its existing hidden playback markers in place.

To access the manual controls, clear the selection and run the plug-in. Choose the settings and check **Use these settings on my next selection** to apply them once to a passage on the next run. Leave that box clear to request whole-score processing with confirmation.

## Enter a natural harmonic

1. Enter a single note with a diamond notehead at the fingered pitch.
2. Attach a **Technique** text item to the same rhythmic position and voice. Enter a string name such as `E` or `sul E`, or a Roman numeral such as `I` or `sul I`. Use a separate label at each diamond. A label on a preceding note does not carry forward.
3. Select the note or passage and run **Advanced Harmonics**.

### String labels

The table gives **sounding open pitches**, with C4 as middle C. In the score, enter the letter alone, without the octave number. Use the spelling shown, including lowercase `sul` and a single space.

| Instrument | I | II | III | IV | V |
|---|---|---|---|---|---|
| Violin | E5 | A4 | D4 | G3 | — |
| Viola | A4 | D4 | G3 | C3 | — |
| Cello | A3 | D3 | G2 | C2 | — |
| Double bass | G2 | D2 | A1 | E1 | C1 (optional fifth string) |

For example, `sul E` identifies string I on violin and string IV on double bass. On five-string double bass, `C`, `sul C`, `V` and `sul V` all identify low C. Multiple labels at a note must agree. On violin, `A` and `II` agree, while `E` and `II` cause the note to be skipped.

### Common touch positions

| Touch above violin A4 | Diamond | Sounding pitch | Partial |
|---|---|---|---|
| Perfect fourth | D5 | A6 | 4 |
| Perfect fifth | E5 | E6 | 3 |
| Major sixth | F♯5 | C♯7 | 5 |
| Octave | A5 | A5 | 2 |

## Natural harmonics on double bass

Each open string has its own harmonic series. The table shows the fundamental and the first seven overtones in **sounding pitch** (middle C = C4). Standard bass notation writes these pitches one octave higher. For example, on string V a fifth touch at written G2 (sounding touch G1) gives **sounding G2**, MIDI 43.

| String | 1 (open) | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| I | G2 | G3 | D4 | G4 | B4 | D5 | F5 | G5 |
| II | D2 | D3 | A3 | D4 | F♯4 | A4 | C5 | D5 |
| III | A1 | A2 | E3 | A3 | C♯4 | E4 | G4 | A4 |
| IV | E1 | E2 | B2 | E3 | A♭3 | B3 | D4 | E4 |
| V | C1 | C2 | G2 | C3 | E3 | G3 | B♭3 | C4 |

**Automatic touch reading.** Use a diamond and a string label. For a node leaving a fraction `k/n` of the string length, the stopped touch is `12 × log₂(n/k)` semitones above the open string. The plug-in compares the diamond to these positions rounded to the nearest semitone and chooses the lowest matching partial. A diamond at the open-string pitch selects the fundamental. An ordinary open-string note already plays at its fundamental.

**Choose an exact partial.** Attach a second, separate Technique text item such as `partial 7` at the same note, position and voice as the string label. This number controls playback directly, including when several nodes round to the same diamond pitch. For example, `sul C` plus `partial 7` plays sounding B♭3 (MIDI 58) on the low C string. Count the fundamental as partial 1. This explicit syntax is for single-diamond natural harmonics on double bass.

**Range and tuning.** The table stops at partial 8 for readability. Every positive partial whose rounded output fits the MIDI range is available on each string. The calculation is `open MIDI pitch + round(12 × log₂(partial))`. The output is a semitone approximation; partials such as 7 and 11 differ audibly from equal temperament. Several very high partials can map to the same MIDI note. Actual playability and audibility depend on the string, performer and sound library.

Reference: [The Modern Double Bass — natural harmonic charts](https://www.themoderndoublebass.org.uk/harmonics---charts.html).

## Manual notation for artificial harmonics

Use the manual controls to choose a touch interval for a normal note representing the stopped pitch. The plug-in adds a diamond above it. A matching two-note chord with a normal lower note and diamond upper note can also be processed. These modes use the stopped pitch directly and do not require a string label.

| Touch above the stopped note | Sound above the stopped note |
|---|---|
| Perfect fourth | Two octaves |
| Perfect fifth | One octave and a perfect fifth |
| Major sixth | Two octaves and a major third |
| Octave | One octave |

Choose **Notate and play the harmonic** for a hidden playback note. The other two actions create the notation and either keep the existing playback settings or mute the written notes.

## Playback and skipped notes

The hidden note uses voice 4 for written voice 1, voice 3 for voice 2, voice 2 for voice 3, or voice 1 for voice 4. The plug-in mutes the written event when it creates playback. Running it again on a matching marked event updates the hidden note. Keep the hidden plain-text marker if you plan to rerun it.

If a note is skipped, check the summary after running the plug-in. Check the text style, attachment point and voice, then check that the named string exists on the instrument. A visible note or rest anywhere in the destination voice in that bar also prevents playback creation. Playback skips grace notes and tuplets.

## Verification

The conversion was checked against the harmonic frequency formula for all five double bass strings, including the low C fifth string and the upper MIDI boundary. Selection playback, manual modes, the other three string instruments and updating an existing hidden note were tested with simulated score objects. An end-to-end playback test in Sibelius is still pending.

