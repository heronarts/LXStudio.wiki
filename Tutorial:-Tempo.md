## Overview

LX offers a number of ways to create time-synced effects based upon a musical tempo. This can be done either via custom code or by using LX's parameter and trigger modulation systems.

## The Tempo Object

The global tempo is represented by the [Tempo](http://lx.studio/api/heronarts/lx/Tempo.html) object, accessible to all pattern and effect code via ```lx.engine.tempo```. This object exposes a few basic methods that may be queried to determine the current beat.

```lx.engine.tempo.beat()``` returns a boolean that will be true if the metronome just clicked on a new beat in this iteration of the run-loop. This is a useful way for patterns to trigger some action on the start of every beat.

```lx.engine.tempo.beatCount()``` returns an integer with the number of beats that have elapsed since the metronome was last triggered. This is useful for patterns that want to perform some evolving action, based upon elapsed musical time.

```lx.engine.tempo.basis()``` returns a double value which indicates the fraction of a beat that has elapsed since the previous beat. This value is bounded between 0-1 and forms a smooth linear ramp on each cycle of the beat.

```lx.engine.tempo.measure()``` is similar to the ```beat()``` method, but returns the boolean value of true only once every measure has completed, based upon the number of beats per measure stored in the ```lx.engine.tempo.beatsPerMeasure``` parameter.

Pattern code may query these methods in combination to perform custom time-based calculations.