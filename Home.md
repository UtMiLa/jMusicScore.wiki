Welcome to the jMusicScore wiki!
The mission for this project is to create a modular, object oriented, extensible Typescript framework for operations on music scores.
The main target audiences are wikis, fora, blogs etc. where authors need to insert short music examples in their texts.
Secondary uses include a GUI frontend for Lilypond and creating command line tools in Node.js for music conversion and analysis.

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
* specialised or avant garde notations
* cross-staff voices
* 

The solution is split in modules to avoid dependencies on other libraries.

The central module is [Model] which models an abstraction of the music. The classes in this module define the music as notes, pitches, clefs etc., but without any knowledge of how the music is displayed.
Model is independent of all other libraries except Math, but including browser variables like window and document. Therefore, it can be used outside of browsers, e.g. in Node.js programs.

The module [Application] includes the Application class. An instance of this class controls one score object and various plugins. It contains a centralised Status object that can notify other objects about status changes. It also centralises message flow and command processing. Plugins can include validators, which makes calculations based on the model after each change. That can be beaming, spacing, or displaying. It also allows for a file I/O with both file systems ad file formats pluggable independently.

The module [Views] contains abstract classes for displaying the score as well as two concrete implementations using svg and html canvas. This can be plugged in to the Application object.

Various plugins allow input from midi devices (using jazzsoft browser plugin), editing notes in a Finale Speedy Entry style, reading and writing various file formats, and so on.

