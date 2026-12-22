# Changelog

## 1.3.1

Changes since 1.2.0.

### Marker placement

- Timecodes now match Premiere at 23.976, 29.97, 47.952 and 59.94 fps. In non-drop sequences at these rates, times written as `HH:MM:SS:FF` landed early: 3.6 seconds at 01:00:00:00 at 23.976. In drop-frame sequences they were never more than a few frames off. Whole frame rates, XML files and times such as `1:30` did not have this error.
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

Updating does not move markers that are already on the timeline.

- **From `HH:MM:SS:FF` times:** if some are early, delete them first, then import the list again. Replace duplicates does not find them, because it only matches markers at the same time.
- **From an SRT file:** import the same file again with the same Start and **Replace duplicates** selected. Comments, colors and types you changed in Premiere are replaced by the ones from the import. A marker you renamed is not matched, so delete the old one yourself.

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
