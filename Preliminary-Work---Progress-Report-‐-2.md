**Progress Report 2 – Browser Cookie & Cache Forensics Analyzer**

This week, I continued planning the structure of the forensic tool and outlining how the data extraction process will work. I reviewed different methods for reading and parsing browser cookie and cache files and started organizing how these results will eventually be stored in a MySQL database.

The main focus right now is understanding the file formats used by Firefox and confirming what data fields (like timestamps and hostnames) can be extracted for timeline reporting. I’ve also been preparing a basic environment where future testing can be done safely without using real browsing data.

The upcoming step will be to begin writing or testing small scripts that can locate and read the browser data files, followed by figuring out how to display the extracted results in a simple HTML format.

Planned next steps:

Set up a clean Firefox profile for testing.

Begin initial extraction tests using small scripts.

Identify which cookie and cache fields will be most useful for analysis.