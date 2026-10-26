Code quality/Organisation
-------------------------

-   We should probably test with -DG\_DISABLE\_SINGLE\_INCLUDES
    -DGTK\_DISABLE\_SINGLE\_INCLUDES to check for GTK 3.0 compatibility
-   Also worth checking with -DPANGO\_DISABLE\_DEPRECATED
    -DG\_DISABLE\_DEPRECATED -DGDK\_PIXBUF\_DISABLE\_DEPRECATED
    -DGDK\_DISABLE\_DEPRECATED -DGTK\_DISABLE\_DEPRECATED
    -DGDK\_MULTIHEAD\_SAFE -DGTK\_MULTIHEAD\_SAFE

