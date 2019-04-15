# The idea

One of the main design ideas op front, was to filter out as much of unwanted DNA before assembling to 
(1) reduce complexity for the assembler and presumably improve assembly quality 
(2) reduce the amount of resources needed for assembly 
(3) have a cleaner binning procedure with less contigs to bin. 

The mode of filtering in my particular case is clear: I want to assemble microbial genomes hidden in a plant genomic dataset.
Thus, I filter the short read sequencing against the plant genome that was already available.
Even though plant contigs should bin well afterwards, 
I will not use them in my studies so why assemble them in the first place and go through the trouble of assembling such a big sequencing dataset.

# The approach

## filtering the genome first

This project was in fact 'born' out of bacterial contigs found in a plant genome assembly.
It stands to reason then to take my plant assembly first and remove any bacterial contigs before I use the plant genome as a filter. 
Any bacterial contigs would left in the filter would wrongly filter out sequencing I want to assemble. 

Bacterial contigs found in the assembly could very well be used as trusted contigs in the assembly procedure, this has yet to be implemented. 

## Default settings

For classifying the plant contigs, I use the excellent Contig Annotation Tool, or CAT.
Initially, I used CAT on default settings with a default database provided by the authors of the tool. 
In creating the filter I neglected all contigs that are Bacterial, or that are Eukaryotic but non-plant (mostly classified as fungi). 
Then I chose only those contigs that are classified as Eukaryotic. 
Something like so.

`cat CAT_file | grep -v Bacteria | grep -v Fungi | grep Eukaryota`

This filter resulted in a filtering list of 3186 contigs out of the total 3807 non-bacterial contigs.
A few hundred of contigs are not classified as eukaryotic non-plant, or not classified at all. 
To be sure that I don't filter out anything interesting I do want to assemble I kept the settings as they were.

### results

These parameters however, resulted in a rather big amount of plant contigs assembled, especially in the plant species that were phylogenetically distant from the reference genome even though they have the same genus. 
This is as expected, hence I chose to repeat this procedure on the assemblies. First I try to optimise this host based filtering.

## Custom settings on the initial filtering with a host reference genome.

First, I chose to make a custom CAT database. 
The default in NCBI non-redundant.
I download protein sequences of my particular host organism, 
add them to NR and make a new diamond database to search against when doing the CAT classification. 

Second, I chose parameter `-r 5` over the default `-r 10`. 
Testing parameters 2, 5, and 10, I found that the number of bacterial contigs does not change, 
but the amount of contigs assigned "Eukaryota" does. Hence the filter will be more efficient.

Third, I chose to filter out any contigs that are non-bacterial. 
The argument to do is that all contigs without any classification follow the contig coverage/contig length pattern of the contigs classified as plant.

**technical hypothesis**

More stringent filtering up front will help reducing assembly resource requirements, assembly size and thereby reduce binning efforts.

### results
Looking at the read counts before and after filtering, the biggest reduction happens when applying CAT with default settings and a default database (29M out of 160-ish). 
Adding a custom protein set to the database reduced the sequencing input with ~ 0.1 Million, then adding the option `-r 5` for less strict classification reduces another 0.4 M. 
Being less strict in what contigs I consider for filtering adds only 0.05 M. 

filter input | tool | database | settings | lines | reads | mreads
-- | -- | -- | -- | -- | -- | --
Azolla filiculoides | trimmomatic | - | - | 638766376 | 159691594 | 159.691594
Azolla filiculoides | cat | default database (nr) | default settings | 520388364 | 130097091 | 130.097091
Azolla filiculoides | cat | nr + azolla high confidence proteins | default settings | 519604304 | 129901076 | 129.901076
Azolla filiculoides | cat | nr + azolla high confidence proteins | setting -r=5 | 517961264 | 129490316 | 129.490316
Azolla filiculoides | cat | nr + azolla high confidence proteins | setting -r=5 + filter everything except bacteria | 517751296 | 129437824 | 129.437824
Azolla filiculoides + chloroplast | cat | nr + azolla high confidence proteins | setting -r=5 + filter everything except bacteria |  |  | 128.181166

