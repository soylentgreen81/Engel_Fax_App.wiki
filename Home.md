# Message formats
All messages are encoded in ASCII characters inside a sms-message. 
There are _prefix based_ and _binary_ message formats. The prefix based formats can contain a message text which is entered via the apps homescreen. Binary messages are composed by the paint activity. This document lists all avaiable prefixes and describes the binary format.


## Ascii Art, Cowsay and Figlet Messages
| Prefix /Index | Name          | 
| ------------- |---------------| 
|AA             |einhorn2.txt   |
|Aa             |einhorn.txt    |
|AB             |batman.txt     |
|Ab             |bolizei.txt    |
|AC             |cat.txt        |
|Ac             |christmas.txt  |
|AE             |elephant       |
|Ae             |eule.txt       |
|AF             |face.txt       |
|Af             |faschistan1.txt|
|Ag             |gammler.txt    |
|AP             |partybot.txt   |
|Ap             |party.txt      |
|AR             |roflkopter.txt |
|AT             |teletubbie.txt |
|AX             |penis.txt      |
|Ax             |penis2.txt     |

## Bitmap messages (Engel Daten Format EDF)
EDF messages are basically 2bit bitmaps with a fixed width of 24 characters (determined by the printer in the receiving server). 
They start with the prefix #P immediatly followed by a 4 character alphabet. The actual bitmap follows directly in a base64 encoded form. This way a 24x18 bitmap can be encoded into a single sms message. While the app currently dictates that size, there should not be a problem to send shorter or longer bitmaps.
The binary bitmap data is little endian encoded.

Given the following alphabet (position and binary are determined by the position in the alphabet array)

| Character     | Position | Binary|
| ------------- | ---------| ------|
| A             | 0        | 00    |
| B             | 1        | 01    |
| C             | 2        | 10    |
| D             | 3        | 11    |

The bitmap 
```
AABCD
```

would result in the following binary data
```
00 00 01 10 11
```

Please note that there are no "line breaks" necessary, since the line width is fixed at 24 characters (24 times 2 bits -> 6 byte)

The message would be encoded as
```
#PABCDBsA=
```
Where #P is the prefix part, ABCD is the alphabet and BsA= the base64 representation of 00 00 01 10 11

The app uses this default alphabet:

| Character     | Position | Binary|
| ------------- | ---------| ------|
| _whitespace_  | 0        | 00    |
| .             | 1        | 01    |
| +             | 2        | 10    |
| #             | 3        | 11    |
