# Vavrik

Vavrik is a turquoise frog with violet spots who sings. His voice is computed from equations: vocal cords, a throat, a tongue and lips, simulated sample by sample. There are no recordings, voicebanks or trained models in him.

He sings Japanese, English and some Russian. He is one character with one voice, deadpan and male, not a general-purpose vocal synth.

There is no editor window. You write notes and words with a command line made for AI agents, though it works by hand too.

## Build

You need [Blood](https://github.com/anomalyco/blood) (written with 0.0.23) and Clang.

    blood build vavrik.main -o vavrik.exe
    blood test

So far it has only been built and run on Windows.

## Make him sing

    ./vavrik.exe new hello
    ./vavrik.exe do hello "note 0.5 A2 0.4 hel" "note 0.9 C3 0.8 lo"
    ./vavrik.exe song hello

The result is `hello/mix.wav`, with his voice alone in `hello/voice.wav`. Pitches are written an octave below what you hear.

`vavrik guide` explains everything on one page. The main commands:

    vavrik show SONG [FROM TO]   phrases, or every note of a stretch
    vavrik do SONG EDITS         change it, all or nothing; --dry previews, --if REV refuses an outdated view
    vavrik hear SONG FROM TO DIR sing one passage and measure it
    vavrik check SONG            what he cannot sing, or sings badly
    vavrik song SONG             sing and mix it
    vavrik record SONG           sing it in parts and mix it like a record: record/mix.wav
    vavrik effects SONG [write]  which effects suit each verse, and why (`vavrik guide effects`)
    vavrik moments SONG SINGER.wav DIR  each effect on another singer's voice, then the same moment sung by him
    vavrik band SONG             his own instruments play band.txt (`vavrik guide band` explains it)
    vavrik read SONG SINGER.wav MUSIC.wav LYRICS.txt
                                 make a song from another singer's track
    vavrik undo | new | set | measure

Edits rewrite only the lines they change and keep the old files in the song's `history`. The measurements find mistakes. They can't tell you whether it sounds good.

## Start from a song that exists

`vavrik read` takes a singer's isolated track, the instrumental and the lyrics (kana, English or Russian, no kanji) and writes the whole song folder: when each syllable is sung, on which note, the key and the tempo. He learns what the words sound like by singing them himself first, then listens. Only timing, tune and loudness are taken, never sound. You bring the two tracks, 48 kHz and in time with each other.

It is a first draft, not a finished cover. On four test songs, 80 to 94 % of the syllables were within 50 ms and 79 to 94 % of the notes were right. Fast words, doubled voices and heavy echo make it worse. `doubts.txt` lists what to check first.

## How the voice works

- **Cords** (`voice/glottis.blood`): a pulse for every opening of the vocal cords, softer or harder with effort and pitch.
- **Throat and mouth** (`voice/tract.blood`): a tube cut into short sections. Its shape is solved for each vowel, and consonants pinch it at the lips or tongue.
- **Hisses** (`voice/synth.blood`): `s`, `f`, `t` and the like are noise released where the gap is, so the mouth in front colours it.
- **Movement** (`voice/singer.blood`): when the tongue and lips move, how sounds run into each other, slides and vibrato.
- **Performance** (`voice/perform.blood`): which notes of a phrase matter, and where to put the effort.
- **Effects** (`effects/space.blood`, `effects/wear.blood`, `effects/place.blood`): rooms, plates and halls are sixteen loops that feed each other and drift by about a cent. `effects/advice.blood` picks them by how crowded the words are, how loud the music is and how the verses compare. `effects/machine.blood` makes him a machine on purpose (nailed pitch, an octave below, a vocoder, a chopped rhythm), and `effects/spot.blood` finds what was done to another singer's voice.

## A song folder

- `mix.txt`: `backing FILE dB`, `track NAME VOICE left-right dB [seconds late]`, `offset`, `length`, `level SECONDS LOUDNESS`, and how he sounds. A new song starts with his standard voice:
  - `throat 14.8`: the length of his throat in centimetres.
  - `studio 1`: a good microphone; 0 is a cheap headset.
  - `life 1`: words flow together, pitch moves like muscle, high notes do not glare.
  - `flesh 1`: cords, throat and tongue act on each other, and consonants are made in the mouth.
  - `flow 1`: sounds run into each other at the pace of a singing mouth.
  - `round`, `gentle` and `clear` are usually left out.
- `NAME.txt` and `NAME.curve` for each track: the score, and the pitch he follows if there is one.
- `record.txt`: how `vavrik record` mixes. `bpm`; then `all` for the whole song, `each` for every verse, `verse N` for one. `over` is how many dB his words lie over the music (6 to 8 works well), `body` the most his low part may; `wide` doubles, `third` harmony, `low` octave below; the effects are `room`, `plate`, `hall`, `echo`, `throw`, `slap`, `swell`, `spread`, `phone` and `far`; `tuned`, `machine`, `robot`, `chop` and `behind` make him a machine or move his extra tracks away; `side` puts him left or right, `sway` walks him across, `echo_beats` and `echo_fade` time his echoes; `part A-B` sets them between two moments; `match` how far his tone is pulled to a reference (keep it low), `warm`, `air`, `hp`, `gain`. `match`, `warm`, `air`, `hp`, `gain`, `high`, `duck`, `trim`, `wet`, `plate_seconds`, `hall_seconds` and `echo_beats` go after `all`, the others after `each` or `verse N`. `third` needs the key in `harmony.txt`.
- `guide.txt`: written by `vavrik measure` from a reference singer's track: when each syllable starts and ends, its verse, its loudness, and the overall tone. No sound is taken from it.
- `harmony.txt`: `SECONDS KEY` lines, 0 for C up to 11 for B.
- `cuts.txt`: if you want a cut-up ending, slices of his finished voice pasted elsewhere, `AT FROM SECONDS [LOUD]`.
- `doubts.txt`: written by `vavrik read`: what it was not sure of, and where effects lie on the singer's voice.

## Score format

    A3 0.4  か  loud=0.70 push=0.00     % pitch, length, sounds
    R 0.3                               % rest
    C4 0.5  -                           % hold the previous vowel on a new pitch

Lengths are beats: `tempo 60` at the top makes them seconds, and without a tempo it is 100. `push` runs from -1 (mumbled) to 1 (strained), `croak` and `crack` from 0 to 1. A `*` whispers an i or u, as in `し*た`. Lowercase sounds are Russian, uppercase ones English ARPABET. The full list is in `voice/phones.blood`.

## Limits

- Fast English lines and `th` are his weakest spots.
- Above C#4 as written he only whistles.
- `vavrik read` makes mistakes that someone has to find by listening.
- No songs are included, because the ones he has sung so far are covers.

## How it was made

The code was written with AI, directed and judged by ear by Kotori. Some settings, such as how loud an `s` or an `h` should be, were tuned by measuring the vocal tracks of finished songs. None of that audio is in here, and nothing was trained on it.

## License

The code is under the [MIT License](LICENSE). It does not cover the character: Vavrik's name and design belong to Kotori.
