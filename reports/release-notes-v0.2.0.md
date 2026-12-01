# MusicDAWM 0.2.0 (preview)

Second preview of MusicDAWM, a songwriting DAW based on Ardour 9.8, for Windows x64.

## Download and start

1. Download `MusicDAWM-0.2.0-win64.zip` below.
2. Before unpacking: right-click the zip → **Properties** → tick **Unblock** → OK. The program is not code-signed.
   On Windows 11, if **Smart App Control** is On, the program will not start at all (user guide §1).
3. Unpack it next to the old version and start `bin\MusicDAWM.exe`. Settings (`%LOCALAPPDATA%\MusicDAWM9`) and songs are kept; delete the old folder when the new one works.

The user guide (`docs/user-guide.md` in the repository) covers setup and each feature.

## New since 0.1.0

| Work package | What you get | User guide |
|---|---|---|
| WP2 | **Start screen**: new song from WAV files, open, recent songs, bring a song from DAWproject / Waveform / Cubase, new empty song. **New song from WAV files**: the takes of a Zoom R8 project become one track each, named from the files and placed where they were recorded (Broadcast WAV time stamp). **Songwriter layout**: recording controls hidden, **View > Show Recording Controls** brings them back. | §12 |
| WP4 | **Tap Tempo Map**: tap along to a song recorded without a click and get a tempo map that follows it; extend the tapped passage to the whole song (beat-following) or keep the tempo elsewhere. **Detect beats and bars**: MusicDAWM finds the tempo, every beat and the bar starts in one or several tracks (from RunBPM's detector), with a one-click correction of bar 1. | §10 |
| WP7 | **Final Mix window** (*Window → Final Mix…*): one column per track grouped by role, vertical faders with meters, high-pass, brightness, punch and space per track, ⊖ to leave a track out of the mix; **Starting mix** per genre and **Randomise FX**; master loudness (LUFS, true peak) against a target with a limiter; **Before / After / Ref** at matched loudness; **Finalise Mix** to WAV (and MP3 with FFmpeg) at the target. **One-click Freeze** on every audio track. Bundled **x42 limiter and EQ**. | §11 |
| R1 | **Match to reference**: compare with a finished song in the same style and get its loudness, a gentle tonal match and advice on width and punch. | §11 |
| R5 | **Vocal presets** (EQ, compression, reverb), about ten, translated from the DiffVox research presets (MIT). | §11 |

Fixes:
- Loudness normalisation and Ardour's loudness analysis were missing from the 0.1.0 zip (the Vamp analysis plug-ins were not where the program looks for them).
- **Crash when moving Drum Studio cue markers** (or stopping or jumping after them) in a song that has other tracks: Drum Studio uses more cues than an ordinary track has clip slots, and Ardour's catch-up code read past the end of those tracks' slots. Those cues are now skipped for tracks that don't have them, as normal playback already did.
- **Melodyne / ARA** (still on trial): fixes for likely causes of crashes (the plug-in was deactivated and restarted from several threads while it rendered) and of unedited audio being heard; a clip's Melodyne edits now survive delete + undo and saving while the clip is not on a track. Two diagnostic switches in Preferences > Plugins (real-time rendering, a log file). See user guide §9.
- **Soundfont after moving the program folder**: every General MIDI drum and bass track gets the soundfont again, not only the first ones.
- **Bass Studio chord chart**: Delete and Backspace (and other unmodified keys) went to the editor's shortcuts instead of the chord text. The chart now keeps the keyboard while you type in it, like any text field.
- No sound while the Final Mix window was open; a crash at closing or reopening a song after using the Final Mix window or a plug-in whose saved state file was missing.

## Known issues

- **Melodyne / ARA is on hold** (unchanged from 0.1.0: tested only with the ARA SDK's test plug-in).
- The Starting mix tables, the vocal presets' choice and names and the matching rules are first versions, to be tuned by listening.
- New song from WAV files has been tested with files written like the R8's, not yet with a real R8 project.
- MP3 export needs FFmpeg installed separately.
- Waveform: plug-ins, sends, clip pan, time-stretch and loops are listed in the import summary, not converted. Cubase's own `.cpr` files cannot be read; export DAWproject from Cubase 14.0.20 or later.

## Licence

MusicDAWM is a modified version of Ardour. Because this build includes the ARA SDK (Apache-2.0), the program is distributed under the **GNU GPL version 3**. The source remains "GPL version 2 or later". Licence texts are in the `licences` folder of the zip. Third-party components are listed in `THIRD_PARTY.md`.
