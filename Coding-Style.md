## Be a good person
If it doesn't compile, DO NOT COMMIT.

## Indentation
Tabwidth: 4, use spaces.

## Kick Assembler scopes
No scopes in KickAsm unless absolutely necessary. 

## Avoid UglyCase
For labels, variable names, file names, etc, use all-lowercase. Use underscores if necessary. Not UglyCase.

## Directory Structure
> .
> ├── LICENSE
> ├── README.md
> ├── bin
> │   ├── index.sym
> │   ├── index.vs
> │   ├── index_BuildLog.txt
> │   └── index_Compiled.prg
> ├── index.asm
> └── src
>     ├── fx
>     │   ├── colorwash_data.asm
>     │   └── colorwash_sub.asm
>     ├── init
>     │   ├── clearscreen_init.asm
>     │   ├── statictext_data.asm
>     │   └── statictext_init.asm
>     ├── main.asm
>     └── res
>         ├── jeff_donald.sid
>         └── load_resources.asm