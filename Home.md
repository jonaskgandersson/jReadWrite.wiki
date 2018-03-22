# jReadWrite
Credit to [Tony Wilk](https://www.codeproject.com/Members/tonywilk)

## Introduction
jReadWrite is an Mbed library composed of [jWrite]( https://github.com/jonaskgandersson/jWrite) and [jRead](https://github.com/jonaskgandersson/jRead).

**jWrite** is a simple way of writing JSON to a char buffer in C, directly from native variables. It manages the output buffer so you don't overrun, it handles all the fiddly quotes, brackets and commas and reports where you have tried to create invalid JSON.

**jRead** is a simple in-place JSON element reader, it maintains the input JSON as unaltered text and allows queries to be made on it directly. Written in C, jRead is small, fast and does not allocate any memory - making it an ideal choice for embedded applications or those cases where all you want is to read a few values from a chunk of JSON without having to learn a large API and have your program generate lots of interlinked structures to represent the JSON.

## Using the Code 
### jWrite
Jumping straight in:
```c
struct jWriteControl jwc;
jwOpen( &jwc, buffer, buflen, JW_OBJECT, JW_PRETTY );  // open root node as object
jwObj_string( &jwc, "key", "value" );                  // writes "key":"value"
jwObj_int( &jwc, "int", 1 );                           // writes "int":1
jwObj_array( &jwc, "anArray");                         // start "anArray": [...] 
    jwArr_int( &jwc, 0 );                              // add a few integers to the array
    jwArr_int( &jwc, 1 );
    jwArr_int( &jwc, 2 );
jwEnd( &jwc );                                         // end the array
err= jwClose( &jwc );                                  // close root object - done
```

which results in:
```c
{
    "key": "value",
    "int": 1,
    "anArray": [
        0,
        1,
        2
    ]
}
```
The output is prettyfied (it's an option) and has all the { } [ ] , : " characters in the right place.

#### To Be, or Not To Be, GLOBAL
For many applications it is a lot simpler to have one global (static) instance of a structure which can be used for jWrite, it makes the API calls easy to type in - you don't have to supply a reference every time.

The above example with JW_GLOBAL_CONTROL_STRUCT set to true in mbed_lib.json:
```c
jwOpen( buffer, buflen, JW_OBJECT, JW_PRETTY );  // open root node as object
jwObj_string( "key", "value" );                  // writes "key":"value"
jwObj_int( "int", 1 );                           // writes "int":1
jwObj_array( "anArray");                         // start "anArray": [...] 
    jwArr_int( 0 );                              // add a few integers to the array
    jwArr_int( 1 );
    jwArr_int( 2 );
jwEnd();                                         // end the array
err= jwClose();                                  // close root object - done
```
However, that is not very flexible and does not allow for multiple uses of jWrite functions at the same time.