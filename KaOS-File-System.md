# Introduction
KaOS File System is a very basic file system I have created for my own operating system. It is designed to be as simple as possible. So, feature-wise it might be insufficient and it might not be an optimal system to store files. But, hey, this is my system, lol. I've tried to open up ways for improvement. (with version in header, and extra flag fields that will allow backwards compatibility.)

This document covers the very first version of KaOS File System v0.0.1

# KaOS File System Data Structures
## KaOS File System Header
Header is the first 4096 bytes of the file-system. Only the first 32 bytes of the header is actually used. Rest is padded with 0's.

Header structure starts with file system signature bytes. They are exactly:

`0x4b 0x61 0x4f 0x53 0x0a 0x0d 0x00`

Which spells out 'KaOS\r\n' in ASCII. The next 3 bytes determine the version of the file-system. The first byte is the major version number, second one is the minor version number, and the last one is the revision number. For this document, they'll be `0x00 0x00 0x01` in this order.

The next 14 bytes define the name of the volume. It is a null-terminated ASCII string, which means there's actually 13 bytes that are usable in volume label field.

The next 8 bytes is an unsigned long that determines the start of the file system blocks. Blocks are 4096 byte long structures.

The next 8 bytes is also an unsigned long. It specifies the number of blocks that are available in the system.

Here's the complete structure of the header:

| Field | Length | Description |
|---|---|---|
| Signature | 10 bytes | Can be used to verify that this volume is a KaOS file system. |
| Volume Name | 14 bytes | null terminated ASCII string |
| Start of Blocks | 4 bytes | An unsigned long int that determines the LBA number of the start of blocks. |
| Total Number of Blocks | 4 bytes | An unsigned long int that determines the number of total blocks that are available in the disk |

## Block Allocation Bitmap
Block allocation bitmap comes right after the header block. According to the total number of blocks, this bitmap structure may span over multiple 4096 byte blocks, but it must always be 4096 byte aligned. Any leftover space must be filled with 0xFF's to specify that those blocks cannot be usable.

Every bit in this bitmap corresponds to a block in the physical medium. To calculate which block it corresponds to, we have to look at the Start of Blocks field in the header. Then using the formula below, we can calculate which 4096 byte block we should be looking at for the file.

(Block LBA address) = (Start of Blocks) + (bit number) * 4096 / (Disk sector size)

## File Descriptor
File descriptors are structures that are defined to be 128 bytes long. But only first 80 are used for now. Here are the fields in a file descriptor:

| Bytes | Field Name | Type | Description |
|---|---|---|---|
| 0-31 | name | char[32] | Name of the file |
| 32-39 | created_time | unsigned long int | UNIX timestamp of the file creation time |
| 40-47 | updated_time | unsigned long int | UNIX timestamp of the last edited time of the file |
| 48-51 | flags | unsigned int | File flags |
| 52-59 | file_size | unsigned long int | Total file content size in bytes (Descriptors are not counted) |
| 60-63 | block_1 | unsigned int | Address of the file's first block |
| 64-67 | block_2 | unsigned int | Address of the file's second block |
| 68-71 | block_3 | unsigned int | Address of the file's third block |
| 72-75 | block_4 | unsigned int | Address of the file's fourth block |
| 76-79 | block_pointer | unsigned int | Address of a block that contains the blocks that this file has allocated |
|80-127| UNUSED | none | unused field that may be useful in the future |

### File Flags
Currently there's only one flag that is useful in the file flags.

| Bit | Flag Name | Description |
|---|---|---|
| 31-1 | RESERVED | Reserved for future use |
| 0 | directory | When set, the file is a directory |

# General File System Structure
In KaOS File System, above mentioned data structures are used in the following order:

| Address | Size | Structure | Notes |
|---|---|---|---|
| 0x0000 | 10240 bytes | 0's | This is a space planned to be used as the bootloader program. Currently it has no use. |
| 0x2800 | 4096 bytes | KaOS File System Header |  |
| 0x3800 | X(Variable length) bytes | Block Allocation Bitmap | X must be a multiple of 4096. |
| 0x3800 + X | As far as the disk goes | File system blocks |  |

# File System Blocks
A block is defined to be a 4096 bytes of space in KaOS File System. There are three types of content that a block may have.

* File Content
* Directory Content
* Allocation Pointers Content

## File Content
Simply file content. Pure bytes of a file.

## Directory Content
List of file descriptors. A directory block can hold 32 file descriptor entries. But a directory file can allocate more than one block, so it is possible to have more than 32 files in a directory.

## Allocation Pointers Content
List of block id's. Block id's are 32 bit unsigned integers. All unallocated block pointers should be 0, but one should use file_size as hint to read the next block. A block holds 1023 block pointers. The last pointer is used to point to another Allocation Pointer block. A list of block allocation pointers can go infinitely recursive which, in theory, allows files with infinite sizes. In practice, this is first blocked by the 8 byte file size field which holds finite amount of information about the size of a file. It is also blocked by the size of a storage medium.