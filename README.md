# Hymnos

### From the first note to the service of God.

Hymnos is a progressive sacred music learning project designed to equip children and young musicians with the knowledge, technical skills, and confidence necessary to serve God through music.

The project provides church hymn arrangements for piano and guitar, organized into progressive difficulty levels, from discovery to advanced congregational accompaniment.

Hymns are collected from various hymnals, languages, and musical traditions, providing students with familiar and meaningful music throughout their learning journey.

## 1. Objectives

- Encourage children to develop their musical talents for the service of God.
- Provide a structured learning path from beginner to advanced musicianship.
- Introduce musical notation and instrumental techniques progressively.
- Promote independent learning through digital practice materials.
- Develop the ability to accompany congregational singing.
- Encourage collaboration between musicians through ensemble arrangements.
- Preserve and promote sacred music across different languages and generations.

## 2. Supported instruments

| Instrument | Code  | Description                           |
| ---------- | ----- | ------------------------------------- |
| Piano      | `PNO` | Piano and electronic keyboard         |
| Guitar     | `GTR` | Classical and acoustic guitar         |
| Ensemble   | `ENS` | Arrangements for multiple instruments |

Each instrument has its own curriculum, arrangements, exercises, and difficulty progression.

Additional instruments may be introduced as the project grows.

## 3. Learning resources

Hymnos provides three complementary file formats:

| Format    | Extension | Purpose                           |
| --------- | --------- | --------------------------------- |
| MuseScore | `.mscz`   | Editable musical arrangements     |
| PDF       | `.pdf`    | Printable sheet music             |
| MIDI      | `.mid`    | Playback and independent practice |

### MuseScore

MuseScore is used to create, edit, arrange, and export musical scores.

