# Minitel Support

## Contents

* [Introduction](home)
* [Installing Telstar](Installing Telstar)
* [Configuration Options](Configuration Options)
* [Example Content](Example Content)
* [Frames](Frames)
* [Frame Schema](Frame Schema)
* [Telstar Markup](Markup)
* [Implementing Response Frames](Implementing Response Frames)
* [Frame Routing](Routing)
* [Telesoftware](Telesoftware)
* [Telstar Viewdata Client](Telstar Viewdata Client)
* [The Telstar API](The Telstar API)
* [Managing Telstar with Portainer](Managing Telstar with Portainer)
* [Orchestrating Telstar with Docker Compose](Orchestrating Telstar with Docker Compose)
* [Orchestrating Telstar with Kubernetes](Orchestrating Telstar with Kubernetes)
* [Differences Between Version 1.x and 2.x](Version Differences)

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

## French System

The development of a French teletext-like system began in 1973. In the mid-1970s, a very simple two-way videotex system called Tictac was also demonstrated. As in the UK, this led to the development of a common display standard for videotex and teletext, called Antiope, which was completed in 1977. Antiope had similar capabilities to the British alphanumeric text display system and robust "mosaic" character block graphics. The difference, however, was that in the UK standard, control codes also automatically occupied one character position on the screen; Antiope allowed control codes "without spaces". This gave Antiope a little more flexibility in using colors in mosaic block graphics and in presenting French language accents and diacritics.

Meanwhile, prompted by the 1978 Nora / Minc report, the French government was determined to catch up with the perceived lagging behind in its computer and communications facilities. In 1980, it launched field trials issuing free Antiopian terminals to more than 250,000 telephone subscribers in the Ille-et-Vilaine region, where the French CCETT established a research center for use as telephone directories. The trial was successful and in 1982 the Minitel was established nationwide.

## Standards

Work to establish an international standard for videotex began in 1978 at CCITT. However, national delegations showed little interest in compromise, each hoping their system would define what was considered a huge new mass market. In 1980, therefore, the CCITT issued Recommendation S.100 (later T.100), [4] noting points of similarity but fundamental incompatibility of systems and declaring all four as recognized options.

Trying to kick-start the market, AT&T Corporation entered the fight and announced its own Presentation Layer Protocol (PLP) in May 1981. [5] [6] It was closely based on the Canadian Telidon system, but added several other graphical primitives and syntax for defining macros, algorithms for defining cleaner pixel spacing for (arbitrarily large) text, as well as dynamically redefinable characters and a set of mosaic block graphics to reproduce content from French Antiope. After several further revisions, it was adopted in 1983 as the ANSI standard X3.110, more commonly called NAPLPS, North American Presentation Layer Protocol Syntax. It was also adopted in 1988 as the presentation layer syntax for NOBTS, the North American teletext specification.

Meanwhile, European Citizens Postal and Telegraph (PTT) agencies have also become increasingly interested in videotex and have convened discussions at the European Conference of Postal and Telecommunications Administrations (CEPT) to coordinate developments that have diverged in national directions. Like the British and French standards, the Swedes proposed extending the British Prestel standard with a new set of smoother mosaic graphics; while the specification for the proposed German Bildschirmtext (BTX) system developed under contract from IBM Germany for the Deutsche Bundespost was becoming increasingly Baroque. Originally designed to follow the British Prestel system, it included elements from all other European standards and more. This became the basis for setting CEPT Recommendation T / CD 06-01, [7] [8] also proposed in May 1981. However, due to national pressure, CEPT did not achieve a single standard and instead recognized four "profiles": CEPT1, corresponding to the German BTX ; CEPT 2, French Minitel; CEPT 3, British Prestel; and CEPT 4, Swedish Prestel Plus. National Videotex Services were invited to monitor one of the existing four basic profiles; or, if extended, to do so in a manner compatible with the "harmonized extended" specification. There was talk of upgrading Prestel to the full CEPT standard "in a few years". But if it never happened. The German BTX eventually founded CEPT1; the French Minitel continued with CEPT2, which was ready for deployment; and the British remained with CEPT3, now too established to compromise compatibility. Other European countries have adopted a mix of different profiles.

In later years, CEPT set a number of standards for basic service extension levels: for photographic images (based on JPEG; T / TE 06-01, later revisions), for alpha-geometric graphics, similar to NAPLPS / Telidon (T / TE 06-02) , [10] for transferring larger data files and software (T / TE 06-03), [11] for active terminal options and scripting (T / TE 06-04), [12] and for determining terminal capabilities (T / TE 06-05). [13] But interest in them was limited.

The videotex standard consists of four distinct sub-sets. the first is called GO graph base
game according to the International Alphabet No. 5. Besides letters and numbers, it can
encode the most common special characters: +, - etc ... It has 94 codes, in addition to
space, representing a displayable character. GO this game is identical to ASCII game. Of
course it is enough for most computer applications. however, it contains no accented
letter, which is a major handicap for viewing text written in French.
Also, to encode accented letters or affected (diacritics, we define an auxiliary set of 94
characters called G2 For example, to encode a highlighted, it will use the following
sequence.:

Code change code GO-G2, called SS2.
code emphasis in G2.
code letter GO.

As in typewriters, a character of G2 does not advance position. Whenever you want to
use a character of G2, it will first use the character change code G0 to G2: indeed, one
can not remain in G2 and it always comes back to G0.

64 semi-graphic characters are defined in the G1 set. A special character called S0 to
switch graphic game GO semi-graphic game G1. All who follow this S0 character
characters are considered semi-graphs. to return to the original position, it will take
another specific character SI noted.

These codes S0, SI, SS2 are common to GO, G1 and G2: they are coded in the same
way in all three sub-assembly and have the same meaning. They form the sub-set C0.
The attributes are stored in a particular gate C1. they occupy columns 4 and 5 of the
International Alphabet No. 5. To call an attribute, it will encode the ESC character that
belongs to C0. As mentioned, the attribute applies to all who follow viewable characters.

The configurations of bit 7 thus belong to one of five different sub-sets, it will be given
the context C0, C1, G0, G1, G2.

### The parity bit

To guard against transmission errors, we add a parity bit to significant 7 bits. The value
of this bit is obtained by the addition of 7 data bits. the parity bit will be one if there is
an odd number of 1s in the seven bits and 0 if it is even number of '1. At the reception,
the 7-bit received data are added again.

The sum thus obtained is compared with the parity bit received. If these two values are
different, it means that there has been a transmission error. Note that if 2 bits are in error
simultaneously, the parity check will not detect this error. Indeed, two configurations for
him such as 0101010 and 0100000 are identical. Fortunately, this case of two errors in a
bitstream is quite rare.

The 128 characters can be encoded with 7 bits are typically represented in 16 x 8
matrices. The row is defined by the four least significant bits and by the column 3 bits.

b1, b2, b3, b4: low weight.
b5, b6, b7: Strong weight

Suppose a character is encoded 0,100,011. 010 which is the binary value of two
represents the column to which belongs the character. 0011 binary value defines three
row (note the order MSB, LSB). 0100011 This character

### JN Summary

G0, G1 and G3 each represent a bank of 128 characters.
C0 Represents the control codes 00-1f
C1 Represents the viewdata controls in columns 4 and 5 of the chacter table.

A shift to G1 is temporary and allows an accent to be selected. This does not output a character, just a selection before returning to G0.
A shift to G2 stays with G2

