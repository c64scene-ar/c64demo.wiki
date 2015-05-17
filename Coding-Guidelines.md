## Be a good person
If it doesn't compile, DO NOT COMMIT.

## KickAssembler
Compile with kickassembler!
### Kick Assembler notes
No Kick Asssember scopes unless absolutely necessary. 

If you can do something faster in asm than using a kick assembler macro, benchmark and use pure asm.

## Indentation
Tabwidth: 4, use spaces.

## Avoid UglyCase
For labels, variable names, file names, etc, use all-lowercase. Use underscores if necessary. Not UglyCase.

## Directory Structure
The directory tree is divided with the following structure:

* src/ 
  * index.asm     includes all asm files in the right order.
  * main.asm   calls initialization routines and orchestrates the whole thing
  * fx/           contains effect related asm files
  * fx/effect_name_data.asm contains tables used by effect_name_sub.asm
  * fx/effect_name_sub.asm contains implementation for the effect effect_name
  * init/ contains initialization related asm files
  

