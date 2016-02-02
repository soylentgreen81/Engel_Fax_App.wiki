# Message formats
All messages are encoded in ASCII characters inside a sms-message. 
There are _prefix based_ and _binary_ message formats. The prefix based formats can contain a message text which is entered via the apps homescreen. Binary messages are composed by the paint activity. This document lists all available prefixes and describes the binary format.


## Prefix based messages
This format just uses simple prefixes and can be sent together with a standard sms text. The prefix must be the first characters in the message (hence the name^^) The app will show you a live preview containing the entered text before sending it over the air.


## Ascii Art
| Prefix /Index | Name          | 
| ------------- |---------------| 
|#AA            |einhorn2.txt   |
|#Aa            |einhorn.txt    |
|#AB            |batman.txt     |
|#Ab            |bolizei.txt    |
|#AC            |cat.txt        |
|#Ac            |christmas.txt  |
|#AE            |elephant       |
|#Ae            |eule.txt       |
|#AF            |face.txt       |
|#Af            |faschistan1.txt|
|#Ag            |gammler.txt    |
|#AP            |partybot.txt   |
|#Ap            |party.txt      |
|#AR            |roflkopter.txt |
|#AT            |teletubbie.txt |
|#AX            |penis.txt      |
|#Ax            |penis2.txt     |

## Cowsay
| Prefix /Index | Name          | 
| ------------- |---------------| 
|#CB            |bong           | 
|#Cb            |bunny          | 
|#CC            |small          | 
|#CE            |elephant       | 
|#CH            |hellokitty     | 
|#CK            |koala          | 
|#CL            |luke-koala     | 
|#CM            |milk           | 
|#CR            |ren            | 
|#CS            |stimpy         | 
|#Cs            |sheep          | 
|#CT            |tux            | 
|#CV            |vader-koala    | 

## Figlet fonts
Unlike the cowsay and ascii art prefixes, the figlet font styles the message itself in an ascii art font. Be aware that even short messages can become rather long!

| Prefix /Index | Name          | 
| ------------- |---------------| 
|#F3            |banner3-D      | 
|#FC            |contessa       | 
|#Fc            |cybermedium    | 
|#FI            |isometric4     | 
|#FL            |larry3d        | 
|#FM            |mini           | 
|#FS            |short          | 
|#Fs            |straight       | 


## Bitmap messages (Engel Daten Format EDF)
EDF messages are basically 2bit bitmaps with a fixed width of 24 characters (determined by the printer in the receiving server). 
They start with the prefix #P immediately followed by a 4 character alphabet. Then the actual bitmap follows in a base64 encoded form. This way a 24x18 bitmap can be encoded into a single sms message. While the app currently dictates that size, there should not be a problem to send shorter or longer bitmaps.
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
