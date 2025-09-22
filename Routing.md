# Frame Routing


## Navigation

Routing in Telstar is handled by a full duplex asynchronous process that allows for routing to occur whilst pages are being rendered. This means that is a user of the system can navigate quickly to a desired page by simply entering the page number one character after another. Each successive key press will start the rendering of a page but as each subsequent key is pressed, the rendering is cancelled and the following page is rendered and so on until the desired page is rendered.

For example simply pressing _2 2 2_ from the main index page (Page 0a) of the Telstar service will result in the Guardians UK News being displayed. For this to work correctly, all intermediary pages must be present. Creating routes through the system such as the one described above, should be the aim when designing a videotex system.

Users can jump directly to a known page by entering the page number using the format _*page#_, for example, entering _*92#_ into the current Telstar system will direct you to page _92_.

## Page Numbering

Pages are defined by a single integer number between _0_ and _999999999_. Each page can have upto 26 frames denoted by the suffix _a-z_. Therefore a frame denoted by for example _222b_ would be the second frame of page _222_.  The maximum page number length is 9 digits plus the frame suffix.

## Zero Page Routing

In cases where a page needs more than 26 frames such as a large Telesoftware program or where a large number of news articles extends beyond frame _z_, a process of _Zero Page Routing_ takes place. For example if a Guradian news article starting on frame _222z_ needed a continuation frame, the frame _2220a_ should be used. If articles continued to frame _2220z_ and needed further continuation frames, frame _22200a_ should be used and so on to the maximum page number length (see above).

## Default Page Routing

When frames are created an optional routing table can be assigned to the frame, (see [[Frames]]) this routing table defines what page is selected when a user enters a digit into their videotex client software.

If a routing table is not defined within the frame, the default routing will be used, for example, pressing _6_ whilst on page _222_ will try and navigate to page _2226_, if this page does not exist, this will return a _Page Not Found_ message, similarly pressing _7_ will try and navigate to _2227_ and so on. In most cases the default routing will work well, however, when that isn't the case, the table can be created or updated manually as required.

For example, the default routing table for page 222 would effectively be:

    [2220, 2221, 2222, 2223, 2224, 2225, 2226, 2227, 2228, 2229, 222]

Each entry represents a key press for example if the user presses a _0_ then element zero is used and the user is routed to page 2220, entering a _1_ would route the user to page 2221 etc. The last element, element 10, represents the routing when the *#* (Return Key) is entered.

In most cases the default routing will work quite well, however, when that isn't the case, the table can be created or updated manually as required. Note that when a # is entered, the priority is that a follow on frame will always be selected if one exists.

For example lets assume you have only 2 menu items, 1 and 2, and you want these to go to pages 1001 and 1002 instead of 2221 and 2222. The manually created routing table should look like this...

    [1001, 1002, 2222, 2223, 2224, 2225, 2226, 2227, 2228, 2229, 222]

If a use presses 3 the system will try and navigate to page 2223 which presumably will not exist (otherwise there would be a menu item for it) and return _Page Not Found_ which is the correct behaviour. In other words simply define the standard routing table with any changes that are required.

## Redirection

There exists a special frame type that will allow a frame to redirect to another frame, for example the following frame redirects from page _0a_ to _9a_.

    {
      "pid": {
        "page-no": 0,
        "frame-id": "a"
      },
      "redirect": {
        "page-no": 9,
        "frame-id": "a"
      },
      "visible": true
    }

See [Frames](Frames) for more information on frame redirects.

## Hash Guard Time

For a client to move to the next frame it should send a '#' character back to the server. Telstar invokes a Hash Guard time of 200ms to aid Packet Radio access to Telstar which means that any hash sent to Telstar to get the next frame must occur after 200ms of any previous character sent. This is only really an issue if a navigation sequence is entered automatically whilst throttling is disabled, i.e. when accessing Telstar using the Telnet protocol see [[Home]].

The basic rule is that if a hash is received by Telstar within 200ms of a previous character, and we are in immediate mode, then it should be ignored.

This has been added for TNC's accessing Telstar e.g. via BPQ32 packet radio nodes.

TNCs tend to operate in Line mode, and therefore for a TNC to send an immediate command e.g. to select an option on a Telstar menu, the user needs to follow the selection with a CR, unfortunately the CR is also sent to Telstar. From Telstar's point of view, the user appears to have selected an option and immediately pressed return (interpreted as a hash at this point in the software). This immediately routes the user away from the frame that was selected, as the route for the hash key (as configured for the selected frame) is invoked. To prevent this and to differentiate between a user deliberately navigating via the hash route, a guard time is implemented to remove any CR sent immediately (<200ms) following a previous character. If a user deliberately presses hash after selecting a menu option it will arrive after the guard time and will be processed as expected.