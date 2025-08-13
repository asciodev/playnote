# Playnote

Playnote is a utility for ergonomically playing tones from the CLI.

## Dependencies

* Ruby 3.4 or later
* ffplay 7.1.1 or later

## Installation

```bash
gem install playnote
```

## Usage

```manpage
Usage: playnote [options] <notes>

Playnote is a utility for ergonomically playing tones from the CLI.

Each note is a string taking the form <tone>[semitone][octave], with
sharps denoted by `#`, and flats denoted by `%`. Both semitones and octaves
are optional; by default, notes are neither flat nor sharp, and each inherits
the octave of the previous note if its octave is unspecified. (If no notes
specify an octave, the octave for all notes is 0.) There is no delimiter character.

    -q, --quiet                      Suppresses all terminal output from command
    -p, --print-only                 Prints the given notes with their frequencies,
                                     without audio playback (overrides -q)
    -d, --duration [DURATION]        Time in seconds to play the given notes
    -h, --help                       Prints this message and exits
    -v, --[no-]verbose               Run verbosely (overrides -q and -p)

EXAMPLES
    playnote c3eg                    Play a C Major Chord in the 3rd Octave

    playnote c3e%4g                  Play a C Minor Chord, with C in 3rd Octave,
                                     and E♭ and G in the 4th

    playnote g#5                     Play a G♯ Note in the 5th Octave

    playnote -p f2ac                 Print the notes comprising an F Major chord
                                     along with their frequencies, and exit
                                     without audio playback
```

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/asciodev/playnote.
