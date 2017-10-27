# Intro
I originally made this script while taking a class in computer security.  In my coursework I was often asked to run a Linux command several times using various different options and to see what changed with different settings.  
In order to make this easier, I wrote a quick python script that would take the various options asked for, and run the command several times using those options. 
This program is based on that original utility.

***

# Usage
## Example:
`python3 bashForEach.py --cmd "openssl dgst -{1} {0}" --args testFile.txt testFile2.txt --args sha256 sha512 --combos`
## Result
`> openssl dgst -sha256 testFile.txt`

`SHA256(testFile.txt)= ca8779162c2647aa0572bd849c3f624320069bb37977da336592d84b6df3eafb`

`> openssl dgst -sha512 testFile.txt`

`SHA512(testFile.txt)= bc1fe8e1b4f3865dc4d5cbd65a9809469d5661db500d264f81299d49f2c9da106fb69b1dbe762490f1d77de276ffdcd299cb454915bb6649d63b250e1927eb6a`

`> openssl dgst -sha256 testFile2.txt`

`SHA256(testFile2.txt)= 12d51a88220116b063986d5929dafd6158f3c7d8bb02e010515990760406075e`

`> openssl dgst -sha512 testFile2.txt`

`SHA512(testFile2.txt)= e7dbc497f9a230d6f6da49d4ae95275a8756bd2e2e41af5421e77ff570464185397b51d26b7c1ba1284f5d04e55f9059b2259878312ef0f40ad5e7bf4d4bced2`

### Notes:
For this example, the --combos flag is used.  For the combos flag, the program takes each list of arguments and runs every possible combination of those arguments with the provided command.  In this example, each file is ran through each hash algorithm to produce multiple hashes per algorithm, per file.  