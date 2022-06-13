# Description

A toy Virtual Machine with a high-order language compiler.

Successor to [jeff-vm-lang-2](https://github.com/jeffreymanzione/jeff-vm-lang-2).

Influenced by: _Java_, _JavaScript_, _Python_, _Ruby_

For how to build this project and use the compiler and runner, see [README.md](https://github.com/jeffreymanzione/jeff-vm/blob/master/README.md).

## Example source that prompts the user for input

hello.jv:

    import io
    
    io.print('Enter your name: ')
    io.println(cat('Hi, ', io.IN.getline().rtrim(), '! Say hello to the world!'))

## Assembly output for the code above

hello.ja:

    module hello
    source 'hello.jv'
        lmdl  io       #0 7
        push  io       #2 0
        res   'Enter your name: ' #2 27
        call  print    #2 3
        push  io       #3 0
        push  cat      #3 11
        push  '! Say hello to the world!' #3 74
        res   io       #3 23
        gtsh  IN       #3 26
        clln  getline  #3 29
        push           #3 38
        clln  rtrim    #3 39
        push           #3 21
        push  'Hi, '   #3 20
        tupl  3        #3 21
        call           #3 14
        call  println  #3 3
        exit  0
