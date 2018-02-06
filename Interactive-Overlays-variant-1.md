This page describes the first variant of of interactive overlays for the Racket plot package.

The following methods were added to the `snip%` object returned by `plot-snip%`:

```racket
(send snip set-mouse-callback callback)
callback: (or/c #f (-> (is-a?/c 2d-plot-snip%) 
                       (is-a?/c mouse-event%)
                       (or/c #f number?) 
                       (or/c #f number?) 
                       any/c))

(send snip clear-overlays)

(send snip refresh-overlays)

(send snip add-mark-overlay
    x y
    #:radius (r 10)
    #:pen (pen #f)
    #:brush (brush #f)
    #:label (label #f)
    #:label-offset (offset 10)
    #:label-font (font #f)
    #:label-fg-color (fg-color #f)
    #:label-bg-color (bg-color #f))
    
(send snip add-vrule-overlay x #:pen (pen #f))

(send snip add-hrule-overlay y #:pen (pen #f))

(send snip add-xrule-overlay x y #:pen (pen #f))

(send snip add-vrange-overlay xmin xmax #:brush (brush #f))

(send snip add-hrange-overlay ymin ymax #:brush (brush #f))

(send snip add-rect-overlay xmin xmax ymin ymax #:brush (brush #f))

(send snip add-general-overlay x y draw-fn width height #:offset (offset 10))

draw-fn: (-> (is-a?/c dc%) number? number?)
```
    
`set-mouse-callback` arranges for CALLBACK to be invoked when the mouse hovers over the plot, or when #f is passed, disable the callback.  When a hover callback is active, the default "zoom on mouse drag" behavior of the plot snip
is disabled.

The callback is invoked with the snip, the mouse event and the X, Y coordinates where the mouse is.  The X, Y coordinates are in plot coordinate system, the domain over which data is being plotted.

The CALLBACK will also be invoked with X and Y being #f when the mouse is over the plot snip, but outside the actual plot area.

The snip% object passed to the callback will always be the one that generated the event and it should be used to add any overlays.  Plot snips can be copied (they certainly are when they are shown in DrRacket), and it is easy to receive hover events from a copy and adding overlays to the original.

----

`clear-overlays` will clear all overlays added to the snip.  The overlays are only cleared when this method is called, so a callback that adds overlays as the mouse moves should start by clearing the previous overlays.

----

`refresh-overlays` will refresh the plot area and draw the overlays.  Overlays are not drawn when they are added, so a callback that adds overlays should finish by refreshing the overlays.  Originally, each of the `add-*-overlay` function contained an internal refresh, but this resulted in the plot being refreshed too many times: once after each overlay was added.

----

`add-mark-overlay` will add a marker overlay at position X Y on the plot (X and Y are in plot coordinates).  The marker is a circle of RADIUS drawn with PEN and BRUSH, or if these parameters are #f a default pen and brush is used. If RADIUS is 0 or negative, the circle is not drawn, this can be used to draw the LABEL only.

LABEL, if not #f, is a string drawn next to the marker, it will be offset in X and Y axes by OFFSET pixels and will be drawn in one of the "top-right", "top-left", "bottom-right", "bottom-left" positions such that the label is always inside the plot.  For example, the label is drawn top-right of the marker by default, but if this would result in the label being drawn off screen on the right, it will be moved to "top-left" position.

FONT, FG-COLOR and BG-COLOR are the font, foreground, and background colors for the label.  If they are #f, default values are used.

----

`add-vrule-overlay` adds a vertical line at position X (in plot coordinates) using PEN.

----

`add-hrule-overlay` adds a horizontal line at position Y (in plot coordinates) using PEN.

----

`add-xrule-overlay` adds both a vertical and horizontal lines to the plot such that they intersect at X, Y (in plot coordinates).  The lines are drawn using PEN.  This method is equivalent to adding a vertical line at X and a horizontal line at Y, but it is more efficient.

----

`add-vrange-overlay` adds a rectangle overlay between XMIN and XMAX, in plot coordinates, for the entire height of the plot.

----

`add-hrange-overlay` adds a rectangle overlay between YMIN and YMAX, in plot coordinates, for the entire width of the plot.

----

`add-rect-overlay` adds a rectangle overlay between the points XMIN, YMIN, XMAX, YMAX, in plot coordinates.

----

`add-general-overlay` will add an overlay that is drawn by a user specified function, DRAWN-FN, at X Y (in plot coordinates) adjusted by OFFSET (in pixels) to either "top-right", "top-left", "bottom-right", "bottom-left", such
that the drawing area is visible on the plot.  WIDTH and HEIGHT represent the dimensions of the picture that will be drawn by DRAWN-FN and they are used to determine the adjustment position relative to the X, Y coordinates.

The function will be invoked with a draw context and X, Y coordinates (in DC coordinates).

This method can be used to draw a pict at a specified position, by using a wrapper such as shown below.  This was not included in the plot interface, to avoid a dependency of the plot package on the pict package.

```racket
(define (add-pict-overlay plot-snip x y pict)
  (send plot-snip add-general-overlay x y
        (lambda (dc x y) (draw-pict pict dc x y))
        (pict-width pict)
        (pict-height pict)))
```
