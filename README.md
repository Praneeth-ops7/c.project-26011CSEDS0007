# c.project-26011CSEDS0007
Two-File Line Comparator (C)

A simple, beginner-friendly C program that compares two text files line by line using fopen, fgets, and strcmp. It reports line numbers where contents differ (printing both lines) and detects if either file has extra trailing lines.

Features

Opens two text files (file1.txt and file2.txt) simultaneously using fopen.

Reads matching lines in a loop using fgets.

Compares corresponding lines with strcmp.

Prints the line number and both lines whenever a difference is found.

Detects and prints extra trailing lines if one file is longer than the other.

Reports when both files are identical.

Requirements

A C compiler such as gcc (or an IDE like Code::Blocks / Dev-C++).

Two text files named file1.txt and file2.txt in the same directory as the executable.

How to Compile and Run

Save the source code as compare.c.

Create file1.txt and file2.txt in the same folder.

Compile the program:

gcc compare.c -o compare

Run the executable:

./compare

On Windows:

compare.exe

Example Usage

Input

file1.txt

Hello world
C programming is fun
Apples are red
End of common text

file2.txt

Hello world
C programming is easy
Apples are red
End of common text
Extra line five
Extra line six

Output

Line 2 differs:
  file1.txt: C programming is fun
  file2.txt: C programming is easy
Line 5: file2.txt has extra line -> Extra line five
Line 6: file2.txt has extra line -> Extra line six

If both files match completely:

Both files are identical.

Limitations

The default line buffer size is 200 characters (char line1[200], line2[200]). Lines longer than 199 characters will be split across multiple reads.

Comparisons are exact and case-sensitive, including trailing spaces and newline characters.

License

This project is open source and free to use for learning and personal projects.
