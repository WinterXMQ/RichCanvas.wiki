# Overview

## Table of contents
* [Panning](#panning)
* [Zooming](#zooming)
* [Scrolling](#scrolling)
* [Selecting items](#selecting)
* [Snapping to grid](#snapping)
* [Commands](#commands)

## Panning

Panning is done by holding the Space key and left click. The panning key which by default is 'Space' can be changed by setting the ```PanningKey``` dependency property to another Key.
> Note: It can be programmatically changed by setting the ```Offset``` dependency property.

While panning, the ```IsPanning``` dependency property will be set to ```true``` and the ```Viewport``` and ```AppliedTransform``` dependency properties will be updated.

Automatic panning is also enabled by default and can be disabled by setting the ```DisableAutoPanning``` dependency property to ```true```. The behavior is to pan the viewport when selecting or dragging a selection or drawing an element near the edges of the viewport. 

The auto panning speed can be changed using the ```AutoPanSpeed``` dependency property.

Default values: 
* ```Offset```: [0, 0]
* ```DisableAutoPanning```: false
* ```AutoPanSpeed```: 10 pixels per tick
* ```AutoPanningTickRate```: 1 millisecond

## Zooming

Zooming is done by pressing ```CTRL +``` to zoom in or ```CTRL -``` to zoom out and can be disabled by setting the ```DisableZoom``` dependency property to ```true```. 
> Note: It can be programmatically changed by setting the ```Scale``` dependency property to a value between ```MinScale``` and ```MaxScale```.