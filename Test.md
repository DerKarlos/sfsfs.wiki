Test: https://www.babylonjs-playground.com/#3BNJN2

Automatik: Geht in Quest mit Firefox und "Chrome". Mac Firefox: Cardboard oder WebXR simulations-Plugin. iPhone: Carboard-Mode (WebGPU geht, WebGL 2.0 nicht!)


WebXR
https://doc.babylonjs.com/playground/?code=WebXRDefaultExperience

https://www.babylonjs-playground.com/#Z570N8#17

WebVR
https://playground.babylonjs.com/#TAFSN0#230

----------
Tests, was wo geht:
[WebVR](https://playground.babylonjs.com/#TAFSN0#230) /
[WebXR](https://www.babylonjs-playground.com/#F41V6N) /
[Auto](https://www.babylonjs-playground.com/#TAFSN0#323) /
[Karl](https://www.babylonjs-playground.com/#3BNJN2#6)
 mit [BabylonJS](https://doc.babylonjs.com/)
* Broswer: VR/XR/A 3/6 Achsen?
* Oculus Quest Browser: Es geht alles, nur ob Auto in XR ist, ist noch zu prüfen.
* Oculus Quest Morzilla: Wie iPhone und MacOS ohne Emulation: kein XR.
* Oculus GO: todo
* MacOS Morzilla: VR/Auto gehen in Cardboard-Mode, bei XR kein Brillensymbol für VR-Mode. 
* MacOS Morzilla mit XR-Emulator: XR/Auto gehen in Emulations-Mode (voll rechteckig Stereo)
* iPhone Safari: Wie MacOS Morzilla. Es wird gefragt, ob die Webseite die Sensoren nutzen darf. Richtung ist -90 Grad falsch! Aber nicht bei "Karl"
* iPad Safari: wie iPhone, aber zeigt im Babylon Playground keine 3D-Szene!

Kommentare:
* Die Webseite zeigt erst im Browserfenster die 3D-Welt. Meist ist da ein Brillen-Symbol zum Wechsel in den VR/AR-Mode
* Verwendet eine Webseite zum ersten mal WebXR wird gefragt, ob sie das darf (immer?)
* Der Karl-Test zeigt grün an, wenn XR aktiv ist.
