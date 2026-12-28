# Huffman coder

A data structures course project by Garv Bahl, in C++.

A command-line tool that compresses a text file and restores it. Common characters get short codes and rare ones get long
codes, so most text takes less space. The tool can:

- **zap** a file: compress it and report how many bits the encoded text takes
- **unzap** a file: rebuild the original text
- report an error when a file can't be opened or the data doesn't match its tree

## How it fits together

```text
zap:    text ──► count characters ──► build tree ──► assign codes ──► compressed file (tree + bits)
unzap:  compressed file ──► rebuild tree ──► follow the bits through the tree ──► text
```

- `HuffmanCoder.cpp` holds the encoder, the decoder, and the code that turns the tree into text and back.
- `main.cpp` reads the command and file names.
- `phaseOne.cpp` and `unit_tests.h` are the first stage: counting characters and saving the tree, with unit tests.
- `HuffmanTreeNode.h` and `ZapUtil.h`, which reads and writes the compressed file, were provided by the course.

## What I learned

| Skill | How I used it |
|---|---|
| **Trees and recursion** | Built the Huffman tree and walked it to assign codes, save it and rebuild it |
| **Priority queues** | Used a min-heap to join the two least common nodes at each step |
| **Greedy algorithms** | Saw how joining the rarest characters first gives the most efficient codes |
| **Pointers in C++** | Worked with linked tree nodes on the heap |
| **Testing** | Unit tested each piece first, then compared restored files with the originals |

## Use it

```bash
chmod +x zap
./zap zap apple.txt apple.zap
./zap unzap apple.zap restored.txt
```

The included `zap` program is built for 64-bit Linux. Rebuilding it with `make zap` also needs the course's compiled
`HuffmanTreeNode.o` and `ZapUtil.o`, which are not in this repo.
