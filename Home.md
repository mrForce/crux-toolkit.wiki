I'm going to be making a few modifications to Crux.

Basically, I'd like to be able to control more precisely how decoys are made. So, I'm adding an option to the tide-index command called decoy-generator, which has one argument to it: the location of a program that takes a peptide in on standard input, generates a decoy, and then outputs that decoy on its standard output. 

Like this

crux tide-index <other arguments> --decoy-generator HMMDecoy