Website: [https://musescore.org](https://musescore.org)

### Synthesia

Synthesia allows piano students to practice hymns independently using MIDI files, adjustable playback speeds, and separate-hand practice when the MIDI tracks are appropriately configured.

Website: [https://synthesiagame.com](https://synthesiagame.com)

### Guitar practice

Guitar students can use standard musical notation, tablature, chord diagrams, fingering indications, and MuseScore playback to develop their instrumental skills.

### Hymnos books

Individual PDF scores are compiled into progressive collections called Hymnos.

- Hymnos Piano
- Hymnos Guitar
- Hymnos Ensemble

Each collection follows the learning progression of its respective instrument.

## 4. Difficulty levels

Hymnos defines seven internal difficulty levels.

| Level | Name               | Piano                                       | Guitar                                               |
| ----- | ------------------ | ------------------------------------------- | ---------------------------------------------------- |
| L01   | Discovery          | Single-hand melodies, five-finger position  | Open strings, simple melodies                        |
| L02   | Beginner           | Both hands, simple bass notes               | First-position notes, open chords                    |
| L03   | Elementary         | Intervals, position changes, simple chords  | Chord transitions, basic strumming                   |
| L04   | Intermediate       | Chord inversions, hand independence         | Fingerpicking, barre chords                          |
| L05   | Upper Intermediate | Arpeggios, syncopation, pedal               | Movable chords, advanced fingerpicking               |
| L06   | Advanced           | Four-part harmony, complex accompaniment    | Polyphony, chord-melody arrangements                 |
| L07   | Church Musician    | Congregational accompaniment, transposition | Congregational accompaniment, capo and transposition |

These levels are specific to the Hymnos curriculum and do not represent an official music examination grading system.

## 5. Learning progression

Each new hymn should introduce a musical concept or instrumental technique while reinforcing previously acquired skills.

The progression considers:

- Musical notation
- Rhythm and timing
- Fingering
- Hand coordination
- Hand positioning and movement
- Scales and key signatures
- Intervals and chords
- Harmony
- Dynamics and articulation
- Musical expression
- Congregational accompaniment

Whenever possible, avoid introducing too many new difficulties in a single arrangement.

The same hymn may be arranged at multiple difficulty levels, allowing students to revisit familiar melodies as their musical abilities develop.

### Progressive notation

| Level | Musical notation                                              |
| ----- | ------------------------------------------------------------- |
| L01   | Note names, fingering, basic note values                      |
| L02   | Staff reading, rests, basic time signatures                   |
| L03   | Key signatures, accidentals, dotted notes, ties               |
| L04   | Chords, dynamics, articulation, repeat signs                  |
| L05   | Syncopation, phrasing, instrument-specific notation           |
| L06   | Multiple voices, complex rhythms, expressive notation         |
| L07   | Complete notation, interpretation and practical accompaniment |

## 6. Repository structure

```
hymnos/
├── README.md
├── LICENSE
├── CHANGELOG.md
│
├── catalog/
│   ├── hymnals.yml
│   └── hymns.yml
│
├── instruments/
│   ├── piano/
│   │   ├── curriculum.yml
│   │   ├── hymns/
│   │   │   ├── level-01/
│   │   │   ├── level-02/
│   │   │   ├── level-03/
│   │   │   ├── level-04/
│   │   │   ├── level-05/
│   │   │   ├── level-06/
│   │   │   └── level-07/
│   │   ├── exercises/
│   │   └── templates/
│   │
│   └── guitar/
│       ├── curriculum.yml
│       ├── hymns/
│       │   ├── level-01/
│       │   ├── level-02/
│       │   ├── level-03/
│       │   ├── level-04/
│       │   ├── level-05/
│       │   ├── level-06/
│       │   └── level-07/
│       ├── exercises/
│       └── templates/
│
├── ensemble/
│   └── piano-guitar/
│
├── books/
│   ├── piano/
│   ├── guitar/
│   └── ensemble/
│
├── resources/
│   ├── music-theory/
│   └── hymn-history/
│
├── scripts/
│
└── .github/
    └── workflows/
```

## 7. Hymn identification

Every hymn registered in Hymnos receives a unique and permanent identifier.

```
Hym001
Hym002
Hym003
...
Hym999
```

The Hymnos identifier is independent of:

- The original hymnal number
- The instrument
- The difficulty level
- The language
- The arrangement
- The curriculum order

A hymn retains its identifier even when new arrangements are introduced.

## 8. Hymnal sources

Hymnos collects hymns from different hymnals. Each source book is identified by a unique acronym.

| Acronym | Hymnal                              | Language    |
| ------- | ----------------------------------- | ----------- |
| SDAH    | Seventh-day Adventist Hymnal (1985) | English     |
| CH      | Church Hymnal (1941)                | English     |
| HL      | Hymnes et Louanges                  | French      |
| GNH     | Guhimbaza Imana                     | Kinyarwanda |
| NYI     | Nyimbo za Kristo                    | Swahili     |
| HY      | Hymnos original compositions        | Multiple    |

These are proposed Hymnos source codes. The authoritative registry, including publication editions, is maintained in `catalog/hymnals.yml`.

Additional hymnals may be registered as needed.

## 9. File naming convention

All arrangements follow the same naming convention.

```
HymNNN-INS-LNN-SRCNNN-title.extension
```

| Component   | Description                        | Example            |
| ----------- | ---------------------------------- | ------------------ |
| `HymNNN`    | Permanent Hymnos identifier        | Hym001             |
| `INS`       | Instrument code                    | PNO                |
| `LNN`       | Difficulty level                   | L01                |
| `SRCNNN`    | Original hymnal reference          | SDAH086            |
| `title`     | Hymn title in lowercase kebab-case | how-great-thou-art |
| `extension` | File format                        | mscz               |

### Piano example

```
Hym001-PNO-L01-SDAH086-how-great-thou-art.mscz
Hym001-PNO-L01-SDAH086-how-great-thou-art.pdf
Hym001-PNO-L01-SDAH086-how-great-thou-art.mid
```

### Guitar example

```
Hym001-GTR-L02-SDAH086-how-great-thou-art.mscz
Hym001-GTR-L02-SDAH086-how-great-thou-art.pdf
Hym001-GTR-L02-SDAH086-how-great-thou-art.mid
```

### Advanced arrangement example

```
Hym001-PNO-L06-SDAH086-how-great-thou-art.mscz
```

The same hymn identifier is preserved across all instruments and difficulty levels.

### Optional file suffixes

| Suffix           | Description              |
| ---------------- | ------------------------ |
| `-rh`            | Right-hand practice      |
| `-lh`            | Left-hand practice       |
| `-bh`            | Both-hands practice      |
| `-slow`          | Reduced practice tempo   |
| `-tab`           | Guitar tablature         |
| `-chords`        | Guitar chord arrangement |
| `-melody`        | Melody-only arrangement  |
| `-accompaniment` | Accompaniment track      |
| `-duet`          | Duet arrangement         |
| `-student`       | Student edition          |
| `-teacher`       | Teacher edition          |

Example:

```
Hym001-PNO-L01-SDAH086-how-great-thou-art-rh.mid
```

If multiple arrangements exist for the same hymn, instrument, and level, an additional arrangement identifier such as `-A02` may be used.

## 10. Hymn catalog

The shared hymn catalog is maintained in `catalog/hymns.yml`.

Each hymn is registered once, regardless of the number of available arrangements.

Example:

```
hymns:
  - id: Hym001
    title: How Great Thou Art

    sources:
      - hymnal: SDAH
        number: 86
        language: en

    arrangements:
      piano:
        - level: 1
        - level: 3
      guitar:
        - level: 2

    copyright:
      status: review-required
```

The catalog provides a centralized reference for hymn identification, original sources, available arrangements, and copyright information.

## 11. Curriculum

Each instrument maintains its own curriculum file.

The curriculum defines the recommended learning order independently of the permanent Hymnos identifiers.

Example:

```
instrument: piano

levels:
  - level: 1
    name: Discovery
    hymns:
      - id: Hym001
        skill: five-finger-position

      - id: Hym002
        skill: basic-rhythm

  - level: 2
    name: Beginner
    hymns:
      - id: Hym003
        skill: both-hands

      - id: Hym004
        skill: simple-bass-notes
```

This approach allows the curriculum to evolve without changing existing hymn identifiers or filenames.

## 12. How to use Hymnos

### For students

1. Select your instrument.
2. Identify your current difficulty level.
3. Follow the recommended curriculum order.
4. Download or print the PDF score.
5. Review the musical notation and fingering.
6. Listen to the arrangement using MuseScore or MIDI playback.
7. Practice slowly, focusing on accuracy.
8. Gradually increase the tempo.
9. Perform the hymn independently.
10. Progress to the next hymn when ready.

### For teachers

Teachers are encouraged to:

- Evaluate each student's current musical abilities.
- Select appropriate arrangements.
- Introduce new musical concepts progressively.
- Encourage students to read musical notation rather than relying exclusively on visual playback.
- Monitor rhythm, fingering, posture, and musical expression.
- Provide opportunities for students to perform during worship.
- Encourage students to play together with other musicians.

## 13. Adding a new hymn

When contributing a new hymn or arrangement:

1. Check whether the hymn already exists in the catalog.
2. Assign a new Hymnos identifier only if necessary.
3. Register the original hymnal reference.
4. Verify copyright and distribution permissions.
5. Select the appropriate instrument.
6. Determine the difficulty level.
7. Define the musical learning objective.
8. Create or adapt the arrangement in MuseScore.
9. Add appropriate fingering and notation.
10. Export the PDF and MIDI files.
11. Verify the exported files.
12. Apply the standard naming convention.
13. Update the hymn catalog and curriculum.
14. Commit and submit the changes.

## 14. Arrangement quality standards

All arrangements should prioritize:

- Faithfulness to the original melody
- Musical accuracy
- Appropriate difficulty
- Clear and readable notation
- Consistent formatting
- Age-appropriate fingering
- Playability
- Accurate MIDI playback
- Suitability for sacred music and worship

Piano MIDI arrangements should use separate tracks for the right and left hands whenever practical.

Guitar arrangements should include appropriate tablature, fingering, or chord diagrams according to the learning objectives.

Ensemble arrangements should maintain compatible keys, tempos, and musical structures across instruments.

## 15. Distribution and releases

Hymnos publications may be distributed through GitHub Releases.

Example release packages:

```
hymnos-pno-vol01.pdf
hymnos-gtr-vol01.pdf
hymnos-ens-vol01.pdf

hymnos-pno-level01-midi.zip
hymnos-gtr-level01-midi.zip

hymnos-pno-level01-musescore.zip
hymnos-gtr-level01-musescore.zip
```

Future automation may include:

- MuseScore PDF and MIDI exports
- File naming validation
- Hymn catalog validation
- Automatic table of contents generation
- Compilation of Hymnos books
- Generation of student practice packages
- GitHub release publication

## 16. Versioning

Hymnos follows semantic versioning for project releases.

| Version  | Description                            |
| -------- | -------------------------------------- |
| `v1.0.0` | Initial official release               |
| `v1.0.1` | Corrections and minor improvements     |
| `v1.1.0` | New hymns and arrangements             |
| `v2.0.0` | Major structural or curriculum changes |

Permanent hymn identifiers should never be reassigned to different hymns.

## 17. Copyright and licensing

Hymnos respects the intellectual property rights of composers, lyricists, translators, arrangers, and publishers.

Only public-domain material, original compositions, or material with appropriate distribution permissions should be published in this repository.

The copyright status of each hymn and arrangement must be verified before public distribution.

The repository license applies only to original project materials that are explicitly covered by it. It does not automatically grant rights to third-party hymns, lyrics, translations, or arrangements.

## 18. Project roadmap

- Establish the shared hymn catalog.
- Register the source hymnals.
- Define the piano curriculum.
- Define the guitar curriculum.
- Create standardized MuseScore templates.
- Develop beginner arrangements.
- Prepare progressive MIDI practice files.
- Publish Hymnos Piano – Volume I.
- Publish Hymnos Guitar – Volume I.
- Introduce piano and guitar ensemble arrangements.
- Automate PDF and MIDI generation.
- Automate Hymnos book compilation.
- Establish regular GitHub releases.
- Introduce additional musical instruments.

## 19. Biblical inspiration

> Sing unto him a new song; play skilfully with a loud noise.
>
> — Psalm 33:3 (KJV)

> Let the word of Christ dwell in you richly in all wisdom; teaching and admonishing one another in psalms and hymns and spiritual songs, singing with grace in your hearts to the Lord.
>
> — Colossians 3:16 (KJV)

---

**Hymnos**

*Learn. Practice. Play. Serve.*

*From the first note to the service of God.*

Soli Deo Gloria — To God alone be the glory.

I've kept the repository extensible while preserving your main architectural principles: permanent `Hym001` identifiers, independent instrument curricula, progressive difficulty levels and original hymnal references.

The sample catalog entries and proposed hymnal acronyms are illustrative. The automation features are presented as future objectives rather than existing functionality, and the licensing terms remain to be selected.