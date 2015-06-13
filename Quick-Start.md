# Compile
Install [gradle](https://gradle.org/) if you do not have gradle.

Then type the following command. It will compile Java files and assemble a jar file and script files in the 'build' directory. 

    % gradle build

# Run examples

    % ./build/bin/rls_aa_extractor j48 examples/model/RLS_W6.model 6 examples/text/008.txt
    % ./build/bin/rlsng_aa_extractor j48 examples/model/RLSNg_W4.model examples/ngrams/2grams_in_aa-non_aa.txt 4 examples/text/008.txt


    % ./build/bin/rls_aa_extractor j48 examples/model/RLS_W6.model 6 examples/text/008.txt | ./build/bin/aa_printer examples/text/008.txt
    % ./build/bin/rlsng_aa_extractor j48 examples/model/RLSNg_W4.model examples/ngrams/2grams_in_aa-non_aa.txt 4 examples/text/008.txt | ./build/bin/aa_printer examples/text/008.txt


