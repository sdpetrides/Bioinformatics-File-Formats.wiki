## General

The FASTA format is used to represent a biological sequence. It is one of the most simple but most common bioinformatics file formats. It came from a software package named FASTA developed in 1985; the software is not used anymore but the file format is ubiquitous. 

The format has evolved very slightly over time but there is no single FASTA specification. The most standard definition of the FASTA file is provided by the [NCBI BLAST specification](https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=BlastHelp).

## Advantages and Importance
The [ASCII encoded characters](http://www.ascii-code.com/) and whitespace character separation between elements allow for easy parsing with scripting languages and human readability. Its simplicity makes it easy to standardize which is why it is used by BLAST and countless software packages in Bioinformatics.

## Elements
The FASTA format is separated into two elements: description and sequence. The elements are separated by a new-line character(`'\n'`).

### Description
Also known as a header, the description provides a unique identifier for the sequence. Without it, there would be no way to distinguish two sequences, aside from the sequences themselves. 

When the sequence is aligned to a reference database through a tool like BLAST, this is called the sequence identifier or SeqID. These SeqIDs are specific to the database of origin; the specifications can be found [here](http://www.ncbi.nlm.nih.gov/books/NBK21097/table/A632/?report=objectonly). Following the SeqID is the reference genome, mapped loci, a whitespace character and an informal but concise description of the sequence. This informal description can include the organism of origin, gene name, chromosome, etc.

There are additional syntax rules the header must follow. To distinguish it from the sequence, it always begins with a `>` character. The maximum number of characters in the description is 80; this is for display format purposes.

###Examples

`>Sequence 1` 
- No SeqID is included; this sequence has not been aligned to a genome database

`>gi|156447023|ref|NM_007526.4|:347-361 Mus musculus BarH-like homeobox 1 (Barx1), mRNA`
- SeqID: gi|156447023|
- Reference: ref|NM_007526.4
- Loci: :303-373
- Additional Information: Mus musculus BarH-like homeobox 1 (Barx1), mRNA`

There are no whitespace characters until after the loci. This is done for so that scripts can easily parse through to separate the SeqID, reference, loci, and additional information.

### Sequence