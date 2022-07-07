## Installation
### Pre-built binaries
Binaries are available for Linux and MacOS, and versioned releases can be found on the [Bandage-NG releases page](https://github.com/asl/BandageNG/releases).
### Building from source
TODO

## In-application help
Many items in Bandage have a help icon next to them. Click these to read a description of that part of Bandage.

## Supported formats
* [GFA1.2](https://github.com/GFA-spec/GFA-spec/blob/master/GFA1.md) ([hifiasm](https://github.com/chhylp123/hifiasm), [ABySS](https://github.com/bcgsc/abyss), and other programs)
* LastGraph ([Velvet](https://www.ebi.ac.uk/~zerbino/velvet/))
* FASTG ([SPAdes](http://bioinf.spbau.ru/spades), [MEGAHIT](https://github.com/voutcn/megahit))
* Trinity.fasta ([Trinity](http://trinityrnaseq.github.io/))
* ASQG ([SGA](https://github.com/jts/sga), [StriDe](https://github.com/ythuang0522/StriDe))

If you are using IBDA, check out [this tool](https://github.com/rrwick/IDBA-to-GFA) for converting IBDA graph to GFA format.

## Load a graph
Load a graph by following these options from the top menu bar: `File > Load graph`
<p align="center">
    <img src="https://camo.githubusercontent.com/57c65114f7c65dac84dc5d1d8567eb45a7b8f200fb8dd978727a9c7696d7c478/687474703a2f2f72727769636b2e6769746875622e696f2f42616e646167652f696d616765732f77696b692f6c6f61645f67726170682e706e67">
    <br>
    <font size="2"><a href="https://github.com/rrwick/Bandage/wiki/">Image credit: Ryan Wick</font></a>
</p>
There are test GFA files available in the [Bandage-NG github repo's inputs folder](https://github.com/asl/BandageNG/tree/dev/tests/inputs): `test_gfa12.gfa`, `test_rgfa.gfa`. These files are included if you downloaded the source code, but may need to be downloaded if you only downloaded the executable binaries.


## Draw a graph
Once the graph is loaded, click the `Draw graph` button on the left sidebar to draw the graph to the screen.
<p align="center">
    <img src="https://camo.githubusercontent.com/8a463b8e1f973b89ae52efbe13819a6da31c6e544b9cf7171b6a14927b87c139/687474703a2f2f72727769636b2e6769746875622e696f2f42616e646167652f696d616765732f77696b692f647261775f67726170682e706e67">
    <br>
    <font size="2"><a href="https://github.com/rrwick/Bandage/wiki/">Image credit: Ryan Wick</font></a>
</p>

This step can take some time depending on the size of the graph. The visual appearance of the layout is seeded based on current time. so the graph may appear different if you redraw it in the future. 
