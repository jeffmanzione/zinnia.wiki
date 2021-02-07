# Description

A toy Virtual Machine with a high-order language compiler.

Successor to [jeff-vm-lang-2](https://github.com/jeffreymanzione/jeff-vm-lang-2).

Influenced by: _Java_, _JavaScript_, _Python_, _Ruby_

For how to build this project and use the compiler and runner, see [README.md](https://github.com/jeffreymanzione/jeff-vm/blob/master/README.md).

## Example source that prompts the user for input

    module hello
    
    import io
    
    io.print('Enter your name: ')
    io.println(cat('Hi, ', io.IN.getline().rtrim(), '! Say hello to the world!'))

## Assembly output for the code above

    module hello
      lmdl  io      ; line=2, col=7
      res   io      ; line=4, col=0
      push          ; line=4, col=2
      res   'Enter your name: '
      call  print   ; line=4, col=3
      res   io      ; line=5, col=0
      push          ; line=5, col=2
      res   cat     ; line=5, col=11
      push          ; line=5, col=14
      res   '! Say hello to the world!'; line=5, col=18
      push          ; line=5, col=16
      res   io      ; line=5, col=18
      gtsh  IN      ; line=5, col=21
      clln  getline ; line=5, col=24
      push          ; line=5, col=33
      clln  rtrim   ; line=5, col=34
      push          ; line=5, col=16
      res   'Hi, '  ; line=5, col=10
      push          ; line=5, col=16
      tupl  3       ; line=5, col=16
      call          ; line=5, col=14
      call  println ; line=5, col=3
      exit  0       ; line=0, col=0
