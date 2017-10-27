# Intro
I originally made this script while taking a class in computer security.  In my coursework I was often asked to run a Linux command several times using various different options and to see what changed with different settings.  
In order to make this easier, I wrote a quick python script that would take the various options asked for, and run the command several times using those options. 
This program is based on that original utility.

***

# Usage
## Example:
`python3 bashForEach.py --cmd "openssl dgst -{1} {0}" --args testFile.txt testFile2.txt --args sha256 sha512 --combos --verbose`
## Result
_Sorry!  A little hard to see unless you open the image in a new tab or zoom in!_
![Combo Example](https://drive.google.com/uc?id=0Bx5ToeN08zKxQTlDQjBWX1hTRE0)
### Notes:
For this example, the --combos flag is used.  For the combos flag, the program takes each list of arguments and runs every possible combination of those arguments with the provided command.  In this example, each file is ran through each hash algorithm to produce multiple hashes per algorithm, per file.  