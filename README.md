Installation Guide
DRPBindv2 installation and use

The predictor is available as a standalone package written and tested in MATLAB.
Installation

To install DRPBindv2 on Ubuntu system

    Unpack: unzip DRPBindv2.zip
    cd DRPBindv2

Usage:

In Ubuntu terminal type: matlab -nodisplay < Start_Prediction_new.m
Or open and simulate 'Start_Prediction_new.m' from MATLAB GUI.
Input files:

    'input.fasta' - Protein sequence fasta file, to be provided by user
    'PSSM.txt' - PSSM profile for the given sequence to be extracted by user using psiblast with nr database
    'HMM.txt' - HMM profile for the given sequence to be extracted by user using hhblits with uniprot20_2016_02 database
    'spider2.hsa2', spider2.hsb2' and 'spider2.spd3' files to be extracted by user using SPIDER2 package available at https://apisz.sparks-lab.org:8443/downloads/Resource/Protein/2_Protein_local_structure_prediction/old_versions/SPIDER2-hse_local.tgz
    'trans.txt' - Use the ProtT5 fine-tuned on UniRef50 to generate one 1,024-dimensional embedding per residue for the protein sequence

Before running the 'Start_Prediction_new.m' file, all the above 4 files should be placed in the 'DRPBindv2' folder and the 'properties.txt' file in the DRPBindv2 folder must be updated as follow:

    line 6 with the full path of libsvm-3.22/matlab folder
    line 2, 4, 8 and 10 can be accordingly updated if users extract PSSM profiles, HMM profiles and spider2 files, otherwise no update of the lines required if files are externally extracted . Note: if PSSM.txt, HMM.txt and spider2 files are to be extracted for the given sequence, then in 'Start_Prediction_new.m' file , uncomment the lines 23, 31 and 39.



Output files:

Text file, DRPbind_ouput.txt will be saved in DRPBindv2 folder after Start_Prediction_new.m execution
Installing other compilers using command line:

sudo apt-get install gawk
