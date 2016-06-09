# Compile
You need [JDK 8 or higher](http://www.oracle.com/technetwork/java/javase/downloads/index.html) and [gradle](https://gradle.org/).
Install them if you do not have.

Then type the following command.
It will compile Java files, and create a jar file and script files in the 'build' directory. 

    % gradle build

# Run Examples
The following command will find ASCII art objects in the file 'examples/text/sample.txt'.
(As the command line is long, scroll text box horizontally to see the right end of the command line.)

    % ./build/bin/rls_aa_extractor j48 examples/model/RLS_W6.model 6 examples/text/sample.txt
    3,19,23,36,40,55,66

The output '3,19,23,36,40,55,66' means as follows.
* The first number '3' is the number of ASCII art objects found in the text.
* The next two numbers '19' and '23' are the starting line number and the end line number of the first ASCII art.
* The next two numbers '36' and '40' are the starting line number and the end line number of the second ASCII art.
* The next two numbers '55' and '66' are the starting line number and the end line number of the third ASCII art.

The line number starts from 0.

We can print the extracted ASCII art objects using the command 'aa_printer' as follows.

    % ./build/bin/rls_aa_extractor j48 examples/model/RLS_W6.model 6 examples/text/sample.txt | ./build/bin/aa_printer examples/text/sample.txt 
    19,23
    -----------------------------------
      |\_/|        ****************************    (\_/)
     / @ @ \       *  "Purrrfectly pleasant"  *   (='.'=)
    ( > º < )      *       Poppy Prinz        *   (")_(")
     `>>x<<´       *   (pprinz@example.com)   *
     /  O  \       ****************************
    -----------------------------------
    36,40
    -----------------------------------
    　 ∧＿∧　　／￣￣￣￣￣
    　（　´∀｀）＜　オマエモナー
    　（　　 　 ）　 ＼＿＿＿＿＿
    　│ │ │
    　（＿_）___）
    -----------------------------------
    55,66
    -----------------------------------
    (@@) (  ) (@)  ( )  @@    ()    @     O
    (   )
    (@@@@)
    (    )
    
    (@@@)
    ++         ------   ____                 ____________________
    ||         |+-+ |   |   \@@@@@@@@@@@     |  ___ ___ ___ ___ |
    /---------|| |  |   |    \@@@@@@@@@@@@@_ |  |_| |_| |_| |_| |
    + ========  +-+ |   |                  | |__________________|
    _|--/~\------/~\----|__________________|-|__________________|
    //// O========O_/       (O)       (O)        (O)        (O)
    -----------------------------------

In the next example, we use another ASCII art extractor.

    % ./build/bin/rlsng_aa_extractor j48 examples/model/RLSNg_W4.model 4 examples/ngrams/2grams_in_aa-non_aa.txt  examples/text/sample.txt
    4,0,0,17,23,36,40,55,66

We can print the extracted ASCII art objects using the command 'aa_printer' as follows.
In this example, sentences with URLs are extracted as ASCII art objects.

    % ./build/bin/rlsng_aa_extractor j48 examples/model/RLSNg_W4.model 4 examples/ngrams/2grams_in_aa-non_aa.txt examples/text/sample.txt | ./build/bin/aa_printer examples/text/sample.txt
    0,0
    -----------------------------------
    The following sentences are quoted from https://en.wikipedia.org/wiki/ASCII_art.
    -----------------------------------
    17,23
    -----------------------------------
    The following ASCII art is quoted from https://en.wikipedia.org/wiki/ASCII_art.
    
      |\_/|        ****************************    (\_/)
     / @ @ \       *  "Purrrfectly pleasant"  *   (='.'=)
    ( > º < )      *       Poppy Prinz        *   (")_(")
     `>>x<<´       *   (pprinz@example.com)   *
     /  O  \       ****************************
    -----------------------------------
    36,40
    -----------------------------------
    　 ∧＿∧　　／￣￣￣￣￣
    　（　´∀｀）＜　オマエモナー
    　（　　 　 ）　 ＼＿＿＿＿＿
    　│ │ │
    　（＿_）___）
    -----------------------------------
    55,66
    -----------------------------------
    (@@) (  ) (@)  ( )  @@    ()    @     O
    (   )
    (@@@@)
    (    )
    
    (@@@)
    ++         ------   ____                 ____________________
    ||         |+-+ |   |   \@@@@@@@@@@@     |  ___ ___ ___ ___ |
    /---------|| |  |   |    \@@@@@@@@@@@@@_ |  |_| |_| |_| |_| |
    + ========  +-+ |   |                  | |__________________|
    _|--/~\------/~\----|__________________|-|__________________|
    //// O========O_/       (O)       (O)        (O)        (O)
    -----------------------------------

# How to create your own model
## RLS ASCII Art Extractor
In this example, we assume that
* ASCCI art files with suffix 'txt' are stored in the directory 'aa'.
* Non-ASCCI art files with suffix 'txt' are stored in the directory 'na'.
* We use 6 as the window size.

Frist, we extract attributes from ASCII art files and non-ASCI art files, 
and get an attribute file 'merged.arff' as follows.

    % rls_attr_extractor arff 6 asciiart aa/*.txt > aa.arff
    % rls_attr_extractor arff 6 non_asciiart na/*.txt > na.arff
    % arff_merger aa.arff na.arff > merged.arff

Next, we create a model 'RLS_W6.model' which is a decision tree implemented in Java as follows.

    % j48_dt_maker merged.arff RLS_W6.model

When you extract ASCII art objects using the model 'RLS_W6.model', type as follows.

    % rls_aa_extractor j48 RLS_W6.model 6 text_with_aa.txt


## RLSNg ASCII Art Extractor
In this example, we assume that
* ASCCI art files with suffix 'txt' are stored in the directory 'aa'.
* Non-ASCCI art files with suffix 'txt' are stored in the directory 'na'.
* We use 6 as the window size.
* We use 2-grams as n-grams.

First, we create an n-gram file '2grams_in_aa-non_aa.txt' as follows.

    % ngram_extractor 2 aa/*.txt > 2grams_in_aa.txt
    % ngram_extractor 2 na/*.txt > 2grams_in_non_aa.txt
    % ngram_diff 2grams_in_aa 2grams_in_na > 2grams_in_aa-non_aa.txt

Next, we extract attributes from ASCII art files and non-ASCI art files, 
and get an attribute file 'merged.arff' as follows.

    % rlsng_attr_extractor arff 6 2grams_in_aa-non_aa.txt asciiart aa/*.txt > aa.arff
    % rlsng_attr_extractor arff 6 2grams_in_aa-non_aa.txt non_asciiart na/*.txt > na.arff
    % arff_merger aa.arff na.arff > merged.arff

Then we create a model 'RLSNg_W6.model' which is a decision tree implemented in Java as follows.

    % j48_dt_maker merged.arff RLSNg_W6.model

When you extract ASCII art objects using the model 'RLSNg_W6.model', type as follows.

    % rlsng_aa_extractor j48 RLSNg_W6.model 6 2grams_in_aa-non_aa.txt text_with_aa.txt


## RLSKsNg ASCII Art Extractor
In this example, we assume that
* ASCCI art files with suffix 'txt' are stored in the directory 'aa'.
* Non-ASCCI art files with suffix 'txt' are stored in the directory 'na'.
* We use 6 as the window size.
* We use 1-skip-2-grams as k-skip-n-grams.

First, we create an k-skip-n-gram file '1skip2grams_in_aa-non_aa.txt' as follows.

    % kskip_ngram_extractor 1 2 aa/*.txt > 1skip2grams_in_aa.txt
    % kskip_ngram_extractor 1 2 na/*.txt > 1skip2grams_in_non_aa.txt
    % ngram_diff 1skip2grams_in_aa 1skip2grams_in_na > 1skip2grams_in_aa-non_aa.txt

Next, we extract attributes from ASCII art files and non-ASCI art files, 
and get an attribute file 'merged.arff' as follows.

    % rlsksng_attr_extractor arff 6 1 1skip2grams_in_aa-non_aa.txt asciiart aa/*.txt > aa.arff
    % rlsksng_attr_extractor arff 6 1 1skip2grams_in_aa-non_aa.txt non_asciiart na/*.txt > na.arff
    % arff_merger aa.arff na.arff > merged.arff

Then we create a model 'RLSKsNg_W6.model' which is a decision tree implemented in Java as follows.

    % j48_dt_maker merged.arff RLSKsNg_W6.model

When you extract ASCII art objects using the model 'RLSKsNg_W6.model', type as follows.

    % rlsksng_aa_extractor j48 RLSKsNg_W6.model 6 1skip2grams_in_aa-non_aa.txt text_with_aa.txt