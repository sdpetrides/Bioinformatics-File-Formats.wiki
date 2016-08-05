# General

The FASTA format is used to represent a biological sequence. It is one of the most simple but most common bioinformatics file formats. It came from a software package named FASTA developed in 1985; the software is not used anymore but the file format is ubiquitous. 

The format has evolved very slightly over time but there is no official FASTA specification. The most standard definition of the FASTA file is provided by the [NCBI BLAST specification](https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=BlastHelp).

# Advantages and Importance
The [ASCII encoded characters](http://www.ascii-code.com/) and whitespace character separation between elements allow for easy parsing with scripting languages and human readability. Its simplicity makes it easy to standardize which is why it is used by BLAST and countless software packages in Bioinformatics.

# Elements
The FASTA format is separated into two elements: description and sequence. The elements are separated by a new-line character(`'\n'`). There can be no blank lines in the file i.e. there should be no consecutive `'\n'` characters. 

## Description
Also known as a header, the description provides a unique identifier for the sequence. Without it, there would be no way to distinguish two sequences, aside from the sequences themselves. To distinguish it from the sequence, it always begins with a `>` character. The maximum number of characters in the description is 80; this is for display format purposes.

When the sequence is aligned to a reference database through a tool like BLAST, the header becomes structured and there are additional rules it must follow. The header now consists of the sequence identifier or SeqID, the reference genome, mapped loci, a whitespace character, and an informal but concise description of the sequence. The SeqIDs are specific to the database of origin; the specifications can be found [here](http://www.ncbi.nlm.nih.gov/books/NBK21097/table/A632/?report=objectonly). This informal description can include the organism of origin, gene name, chromosome, etc.

###Examples

```
>Sequence 1
```
- No SeqID is included; this sequence has not been aligned to a genome database

```
>gi|156447023|ref|NM_007526.4|:347-361 Mus musculus BarH-like homeobox 1 (Barx1), mRNA
```
- SeqID: `gi|156447023`
- Reference: `NM_007526.4`
- Loci: `303-373`
- Additional Information: `Mus musculus BarH-like homeobox 1 (Barx1), mRNA`

There are no whitespace characters until after the loci. This is done for so that scripts can easily parse through to separate the SeqID, reference, loci, and additional information.

## Sequence
The sequence most commonly encodes nucleotides or amino acids with each character in the sequence referring to one nucleotide or amino acid. Therefore, each combination of nucleotides and each amino acid must have a single corresponding character for proper representation.

- [Nucleotide Single-Character Encoding](../Nucleotide-Single-Letter-Encoding)
- [Amino Acid Single-Character Encoding](../Amino-Acid-Single-Letter-Encoding)

Similar to the description, the sequence should only have 80 characters on one line.

### Example
```
ATTGTCGCCGTGCCGTGTGCCGTGTACCAGCGCGAGCGAGCTCCGCCTCTAAAAGAGAAGATTCAGCGAT
ACGCTACGCTAGAGTCAGCTAGCCTAGCGTTGATCGATCCGATCGATCCGCGCGATAGATCCGACCTAGA
ACGCTAAGCTCGAGCCTAGCTCGA
```
The sequence is greater than 80 characters and is thus separated by `'\n'` characters so that each line is under the maximum.

#Example FASTA
```
>gi|133892046|ref|NM_013641.2|:1-160 Mus musculus prostaglandin E receptor 1 (subtype EP1) (Ptger1), mRNA
ATTCAGAGAACCTCAGTCCTTGGCGGGAAGGAGCTGGGCCCAGTTGCCCTGACTGTTGCCAGCAGTTTTGCCCACTCAAG
GCTCCCAGCCCCAGAGAGCAGACATGCATGGGGTGGAGCAGCCCCTGGAGGCCAGTGAAGTGCGGGTGGAGGCGGCACGG
```