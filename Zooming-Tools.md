# Einleitung
" Zoom und Pan" um große Bilder (wie wir jetzt mit Maps umgehen):
wenn wir unsere Perspektive nur ein wenig ändern, stellen Sie fest, dass eine Karte/Map ein Sonderfall eines riesigen Bildes ist, Sie haben eine Darstellung der Erde ein 3D-Objekt, das in eine 2D-Oberfläche projiziert wird.
es ist sehr lage, dass man nicht das Ganze auf einmal betrachten kann, aber auch nicht den Detaillierungsgrad bekommen kann, an den man denken will, wenn man das Ganze betrachtet. 
So müssen Sie in der Lage sein, zu zoomen und um ihn herum zu schwenken, so dass Sie verstehen können, wo Sie sich auf der Sache befinden, und dass Sie die Teile betrachten können, die Sie jederzeit betrachten möchten, ohne den Überblick behalten oder in Ihrem Kopf behalten zu müssen, wie die ganze Sache ist.
Das ist der Sinn von Google Maps, aber Sie können dies auch mit jedem Bild tun, das Sie wollen, mit bestimmten Tools, hier werde ich über einige dieser Zooming-Tools sprechen, die in Websites und mobilen Apps verwendet werden können.


# Vorgeschlagene Technologien:

