While a variable-time delay through LFO Mid/Side utility might seem like an entertaining concept, it is a somewhat random feature to have within a system, where a simple Mid/Side channels splitter might seem more convenient; for this reason, a future version of this plugin will put its focus on the LFO-controlled delay. Its ability to morph between different sound effects offers interesting experimental sound design possibilities. These, however, might be unnecessary within a desktop DAW environment where several Vst plugins might be turned on/off or chained against each other. In the other hand, in the hardware realm - where room is scarce -, being able to push together a handful of sound effects taking as little space as possible might seem extremely convenient. Moreover, the direct relationship between parameters on variable-time delay effects could allow for an implementation that does not fall into extreme abstraction.

# Eurorack & VCV Rack

Eurorack seems a convenient format in which to develop such a device, since it could benefit from external modulation greatly. Before exploring hardware possibilities, VCV Rack seems a convenient environment in which to design and plan interface and interaction with other devices.

# Features

1. Increasing the range of the "Osc" oscillator class has proven to have interesting effects on the delay-time variation. Hence, additional features will be explored within the class, such as waveshaping and wavefolding capabilities. Externally, a wider class that makes use of "Osc" objects might be used to create a wavetable, allowing seamless transition between waveforms.

2. Additional taps will be necessary to effectively recreate some of the features within chorus effects and other traditional delay-based effects.

3. A friendlier GUI that points out common parameter ranges within a chosen effect, hence conducting the user to the common ranges of, for example, a flanger or chorus effect. On top of that, the ability to save presets.

4. Given Karplus-Strom and wavetable physical modelling consist of a combination of filters and high-feedback variable-time delay units, nothing stops this project to take on a wider scope incorporating a more complex set of features. This can easily be implemented with the addition of internal routings.