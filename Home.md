Welcome to the Curves2 wiki!

The Curves 2 reinvents the original [Curves](https://github.com/bart4223/Curves) with AI.

Curves draws mathematical curves in graph windows: polynomials, trigonometric and exponential families, own formulas, with panels, a console, animation and analysis. It is a rebuild of the Java/JavaFX project from 2015 as a single HTML page (Claude artifact, also running as Mac app). Every phase below was delivered and tested on its own. The pictures are shot in dark mode with the Modern look.

# Core
Parameters (x, y, factor), curve families as definitions with a formula template, definition areas (several intervals, gaps), sampling per pixel column, curve manager with events, view maths. Shown here through the console: a curve is added, its factor `a` changes, its area is limited to -3..3.

![](https://github.com/bart4223/Curves2/blob/main/images/CurvesR0.gif)

# Graph window
Canvas layers (grid, axes, curves, info), zoom with the mouse wheel and by command, panning, grid with 1-2-5 steps, alternate grid colour, light and dark palette. Shown: zoom, centre, grid off, alternate grid colour, reset.

![](https://github.com/bart4223/Curves2/blob/main/images/CurvesR1.gif)

# Curves, panels, files

Movable panels: Control, Add (live preview), Curve props, Manager props, Editor (form and JSON with live check). Curve sets are saved and opened as JSON, samples are built in. Shown: Add panel, a sample, curve properties, the editor.

![](https://github.com/bart4223/Curves2/blob/main/images/CurvesR2.gif)

# Several windows

Independent graph windows, each with its own curve set, view and grid. All panels act on the active window. Workspace files hold all windows. Shown: three windows, then Arrange.

![](https://github.com/bart4223/Curves2/blob/main/images/CurvesR3.gif)

# Console and app
One command table drives console, help, Tab completion, grey suggestion and the Mac menu. Modern look, dark mode command, Restore on start, Reset all, docked Control and Console, Arrange. Shown: Tab completion, Modern look, light and dark mode.

![](https://github.com/bart4223/Curves2/blob/main/images/CurvesR4.gif)

# More families and own formula
Sine, cosine, exponential, logarithm, 1/x (no line across the pole), absolute value. Own formulas with a safe parser, extra letters become factors, formulas are editable afterwards (`curve.formula`). Shown: families added, an own formula edited.

![](https://github.com/bart4223/Curves2/blob/main/images/CurvesR5.gif)

# Animation
One animation per window: a factor runs between two values in loop, ping-pong or once mode. Changes in the panel apply at once, the settings are remembered. Commands `anim.start`, `anim.play`, `anim.pause`, `anim.stop`, `anim.step`.

![](https://github.com/bart4223/Curves2/blob/main/images/CurvesR6.gif)

# Analysis
Roots (rings), extrema (diamonds), derivative (dashed) and the tangent at the mouse position with its slope. The Analysis panel lists the values of the visible part, `analysis.list` and `analysis.at <x>` do the same in the console.

![](https://github.com/bart4223/Curves2/blob/main/images/CurvesR7.gif)

# History and compare
Undo and Redo of factor changes (buttons, Ctrl/Cmd+Z, `history.undo`, `history.redo`); quick changes of one factor become one step, animation frames are not recorded. Compare two curves: difference curve (dotted) and intersections (crosses), `analysis.compare`.

![](https://github.com/bart4223/Curves2/blob/main/images/CurvesR8.gif)