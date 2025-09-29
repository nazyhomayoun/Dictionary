# Dictionary (C)

## Description
This project implements a **dictionary** data structure in C using a **hash table** with linked lists for collision handling. It provides basic dictionary functionalities such as loading a word list, checking if a word exists, and unloading the dictionary from memory.

The hash table uses a **DJB2-based hash function** to map words to buckets and efficiently supports word lookups.

## Features
- Load a dictionary file into memory.
- Check if a word exists in the dictionary (case-insensitive).
- Count the total number of words loaded.
- Unload dictionary from memory to free resources.
- Handles collisions using linked lists.

## How to Compile and Run
1. Compile the source files (example using gcc/MinGW):
```bash
gcc dictionary.c main.c -o bin/dictionary.exe

2. Run the program:
bin\dictionary.exe

3. The program will load a dictionary file (e.g., dictionary.txt) and allow word checks.
```

## Code Structure:

dictionary.c — Implementation of dictionary functions (load, check, unload, hash, etc.).

dictionary.h — Header file declaring dictionary constants, structs, and function prototypes.

main.c — Example driver program (if provided).
