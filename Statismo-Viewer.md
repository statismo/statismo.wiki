Statistical Shape Models created with statismo can easily be visualized using the Scalismo Viewer.

![Scalismo Viewer Screenshot](http://statismo.cs.unibas.ch/statismo-ui.png)

The viewer is a standalone application written in Scala, and should run on any JRE >= Java 6, on Linux (32/64 bit), Windows (32/64 bit), and MacOS (>= 10.7, 64 bit).

To start the program, issue "java -jar scalismo-ui.jar". (On Windows, you should also be able to double-click the jar file).

To open a statistical shape model, use the File menu, or right-click on the "Statistical Shape Models" in the tree at the left side. (There are various other options available by right-clicking nodes in that tree...). You can also pass files to be opened as command-line parameters.

Feel free to experiment with the various features of the program, but please note that this program is still under development, so you may encounter a few glitches here and there. Feedback and bug reports are welcome! 

[**Download current version**](http://statismo.cs.unibas.ch/viewer/0.5.0/scalismo-ui.jar) (Version **0.5.0**, 157 MB)

**Old releases:**
* [Version 0.4.0](http://statismo.cs.unibas.ch/viewer/0.4.0/statismo-ui.jar) (156 MB)
* [Version 0.2.6](http://statismo.cs.unibas.ch/viewer/0.2.6/statismo-ui.jar) (151 MB)


***

**Change log:**
* 0.5.0: Tons of new visualization features :-)
* 0.4.0: Bugfixes
* 0.2.6: updated to JOGL 2.2.4, to support new nVidia drivers
* 0.2.5: recompiled VTK, to support old (but still vendor-supported) distributions like Scientific Linux 5; dropped support for 32-bit Linux.
* 0.2.4: first released version