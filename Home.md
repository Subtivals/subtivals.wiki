Welcome to the subtivals wiki!

## Main Features

* Control play/pause/delay/speed
* Switch between several modes : timecode based, semi-automatic or fully manual
* SSA styles (italic, positions, colors)
* Override styles (color, font size, margins, alignments)
* Text outline (color and width)
* Easily adjust position and size of screen window with the mouse
* Configure presets for screen positions and overriden styles
* Support of screen rotation
* Calibration mode (for both SRT and ASS)
* Support for subtitles without timecodes (fixes duration automatically)
* Support for dual head (Xinerama) setup
* Hide desktop (fullscreen) on screen monitor
* Feedback on number of characters per second
* Reload subtitles file if modified while playing
* Shortcut editor
* Runs on GNU/Linux, Windows, Mac OSX
* Available in English, French, Spanish and Catalan

## Ubuntu Installation

### Using menus

* Go **Ubuntu Software Centre** > **Edit** > **Software Sources** > **Other Software** and click **Add**.
* Enter `ppa:mathieu.leplatre/subtivals` and click **Add source**
* Search for *Subtivals* and install !

### Using the command-line

    sudo add-apt-repository ppa:mathieu.leplatre/subtivals
    sudo apt-get update && sudo apt-get install subtivals

## Frequently Asked Questions

### Some characters are not displayed properly

The files must be saved using UTF-8 encoding.

![UTF8 in Notpad++](https://docs.openclinica.com/sites/fileuploads/akaza/cms-docs/convUtf-8.png)
![UTF8 in TextEdit](http://res1.sayqua.com/img/utf8te.png)

### Can I display two languages simultaneously ?

Yes, using the SSA format (.ass), you can define colors and styles.
- Merge both languages into one file
- Set a specific style for each language
- Put margin/color to one of the two styles

*Note: If timecodes are used, the subtitles do not need to be necessarily ordered in the file. Subtivals will order them and show simultaneous subtitles automatically*

### What do you recommend for the videoprojector ?

Concerning the projector, it depends if you need coloration or not.

For classic subtitling, 4 000 lumen will be quite enough for white or yellow projection.

In case of hearing impaired subtitling, we have 6 colours in France and some of them need a bit much more power to be seen correctly.

We have xga (1024x768) projectors with 6 000 lumen of power, but in most cases, we are using the eco mode (4 800 lumen).

It really depends of the configuration of the theatre too.

### Can I edit subtitles with Subtivals ?

No.

We always meant to keep the tool very simple, and focused on one thing: project subtitles.
There are many (*many*) subtitles editors. Like [Aegisub](http://www.aegisub.org/) or [Subtitle Edit](http://www.nikse.dk/subtitleedit/) which are free and Open Source.

Subtivals will reload the subtitles file automatically when it is being saved. That means you can open two windows and preview your changes instantly.