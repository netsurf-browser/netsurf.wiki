[[!meta title="NetSurf 3.6"]]
[[!meta author="Chris"]]
[[!meta date="2016-10-25T17:21:43Z"]]


[[!toc]] This page lists the main goals for NetSurf 3.6.

# Released 

## Important


## Core

-   <s>it's probably worth checking if the root certificates need an
    update</s>
-   <s>check library is noisy if missing</s>
-   need to fix build without libutf8proc
-   <s>fix build without libcurl (for local only and non standard http
    fetchers)</s>

## Docs

-   need to go on a docs rampage as everything is a bit out of date or
    missing references

## Frontends

### GTK

-   <s>SSL cert window is broken again</s>

### RISC OS

-   <s>SSL cert window broken</s>

### Amiga

-   should we be doing something with os3 release yet?
    -   maybe enable CI builds now JS is working?
-   <s>I might have an issue with NetSurf freezing which I need to
    confirm/fix before release (bug 2478)</s>

### haiku

-   need to sort out binary stripping.
    -   (building with NETSURF\_STRIP\_BINARY=YES seems to work, what's
        wrong??)

### windows

-   mostly work again so possible preview release candidate

### cocoa

-   completely non functional - crashes badly

### framebuffer

-   Linux framebuffer surface input still broken

### atari

-   no feedback on if either version build properly on CI

