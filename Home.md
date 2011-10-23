WaveView is a Java based digital waveform viewer.  It currently can read VCD (value change dump) files.

I created WaveView because I was frustrated with certain aspects of using GtkWave. One of the biggest was controlling which signals were visible. WaveView allows adding and reordering signals by dragging and dropping. It also allows the user to save the visible signal configurations in 'signal sets' that can be reloaded easily.

WaveView is written in Java, mostly because it is cross-platform. It currently only reads VCD format files, but it is relatively easy to add new file formats by extending the TraceLoader interface.

This is a work in progress and there are a number of places where functionality is missing.

![Screenshot](https://github.com/jbush001/WaveView/wiki/screenshot.png)

[User Guide](https://github.com/jbush001/WaveView/wiki/User Guide)
