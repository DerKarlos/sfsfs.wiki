## Tests für WebVR/WebXR, wo geht was

* [BabylonJS](https://doc.babylonjs.com/): [Forum](https://forum.babylonjs.com/) [Doku:WebXR](https://doc.babylonjs.com/search/?bjsq=webxr) [playgr.seach](https://doc.babylonjs.com/playground/) / Browser [about:addons](about:addons) [chrome://flags](chrome://flags)



* [lh](https://192.168.1.9:8080/sfsfs/rsim.html)     [rsim](https://osmgo.org/sfsfs/rsim.html)
* [lh](https://192.168.1.9:8080/sfsfs/blocks.html) [Blocks](https://osmgo.org/sfsfs/blocks.html)
* [lh](https://192.168.1.9:8080/sfsfs/stars.html)   [Stars](https://osmgo.org/sfsfs/stars.html)
* [LH](https://192.168.1.9:8080/sfsfs/maze.html)     [MAZE](https://osmgo.org/sfsfs/maze.html)


Test-Matrix: Playground/HTML WebVR/XR/Automatik+useXR/polyfill/6Axen Mac/iOS/Quest Teleport

* im-hmd:  [lh](https://192.168.1.9:8080/sfsfs/test_im_hmd.html) / [https](https://osmgo.org/sfsfs/test_im_hmd.html) --
  Check:   [lh](https://192.168.1.9:8080/sfsfs/check.html) / [https](https://osmgo.org/sfsfs/check.html) 
* WebVR:
[lh](https://192.168.1.9:8080/sfsfs/webvr.html) / 
[https](https://osmgo.org/sfsfs/webvr.html) / 
[play](https://www.babylonjs-playground.com/#3BNJN2#15)[.](https://www.babylonjs-playground.com/#12CRTH#1)[.](https://playground.babylonjs.com/#TAFSN0#230) / 
[useXR](https://osmgo.org/sfsfs/webvr.html?useXR)
* WebXR:
[lh](https://192.168.1.9:8080/sfsfs/webxr.html) / 
[https](https://osmgo.org/sfsfs/webxr.html)
[play](https://www.babylonjs-playground.com/#3BNJN2#16)[..](https://babylonjs-playground.com/#F41V6N) /
* polyfill: 
[lh](https://192.168.1.9:8080/sfsfs/polyfill.html) 
[https](https://osmgo.org/sfsfs/polyfill.html) / 
[play](https://www.babylonjs-playground.com/#JA1ND3#260)
[.](https://www.babylonjs-playground.com/#3BNJN2#17) /
(https und lh reagieren ungleich falsch)


Geräte und Browser, die gehen sollten, als Virtuelle Welt oder als Cardboard-Mode:
* Oculus Quest Browser: ok sind VR und useXR, XR und Polyfill. Hier wird useXR von Babylon wohl ohnehin gesetzt, da es kein VR mehr gibt.
* Oculus Quest Morzilla: ok ist VR, bei useXR, XR, auch Polyfill kommt beim "Klick" auf das Brillensymbol darin ein "ERROR". Playground ist aber ok! TODO!
* Oculus GO: Habe ich nicht, wer mag testen? TODO!
* iPhone/iPad Firefox/Safari: ok sind VR und useRX, **kein XR auch mit Polyfill**. WebGL2 nicht aktivieren! Richtung ist -90 Grad falsch! Aber nicht bei "Karl"??? 
* MacOS Firefox/Safari: ok sind VR und useXR, es kommt der Cardboard-Mode. **Kein XR**, kein Brillensymbol. Polyfill geht ohne Bedienungsmöglickheit TODO!

* polyfill:
oculus Browser: ok.
oculus Firefox: [Error]
macOS Firefox/Safari is ok localhost=>no https but ok anyway.
iOS Firefox: Error 0 und keine Orientation.
iOS Safari: is ok, first there is a dialog "Put into Cardboard". First rotate to landscape to avoid raw pixel solution. It looks like right and left view are swapped.


Kommentare:
* Es sollte kein Unterschied zwischen https und Babylon Playground sein (Oculus-Firefox?!)
* Die Webseiten zeigen erst im virtuellen Browserfenster die 3D-Welt. Meist ist da ein Brillen-Symbol zum Wechsel in den VR/AR-Mode.
* Verwendet eine Webseite zum ersten mal WebXR wird (einmalig) gefragt, ob sie das darf.
* Der WebVR-Test zeigt den Würfel grün an, wenn XR aktiv ist.
* Wenn kein VR sondern nur XR da ist, wird bei createDefaultVRExperience das useXR automatisch gesetzt.
* MacOS Firefox mit XR-Emulator wird nicht mehr betrachtet, da der nicht wirklich geht.
* iPhone/iPad Morzilla-[WebXR Viewer 2.0 (280)](https://apps.apple.com/us/app/webxr-viewer/id1295998056) kann nur AR, kein VR/XR?

-----------

Historische Katastrophen:

Mit Playground war folgendes soweit ok. Per http auf ac1000.de wollten dann die iOS-Gyros/Device-Orientation nicht und bei der Quest war auch nur der Cardboard Mode. WebXR wollte auf der Quest nicht. LÖSUNG: Nur mit https wie "Save"! geht alles. Im Test-Code wird jetzt automatisch auf https gewechselt.

useXR bei Okulus Firefox gibt "Error" in der Brille. TODO

Heute war ein guter Tag (2002-06-11): Auf dem Mac läuft jetzt ein httpS-Server und mit dem Firefox WebXR-Emulator kann man Kopf und Hände simmulieren!

---------------

Links notiert:
* WebXR https://mixedreality.mozilla.org/hello-webxr/
* WebAR https://webxr-ios.webxrexperiments.com/splash.html
* Gorilla https://theellenfund.org/getvr
* Dragon-Hub:  hub.link/F96AbPc   https://hubs.mozilla.com/F96AbPc/karlos-space/
* TODO: weg? [bad tennis](https://www.babylonjs-playground.com/#CHF3KW#40)
* [How to localhost httpS](https://medium.com/@jonsamp/how-to-set-up-https-on-localhost-for-macos-b597bcf935ee)  (source ~/.bash_profile↵ cd Public↵ https-server)
* Varniche Cache deaktivieren: https://help.one.com/hc/de/articles/115005586269-Wie-kann-ich-den-Varnish-Cache-deaktivieren-
* Änderung in local-httpS kommen beim iPhone nicht durch !!! Browser-Daten löschen
* beautifuller ^altB


To debug, changes should get valide without cashe used:
* about:config  --  about:addons
* browser.cache.disk.enable = false
* browser.cache.memory.enable = false
* browser.cache.offline.enable = false



BEKANNTE PROBLEME:
In https://cdn.jsdelivr.net/npm/webxr-polyfill@latest/build/webxr-polyfill.js wird navigator.userAgent genutzt, was Chrome bald abschafft. Ein neues polyfill wird es kaum geben. Es sollte besser garnicht mehr genutzt werden.