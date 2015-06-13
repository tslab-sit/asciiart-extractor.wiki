# Compile
Install [gradle](https://gradle.org/) if you do not have gradle.

Then type the following command. It will compile Java files and assemble a jar file and script files in the 'build' directory. 

    % gradle build

# Run examples
The following command will find ASCII art object in the file 'examples/text/008/txt'.

    % ./build/bin/rls_aa_extractor j48 examples/model/RLS_W6.model 6 examples/text/008.txt
    1,1,4

The output '1,1,4' means as follows.
* The first number '1' is the number of ASCII art objects found in the text.
* The second number '1' is the starting line number of the found ASCII art.
* The third number '4' is the end line number of the found ASCII art.

We can print the extracted ASCII art object using the command 'aa_printer' as follows.

    % ./build/bin/rls_aa_extractor j48 examples/model/RLS_W6.model 6 examples/text/008.txt | ./build/bin/aa_printer examples/text/008.txt
    1,4
    -----------------------------------
    　　　　　 ﾊ,,ﾊ　　ﾊ,,ﾊ 
    　 ぃょぅ( =ﾟωﾟ)(ﾟωﾟ= )ぃょぅ 
    　　　　　 ﾟTﾟ _)～ﾟTﾟ _)～ 
    　　　　　　ﾟ￣ﾟ　　ﾟ￣ﾟ 
    -----------------------------------

In the next example, we use another ASCII art extractor.

    % ./build/bin/rlsng_aa_extractor j48 examples/model/RLSNg_W4.model examples/ngrams/2grams_in_aa-non_aa.txt 4 examples/text/008.txt
    1,1,4

We can print the extracted ASCII art object using the command 'aa_printer' as follows.

    % ./build/bin/rlsng_aa_extractor j48 examples/model/RLSNg_W4.model examples/ngrams/2grams_in_aa-non_aa.txt 4 examples/text/008.txt | ./build/bin/aa_printer examples/text/008.txt
    1,4
    -----------------------------------
    　　　　　 ﾊ,,ﾊ　　ﾊ,,ﾊ 
    　 ぃょぅ( =ﾟωﾟ)(ﾟωﾟ= )ぃょぅ 
    　　　　　 ﾟTﾟ _)～ﾟTﾟ _)～ 
    　　　　　　ﾟ￣ﾟ　　ﾟ￣ﾟ 
    -----------------------------------


