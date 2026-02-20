Password are found in /etc/passwd and /etc/shadow

Shadow file format  
$6$rounds=1000$hashexample$passwordafterhash

The $6$ is a prefix used to determine the type of encryption, with $6$ being for SHA-512

Unshadowing merged password and shadow information to allow password crackers to process.
This can be done using the code below

unshadow /etc/passwd /etc/shadow > unshadowed.txt

Cracking with john
john –wordlist=wordlist.txt unshadowed.txt


Cracking with hashcat
Hashcat -m 1800 -a 0 -o outputfile.txt unshadowed.txt wordlist.txt

-m 1800 specifies SHA-512
-o specifies an output file
-a 0 sets attack mode to dictionary attack

