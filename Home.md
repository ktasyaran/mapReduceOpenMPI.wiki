# Description

# Implementation

# Input/Output Format

Input file is tokenized version of text file. Output file consists of word and its corresponding occurrence in each line in lexicographical order.

Example commands (Both compile and run):

Compile:

mpicc code.c -o executable_name

Run:

mpirun -np 3 ./executable_name tokenized_speech output_file

mpirun --oversubscribe -np 7 ./executable_name tokenized_speech output_file (Sometimes it may be required)

# Testing

To test results, run MPITest.py file with argument type described above. It prints result to the console whether true or false.

Example commands:

./MPITest.py input_file example_output_file generated_output_file_by_user

python MPITest.py input_file example_output_file generated_output_file_by_user