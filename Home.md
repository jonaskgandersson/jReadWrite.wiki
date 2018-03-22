# jReadWrite
Credit to [Tony Wilk](https://www.codeproject.com/Members/tonywilk)

## Introduction
jReadWrite is an Mbed library composed of [jWrite]( https://github.com/jonaskgandersson/jWrite) and [jRead](https://github.com/jonaskgandersson/jRead).

**jWrite** is a simple way of writing JSON to a char buffer in C, directly from native variables. It manages the output buffer so you don't overrun, it handles all the fiddly quotes, brackets and commas and reports where you have tried to create invalid JSON.

**jRead** is a simple in-place JSON element reader, it maintains the input JSON as unaltered text and allows queries to be made on it directly. Written in C, jRead is small, fast and does not allocate any memory - making it an ideal choice for embedded applications or those cases where all you want is to read a few values from a chunk of JSON without having to learn a large API and have your program generate lots of interlinked structures to represent the JSON.