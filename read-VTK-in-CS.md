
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

Der vtkXMLImageDataReader ist der richtige, aber in der Version 5.6 der ActiViz Software liest er nur vti Daten bis Version 0.9 ein. Unsere Daten sind Version 2.1. Einfach die Version auf 0.9 lässt den Reader zwar mit dem einlesen beginnen, wirft aber eine Div by Zero Exception ... . Daher versuche ich an die aktuelle Version zu gelangen.
https://github.com/dlrdave/activizdotnet
https://github.com/dlrdave/mummy
https://gitlab.kitware.com/vtk/vtk
Mal sehen, wie einfach das bauen wird.