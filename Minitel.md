# Minitel Support

## Minitel/Antiope

Antiope was a French teletext standard that formed the basis for the display standard used in the French videotex service Minitel.

The development of the French system began in 1973. In the mid-1970s a simple two-way videotex system called Tictac was demonstrated. As in the UK, this led to the development of a common display standard for videotex and teletext, completed in 1977 the system was called Antiope. Antiope has similar capabilities the Prestel/Telstar text display system with "mosaic" character block graphics. The difference, however, was that in the UK standard, control codes also automatically occupied one character position on the screen; Antiope allowed control codes "without spaces". This gave Antiope a little more flexibility in using colors in mosaic block graphics and by using multiple character sub-sets, the French language accents and diacritics The development of the French system began in 1973. In the mid-1970s a simple two-way videotex system called Tictac was demonstrated. As in the UK, this led to the development of a common display standard for videotex and teletext, completed in 1977 the system was called Antiope. Antiope has similar capabilities the Prestel/Telstar text display system with "mosaic" character block graphics. The difference, however, was that in the UK standard, control codes also automatically occupied one character position on the screen; Antiope allowed control codes "without spaces". This gave Antiope a little more flexibility in using colors in mosaic block graphics and by using multiple character sub-sets, French language accents and diacritics can be presented.

Telstar's Antiope support is restricted to rendering Telstar content in a suitable format for consumption by Minitel terminals.

Please note that the technical details of Antiope described here represent the authors understanding of the serial protocol.

## Escape Codes and Character Sets

Antiope uses the same escape codes as those used by Prestel/Telstar, these are used to select colours, character size etc., however, Antiope makes use of additional codes to Prestel/Telstar (see below).

Antiope makes use of multiple 128 byte character sub-sets, these are referred to as G0, G1 and G2. G0 includes the International Alphabet No. 5. Subset G1 includes graphic characters and G2 includes accents.

Switching between character sets is accomplished using the SI (OE), SO (0F) and US (1F) control codes.

Minitel terminals must follow the 40 column Videotex standard with coding specified in profile 2 of the CEPT Videotex Recommendation. This spec has been updated and is now specified in document ETS 300 072.

### Escape Codes

The following escape sequences are valid for Prestel/Telstar and Antiope unless otherwise stated.

    ESC 40 Alpha Black. Switch to alphabetic, black foreground. (Antiope Only)
    ESC 41 Alpha Red. Switch to alphabetic, red foreground.
    ESC 42 Alpha Green. Switch to alphabetic, green foreground.
    ESC 43 Alpha Yellow. Switch to alphabetic, yellow foreground.
    ESC 44 Alpha Blue. Switch to alphabetic, blue foreground.
    ESC 45 Alpha Magenta. Switch to alphabetic, magenta foreground.
    ESC 46 Alpha Cyan. Switch to alphabetic, cyan foreground.
    ESC 47 Alpha White. Switch to alphabetic, white foreground.
    ESC 48 Flashing. Characters displayed flashing between foreground and background.
    ESC 49 Steady. Terminates flashing.
    ESC 4a End Box. Terminates Start Box. (Antiope Only)
    ESC 4b Start Box. Defines a non-alphanumeric area, with transparent background. Terminated by EBX. (Antiope Only)
    ESC 4c Normal Size. Characters normal width and height.
    ESC 4d Double Height. Characters normal width and double normal height. Inactive on bottom line.
    ESC 4e Double Width. Characters normal height and double normal width. Inactive in last position of line. (Antiope Only)
    ESC 4f Double Size. Characters double height and double normal width. Inactive on bottom line or in last position of line. (Antiope Only)
    ESC 50 Mosaic Black. Switch to mosaic, black foreground. (Antiope Only)
    ESC 51 Mosaic Red. Switch to mosaic, red foreground.
    ESC 52 Mosaic Green. Switch to mosaic, green foreground.
    ESC 53 Mosaic Yellow. Switch to mosaic, yellow foreground.
    ESC 54 Mosaic Blue. Switch to mosaic, blue foreground.
    ESC 55 Mosaic Magenta. Switch to mosaic, magenta foreground.
    ESC 56 Mosaic Cyan. Switch to mosaic, cyan foreground.
    ESC 57 Mosaic White. Switch to mosaic, white foreground.
    ESC 58 Conceal Display. Display characters as spaces (might be terminated by SCD).
    ESC 59 Stop Lining. Terminates underlining. For mosaic characters, non-underlined font corresponds to contiguous display, with the blocks within a mosaic character joined together. (Antiope Only)
    ESC 5a Start Lining. Begins underlined letters. For mosaics, this corresponds to separated display, with the blocks within a mosaic character shown separated. (Antiope Only)
    ESC 5b Control Sequence Introducer. (Antiope Only)
    ESC 5c Black Background.
    ESC 5d New Background. Set background colour to previous foreground colour. The current foreground colour is not affected.
    ESC 5e Hold Mosaic. Image subsequently stored control functions as the last received mosaic character.
    ESC 5f Release Mosaic. Terminate HMS.


## Mosaic Characters

There are 64 mosaic characters each divided into blocks (2 wide x 3 high) as per Prestel/Telstar, the codes for these (20-3F and 60-7F) are the same as those for Prestel/Telstar, however, these form part of the G1 sub-set. With Prestel/Telstar systems the graphic code can be specified following a graphic colour escape sequence, with Antiope, a switch to sub-set G1 is required.== Minitel Terminal Attributes ==

Attributes coded internally in 16 bits and as a result, there can only be 449 chars on a page with * colours, mosaic blinking, double height double width, underline, video inversion.

## Example Minitel Page

    0C                      // cls
    1F 4C 4C                // goto row 12,12
    1B 4F                   // DoubleHeight + Double Width
    1B 43                   // Foreground yellow.
    46 4F 53 44 45 4D 27    // "FOSDEM'"
    1B 4E                   // double width + normal heoght
    0B                      // VT
    32 30                   // "20"

## Minitel Connection Sequence

After connection, the answer mode terminal takes the initiative to set the terminals into a mode suitable for text telephony by the following control sequences. Answer mode terminal sends Call mode terminal responds Reset (1B,39,7F)

    13, 5E         Acknowledge reset.
    1B, 3A,69,43   Request scroll up mode.
    1B,3A,73,46    Acknowledge scroll mode.
    0C             Clear screen.

### Summary of Character Sets

* G0, G1 and G3 each represent a bank of 128 characters.
* C0 Represents the control codes 00-1f
* C1 Represents the viewdata controls in columns 4 and 5 of the chacter table.
* A shift to G1 is temporary and allows an accent to be selected. This does not output a character, just a selection before returning to G0.
* A shift to G2 stays with G2

