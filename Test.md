Matrix: Playground/HTML WebVR/XR/Automatik+useXR/polyfill Mac/iOS/Quest Teleport

----------
Babylon V 4.1 ohne Playground


[polyfill](http://ac1000.de/sfsfs/polyfill.html) 
[bad](https://www.babylonjs-playground.com/#CHF3KW#40)

[maze](http://ac1000.de/sfsfs/maze.html) 
[XRonly](https://www.babylonjs-playground.com/#F41V6N)


----------
Tests **mit HTML**, wo geht was:
[WebVR](http://ac1000.de/sfsfs/webvr_b41.html) /
* MacOS Morzilla (mit XR-Emulator*): alles wie beim Playground

----------
Tests **mit Playgrounds**, wo geht was:

[WebVR](https://www.babylonjs-playground.com/#3BNJN2#15)[.](https://www.babylonjs-playground.com/#12CRTH#1)[.](https://playground.babylonjs.com/#TAFSN0#230) /
[WebXR](https://www.babylonjs-playground.com/#3BNJN2#16)[.](https://babylonjs-playground.com/#F41V6N) /
[Auto]( https://babylonjs-playground.com/#3BNJN2#13)[.](https://babylonjs-playground.com/#TAFSN0#323)
 mit [BabylonJS](https://doc.babylonjs.com/) todo: 3/6 Achsen?
* Oculus Quest Browser: VR geht, **XR** geht, auch per Auto.
* Oculus Quest Morzilla: Wie iPhone und MacOS (ohne Emulation): _kein XR_.
* Oculus GO: todo
* MacOS Morzilla: VR und Auto gehen in den Cardboard-Mode. _Kein XR_, da kommt schon kein Brillensymbol.
* MacOS Morzilla **mit XR-Emulator**: XR und Auto gehen in den Emulations-Mode: voll rechteckige Stereoansicht. (Add-on an/aus: Tab neu laden!)
* iPhone/iPad Morzilla-[WebXR Viewer](https://apps.apple.com/us/app/webxr-viewer/id1295998056): Da sollte XR gehen, tuts aber nicht??? :-(  nur Cardboard-Mode
* iPhone/iPad Safari: Wie MacOS Morzilla.  Es wird gefragt, ob die Webseite die Sensoren nutzen darf. WebGL2 nicht aktivieren! Richtung ist -90 Grad falsch! Aber nicht bei "Karl"???   Es geht die Raumrichtungs-Orientierung sporadisch nicht, nur wann und warum???

Kommentare:
* Die Webseite zeigt erst im virtuellen Browserfenster die 3D-Welt. Meist ist da ein Brillen-Symbol zum Wechsel in den VR/AR-Mode.
* Verwendet eine Webseite zum ersten mal WebXR wird gefragt, ob sie das darf (immer?)
* Der Auto-Test zeigt grün an, wenn XR aktiv ist.

-----------

Historische Katastrophen:

Mit [Playground]( https://babylonjs-playground.com/#3BNJN2#13) war es soweit ok. Auf ac1000.de wollten dann die iOS-Gyros nicht und bei der Quest war auch nur der Cardboard Mode. WebXR wollte auf der Quest nicht, fest auf VR änderte nichts. relative Babylon.js files 4.0 oder 4.1 auch nicht.