Adding the chloroplast genome to the filtering fasta file after the CAT steps and subsequent filtering resulted in a fastq file with 128.2 M reads (128181166 to be exact), another million read reduction. See [Issue #31](https://github.com/lauralwd/Azolla_genus_metagenome/issues/31)

The improvement after including more host genome contigs seems minimal compared to the step before,  adding host specific proteins and adjust CAT parameters. Overall, with custom parameters, a bit over half a million reads were filtered out extra compared to the default CAT database and settings. Adding the chloroplast to the filter yielded in a more substantial reduction of reads than optimising the settings did.

## Filtering sequencing for too big assemblies

Since the resulting set of reads was still too big to assemble, I decided to assemble a portion of the data I filtered using the Azolla filiculoides and chloroplast references and use a eukaryotic selection of that assembly as a filter.
First I took a quarter of the sequencing of the sample which ran out of memory (Azolla rubra) and assembled it.
Filtering the original sequencing with a CAT plant subset of the assembly (default CAT settings), which resulted in 127M reads remaining out of the 128.2 that were put in. 
Next I re-ran the subset classification with `CAT contigs -r 5` and the custom database with Azolla filiculoides high confidence proteins.
Changing the filtering taxonomy of contigs had no effect so I simplified the filter to select all Eukaryote contigs and filter the corrected full set of reads against these Eukaryote contigs.
Earlier I was less strict, not using any Eukaryotic contigs which were classified not classified as plant.
This resulted again in 127M reads remaining; I find this a non-satisfactory reduction.

## subset workflow

Next, I use three quarters of the reads rather than one quarter. 
This assembly failed due to high memory usage as well. 
Reducing number of reads further resulted in a successful assembly: 60% of the reads.
I classified the contigs of the assembly with CAT custom database and settings `-r 5`, selected contigs classified as Eukaryotic
and used this selection to filter the full set of corrected reads.
This resulted in  126.8M reads remaining.  
Clearly this is not working sufficiently. 
Next, I slightly rewrote the workflow so that the subset assembly was binned.
Rather than using contigs classified as Eukaryotic, I binned the assembly, which is slightly more time intensive and classified the bins using CAT. 
As a filter, I selected contigs from these Eukaryotic bins, and contigs which were classified as eukaryotic by CAT before.
This resulted in a couple of hundred extra contigs in the filter. 
Again, I filtered the full set of corrected reads against this filter of bins and contigs of the subset assembly and counting the remaining reads: 123.2 Million.
An attempt to assemble these 123.2 M PE reads into contigs with spades failed again, running out of memory (500+GB RAM) in distance estimation.

### Bigger computer

Since filtering the data has been time intensive and fruitless, 
I invested in acquiring access to a computer with more RAM memory at surfsara in Amsterdam. 
Using the 2000 GB RAM machine, the data set assembled without errors within 24 hours.

## Conclusions

When a high input (meta)genome assembly runs out of memory, 
filtering out reads by mapping to a reference genome has worked well to reduce input size (160M to 130M).
Optimisation yielded an extra reduction of approximately 7M reads;
a reduction insufficient to assemble this particular dataset. 
In hindsight I would have advised myself and others to not spend a lot of coding and calculation time in filtering but in acquiring access to a bigger machine. 

## Paired end

Here I chose to filter out only those reads that aligned concordantly, (both ends of PE sequencing map). In hindsight, I could have been less strict on this matter.



# Filtering assemblies

Basic idea:

1 classify assembled contigs as plant
2 make a filter
3 filter the already filtered sequencing data again, now with a host species specific filter
4 assemble again.

After assembling again, and running the CAT tool again, I found next to none plant contigs anymore. 
However, there was a big number of non-classified contigs that had a similar coverage pattern as the plant contigs before (figures may follow). 
Hence, I'm sure there is a lot of plant DNA assembled still.

Another observation: Considering only contigs and scaffolds annotated as Bacterial,
I found there was no improvement in assembly length distribution. 
Naturally, length distribution is not the only nor the best assembly diagnostic, 
but is is a sufficient quick and dirty tell that the second filter does not give me better bacterial scaffolds for subsequent binning.

note to self: quantify reduction in input sequencing for less demanding (cross-)assembly.

Intermediate and preliminary conclusion: filtering the assembly of plant DNA seemingly does not improve bacterial contig quality but does reduce resource requirement for assembly.

**Binning** 

I will write a separate document about the binning later, but considering the filtering:

Binning these double filtered assemblies went well with metabat2, visually examining the assemblies however, 
showed that assemblies are dominated by "non-bacterial" DNA, likely plant and anyhow unuseful for my research goals. 
Few to no open reading frames were found on these contigs and the bins were too big to be bacterial. Given the assembly is dominated by presumably plant DNA is a big trouble in the visual binning workflow with Anvi'o. 

Also, looking at the bins I acquire, all but one eukaryotic bins are now classified as plant in all host plant assemblies. 
Hence I now choose to re-evaluate the first filtering step and be more stringent in removing anything non-bacterial, 
and advised by the CAT authors, be less stringent in assigning classification to contigs.

