## arff_merger

This command merge one or more [ARFF](https://weka.wikispaces.com/ARFF) files with same attributes.

    % arff_merger file1.arff file2.arff > merged.arff


## j48_dt_maker

This command generates a decision tree from an ARFF file using [Weka](https://weka.wikispaces.com/) .

    % j48_dt_maker file.arff dtree

It generates two files: a Java class file 'dtree.model' and a text file 'dtree.txt'.


## ngram_diff
This command outputs differences of two n-gram files.

    % ngram_diff ngrams_a.txt ngrams_b.txt > ngrams_a-b.txt

It outputs n-grams in 'ngrams_a.txt', but not in 'ngrams_b.txt' into 'ngarms_a-b.txt'

## ngram_extractor

This command extracts n-grams from given UTF-8 encoded text files.
The first argument specifies the length of a n-gram.

    % ngram_extractor 2 file1.txt file2.txt file3.txt > 2grams.txt

It extracts 2-grams from the three files, which are file1.txt, file2.txt and file3.txt,  and outputs them into '2grams.txt'.

## kskip_ngram_extractor

This command extracts k-skip-n-grams from given UTF-8 encoded text files.
The first two arguments specifies k and n of k-skip-n-gram.

    % kskip_ngram_extractor 1 2 file1.txt file2.txt file3.txt > 1skip2grams.txt

It extracts 1-skip-2-grams from the three files, which are file1.txt, file2.txt and file3.txt,  and outputs them into '1skip2grams.txt'.