Locale-specific variants
of ctype.h functions.

Prefix
------

`ls_`

Depends on
----------

None.

Description
-----------

This module supplies versions of the character classification functions
in <ctype.h> that respect the current locale.

NetSurf has a setlocale(LC\_ALL, "C") call in initialization for
consistent and predictable behaviour. These functions however use the
environment's locale.

Files
-----

utils/locale.h
:   Interface
utils/locale.c
:   Implementation

[[!inline raw=yes pages="Module:Index"]]

