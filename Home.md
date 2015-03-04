Welcome to the jMusicScore wiki!
The mission for this project is to create a modular, object oriented, extensible Typescript framework for operations on music scores.
The main target audiences are wikis, fora, blogs etc. where authors need to insert short music examples in their texts.
Secondary uses include a GUI frontend for Lilypond.

Release 1.0 will include these features:
* support for all common music elements like multiple voices per staff, tuplets, slurs, beaming, and chords
* a GUI where all of these elements can be viewed, created, edited, and deleted
* readable display, not necessarily beautiful
* input/output MusicXml format
* output Lilypond format
* input/output Humdrum **kern format
* output MIDI format
* output png and svg formats
* load/save to server or local store

These features will not be supported (unless somebody writes a plugin):
* line breaks and page breaks