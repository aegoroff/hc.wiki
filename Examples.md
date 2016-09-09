Calculate SHA1 hash of string 123
```
hc.exe sha1 -s 123
```

Calculate SHA1 hash of a file
```
hc.exe sha1 -f file.txt
```

Calculate SHA1 hash of the part of the file (the first kilobyte)
```
hc.exe sha1 -f file.txt -z 1024
```

Calculate SHA1 hash of the part of the file (one kilobyte skiping the first 512 bytes)
```
hc.exe sha1 -f file.txt -z 1024 -q 512
```

Validate file using it's SHA1 hash
```
hc.exe sha1 -f file.txt -m 8BD7954C40C1E59A900F71EA3A266732609915B1
```

Calculate SHA1 of all files in c:\dir directory
```
hc.exe sha1 -d c:\dir
```

Calculate SHA1 of all files in c:\dir directory including all it's subdirectories
```
hc.exe sha1 -r -d c:\dir
```

Calculate SHA1 of all files in c:\dir directory and output results in checksum file format
```
hc.exe sha1 -d c:\dir --checksumfile
```

Calculate SHA1 of all files in c:\dir directory and save results to dir.sha1 in checksum file format
```
hc.exe sha1 -d c:\dir --checksumfile -o dir.sha1
```

Calculate CRC32 of all files in c:\dir directory and save results to dir.sfv in SFV format
```
hc.exe crc32 -d c:\dir --sfv -o dir.sfv
```

Calculate SHA1 of all exe files in c:\dir directory
```
hc.exe sha1 -d c:\dir -i *.exe
```

Calculate SHA1 of all files in c:\dir directory excluding files with tmp extension
```
hc.exe sha1 -d c:\dir -e *.tmp
```

Calculate SHA1 of all exe and dll files in c:\dir directory
```
hc.exe sha1 -d c:\dir -i *.exe;*.dll
```

Calculate SHA1 of all exe files in c:\dir directory excluding files beginning with bad
```
hc.exe sha1 -d c:\dir -i *.exe -e bad*
```

Searching file on C:\ drive using known SHA1 hash
```
hc.exe sha1 -d c:\ -r -h 8BD7954C40C1E59A900F71EA3A266732609915B1
```

Restore string by it's SHA1 hash using default dictionary
```
hc.exe sha1 -с -m 40BD001563085FC35165329EA1FF5C5ECBDBBEEF
```

Same as above but simplier (switch -c not required if only -m or -b option specified)
```
hc.exe sha1 -m 40BD001563085FC35165329EA1FF5C5ECBDBBEEF
```

Same as above (restore string by SHA1 hash) but hash in Base64 form
```
hc.exe sha1 -с -b QL0AFWMIX8NRZTKeof9cXsvbvu8=
```

Restore string by it's SHA1 hash using user defined dictionary
```
hc.exe sha1 -с -m 40BD001563085FC35165329EA1FF5C5ECBDBBEEF -a 0123456789
```

Restore string by it's SHA1 hash using user defined dictionary short form (only digits)
```
hc.exe sha1 -с -m 40BD001563085FC35165329EA1FF5C5ECBDBBEEF -a 0-9
```

Restore string by it's SHA1 hash using user defined dictionary short form (low case latin letters)
```
hc.exe sha1 -с -m 40BD001563085FC35165329EA1FF5C5ECBDBBEEF -a a-z
```

Restore string by it's SHA1 hash using user defined dictionary short form (digits, upper and low case latin letters)
```
hc.exe sha1 -с -m 40BD001563085FC35165329EA1FF5C5ECBDBBEEF -a 0-9a-zA-Z
```

Restore string by it's SHA1 hash using user defined dictionary and string to restore min and max length
```
hc.exe sha1 -с -m 40BD001563085FC35165329EA1FF5C5ECBDBBEEF -a 0123456789 -n 2 -x 6
```

Test performance SHA1 using default dictionary
```
hc.exe sha1 -p
```

Test performance using user defined dictionary short form (only digits)
```
hc.exe sha1 -p -a 0-9
```

Calculate SHA1 hash of string 123
```
hc.exe -C "for string '123' do sha1;"
```

