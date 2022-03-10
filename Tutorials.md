# Redocking

How to redock ADP in Aurora-A with RxDock.


### Video Tutorial on Youtube: 

[![prova](https://user-images.githubusercontent.com/68196372/157300175-6fabfd9b-e471-40c7-9a11-45af316c113a.png)](https://www.youtube.com/watch?v=KlzilxrTaz4 "Click to see it on YouTube")


### Steps:

* Open PyMOL 
* [PyMOL workspace] - File →  Get PDB → Type “1OL5” →  Download
* [PyMOL workspace] - Select ADP →  Action (A) → extract object
* [PyMOL workspace] - Plugin → DockingPie 1.0
* RxDock Tab → Receptors Tab → Import from PyMOL → check “1OL5” → Import
* check “1OL5 (1) PROTEIN” → Generate receptor
* select “01_1ol5_RxDock” → Set 
* Ligands Tab → Import from PyMOL → check “obj01” → Import 
* check “obj01 (1)” → Generate Ligand 
* select “01_obj01_RxDock” → Set
* Grid settings Tab → check ‘Reference ligand method’ → Receptor: “01_1ol5_RxDock” → Reference Ligand: “01_obj01_RxDock” → Generate Cavity
* visualize “prm_file0_cav1” → Set 
* Docking Tab → Available cavities: “prm_file0_cav1” → Receptors: “01_1ol5_RxDock” → Ligands → “01_obj01_RxDock” → Run Docking
* Results Tab → double-click on the table to visualize the docked pose in PyMOL 
* Calculate RMSD → Import from PyMOL → select “obj01” → Calculate RMSD



