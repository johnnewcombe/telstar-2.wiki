# Version Differences

Version 2 of the Telstar Videotex Service components. Ignore everything you have learn't !!!

## Contents

* [Introduction](home)
* [Installing Telstar](Installing Telstar)
* [Configuration Options](Configuration Options)
* [Example Content](Example Content)
* [Frames](Frames)
* [Frame Schema](Frame Schema)
* [Telstar Markup](Markup)
* [Implementing Response Frames](Implementing Response Frames)
* [Minitel Support](Minitel)
* [Frame Routing](Routing)
* [Telesoftware](Telesoftware)
* [Telstar Viewdata Client](Telstar Viewdata Client)
* [The Telstar API](The Telstar API)
* [Managing Telstar with Portainer](Managing Telstar with Portainer)
* [Orchestrating Telstar with Docker Compose](Orchestrating Telstar with Docker Compose)
* [Orchestrating Telstar with Kubernetes](Orchestrating Telstar with Kubernetes)
* [Differences Between Version 1.x and 2.x](Version Differences)

## Main Differences Between v2.0 and Previous Versions.

## Settings

* Settings should be set using environment variables (see [Configuration Options](Configuration Options.md)). Environment Variables can be specified in the docker-compose.yml file if appropriate (see [Orchestrating Telstar with Docker Compose](Orchestrating Telstar with Docker Compose.md)).

## Plugins

Plugins have been completely re-written and are much simpler to use (see [Implementing Response Frames](Implementing Response Frames.md)).

## Content Field

The content field no longer supports a collection of strings. The collection will need to be concatenated and delimited with CR/LF.

There are now four different data formats as defined by Telstar:

* RawV (or Raw) - this is 7bit (00-7F) videotex format with control chars between 00-1F and escaped codes for alpha and graphi attributes. Ideally rows with should have any trailing spaces removed and replaced with with a CR/LF combination. This will be rendered as is.
* RawT = this is a 24 x 40 block of 7 bits chars (960 chars) in Teletext format (range 00-7F). This format is used internally when manipulating page data. It will be converted to RawV before being rendered.
* Markup - This is Telstar markup and is converted to Raw8 before being rendered.
* EditTf - This is the edit.tf editor's url format. This is converted to Raw8 before being rendered.

The following placeholder tags are available, if any of these tags appear in the content or header field they will automatically be replaced as follows:

* [SERVER] e.g. CURRER
* [GREETING] e.g. GOOD EVENING, GOOD MORNING etc.
* [DATE] e.g. TUE 17 JULY 1979
* [TIME] e.g 12:10

Both Title and Content Fields can be used to populate content, this allows two different data formats to be used, for example, 'raw' could be used for the title and 'edit.tf' could be used for the content. The only difference is that when using the 'edit.tf' format in a title, only the top four rows are taken from the Edit.tf page.

## Markup

Content _Markup_ has been extended as follows.

    [R] ALPHA_RED
    [G] ALPHA_GREEN
    [Y] ALPHA_YELLOW
    [B] ALPHA_BLUE
    [M] ALPHA_MAGENTA
    [C] ALPHA_CYAN
    [W] ALPHA_WHITE
    [F] FLASH
    [S] STEADY
    [N] NORMAL_HEIGHT
    [D] DOUBLE_HEIGHT
    [-] BLACK_BACKGROUND
    [n] NEW_BACKGROUND
    [r] MOSAIC_RED
    [g] MOSAIC_GREEN
    [y] MOSAIC_YELLOW
    [b] MOSAIC_BLUE
    [m] MOSAIC_MAGENTA
    [c] MOSAIC_CYAN
    [w] MOSAIC_WHITE
    [h.] SEPARATOR_GRAPHIC_DOTS_HIGH
    [m.] SEPARATOR_GRAPHIC_DOTS_MID
    [l.] SEPARATOR_GRAPHIC_DOTS_LOW
    [h-] SEPARATOR_GRAPHIC_SOLID_HIGH
    [m-] SEPARATOR_GRAPHIC_SOLID_MID
    [l-] SEPARATOR_GRAPHIC_SOLID_LOW

Alpha-graphics can now be defined in markup using a special markup syntax using double square brackets e.g.

    [b[Welcome to Telstar]]

The character between the first and second bracket, i.e. the 'b' in the above exampple represents the colour to be used. Note that Alpha-graphics take up four row, therefore, sat least 4 linefeeds will be required to position the cursor to the next row.

e.g.

    [b[Welcome to Telstar]]\n\n\n\r\n
