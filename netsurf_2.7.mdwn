[[!meta title="NetSurf 2.7"]]
[[!meta author="Tlsa"]]
[[!meta date="2011-03-13T09:59:48Z"]]


[[!toc]] This is a list of things
that still need to be fixed before NetSurf 2.7 can be released.

Code
----

### Potential crashers

-   ?

### Memory usage

-   ?

### Other

-   Install targets have bitrotted
-   Debian/Ubuntu packages

### WONTFIX in 2.7

-   GTK: URL bar and search bar border messed up with Ubuntu 10.04 theme
    -- Rounded corners are clipped. Probably the lib sexey thing is
    broken.
-   framebuffer: leaks font stuff (Well, leaks in that it doesn't free
    them on exit)
-   RISC OS: SSL / https breakage has been reported. (on Beagleboard
    only)
-   core: cURL handles are huge, can we reduce our defaults or are we at
    the minimum limit of acceptability?
-   core: Frames

Admin
-----

### Timeline

-   Sat/Sun 12th/13th March developer weekend
-   Sunday 27th March SVN branch made
-   Sunday 10th April CD iso ready
-   Saturday 16th April Wakefield

### Target frontends for release

-   RISC OS
-   GTK
-   Amiga OS 4.0
-   Cocoa
-   Windows - Currently set for tech. preview only

### Misc

-   [Changelog](http://www.netsurf-browser.org/temp/ChangeLog)
-   Testing
-   [Preparing release
    branch](http://source.netsurf-browser.org/branches/release/netsurf/2/ReleaseAdmin)

Website
-------

-   For each front end, screenshots (1024x768 window size prefered) of
    the following:
    1.  <http://www.netsurf-browser.org/>
    2.  <http://en.wikipedia.org/wiki/Main_Page>
    3.  <http://www.bbc.co.uk/>

