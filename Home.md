# Welcome to the Randomizer wiki!

This program takes an input file, shuffles the line order randomly, and outputs the reordered file into a new file.

This shuffle program does not store the file contents in memory. Instead, it only stores the file pointers corresponding to the start of each line. Thus, making it feasible to shuffle large text files on memory constrained systems.

Compiling:

    make clean && make

Usage:

    ./randomizer -f <file name> -o <output file name> [-i <iterations>]

Example:

    $ cat test.txt 
    1
    2
    3
    4
    5
    6
    7
    8
    9
    10
    $ ./randomizer -f test.txt -o test-out.txt
    $ cat test-out.txt 
    8
    9
    10
    1
    5
    6
    7
    4
    2
    3
    $ # Verify two files
    $ sort test.txt > 1
    $ sort test-out.txt > 2
    $ diff 1 2
    $ echo $?
    0
    $ 

