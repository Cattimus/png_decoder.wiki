## tldr
This project implements a PNG decoding algorithm as defined by [RFC 1950](https://tools.ietf.org/rfc/rfc1950.txt), [RFC 1951](https://tools.ietf.org/rfc/rfc1951.txt), and [W3 PNG specification](https://www.w3.org/TR/2003/REC-PNG-20031110/).

## Okay but how though?
This will likely be a VERY long explanation of all the concepts required to decode a PNG image. If you are looking for some quick pointers on how to get started and not have everything explained (I guess spoiled would also be a word you could use), see the above documentation for specifications on how your implementation should work. You should be familiar with data structures, in particular binary trees and [huffman trees](http://homes.sice.indiana.edu/yye/lab/teaching/spring2014-C343/huffman.php). You must also be familiar with low-level programming and concepts such as [endianness](https://en.wikipedia.org/wiki/Endianness) or you may find this project excessively difficult.

If you would like a full explanation of the steps required to decode a PNG image, then continue reading below.

## The basics
The first thing you'll need to decode from a png is the header. the first 8 bits of a PNG file will be something called the file signature. This is a unique sequence of the following bytes: `0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A, 0x1A, 0x0A`. You will need to check this to ensure the file you are reading is actually a PNG. However, do not assume that just because a file has a PNG signature it is a PNG, somebody could easily use a PNG specifier on arbitrary data which will crash your program.

A PNG file is broken into a series of "chunks". Each chunk is defined by the following data (in order as it appears in the file):
1. a 4 byte length value
2. a 4 byte chunk_type value
3. length bytes of data
4. CRC check

To read a chunk, you must read it's length (which is stored in big-endian format), it's chunk type specifier, then interact with the data accordingly, and skip CRC (for a simple decoder).

There are various chunks present in a PNG image. For a basic decoder you will only need to decode a few:
- IHDR (file information chunk)
- IDAT (compressed data)
- IEND (end of file)

To see how to interact with each of these chunks, see the [W3 specification](https://www.w3.org/TR/2003/REC-PNG-20031110/#4Concepts.FormatTypes).

As per the specification, certain chunks are required for decoders to properly decode a file. These are denoted by the first letter in the chunk identifier being capitalized. If you encounter a chunk that is required and your decoder does not recognize it, you should error out instead of attempting to continue execution. If a chunk is not required, it may be safely ignored.

At this point, you will read IHDR for file information, then read the data from each IDAT chunk until you reach IEND. When IEND has been reached, you have read all of the compressed data and may move on to decoding.

## Compressed data
PNG compressed data is stored in [ZLIB compressed data format](https://tools.ietf.org/rfc/rfc1950.txt) which internally implements the [DEFLATE compressed data format](https://tools.ietf.org/rfc/rfc1951.txt). If you do not wish to continue decoding from scratch at this point, you may use [zlib](https://zlib.net/) to decode the binary data. This means you will skip ahead to the filtering(LINK) section.

Essentially, the compressed data format is one ZLIB stream consisting of a ZLIB header, followed by an unknown of DEFLATE compressed chunks. In order to decode this data, we will need to have an understanding of both formats.

## ZLIB:
As per the [ZLIB specification](https://tools.ietf.org/rfc/rfc1950.txt), A zlib stream will always have 2 bytes preceding the compressed data. These are (in order) titled CMF and FLG.

CMF contains information about the compression method. The first 3 bits of this value detail the compression method, which for PNG must always be 8 (DEFLATE). The remaining bits can be safely ignored for a decoder, they do not effect the rest of the data. Crucially to this step, bits have a specific order in both formats. Bits are read in the order of least significant bit (0x01) to most significant bit (0x80).

The easiest way to pull specific bits from a variable is to utilize bitwise and (&). This will allow you to "test" if certain bits are set or not. This is a concept you will become intimately familiar with as time goes on. Since we want the first 3 bits of our CMF variable, we will extract them using bitwise and like so: `CM = CMF & 0x03`. The binary representation of `0x03` is `0x00000111`. You will then be able to test to see if CM is 8 or not.

FLG contains information that is mostly irrelevant for our simple decoder. However, you will need to check if bit 5 (`0x20`) is set. If bit 5 is set, there is a preset dictionary which requires you to skip 4 bytes immediately after the ones you just read.

With all of this accomplished, we have now reached the DEFLATE compressed data, which I like to refer to as `unadulterated pain`

## DEFLATE Prerequisites:
Before you can effectively deal with `unadulterated pain`, you must be prepared. This is by far the most complicated part of the project and will require the most time investment. Below is a list of requirements to actually decode this data:

- A binary tree implementation
- Ability to pull individual bits from a buffer
- A good understanding of algorithms and pointers
- Incredible patience

## Huffman trees
We'll start with binary trees, since they're relatively easy. If you've never been introduced to data structures before, in C they are represented primarily by structs. For a binary tree, you will have a structure called a `node`. Each node holds some data and points to two other nodes. That's why the structure is called a binary tree, each node has a maximum of 2 children (0 and 1). If you would like an example of what a binary tree node structure would look like, here's the node implementation used in this program.

```C
typedef struct Node node;
typedef struct Node
{
	uint32_t symbol;
	node* left;
	node* right;

	int is_leaf;
}node;
```

At first glance, it may look complicated, but it's not very. The first line is a `forward declaration`, this works exactly like a forward declaration for functions. We first declare something and then define it later. So why do we have to use that here? because our node contains pointers to other nodes. The main thing our node holds is a `symbol`, which in this case is just a 32-bit integer. `is_leaf` is a flag used to see if a node has any children or not. If a node does not have children, it is said to be a `leaf` node (because it's on the very edge of a tree).

A huffman tree in this context is a binary tree that has been initialized with values so that it may decode data that has been compressed using [huffman coding](http://homes.sice.indiana.edu/yye/lab/teaching/spring2014-C343/huffman.php). Once you have built such a tree, you can decode data from a compressed series of bytes by "pulling" one bit off of a binary data stream at a time. If that bit is 0, you traverse the tree to the left. If that bit is 1, you traverse the tree to the right. When you hit a "leaf" node, you have decoded a symbol.

## How to build huffman trees