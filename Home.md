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


# Einlesen der Daten
Installation hat soweit geklappt, jetzt einlesen der Meteor Daten
Fehler1: Beim einlesen
ERROR: In ..\..\..\..\vtksource-prefix\src\vtksource\IO\vtkDataReader.cxx, line 500
vtkGenericDataObjectReader (0BE5ADB8): Unrecognized file type: <VTKFile type="ImageData" version="2.1" byte_order="LittleEndian" header_type="UInt64" compressor="vtkZLibDataCompressor"> for file: c:\Users\Tobiv\Neu\scivis\oceans11.lanl.gov\deepwaterimpact\yA31\300x300x300-AllScalars_resolution\pv_insitu_300x300x300_00000.vtk

Offenbar hatte ich mit dem **vtkGenericDataObjectReader** den falschen Reader -> es gibt duzende

Use **vtkXMLPolyDataReader** to read .vtp files. 
**vtkPolyDataReader** reads legacy .vtk files.. 
Aus <http://vtk.1045678.n5.nabble.com/vtkPolyDataReader-Error-td1243926.html> 

vtkXMLParser liefert erst bei **Parse()** Fehler:
ERROR: In ..\..\..\..\vtksource-prefix\src\vtksource\IO\vtkXMLParser.cxx, line 469
vtkXMLParser (0B85EFA0): Unknown element in XML stream: DataArray

Mit dem **vtkXMLFileReadTester** klappt das jetzt schon ganz gut, aber das parsen klappt nicht.
Zum einen weiß ich nicht, wie und wo ich das geparste ansprechen soll und zum anderen ist die Datei am anfang aus XML aufgebaut und dann kommt Binärkram. Da weiß ich nicht, wie der Reader das hinbekommt.

Erkenntnis: Nutze die Beispiele
https://www.vtk.org/Wiki/VTK/Examples/CSharp#VTK_Formats

