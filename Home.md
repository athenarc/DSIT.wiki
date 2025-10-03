* Access to [gdrive](https://drive.google.com/drive/folders/1IXWfPvmvas7BWhfDrrRjbjpzJTAlYMf-?usp=sharing) to DOWNLOAD lecture material. 
* Access to [gdrive](https://drive.google.com/drive/folders/1vEso4MEIy6KsPKy2D2hIPy7Ywwm-gV-e?usp=sharing) to UPLOAD lecture material. 


**EXERCISE 3**

Write a Python script to perform the following tasks on the strings:
 
String1 (it is one long string!)
-CAGGTGGTGATGGCGGAAAGGTCACACCCGAACACATCCCGAACTCGGAAGTTAAGCTTTCCAGCGCCGATG-GTAGTTGG--GGGTTTCCCCCTGCGAGAGTAGGACGTTGCCGGGCAACGGCGGTCATAGCGGTGGGGAAACGCCCGGTCCCATCCCGAACCCGGAAGCTAAGCCCACCAGCGCCGATG-GTACTGCACTC-GTGAGGGTGTGGGAGAGTAGGACGCCGCCGGACGCTGGCGACCATAGCAAGAGTGAACCACCTGATCCCTTCCCGAACTCAGAAGTGAAACCTCTTCGCGCTGATG-GTAGTGNGG-GT-GTA-CCCATGTGA-AGTAAGTCATCGCCAGCTGTCGGTGGTCATTGCGGAGGGGGAACGCCCGGTCCCATCCCGAACCCGGAAGCTAAGCCCTCCAGCGCCGATG-GTACTGCACTC-GCCAGGGTGTGGGAGAGTAGGTCGCCGCCGACA
 
String2 (it is another one long string!)
--CAGGTGTGATGGCGGAAAGGTCACACCCGAACACATCCCGAACTCGGAAGTTAAGCTTTCCAGCGCCGATG-GTAGTTGG--GGGTTTCCCCCTGCGAGAGTAGGACGTTGCCGGGCAACGGCGGTCATAGCGGTGGGGAAACGCCCGGTCCCATCCCGAACCCGGAAGCTAAGCCCACCAGCGCCGATG-GTACTGCACTC-GTGAGGGTGTGGGAGAGTAGGACGCCGCCGGACGC-TGGCGACCATAGCAAGAGTGAACCACCTGATCCCTCCCGAACTCAGAAGTGAAACCTCTTCGCGCTGATG-GTAGTGNGG-GT--TA-CCCATGTGAGAGTAAGTCATCGCCAGCTGTCGGTGGTCATTGCGGAGGGGGAACGCCCGGTCCCATCCCGAACCCGGAAGCTAAGCCCTCCAGCGCCGATG-GTACTGCACTC-GCCAGGGTGTGGGAGAGTAGGTCGCCGCCGACA
 
1. Create a new notebook, giving the name: EX3-YourLastName-YourFirstName (e.g., EX3-THEODORE-DALAMAGAS.
2. Calculate the base occurrence frequency, per string. The strings contain bases ("A", "G", "T", "C"), but also contain errors (e.g., characters which are not A, G, T, C). You should use a dictionary to store key/value pairs, i.e., one key per base, with value to be the frequence of occurrence. An example of the output should be like (note that these are not the results!):

TOTAL BASES FOR STRING 1: 100, ERRORS: 5, "A": 45, "G": 25, "T": 15, "C": 10.
...


3. Calculate the number of mismatches. E.g., the two strings, in the 2nd character they have mismatch. The same in the 3rd character. However, in the 5th character they do not have a mismatch. Print the number of mismatches for each string.