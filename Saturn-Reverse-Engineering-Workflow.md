## Identifying Overlays
### If you already know the address
If you already know where the overlay is loaded, the process is easier. For example let's do a stage overlay. We know that stages are loaded at `0x060DC000`. This is a an address in High Work Ram. To get the address within High Work Ram, subtract `0x06000000`. So we want to look at `0x000DC000` in Mednafen's debugger.

Press Alt-D to bring up the debugger.

<img width="509" alt="image" src="https://github.com/Xeeynamo/sotn-decomp/assets/122322823/d0078fc1-6dd7-4d70-9f1b-8c0cb45528fb">

Press Alt-3 to bring up the memory view.

<img width="509" alt="image" src="https://github.com/Xeeynamo/sotn-decomp/assets/122322823/3dc0b97c-b114-42d9-8baa-39fb0f2b3247">

Select High Work Ram by pressing `>` twice.

<img width="509" alt="image" src="https://github.com/Xeeynamo/sotn-decomp/assets/122322823/c6154daa-68f9-4f54-b683-cb51df8287f9">

Press `G` and enter `000DC000`

<img width="509" alt="image" src="https://github.com/Xeeynamo/sotn-decomp/assets/122322823/7454e094-38c8-4017-8ae6-e5f20afc90c0">

We need to search for these bytes in the files on the CD: `06 0E E9 C4 06 0E E9 38`. Eight bytes is usually enough to eliminate false positives.

<img width="509" alt="image" src="https://github.com/Xeeynamo/sotn-decomp/assets/122322823/faa9f2a8-51e8-429c-bbb6-c37cc76fb863">

I've written a tool to help with this, in https://github.com/sozud/saturn-splitter/tree/main/byte-search

It can be used as follows:

```
cargo build --release
./target/release/byte-search /disks/saturn/ 06,0E,E9,C4,06,0E,E9,38
Byte sequence found at address 0x00000000 in file: "/disks/saturn/STAGE_02.PRG"
Search complete.
```

We've now identified that STAGE_02.PRG is the Alchemy Lab.

### If you don't know the address

Let's say we don't know where the Bat overlay is loaded. We acquire the familiar and turn it on so that it's loaded. We need to look at the start of the file to see the bytes. We can get the first 8 bytes like this:

```
xxd -l 8 -p ./T_BAT.PRG
060cfb00060cfc48
```

Enable the debugger and go to High Work Ram as in the previous example. Press S to search. Input the string and press enter.

<img width="509" alt="image" src="https://github.com/Xeeynamo/sotn-decomp/assets/122322823/d14f8088-cf47-408d-8b19-a54c05c6ad03">

The debugger finds it at `0xCF000`, which is the correct location.

<img width="509" alt="image" src="https://github.com/Xeeynamo/sotn-decomp/assets/122322823/7b10b08b-fda6-4d2f-bf7c-294b069d0204">

Note that some overlays may use compression or be stored in other memory areas.

## Finding functions

The splitter tool can help with finding function entrypoints. 