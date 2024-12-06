Welcome to the Dashboard wiki!

Dashboard for Net Logger is an application providing an alternative method to view Net Logger amateur radio net. It uses Net Logger's XML Api. It is implemented using Embarcadero C++ Builder using the Delphi VCL classes.

Dashboard has an embedded SQLite engine which isn't being exploited at the moment, but is in place for later features to be added.

The major component of the application is the TDBGrid, which is using a FireDac connection to SQLIte. Data is obtained via http and returned as a xml document. A VCL component for the document and its nodes are used to traverse the xml. Data is currently treated as strings, there's no validation since it's not really validated at the Net Logger server and as far as I can tell, the Net Logger system is perl script based.

To build the application, simply open the dashboard.cbproj in C++ Builder. The project is using C++ Builder Community Edition, Athens 12.2. 

The application expects two files to be present in the same directory as the executable, a help file and a font file.

The help file is a simple .pdf file name **dashboard.pdf**
The font file is **alarm clock.ttf**

The application will run without either of these files without complaint. However, without the font file, the clock display will use a system default font. Alternatively, the font alarm clock.ttf file could be "installed" on the local machine.

The application also generates a file named dashboard.csl in the local users temp directory (c:\users\USERNAME\Appdata\Local\Temp). This is a debug log output that can be used with CodeSite for troubleshooting purposes.
