# Implementation-of-an-inverted-search-database-using-linked-lists-in-C.
c, data-structures, linked-list, file-handling, inverted-search, database

## Overview
This project implements an inverted search database using C programming. It reads multiple text files, extracts words, and creates a database that stores the occurrence count of each word in different files.

The project uses linked lists and file handling concepts to organize and manage the database efficiently.

## Features
- Accepts multiple input text files through command-line arguments.
- Checks whether the input files exist.
- Detects duplicate filenames.
- Creates a linked list to maintain the input files.
- Reads files character by character.
- Extracts words and converts them into lowercase.
- Maintains word frequency for each file.
- Uses dynamic memory allocation to create database nodes.
- Handles memory allocation and file-reading errors.

## Project Structure

```text
Inverted-Search/
│
├── main.c
├── create_db.c
├── types.h
└── README.md
```

## Data Structures Used

**1. File List (Flist)**

Maintains the list of input filenames.

**2. Word List (Wlist)**

Stores unique words along with the number of files in which each word appears.

**3. File Table (FileTable)**

Stores filenames and the occurrence count of each word in the respective file.

## Concepts Used
- C Programming
- Structures
- Singly Linked Lists
- Pointers
- Dynamic Memory Allocation (`malloc` and `free`)
- File Handling (`fopen`, `fgetc`, `fclose`)
- Command-Line Arguments
- String Handling
- Character Handling

## Compilation

Compile the program using GCC:

```bash
gcc main.c create_db.c -o inverted_search
```

## Execution

Pass the input text files as command-line arguments:

```bash
./inverted_search file1.txt file2.txt file3.txt
```

Example:

```bash
./inverted_search file1.txt file2.txt
```

The program validates the input files, creates a file linked list, and builds the inverted database.

## Learning Outcomes
- Understanding linked-list implementation and manipulation.
- Understanding file handling in C.
- Learning how to organize data using multiple linked lists.
- Understanding dynamic memory allocation.
- Implementing word extraction and frequency counting.

## Author
Ardra S Mohan
