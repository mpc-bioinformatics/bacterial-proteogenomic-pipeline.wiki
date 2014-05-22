This page contains a walkthrough of how to use the GUI of
the Bacterial Proteogenomic Pipeline.

The example files can be found in the release section, in
the [release 20140521](https://github.com/mpc-bioinformatics/bacterial-proteogenomic-pipeline/releases/tag/20140521)

## Step 1: Parse Protein Information
This step reads in a protein database in FASTA format,
which should contain the reading frame positions of the
proteins in the header. Alternatively a TSV/CSV file may be
used, which holds all information for the annotated
genes/proteins. With this information, a GFF3 file for the
"known proteins" is created.

### Using TSV input file:
For a TSV/CSV input file, you need to specify a separator
(usually \t for TAB) and the columns with the respective
information.

Check the "TSV/CSV file" and use the
`b_japonicum_usda_110-refseq_sequence-proteins.tsv`. Keep
\t as separator and the following columns

    Accession: 2
    Description: 3
    Genome Name: 1
    Start: 4
    End: 5
    Strand: 6

### Alternative: Using FASTA input file
Using `b_japonicum_usda_110-refseq_sequence-proteins.fasta`
as filename, check FASTA file.

The used regular expressions are (without the quotes):

    Accession:   ">([^ ]+) .*$"  (greps the accession, everything up to the first whitespace)
    Description: ">[^ ]+ (.*)\[location=.*\]$" (greps the description)
    Start:       ">.*\[location=(?:complement\()?(\d+)\.\.\d+\)?\]$" (greps the start in the genome)
    End:         ">.*\[location=(?:complement\()?\d+\.\.(\d+)\)?\]$" (greps the end in the genome)
    Forward:     ">.*\[location=\d+\.\.\d+\]$" (matches, if the protein is in a forward reading frame)
    Complement:  ">.*\[location=complement\(\d+\.\.\d+\)\]$" (matches, if the protein is on a backward/complementary reading frame)


Whether using the TSV or FASTA input, it is advised to test
the settings before processing the whole file.

The output GFF can be any file, in this tutorial it was set
to "./GFFs/b_japonicum_usda_110-refseq_sequence.gff"


## Step 2: Compare and Combine
This step helps to get further protein information from
another FASTA file. To do this, take the information from
the GFF file created in step 1 with the corresponding FASTA
file as target and another FASTA database as reference set.
The enriched information will be written into new GFF and
FASTA files.

We add two more protein DBs to the set of known proteins,
the current cRAP (containing contaminants) and the cowpea
entries from UniProt.

First, select as target GFF the
`./GFFs/b_japonicum_usda_110-refseq_sequence.gff` from
step 1 and the same FASTA used in step 1. Keep the
accession regex `>([^ ]*) .*`.

There is no mapping information (we are adding other
species databases), so don't check the "parse mapping
information".

Select as reference the cowpea FASTA file under proteinDBs.
For the accession regex use `^>[sptr]{2}\|(\S+)\|.*` and
for the description `^>[sptr]{2}\|\S+\|(.*)`, there is no
alternative gene name, so you may just clear the regex.

As GFF and FASTA output you may use 
`./GFFs/b_japonicum_usda_110-refseq_sequence_with_cowpea.gff`
and `./proteinDBs/b_japonicum_usda_110-refseq_sequence_with_cowpea.fasta`.

Now, select as target the just created FASTA and GFF file
and Select as target the cRAP FASTA file. For the accession
and description regexes use `^>[sptr]{2}\|(\S+)\|.*`, there
is no alternative gene, so you may keep the regex empty
again.

As GFF and FASTA output you may use 
`./GFFs/b_japonicum_usda_110-refseq_sequence_with_cowpea_and_cRAP.gff`
and `./proteinDBs/b_japonicum_usda_110-refseq_sequence_with_cowpea_and_cRAP.fasta`.


## Step 3: Genome Parser
The Genome Parser reads in a FASTA containing the genome of
a specific species in all six reading frames and translates
it into all possible "pseudoproteins". 

Select the genome FASTA file
(`b_japonicum_usda_110-refseq_sequence-genome.fasta`), keep
"Genome Name" set to Chr and select the just created GFF
file to `./GFFs/b_japonicum_usda_110-refseq_sequence_with_cowpea_and_cRAP.gff`.
As Output base we select `./GFFs/b_japonicum_usda_110-pseudoproteins`,
without any file extension. This will create the files
`./GFFs/b_japonicum_usda_110-pseudoproteins_frame[0-5].gff` and
`./GFFs/b_japonicum_usda_110-pseudoproteins.fasta`.

As we have no more plasmids in this sample, we are finished
with the genome parsing.


## Step 4: Create Decoy DB
This step will create a shuffled decoy or target-decoy
database from a set of input FASTAs. The created decoy
entries start with "decoy_". This step is optional, as you
may use your own decoy databases and search engines.

For the tutorial, add the just created pseudoproteins
`./GFFs/b_japonicum_usda_110-pseudoproteins.fasta` and the
prior created concatenation of our proteins, the cowpea and
the cRAP DB
`./proteinDBs/b_japonicum_usda_110-refseq_sequence_with_cowpea_and_cRAP.fasta`.
The output file may be chosen as you like, as well as it
is your choice whether you prefer a decoy only or a
target-decoy database. Tick the box accordingly, type in a
output filename and start the creation of the decoy DB.


## Identifying and Validating MS spectra, export into mzTab:
This step is up to the user and must be run externally.
Use the just created database(s) and identify the spectra
with a search engine of your choice. The next step of the 
pipeline needs the identifications at PSM level in
mzTab format.

For this walkthrough we provide the MGFs (for your own
searches) and the combined, FDR 1% valid results of the
identifications using MS-GF+ and X!Tandem.

For the export to mzTab you can use e.g.
[OpenMS](https://github.com/OpenMS/OpenMS) or
[PIA](https://github.com/mpc-bioinformatics/pia)

## Step 5: Combine Identifications
In this step, the search results of an external search are
combined.

For the known proteins, we select again the GFF file 
`./GFFs/b_japonicum_usda_110-refseq_sequence_with_cowpea_and_cRAP.gff`,
for the pseudoproteins select the GFFs for each frame, i.e.
`./GFFs/b_japonicum_usda_110-pseudoproteins_frame[0-5].gff`.

We have three identification files for this example, in the
identifications folder, add these to the identifications.
As there are no different conditions, the assay (or group)
can be default for all. For experimenting you can also
give any name, just double click on the respective cell
and type any name.

The decoy expression is only used, if there are still decoy
identifications in the mzTab files. Any identifications
matching the regex will be ignored.

To get the full protein sequences, the fasta is needed. One
more time, select `./proteinDBs/b_japonicum_usda_110-refseq_sequence_with_cowpea_and_cRAP.fasta`
(the decoys are not needed).

Finally, select the path to a file, which will contain any
information, for example 
`./b_japonicum_usda_110-refseq_sequence.proteogenomic`, and
click process.


## Step 6: Analysis
First thing here is to load the just created file. Click
open and select the file.

You will see for all peptides the sequence, the originating
genome or plasmid (in the example, all peptides originate
from "Chr") and the accessions of the peptide's proteins.
Additionally, it is indicated whether the peptide is only
found in pseudo proteins, any pseudo protein where it is
found in is an elongation of a known protein or the peptide
is only found in pseudo proteins (standalone).

Furthermore, the overall number of identifications and the
number of identifications per group are given. The number
per group may be shown in a normalized manner (if the
respective box under Filter is ticked). This normalizes the
numbers to the total number of identifications per file, for
the sake of human readability this normalized number is
multiplied by the maximal number of identifications in any
file.

In the lower left area of the screen you will see the protein
sequences containing the peptide and the (normalized) numbers
of identifications per group depicted as a bar plot. The right
side of the screen lets you filter the results list and add
additional identification files to the result (the same decoy
regex, which was given in step 5, will be used).

You can save your changes to a new file and export the results
as a simple TSV file (e.g. for usage in Excel) or as a GFF file
(for visualization in a genome browser).
