# Installation

VTK ist Bibliothek in c++
Es gibt einen Wrapper für C#
Wrapper "ActiViz" bereitgestellt von "Kitware"
Installiert ein paar *.dll Files, die vtk für .Net Anwendungen verfügbar machen.

## Installation:
https://www.vtk.org/Wiki/VTK/Examples/CSharp
https://www.vtk.org/Wiki/VTK/CSharp/ActiViz.NET
https://www.kitware.eu/product/activiz
Offizielle Installations Anleitung
https://www.kitware.eu/core/public/data/ActiViz.NET_5.2_Users_Guide.pdf

Aber viel Einfacher mit PaketManager
https://www.nuget.org/packages/Activiz.NET.x64/5.8.0
https://www.nuget.org/packages/Activiz.NET.x86/5.8.0

## CodeBeispiele
https://www.vtk.org/Wiki/VTK/Examples/CSharp (ungetestet)
https://sourceforge.net/projects/vtknetexamples/ (ungetestet)

## Generell:
VTK Formate
https://www.vtk.org/wp-content/uploads/2015/04/file-formats.pdf

## Erfahrungen
ACHTUNG *.dll Files konnten nicht bei der 64 Bit Version geladen werden (WinForms) (system.badimageformatexception https://stackoverflow.com/questions/5229310/system-badimageformatexception-could-not-load-file-or-assembly)

Bei einer .Net Core Konsolen Anwendung wehlte VTK der WinForms NameSpace (logishc, aber dennoch 💁‍♂️…)
Bei einer .Net Konsolen Anwendung wird funktioniert VKT in der 32 Bit Version.

## Fazit:
Projekttyp: "Konsolen-App (.Net Framework)"
VKT Libs: Über den NuGet-PaketManager nach "Kitware" oder "Activiz" suchen und "Activiz.NET.x86" installieren (fügt die Verweise "Kitware.VTK" und "Kitware.mummy.Runtime" hinzu)


