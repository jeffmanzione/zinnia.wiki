# Description
A toy Virtual Machine with a high-order language compiler.

Successor to [jeff-vm-lang-2](https://github.com/jeffreymanzione/jeff-vm-lang-2).

Influenced by: _Java_, _JavaScript_, _Python_, _Ruby_

# Example source
    ; hello.jl
    ;
    ; Created on: 2018/03/21
    ; Author: Jeff (jeffreymanzione@gmail.com)
    
    import io
    
    io.println('Hello, world!')
# Example instructions
    lmdl  io
    push  io
    res   'Hello, world!'
    call  println
    exit  0
