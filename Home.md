# ASCII Art Extractors

# Compile
The following command will compile Java files and assemble a jar file and script files in the 'build' directory.
You need [gradle](https://gradle.org/) to invoke the command.

    % gradle build

Add the absolute path of './build/bin' to your command search path if you need.
All executable files are in the directory './build/bin'.

# Commands

## ARFFMerger

This command merge more than one [ARFF](https://weka.wikispaces.com/ARFF) files with same attributes.

    % ARFFMerger file1.arff file2.arff > merged.arff


## J48DTMaker

This command generates a decision tree from an ARFF file using [Weka](https://weka.wikispaces.com/) .

    % J48DTMaker file.arff dtree

It generates two files: a Java class file 'dtree.model' and a text file 'dtree.txt'.


## NgramDiff
This command output differences of two n-gram files.

    % NgramDiff ngrams_a.txt ngrams_b.txt > ngrams_a-b.txt

It outputs n-grams in 'ngrams_a.txt', but not in 'ngrams_b.txt' into 'ngarms_a-b.txt'

## NgramExtractor

This command extracts n-grams from given UTF-8 encoded text files.

    % NgramExtractor 2 file1.txt file2.txt file3.txt > 2grams.txt

It extracts 2-grams from the three files, which are file1.txt, file2.txt and file3.txt,  and outputs them into '2grams.txt'.


## RLSAAExtractor

## RLSAttrExtractor

## RLSNgAAExtractor

## RLSNgAttrExtractor
