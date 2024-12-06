Welcome to the Dashboard wiki!

Dashboard for Net Logger is an application providing an alternative method to view Net Logger amateur radio net. It uses Net Logger's XML Api. It is implemented using Embarcadero C++ Builder using the Delphi VCL classes.

Dashboard has an embedded SQLite engine which isn't being exploited at the moment, but is in place for later features to be added.

The major component of the application is the TDBGrid, which is using a FireDac connection to SQLIte. Data is obtained via http and returned as a xml document. A VCL component for the document and its nodes are used to traverse the xml. Data is currently treated as strings, there's no validation since it's not really validated at the Net Logger server and as far as I can tell, the Net Logger system is perl script based.
