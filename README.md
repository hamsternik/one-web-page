# One Web Page

A copy of the "Little Arc" in a standalone browser.

The idea is to build up an Arc's "Little Arc" feature competitor as a
standalone browser. There are many options of what is the browser
engine should be for this "Little Browser" companion. The goal is to
have as much flexibility and features the browser will provide as
possible. For that reason I am choosing between Chromium / Blink
(https://www.chromium.org/blink/) AND the WebKit
(https://webkit.org/).

For the Proof-of-Concept first iteration it is nice to follow the
easiest way, so built-in WebKit SDK (as part of Apple Platforms SDKs)
is the good start. 

To test out the Blink as alternative there is an option to start off
from Chromium Embedded Framework (https://github.com/chromiumembedded)
which should be far easier alternative to build and embed an entire
Chroium/Blink web engine.

Despite CEF is the compilation of the Chromium provides stable API
that Goole refused to provide with their layer (sourced
https://stackoverflow.com/questions/58382556/whats-the-difference-between-the-chromium-embedded-framework-cef-3-and-chromiu), 
CEF does not work "fine" with Chrome Extensions which is the vast
majority of community who using Chrome because of their wide range of
extensions:

- https://www.magpcss.org/ceforum/viewtopic.php?f=6&t=20003
- https://github.com/chromiumembedded/cef/issues/3685

For the reference of another new-ear browsers that was built upon
WebKit check out Nook browser (https://github.com/nook-browser/Nook).