Calculate MD5 hash of a file
```
hc.exe -C "for file f from 'file.txt' do md5;"
```

Calculate SHA384 hash of the part of the file (the first kilobyte)
```
hc.exe -C "for file f from 'file.txt' let f.limit = 1024 do sha384;"
```

Calculate SHA256 hash of the part of the file (one kilobyte skiping the first 512 bytes)
```
hc.exe -C "for file f from 'file.txt' let f.limit = 1024, f.offset = 512 do sha256;"
```

Validate file using it's MD4 hash
```
hc.exe -C "for file f from 'file.txt' let f.md4 = 'C58CDA49F00748A3BC0FCFA511D516CB' do validate;"
```

Calculate SHA512 of all files in c:\dir directory
```
hc.exe -C "for file f from dir 'c:\dir' do sha512;"
```

Calculate Whirlpool of all files in c:\dir directory including all it's subdirectories
```
hc.exe -C "for file f from dir 'c:\dir' do whirlpool withsubs;"
```

Calculate CRC32 of all exe files in c:\dir directory
```
hc.exe -C "for file f from dir 'c:\dir' where f.name ~ '.*exe$' do crc32;"
```

Calculate MD5 of all files in c:\dir directory excluding files with tmp extension
```
hc.exe -C "for file f from dir 'c:\dir' where f.name !~ '.*tmp$' do md5;"
```

Calculate MD5 of all exe and dll files in c:\dir directory
```
hc.exe -C "for file f from dir 'c:\dir' where f.name ~ '.*exe$' or f.name ~ '.*dll$' do md5;"
```

Calculate MD5 of all exe files in c:\dir directory excluding files beginning with bad
```
hc.exe -C "for file f from dir 'c:\dir' where f.name !~ '^bad.*' do md5;"
```

Searching file on C:\ drive using known MD4 hash
```
hc.exe -C "for file f from dir 'c:\' where f.md4 == 'C58CDA49F00748A3BC0FCFA511D516CB' do find withsubs;"
```

Restore string by it's MD4 hash using default dictionary
```
hc.exe -C "for string s from hash '3689CA24BF71B39B6612549D87DCEA68' do crack md4;"
```

Restore string by it's MD4 hash using user defined dictionary
```
hc.exe -C "for string s from hash '3689CA24BF71B39B6612549D87DCEA68' let s.dict = '0123456789' do crack md4;"
```

Restore string by it's MD4 hash using user defined dictionary short form (only digits)
```
hc.exe -C "for string s from hash '3689CA24BF71B39B6612549D87DCEA68' let s.dict = '0-9' do crack md4;"
```

Restore string by it's MD4 hash using user defined dictionary short form (low case latin letters)
```
hc.exe -C "for string s from hash '3689CA24BF71B39B6612549D87DCEA68' let s.dict = 'a-z' do crack md4;"
```

Restore string by it's MD4 hash using user defined dictionary short form (digits, upper and low case latin letters)
```
hc.exe -C "for string s from hash '3689CA24BF71B39B6612549D87DCEA68' let s.dict = '0-9a-zA-Z' do crack md4;"
```

Restore string by it's MD4 hash using user defined dictionary and string to restore min and max length
```
hc.exe -C "for string s from hash '3689CA24BF71B39B6612549D87DCEA68' let s.dict = '0123456789', s.min = 2, s.max = 6 do crack md4;"
```

Using queries' files

Create text file queries.hq with the following content for example:
```
# string query - this is comment
for string '123' 
do sha1;

# file query  - this is comment
for file f 
from dir 'c:\dir' 
where f.name !~ '^bad.*' 
do md5;
```
Then run compiler using this file:
```
hc.exe -F queries.hq
```
Two queries from the file will be executed


## Variables usage

Variables are very useful so as not to duplicate same data in different queries. Example:
```
# query that calculates md5 and sha1 for some files in a directory

let p = 'c:\dir';
let mask = '^bad.*';

for file f 
from dir p 
where f.name !~ mask 
do md5;

for file f 
from dir p 
where f.name !~ mask 
do sha1;
```