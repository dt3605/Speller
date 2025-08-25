Filter More

This is one of the projects of the CS50x course.
The goal is to implement a program that applies different filters to BMP images.

What it does
The program can apply the following filters to BMP images:

Grayscale → Converts the image to black and white shades.
Reflect → Mirrors the image horizontally.
Blur → Applies a simple blur effect to the image.
Edges → Detects edges using the Sobel operator.

How to use
Compile the code
make filter

Run the program
./filter -g input.bmp output.bmp
./filter -r input.bmp output.bmp
./filter -b input.bmp output.bmp
./filter -e input.bmp output.bmp

-g → Grayscale
-r → Reflect
-b → Blur
-e → Edges

Example
./filter -e images/yard.bmp out.bmp
This will detect edges in yard.bmp and save the result as out.bmp.

About

This project is part of CS50x — Introduction to Computer Science by Harvard University.
It practices concepts such as:

Working with structs and arrays in C
Manipulating pixel data in BMP files
Using loops and conditionals for image processing

Project by Davi Teodoro
