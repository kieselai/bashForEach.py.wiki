# Tips:  
###1. Add a bin directory in your home folder and add a script with the following:
\#!/bin/sh
python /home/USER/bin/forEach.py "$@"

###2. Copy the forEach.py script to the same directory

###3. Add an alias to your .bashrc file like so:
alias forEach='/home/USER/bin/forEach'

#Usage: 
Ex:
forEach -cmd "rm {0}" -args fileOne.txt fileTwo.pdf fileThree.conf
### Result: 

rm fileOne.txt 

rm fileTwo.txt 

rm fileThree.conf 


Ex: 
forEach -cmd "openssl dgst -{1} {0}" -args fileOne.txt fileTwo.txt -args sha256 sha512
### Result

openssl dgst -sha256 fileOne.txt

openssl dgst -sha512 fileOne.txt

openssl dgst -sha256 fileTwo.txt

openssl dgst -sha512 fileTwo.txt


#Notes:
For each set of arguments, every possible combination of those arguments is ran.  So for the last example, each file is ran through each hash algorithm to produce multiple hashes per algorithm, per file.  