## Open Sea Dragon : 
![openseadragon-logo](https://user-images.githubusercontent.com/15965492/65390377-50933600-dd5e-11e9-9077-d156b3bc6602.png)


Ein Open-Source, webbasierter Viewer für hochauflösende, zoombare Bilder, implementiert in reinem JavaScript, für Desktop und Mobile. Das bedeutet, dass Openseadragon der Teil des Dienstes ist, der es Ihnen ermöglicht, sich coole Zoom-Bilder anzusehen.

### Supported Tile Sources:
OpenSeadragon unterstützt mehrere Image-Serving-Protokolle wie : 
* [Legacy Image Pyramids](http://openseadragon.github.io/examples/tilesource-legacy/)
* [IIIF (International Image Interoperability Framework)](http://openseadragon.github.io/examples/tilesource-iiif/)
* [DZI (Deep Zoom Images)](http://openseadragon.github.io/examples/tilesource-dzi/)
* [OSM (Open Street Maps)](http://openseadragon.github.io/examples/tilesource-osm/)
* [TMS (Tiled Map Service)](http://openseadragon.github.io/examples/tilesource-tms/)
* [Zoomify](http://openseadragon.github.io/examples/tilesource-zoomify/)
* [Custom Tile Sources](http://openseadragon.github.io/examples/tilesource-custom/)
* [Simple Image](http://openseadragon.github.io/examples/tilesource-image/) (In diesem Fall sollten Sie eine Pyramide bauen.)
### Features:
OpenSeadragon bietet viele optionale Oberflächenelemente, die einfach über einfache Konfigurationseinstellungen aktiviert werden können. Darüber hinaus möchte OpenSeadragon es Ihnen ermöglichen, seine Steuerelemente an vollständig benutzerdefinierte Schnittstellen zu binden. wie z.B:
* [Zoom and Pan](http://openseadragon.github.io/examples/ui-zoom-and-pan/)
* [Overlays](http://openseadragon.github.io/examples/ui-overlays/)
* [Viewport Navigator](http://openseadragon.github.io/examples/ui-viewport-navigator/)
* [Rotation](http://openseadragon.github.io/examples/ui-rotation/)
* [Toolbar](http://openseadragon.github.io/examples/ui-toolbar/)
* [Binding Custom Buttons](http://openseadragon.github.io/examples/ui-binding-custom-buttons/)
* [Keyboard Navigation](http://openseadragon.github.io/examples/ui-keyboard-navigation/)

Es kommt sehr häufig vor, dass Gruppen verwandter Bilder so dargestellt werden müssen, dass der Benutzer leicht durch sie navigieren kann. OpenSeadragon bietet hierfür einfache Optionen sowie vollständige Unterstützung für mehrere Bilder mit vollständiger Kontrolle

* [Sequence Mode](http://openseadragon.github.io/examples/tilesource-sequence/)
* [Image Reference Strip](http://openseadragon.github.io/examples/ui-reference-strip/)
* [Collection Mode](http://openseadragon.github.io/examples/tilesource-collection/)
* [Full Multi-Image](http://openseadragon.github.io/examples/multi-image/)

Link : http://openseadragon.github.io/



## Deep Zoom Composer
Deep Zoom ist eine Open-Source-Technologie, die von Microsoft bereitgestellt wird und Teil von Silverlight ist, mit der Benutzer ein großes Bild mit hoher Auflösung oder eine große Sammlung von Bildern schwenken und vergrößern können.
Deep Zoom Composer Nehmen Sie Ihr Bild und geben Sie Ihnen die Bildpyramide.
Es reduziert die für das erstmalige Laden erforderliche Zeit, indem nur der angezeigte Bereich und / oder nur die Auflösung heruntergeladen werden, in der er angezeigt wird. Nachfolgende Regionen werden heruntergeladen, während der Benutzer darauf schwenkt (oder hinein zoomt).
> Um die Bilder zu sehen und zoomen und erkunden zu können, benötigen Sie OpenSeaDragon
1. Laden Sie das Bild in DZ hoch
<img width="506" alt="1" src="https://user-images.githubusercontent.com/15965492/65390765-fa27f680-dd61-11e9-82a8-639123421df4.PNG">

2. Exportieren Sie das Bild als gewünschten Ausgabetyp
<img width="369" alt="2" src="https://user-images.githubusercontent.com/15965492/65390767-fb592380-dd61-11e9-98e9-650e55152452.PNG">

3. Das Bild wird in verschiedene Dateien aufgeteilt, um mehrere kleinere Bilder zu erstellen
<img width="488" alt="3" src="https://user-images.githubusercontent.com/15965492/65390800-0744e580-dd62-11e9-8f7b-f560b67213e0.PNG">


<img width="953" alt="4" src="https://user-images.githubusercontent.com/15965492/65390897-fba5ee80-dd62-11e9-8b11-3e0541ddae8c.PNG">

----

* Hier ist ein Beispiel : https://habibmokni.github.io/MMI-Challenge/menu/1.html
* Download Link : https://www.microsoft.com/en-us/download/details.aspx?id=24819de

## Vue Croppa
Croppa ist ein einfacher und benutzerfreundlicher Bildbeschneider, der auch Zoom-Funktionen bietet. 
### Zooming-Features :
* Zooming control
* Drag & Drop Pictures
* Speed
* Maximum-Minimum zoom
* No Limit zooming

* Hier ist ein Beispiel : http://127.0.0.1:5500/menu/3.html
* Git-Repo-Link : https://github.com/zhanziyang/vue-croppa


## Openlayers
![OpenLayers-370x206](https://user-images.githubusercontent.com/15965492/65391382-cd2b1200-dd68-11e9-8c16-d7daf1526c59.png)

OpenLayers erleichtert das Einfügen einer dynamischen Karte in jede Webseite. Es kann Kartenkacheln, Vektordaten und Markierungen anzeigen, die aus einer beliebigen Quelle geladen wurden. OpenLayers wurde entwickelt, um die Nutzung von Geoinformationen aller Art zu fördern. Es ist völlig kostenlos, Open Source JavaScript.
OpenLayer können nicht nur für Karten/Maps, sondern auch für statik Bilder verwendet werden.

### Features: 
* Tiled Layers :
* Vector Layers: 
* Cutting Edge, Fast & Mobile Ready: 
* Easy to Customize and Extend:

* Hier ist ein Beispiel : https://openlayers.org/en/latest/examples/static-image.html

## easyzoom
![easyzoom-logo](https://user-images.githubusercontent.com/15965492/65391403-18452500-dd69-11e9-82f2-837f958ce132.png)

EasyZoom ist ein öffentlicher Dienst für Leute, die hochauflösende Bilder hosten und teilen möchten.
Es unterstützt sowohl gelegentliche Dateiformate (jpg, tif, png, pdf, psd) als auch spezifische Mikroskopformate (svs, ndpi, scn, ...).
Benutzer können problemlos große Dateien wie z. B. 2 GB mit einer Auflösung von 200.000 x 200.000 hochladen und diese dann in einem Browser anzeigen. Außerdem gibt es viele zusätzliche Funktionen wie das Hinzufügen von Anmerkungen, Kommentieren und Einbetten in externe Websites. Wir glauben, dass dieses Produkt vielen Fachleuten helfen kann, ihre riesigen Bilder im Internet zu teilen und mit anderen Menschen in ihren Interessengebieten zusammenzuarbeiten, sei es als Objektträger, Astronomiebilder oder einfach nur als großes Fotopanorama.

### Features : 
* Zooming: Hochauflösende Bilder herunterladen und einfach im Browser betrachten. EasyZoom unterstützt viele verschiedene Formate: JPG, NDPI, SCN, SVS, VMS, VMU, MRXS... 
Auch Designer können ihre Projekte in den folgenden Formaten herunterladen: PSD, PDF, PNG, PNG, TIFF. 
* Annotations: Gigapixel-Bilder Kommentieren, um ihnen eine neue Perspektive hinzuzufügen. es ist möglich Text, Bilder, Links oder Videos in Anmerkungen einzufügen.
* Advanced sharing: Mit dem iFrame EasyZoom ist es möglich, Bilder auf jeder Website zu teilen und einzufügen. 
* Catalog : Catalogen erstellen nach Kategorien wie Kunst, Astronomie, Fotografie, Medizin, Mikroskopie, Grafikdesign...
* Watermarking : Schutz des Originalinhalts durch Anbringen eines Wasserzeichens auf allen Ebenen Ihrer Bilder.

<img width="490" alt="11" src="https://user-images.githubusercontent.com/15965492/65391330-424a1780-dd68-11e9-92b3-a0d8a42d64a4.PNG">

> Easyzoom hat mehrere ausgezeichnete Funktionen, aber leider ist es nicht kostenfrei.

<img width="503" alt="12" src="https://user-images.githubusercontent.com/15965492/65391331-424a1780-dd68-11e9-953e-fe462f870ac4.PNG">

* Link : https://easyzoom.com/