### Coding with LX

LX is a simple but powerful framework for developing real-time, point-based animations. The system is built around a few core concepts. The first step is to familiarize yourself with these:

* [[Parameters|Learning LX: Parameters]]: values which may be stored, retrieved, mapped to UI knobs, MIDI controllers, etc.

* [[Modulators|Learning LX: Modulators]]: values which change over time, either algorithmically or based upon some other data

* [[Components|Learning LX: Components]]: an object in the system which utilizes a set of parameters and modulators to perform some task, e.g. an animation pattern

Next, you're ready for animation: [[Writing an LXPattern]]

### Developing your Model

Soon to come, documentation of how to write your own LXModel object to represent your particular lighting sculpture and its components...

### Mapping your Hardware

LX supports a variety of common lighting control protocols, such as ArtNet, OPC, etc. The [LXOutput package](http://lx.studio/api/heronarts/lx/output/package-summary.html) contains a variety of classes representing output types and datagrams. For a basic guide on how to use these classes: [[Mapping Outputs]]

### Tutorials

* [[Tempo-Based Effects|Tutorial: Tempo]]: Writing time-synced routines based upon musical tempo

### Learn More

For a deeper dive into the library structure, consult the [Javadoc API reference &rarr;](http://lx.studio/api/)