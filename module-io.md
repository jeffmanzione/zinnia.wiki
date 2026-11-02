# `module io`

Console and file I/O. File operations run on the blocking pool, so they don't
stall the other tasks on an isolate.

```zinnia
import io
```

## Console

| Member | Description |
| --- | --- |
| `io.IN` | Standard input, as a `FileReader`. |
| `io.OUT` | Standard output, as a `FileWriter`. |
| `io.ERROR` | Standard error, as a `FileWriter`. |
| `print(x)`, `println(x)` | Writes `str(x)` to stdout. `println` adds a newline. |
| `error(x)`, `errorln(x)` | Writes to stderr. |
| `fprint(f, x)`, `fprintln(f, x)` | Writes to the `FileWriter` `f`. |

Passing several arguments prints them as a tuple:
`io.println(a, b)` prints `(a, b)`. Use `cat()` or `strfmt()` to join them
instead.

```zinnia
io.print('Enter your name: ')
name = io.IN.getline().trim()
io.println(cat('Hi, ', name, '!'))
```

## `class FileReader`

`FileReader(path, binary=False)` opens a file for reading.

| Method | Description |
| --- | --- |
| `getline()` | The next line, including its `\n`, or `None` at the end of the file. |
| `getlines()` | The remaining lines as an array, without line terminators. |
| `getall()` | The rest of the file as one string. |
| `gets(n)` | The next `n` characters. |
| `close()` | Closes the file. |

## `class FileWriter`

`FileWriter(path, append=False, binary=False)` opens a file for writing. By
default the file is truncated. With `append: True`, writes go to the end.

| Method | Description |
| --- | --- |
| `write(s)` | Writes `s`. |
| `writeln(s)` | Writes `s` and a newline. |
| `close()` | Closes the file. |

## Example

```zinnia
import io

fw = io.FileWriter('test.out')
fw.writeln('one')
fw.close()

fw = io.FileWriter('test.out', True)   ; append
fw.writeln('two')
fw.close()

fr = io.FileReader('test.out')
io.println(fr.getlines())   ; ['one', 'two']
fr.close()
```
