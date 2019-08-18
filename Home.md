Welcome to the PatchDCA wiki!
In order to run the patch-DCA on new proteins, you need to prepare the following data
* You need to have an alignment file for two proteins. (please see example data for the alignment format). For instruction on building alignment file, we recommend following the [GREMLIN](https://elifesciences.org/articles/02030) paper.
* You need to have PDB files for two proteins.
* You need to have a map file which maps the residues number from PDB file to the corresponding position in the alignment file.
* You may need to get the result of docking from ClusPro or any other docking which returns PDB files. (You may want to use other information as a penalty and skip this step)   
 
* You need to install [PSICOV](https://github.com/psipred/psicov). If you're interested in running Patch-GREMLIN you also need to install [GREMLIN](https://github.com/soedinglab/CCMpred).

Here is the hierarchy for running the code based on the data.
data/
