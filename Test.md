WebXR https://mixedreality.mozilla.org/hello-webxr/

WebAR https://webxr-ios.webxrexperiments.com/splash.html

Gorilla https://theellenfund.org/getvr

Dragon-Hub:  hub.link/F96AbPc   https://hubs.mozilla.com/F96AbPc/karlos-space/

---------------

[BabylonJS](https://doc.babylonjs.com/) V 4.1

* Test-Matrix: Playground/HTML WebVR/XR/Automatik+useXR/polyfill/6Axen Mac/iOS/Quest Teleport

[polyfill](http://ac1000.de/sfsfs/polyfill.html) 
[bad](https://www.babylonjs-playground.com/#CHF3KW#40)

[maze](http://ac1000.de/sfsfs/maze.html) 


----------
Tests für WebVR/WebXR, wo geht was:
* WebVR:
[play](https://www.babylonjs-playground.com/#3BNJN2#15)[.](https://www.babylonjs-playground.com/#12CRTH#1)[.](https://playground.babylonjs.com/#TAFSN0#230) /
[https](https://osmgo.org/xr/webvr.html) /
[useXR](https://osmgo.org/xr/webvr.html?useXR)
* WebXR:
[play](https://www.babylonjs-playground.com/#3BNJN2#16)[..](https://babylonjs-playground.com/#F41V6N) /
[https](https://osmgo.org/xr/webxr.html)



----------
Tests **mit HTML** (OSMgo.org wegen httpS!), wo geht was:
* Oculus Quest Browser: VR geht, **XR** geht, ...todo
* Oculus Quest Morzilla: VR geht, bei XR kommt beim "Klick" auf das Brillensymbol darin ein "ERROR" todo
* Oculus GO: todo, hab keine, wer mag?
* MacOS Morzilla: VR und useXR gehen in den Cardboard-Mode. _Kein XR_, da kommt schon kein Brillensymbol.
* MacOS Morzilla **mit XR-Emulator**: XR geht in den Emulations-Mode: voll rechteckige Stereoansicht. (Add-on an/aus: Tab neu laden!)
* iPhone/iPad Morzilla-[WebXR Viewer 2.0 (280)](https://apps.apple.com/us/app/webxr-viewer/id1295998056): Da sollte XR gehen, tuts aber nicht??? :-(  KEIN Brillensymbol! Aber VR geht in Cardbord-Mode
* iPhone/iPad Safari: Wie MacOS Morzilla.  Es wird einmal pro URL gefragt, ob die Webseite die Sensoren nutzen darf. WebGL2 nicht aktivieren! Richtung ist -90 Grad falsch!


----------
Tests **mit Playgrounds**, wo geht was :

[WebVR](https://www.babylonjs-playground.com/#3BNJN2#15)[.](https://www.babylonjs-playground.com/#12CRTH#1)[.](https://playground.babylonjs.com/#TAFSN0#230) /
[WebXR](https://www.babylonjs-playground.com/#3BNJN2#16)[.](https://babylonjs-playground.com/#F41V6N) /
[useXR]( https://babylonjs-playground.com/#3BNJN2#13)[.](https://babylonjs-playground.com/#TAFSN0#323) / 
polyfill???
* Oculus Quest Browser: VR geht, **XR** geht, auch per useXR.
* Oculus Quest Morzilla: Wie iPhone und MacOS(ohne Emulation): _kein XR_.
* Oculus GO: todo, hab keine, wer mag?
* MacOS Morzilla: VR und useXR gehen in den Cardboard-Mode. _Kein XR_, da kommt schon kein Brillensymbol.
* MacOS Morzilla **mit XR-Emulator**: XR und useXR gehen in den Emulations-Mode: voll rechteckige Stereoansicht. (Add-on an/aus: Tab neu laden!)
* iPhone/iPad Morzilla-[WebXR Viewer](https://apps.apple.com/us/app/webxr-viewer/id1295998056): Da sollte XR gehen, tuts aber nicht??? :-(  nur Cardboard-Mode
* iPhone/iPad Safari: Wie MacOS Morzilla.  Es wird gefragt, ob die Webseite die Sensoren nutzen darf. WebGL2 nicht aktivieren! Richtung ist -90 Grad falsch! Aber nicht bei "Karl"???   Es geht die Raumrichtungs-Orientierung sporadisch nicht, nur wann und warum???

Kommentare:
* Es sollte kein Unterschied zwischen https und Babylon Playground sein (Oculus-Firefox?!)
* Die Webseiten zeigen erst im virtuellen Browserfenster die 3D-Welt. Meist ist da ein Brillen-Symbol zum Wechsel in den VR/AR-Mode.
* Verwendet eine Webseite zum ersten mal WebXR wird (einmalig) gefragt, ob sie das darf.
* Der WebVR-Test zeigt den Würfel grün an, wenn XR aktiv ist.
* Wenn kein VR sondern nur XR da ist, wird bei createDefaultVRExperience das useXR automatisch gesetzt.

-----------

Historische Katastrophen:

Mit [Playground]( https://babylonjs-playground.com/#3BNJN2#13) war es soweit ok. Auf ac1000.de wollten dann die iOS-Gyros nicht und bei der Quest war auch nur der Cardboard Mode. WebXR wollte auf der Quest nicht, fest auf VR änderte nichts. relative Babylon.js files 4.0 oder 4.1 auch nicht. LÖSUNG: Das geht nur mit https wie Save! Für XR und VR, auch wegen der Zugriffe auf Device-Orientation daten.