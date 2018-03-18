VTK muss (vermutlich) in der aktuellen Version benutzt werden. Dazu ist es wohl nötig, die aktuelle Version selber zu bauen.

Prof. Hlawitschka meinte, es gäbe einen C# Wrapper direkt eingebaut in VTK.
Dazu ist es wohl nur nötig, VTK mit CMAKE zu bauen.
Hier gibt es eine entsprechende [Anleitung](ttps://www.particleincell.com/2011/vtk-java-visualization/) für Java h .
Das funktioniert auch soweit. Nur nicht mit C#.
Eine andere Anleitung ist die von [Kitware ActiViz](https://www.kitware.eu/product/activiz).
Im Nachfolgenden Dokumentiere ich Besonderheiten bei dieser Anleitung.
CVS Installieren (binär) -> http://cvsgui.sourceforge.net/ (nicht den bare installer nehmen)
gccxml Installieren (git+cmake, verläuft ohne Probleme) -> http://gccxml.github.io/HTML/Download.html
mummy installieren (git+cmake, verläuft ) -> git://public.kitware.com/mummy.git
activizdotnet installieren (git+cmake, verläuft ) -> git://public.kitware.com/activizdotnet.git

### Abhängigkeiten und Status
* activizdotnet
* * CMake
* * VTK
* * Mummy
** gccxml (veraltet, Nachfolger: CastXML)
*** Visual Studio 2008 / 2010
** CastXML
*** CLANG
**** CMake hängt sich auf, da es versucht, ein c file zu kompilieren
*** LLVM