# 07/02/2023 : release - 2.2.0

- upgrade web application for PHP8 and Symf5.4LTS 
- fixed the bug of the Site form: problem of validation of the form when changing the fields: Country and Municipalities
- fixed the bug in the Sampling form during the automatic generation of the Collection code
- change the label "Etat / Status" to "To be processed / To be processed" in Sampling and Biological material forms
- change "Required" status of the "individual molecular code" field to "None-Required" in the Individual form
- prohibition of the 'space' and $ character (in creation and edit mode) for the Vocabulary Code
- hide "delete button" in show or disabled context

# 11/10/2019 : release - 1.1.2

- fixed issue : "bad selected country value when you add a new municipality from an existing site form"
- include the last version of the bundle SpeciesSearchBundle v1.1 with leaflet maps
- update font-awesome to v5
- update documentation GOTIT_install.pdf and file vocabulary_gotit1-1.csv
- update SpeciesSearchBundle & GOTIT to accept code of Valid status sequences like VALID% 

# 22/07/2019 : release -1.1.1

Second release deposited to Github and submitted for revision in Methods in Ecology and Evolution

-       Adding a scrolling list for the ‘parent’ field in the vocabulary forms
-	Modification of the code for better integrating YES/NO (0/1) fields in forms (i.e. forms ‘Sampling’ and ‘Specimen lot’)
-	Bug fixed in the self-generation of the Sample code
-	Improved integration of English labels for qualifying the precision of dates (MONTH, YEAR, DAY, NOT KNOWN)
-	Modifying of upload scripts to accept YES and NO values (or 1 and 0)  for the ‘status’ field of ‘Sampling’ and ‘Biological material’ tables
-	Organizing and adding comments to the French/English dictionaries (messages.fr.yml, messages.en.yml) for better readability of the English version
-	Improved English commenting in the codes of GOTIT core and "Species Search" add-on

# 13/03/2019 : release -1.1.0

First release deposited to Github and submitted to Methods in Ecology and Evolution

-	Upgrading Symfony 3.4.1 (LTS) to 3.4.19 (test security OK)
-	Adding licence GNU GPL3 and DOI
-	Internationalization of the web interface and English commenting of the codes of GOTIT core and "Species Search" add-on
