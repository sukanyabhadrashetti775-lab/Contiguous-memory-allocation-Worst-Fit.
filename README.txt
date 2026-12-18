WORST FIT MEMORY ALLOCATION
Operating Systems (1BCS304) - CCA Project

PROJECT DESCRIPTION
This project simulates contiguous memory allocation using the Worst Fit
memory allocation algorithm.

The program:
- Reads the number and sizes of memory blocks.
- Reads the number and sizes of process requests.
- Selects the largest available block that can accommodate each process.
- Updates the remaining free space after allocation.
- Displays whether each process was allocated.
- Displays the remaining free space in every block.

FILES
worst_fit.c  - C source code for the Worst Fit memory allocation program.
README.txt   - Project information and execution instructions.

REQUIREMENTS
- GCC compiler (MinGW/GCC on Windows).
- Visual Studio Code (recommended editor).
- C/C++ extension in VS Code (optional, for editor support).

HOW TO OPEN IN VISUAL STUDIO CODE
1. Download both files into the same project folder.
2. Open Visual Studio Code.
3. Select File > Open Folder and choose the project folder.
4. Click worst_fit.c in the Explorer panel to open the C source code.

HOW TO COMPILE AND RUN
Open the VS Code terminal (Terminal > New Terminal).

For GCC on Windows:
    gcc worst_fit.c -o worst_fit.exe
    .\worst_fit.exe

For Linux/macOS:
    gcc worst_fit.c -o worst_fit
    ./worst_fit

INPUT FORMAT
Enter:
1. Number of memory blocks.
2. Size of each memory block.
3. Number of processes.
4. Size of each process.

EXAMPLE INPUT
Number of memory blocks: 5
Memory block sizes: 100 500 200 300 600
Number of processes: 4
Process sizes: 212 417 112 426

The program displays the allocation status and final remaining free space
for each memory block.

ALGORITHM
For each process, the program scans all current free blocks and chooses
the largest block that is large enough. It allocates the process to that
block and subtracts the process size from the block's remaining size.
If no suitable block is found, the process is marked as Not Allocated.

LIMITATIONS MENTIONED IN THE REPORT
- The arrays have a fixed capacity of 20 elements.
- Input is assumed to contain valid positive integers.
- Process deallocation, memory compaction, and merging of adjacent free
  areas are not implemented.

NOTE
The C source code in worst_fit.c has been transcribed from Section 5.1
of the supplied report. The source code logic has not been intentionally
modified.
