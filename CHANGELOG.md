# Changelog

## 1.3.3

- On Windows, text copied from apps that end lines with LF or CR alone now shows its lines in the Paste text box, and each line is read as its own marker.
- With Replace duplicates selected, the status line at the bottom now counts new markers and markers to replace separately, for example "1 new · 2 to replace". It used to call all of them new.

## 1.3.2

- A table without column names, pasted or opened from a CSV or TSV file, now keeps its first marker and has its names matched. The first row used to be taken for the column names.
- After an import with Replace duplicates, Undo import and Remove in Recent imports also bring back the markers that were replaced, with their name, time, comment, type, duration and color.

## 1.3.1

Changes since 1.2.0.

### Marker placement

- Timecodes now match Premiere at 23.976, 29.97, 47.952 and 59.94 fps. In non-drop sequences at these rates, times written as `HH:MM:SS:FF` landed early: 3.6 seconds at 01:00:00:00 at 23.976. Whole frame rates, XML files and times such as `1:30` did not have this error.
- Some SRT markers showed one frame early at every frame rate except 25 and 50 fps. They now land on their frame.
- Drop-frame timecode (`00;01;00;02`) is shown and accepted, and a sequence that starts at another timecode, such as 01:00:00:00, shows that timecode in the panel.
- In a sequence that starts at 01:00:00:00, a text or CSV list with times such as `01:00:05:00` is read as the sequence's own timecode. A note under the source says so, and one click counts the list from Start instead.

### New

- **Add > Use markers from this sequence** adds the open sequence's markers as a source. Export them as YouTube chapters or CSV, or import them into another sequence.
- Premiere's own marker lists (**File > Export > Markers**) open with their columns already matched.
- CSV files separated by semicolons and UTF-16 text files open.
- **Export markers** checks YouTube chapter rules: first chapter at 0:00, at least 3 chapters, none under 10 seconds.

### Fixed

- Chapter lists with a comma in the first line paste correctly.
- After **Edit > Undo**, the "markers added" screen no longer stays open.
- With source colors, white markers stay white. They used to import as blue.
- The panel notices when you switch to another sequence or close the last one.
- Damaged XML files are rejected with a plain message.
- Muted text is easier to read in the light theme.

### Markers from an older version

To correct markers from an older version, delete them and import the list again.

## 1.0.0 — initial release

- Import markers from XMEML/XML (including OBS recording markers), MarkerShuttle CSV, timestamp text, SRT, and mapped CSV/TSV.
- Place each source relative to where the recording actually starts in the sequence, or at the playhead.
- Queue multiple sources into one active sequence.
- Preview every marker as NEW, DUPLICATE, WILL REPLACE or EXCLUDED before Premiere is changed.
- Preserve or override marker names, comments, durations, types and colors where Premiere supports them; batch edits; manual marker sources.
- Export sequence markers to round-trip CSV and creator formats such as YouTube chapters.
- Reposition or conservatively remove recent imports; markers edited after import are left alone.
- Privacy-bounded Copy Diagnostics.

Requires Premiere Pro 25.6 or newer on Windows or macOS.
