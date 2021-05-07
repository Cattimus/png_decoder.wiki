## tldr
This project implements a PNG decoding algorithm as defined by [RFC 1950](https://tools.ietf.org/rfc/rfc1950.txt), [RFC 1951](https://tools.ietf.org/rfc/rfc1951.txt), and [W3 PNG specification](https://www.w3.org/TR/2003/REC-PNG-20031110/).

## Okay but how though?
This will likely be a VERY long explanation of all the concepts required to decode a PNG image. If you are looking for some quick pointers on how to get started and not have everything explained (I guess spoiled would also be a word you could use), see the above documentation for specifications on how your implementation should work. You should be familiar with data structures, in particular binary trees and [huffman trees](http://homes.sice.indiana.edu/yye/lab/teaching/spring2014-C343/huffman.php) which is what I've decided to call a binary tree built primarily for decoding data that's been encoded using huffman coding. You must also be familiar with low-level programming and concepts such as [endianness](https://en.wikipedia.org/wiki/Endianness) or you may find this project excessively difficult.

If you would like a full explanation of the steps required to decode a PNG image, then continue reading below.

## The basics
The first thing you'll need to decode from a png is the header. the first 8 bytes of a PNG file will be something called the file signature. This is a unique sequence of the following bytes: `0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A, 0x1A, 0x0A`. You will need to check this to ensure the file you are reading is actually a PNG. However, do not assume that just because a file has a PNG signature it is a PNG, somebody could easily use a PNG signature on arbitrary data which will crash your program or introduce serious vulnerabilities. Always stop/exit if the data you are reading is not what you're expecting at any point in the process.

A PNG file is broken into a series of "chunks". Each chunk is defined by the following data (in order as it appears in the file):
1. 4-byte length value
2. 4-byte chunk_type value
3. length bytes of data
4. 4-byte CRC check

To read a chunk, you must read it's length (which is stored in [big-endian format](https://en.wikipedia.org/wiki/Endianness#Example)), it's chunk type specifier, then interact with the data accordingly, and skip CRC (for a simple decoder).

There are various chunks present in a PNG image. For a basic decoder you will only need to decode a few:
- IHDR (file information chunk)
- IDAT (compressed data)
- IEND (end of file)

To see how to interact with each of these chunks, see the [W3 specification](https://www.w3.org/TR/2003/REC-PNG-20031110/#4Concepts.FormatTypes).

As per the specification, certain chunks are required for decoders to properly decode a file. These are denoted by the first letter in the chunk identifier being capitalized. If you encounter a chunk that is required and your decoder does not recognize it, you should error out instead of attempting to continue execution. If a chunk is not required, it may be safely ignored. Since this project is a simple decoder and not aiming for completeness, all unnecessary chunks are ignored.

At this point, you will read IHDR for file information, then read the data from each IDAT chunk until you reach IEND. When IEND has been reached, you have read all of the compressed data and may move on to decoding.

## Compressed data
PNG compressed data is stored in [ZLIB compressed data format](https://tools.ietf.org/rfc/rfc1950.txt) which internally implements the [DEFLATE compressed data format](https://tools.ietf.org/rfc/rfc1951.txt). If you do not wish to continue decoding from scratch at this point, you may use [zlib](https://zlib.net/) to decode the binary data. This means you will skip ahead to the [filtering section](https://github.com/Cattimus/png_decoder/wiki/How-does-this-project-work%3F/#removing-filters).

Essentially, the compressed data format is one ZLIB stream consisting of a ZLIB header, followed by an unknown number of DEFLATE compressed chunks. In order to decode this data, we will need to have an understanding of both formats.

## ZLIB:
As per the [ZLIB specification](https://tools.ietf.org/rfc/rfc1950.txt), A zlib stream will always have 2 bytes preceding the compressed data. These are (in order) titled CMF and FLG.

CMF contains information about the compression method. The first 4 bits of this value detail the compression method, which for PNG must always be 8 (DEFLATE). The remaining bits can be safely ignored for a decoder, they do not effect the rest of the data. Crucially to this step, bits have a specific order in both formats. Bits are read in the order of least significant bit (0x01) to most significant bit (0x80).

The easiest way to pull specific bits from a variable is to utilize bitwise and (&). This will allow you to "test" if certain bits are set or not. This is a concept you will become intimately familiar with as time goes on. Since we want the first 3 bits of our CMF variable, we will extract them using bitwise and like so: `CM = CMF & 0x0F`. The binary representation of `0x0F` is `0x00001111`. You will then be able to test to see if CM is 8 or not.

FLG contains information that is mostly irrelevant for our simple decoder. However, you will need to check if bit 5 (`0x20`) is set. If bit 5 is set, there is a preset dictionary which requires you to skip 4 bytes immediately after the ones you just read.

With all of this accomplished, we have now reached the DEFLATE compressed data, which I like to refer to as `unadulterated pain`

## DEFLATE Prerequisites:
Before you can effectively deal with `unadulterated pain`, you must be prepared. This is by far the most complicated part of the project and will require the most time investment. Below is a list of requirements to actually decode this data:

- A binary tree implementation
- Ability to pull individual bits from a buffer
- A good understanding of algorithms and pointers
- Incredible patience

## Huffman trees
We'll start with binary trees, since they're relatively easy. If you've never been introduced to data structures before, in C they are represented primarily by structs. For a binary tree, you will have a structure called a `node`. Each node holds some data and points to two other nodes. That's why the structure is called a binary tree, each node has a maximum of 2 children (left and right or 0 and 1). If you would like an example of what a binary tree node structure would look like, here's the node implementation used in this program.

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

At first glance, it may look complicated, but it's not very. The first line is a `forward declaration`, this works exactly like a forward declaration for functions. We first declare something and then define it later. So why do we have to use that here? because our node contains pointers to other nodes, that's the only reason. The main thing our node holds is a `symbol`, which in this case is just a 32-bit integer. `is_leaf` is a flag used to see if a node has any children or not. If a node does not have children, it is said to be a `leaf` node (because it's on the very edge of a tree and has no branches).

A huffman tree in this context is a binary tree that has been initialized with values so that it may decode data that has been compressed using [huffman coding](http://homes.sice.indiana.edu/yye/lab/teaching/spring2014-C343/huffman.php). Once you have built such a tree, you can decode data from a compressed series of bytes by "pulling" one bit off of a binary data stream at a time. If that bit is 0, you traverse the tree to the left. If that bit is 1, you traverse the tree to the right. When you hit a "leaf" node, you have decoded a symbol.

## Setup to huffman trees
This is the part where things get complicated. I was frequently frustrated while making this project, and ran into a lot of roadblocks that were difficult to overcome. However, I shall do my best to explain things in a way that's as simple as possible.

Huffman trees require at minimum 3 things to be built. They need a series of symbols otherwise known as an <b>alphabet</b>, this is the data stored by each node. They also require a <b>code</b>, a code is used to access the symbol held at a particular node by traversing the tree, the algorithm to generate these will be explained in more detail below. The final thing a huffman tree requires is a <b>code length</b>, the code length is the number of bits a code is stored using. The codes for a given tree may be calculated if you have a known alphabet and a series of code lengths (in the same order as the known alphabet). The sequence of steps to do so is defined in [RFC 1951](https://tools.ietf.org/rfc/rfc1951.txt), but the instructions there are somewhat nebulous and confusing if you're not well versed in mathematics and/or theoretical computer science. I'm going to attempt to simplify them here.

Let's use the example provided by RFC 1951. We have the following alphabet: `A, B, C, D, E, F, G, H`. This alphabet will have the following bit lengths (in order). `3, 3, 3, 3, 3, 2, 4, 4`. that means the code for A will be 3 bits long, and the code for F will be 2 bits long. We then must implement this somewhat complicated algorithm to generate codes for this alphabet:
```
1. Count the number of codes for each code length
2. Find the smallest code for each length
3. Fill in blank codes with incrementing values
```

### Part 1: 
In our example, we have:
```
5 codes of length 3
1 code of length 2
2 codes of length 4
```

We store these values in an array called bl_count. `bl_count[n]` is the number of times the code length `n` appears in the array. For example - `bl_count[3]` would be 5, `bl_count[2]` would be 1, and `bl_count[4]` would be 2. `bl_count[1]` would be 0 since we have no codes of length 1.

### Part 2: 
In order to find the smallest code for each length, we implement this algorithm defined by rfc 1951:
```
code = 0;
bl_count[0] = 0;
for (bits = 1; bits <= MAX_BITS; bits++) 
{
    code = (code + bl_count[bits-1]) << 1;
    next_code[bits] = code;
}
```

We've already defined bl_count as the number of code lengths. next_code is an array that stores the smallest code for each code length. These values are calculated with the algorithm above. In this example, `next_code[2]` is 0, `next_code[3]` is 2, and `next_code[4]` is 14.

### Part 3: 
Since we've calculated the minimum values for each code length, now all we need to do is increment. In this example next_code 2 is 0. Since the length of this code is 2 we'll be representing it as binary with 2 bits (00). After that we would move to 3. the first value will be 2 (010), after that 3 (011), and then 4 (100) and so on.

We are given an example to accomplish this as well, but I won't be using it since I find it more difficult to understand than it needs to be. Following that rule, our binary tree will look like this:

```
A:  010(2)
B:  011(3)
C:  100(4)
D:  101(5)
E:  110(6)
F:   00(0)
G: 1110(14)
H: 1111(15)
```

Each bit in these codes represents a traversal of our binary tree. 0 is left and 1 is right. thus: 010 is left-right-left, 011 is left-right-right, 1110 is right-right-right-left. The symbol on our leaf node in this case is the letter of the alphabet. If we were given 010 then we would decode `A`, so on and so forth.

Instead of describing the algorithm defined by RFC 1951, I will explain later how to add nodes to the tree using the values calculated in this step. If you wish to have a more thorough understanding of the algorithm, you may reference RFC 1951 instead of this part of the documentation if you wish.

## How to build a huffman tree
In essence, to add a node to a huffman tree we will need 3 things:
1. the symbol to be stored by the node
2. the code generated above
3. the length of the code

Given these, we can add this node onto our tree. The steps are as follows:
1. start at the root node
2. pull a bit off the code, if it is 0 go left, if it is 1 go right
3. if the node we are stepping to is `NULL`, create a new empty node there and step to it
4. continue until you've iterated for code_length times
5. assign the current (leaf) node the value of symbol

It is worth noting that in the data stream, huffman codes are stored backwards. Why is this?

.....

Just to frustrate us I guess, this is the `unadulterated pain` stream after all.

So, to fix this, you must somehow <b>reverse</b> the code you pass to this function. This will allow you to traverse the tree properly and get the intended symbol. Following those steps, your node should be placed at the right location for decoding. Decoding is done in the same way as placing a node, when a bit is 0 you traverse left, when a bit is 1 you traverse right.

## Finally decoding
Now that we understand how huffman trees work and how to build them, it's time to tackle the compressed data. The first thing you must know about the compressed data is it has certain requirements for your decoder. You must store at least the last 32kb of output data, as it may be referenced during the decoding process. The easiest (but potentially less efficient) method for doing this is to just store the entire output data all at once. Unless you are working with a very large PNG image, this should be feasible.

At the start of each block of compressed data, there will be a small header that will specify the type of data the block holds and how we should interpret it. The first 3 bits of each block of data form this header.

The first bit is known as <b>bfinal</b>, if this is 1 the block is the final block in the data stream. If this is 0 then it is not the final block in the data stream.

The next two bits in the data stream are known as <b>bytpe</b>. This describes the data held by the block in the following format:  
0 - uncompressed data (raw bytes)  
1 - compressed with fixed huffman codes  
2 - compressed with dynamic huffman codes  
3 - error  

Each of these will be explained further in their own subsection below, but for now we will discuss the actual data that we will be decoding. Each symbol that is decoded may be either a literal symbol or a (length, distance) pair. For this we are provided two tables by RFC 1951:
```
                 Extra               Extra               Extra
            Code Bits Length(s) Code Bits Lengths   Code Bits Length(s)
            ---- ---- ------     ---- ---- -------   ---- ---- -------
             257   0     3       267   1   15,16     277   4   67-82
             258   0     4       268   1   17,18     278   4   83-98
             259   0     5       269   2   19-22     279   4   99-114
             260   0     6       270   2   23-26     280   4  115-130
             261   0     7       271   2   27-30     281   5  131-162
             262   0     8       272   2   31-34     282   5  163-194
             263   0     9       273   3   35-42     283   5  195-226
             264   0    10       274   3   43-50     284   5  227-257
             265   1  11,12      275   3   51-58     285   0    258
             266   1  13,14      276   3   59-66
```
```

                  Extra           Extra               Extra
             Code Bits Dist  Code Bits   Dist     Code Bits Distance
             ---- ---- ----  ---- ----  ------    ---- ---- --------
               0   0    1     10   4     33-48    20    9   1025-1536
               1   0    2     11   4     49-64    21    9   1537-2048
               2   0    3     12   5     65-96    22   10   2049-3072
               3   0    4     13   5     97-128   23   10   3073-4096
               4   1   5,6    14   6    129-192   24   11   4097-6144
               5   1   7,8    15   6    193-256   25   11   6145-8192
               6   2   9-12   16   7    257-384   26   12  8193-12288
               7   2  13-16   17   7    385-512   27   12 12289-16384
               8   3  17-24   18   8    513-768   28   13 16385-24576
               9   3  25-32   19   8   769-1024   29   13 24577-32768
```

Decoded values from 0 to 255 are literal bytes that are copied directly to the output stream. Value 256 is end of block. Values between 257 and 285 represent a length code, and may require reading extra bits to get the value. These extra bits are added to the minimum value to get the final value. Once a length code has been decoded, it will be followed immediately by a distance code which must be decoded using a different huffman tree. Since we are decoding both literal bytes and (length, distance) pairs, it is necessary to have at least <b>two</b> huffman trees to properly decode the data. One will store literal bytes and length codes, the other will store only distance data.

Length distance pairs work like so: The length is the number of bytes of data to copy, distance is the number of points backwards in the data stream you should start reading from. As you can see, the maximum distance is 32,768 bytes (or 32kb) which is the minimum size required by your output buffer. Once at the index pointed to by the distance number, you will copy length bytes to the front of the output buffer. It may happen that you reach the end of the output buffer before you reach the end of length. In this case you will wrap back around to the starting point and copy the same data again. You will never go past the original ending point of the buffer. For instance, you have an output buffer that contains `0, 1, 2, 3, 4, 5`. Your length-distance pair is (256, 3). The correct output would be: `0, 1, 2, 3, 4, 5, 3, 4, 5, 3, 4, 5, 3, 4, 5...`.

## Uncompressed blocks
Uncompressed blocks contain raw binary data. In practice these are somewhat rare in a PNG image, however to be compliant you will need to support them lest your PNG decoder break on the first uncompressed block it encounters. Firstly you must skip to the next byte boundry, since you have read 3 bits and you may be at any arbitrary point in the bit stream. Next, you will read LEN and NLEN, which are both 16-bit (2 byte) integers. NLEN can be safely ignored as it is the "one's compliment" of LEN. LEN is the number of bytes of data that you will copy from the stream directly to the output stream. These bytes are not encoded in any way and thus do not require any special processing besides reading LEN and NLEN.

## Fixed huffman codes
Blocks encoded using fixed huffman codes will always use the same huffman codes, and thus the huffman trees we generate will always be the same. You may generate these huffman trees at the beginning of the program and keep them until the end for greater efficiency. The formula for the fixed trees are given to us by RFC 1951:

```
                   Lit Value    Bits        Codes
                   ---------    ----        -----
                     0 - 143     8          00110000 through
                                            10111111
                   144 - 255     9          110010000 through
                                            111111111
                   256 - 279     7          0000000 through
                                            0010111
                   280 - 287     8          11000000 through
                                            11000111
```

Here we are given a symbol as defined in the left hand column, a code length as defined in the center column, and a code as defined in the right hand column. If you are inexperienced with reading binary/hex, I would recommend using an online binary converter such as [this](https://www.rapidtables.com/convert/number/binary-to-decimal.html) to find the decimal values to avoid misinterpreting a number.

The distance tree uses the following format:
```
                   Lit Value    Bits        Codes
                   ---------    ----        -----
                     0 - 31      5          00000 through
                                            11111
```

To construct these trees is fairly simple, I will show construction of the distance tree in my PNG decoder to illustrate how one might do this:
```C
//generate static distance tree
node* static_distance()
{
    node* to_return = create_node();

    for(uint32_t i = 0; i < 30; i++)
    {
        add_node(to_return, i, reverse_bits(i, 5), 5);
    }

    return to_return;
}
```
The add_node function takes parameters in the following order, `(tree*, symbol, code, code_length)`. If you recall earlier, the code must be reversed to function properly, so that is the purpose of reverse_bits. This should give you a correctly constructed tree. The loop in the above example stops at 29 for the static tree because 30 and 31 will never actually be represented in the binary data. As such, it is not necessary to include them in the static trees.

## Dynamic huffman codes
Dynamic huffman codes are quite challenging to work with, they are stored in a way that seems strange to my merely human brain, and their construction is non-trivial. The first thing we must do is read the header for this block. Immediately after the 3 bits you have previously read to get to this point (do not skip to the end of the boundry), you will read these values:  
```
5 bits - HLIT:  the number of literal length codes - 257
5 bits - HDIST: the number of distance codes - 1
4 bits - HCLEN: the number of code length codes - 4
```

Now, if you're anything like me you may be thinking "the number of code length codes? what the heck?". Turns out whoever designed the PNG specification decided that having things encoded by huffman coding wasn't enough, the trees themselves are encoded using huffman coding. So we must create a tree to decode the code lengths to form our two dynamic trees in order to decode the data. Confused yet? Yeah I know how you feel.

### Code length tree
To make matters even worse, these code lengths for the "code length tree" (which is used to decode the two other trees) isn't stored in a normal person order, like say, 0 to 18. That would be far too easy. Instead they are stored in the following order: `16, 17, 18, 0, 8, 7, 9, 6, 10, 5, 11, 4, 12, 3, 13, 2, 14, 1, 15`. Wow... that's great. In order to actually make this work with my code, I implemented a lookup table to be able to index from 0 to 18 in a linear order, if you wish to copy-paste that table for your own code, here it is:
```C
static uint32_t alphabet_indexes[] = {3, 17, 15, 13, 11, 9, 7, 5, 4, 6, 8, 10, 12, 14, 16, 18, 0, 1, 2};
```

You must now:
1. Read HCLEN + 4 code lengths from the data stream. each of these code lengths are 3 bits.
2. Use the algorithm [described above](https://github.com/Cattimus/png_decoder/wiki/How-does-this-project-work%3F/#setup-to-huffman-trees) to calculate `bl_count` and `next_code` arrays.
3. Iterate from 0 to 18 in a loop. The code length will be `code_lengths[lookup_table[loop_count]]`. if the code length is 0 then the code is ignored and not used. The code is `next_code[code_length]`. the symbol will be `loop_count`.
4. Regret taking on this project when inevitably none of this works and you can't figure out why.

If you get stuck at this step and can't figure out how to make things work, I recommend reading [RFC 1951](https://tools.ietf.org/rfc/rfc1951.txt) carefully from cover to cover and taking notes. This process may be very confusing and cause many obscure bugs. The lookup table mentioned above is to allow you to assign nodes in sequential order from 0 to 18. I find that is easier and more correct than trying to add them in the order they are provided. Feel free to also reference the [source code for this project](https://github.com/Cattimus/png_decoder/tree/main/src) for ideas on how to implement these things.

Once you have created an alphabet tree, you must use it to decode (HLIT + 257) code lengths for the literal/length tree, and (HDIST + 1) code lengths for the distance tree. The decoding algorithm using the tree is defined again by RFC 1951:
```

               0 - 15: Represent code lengths of 0 - 15
                   16: Copy the previous code length 3 - 6 times.
                       The next 2 bits indicate repeat length
                             (0 = 3, ... , 3 = 6)
                          Example:  Codes 8, 16 (+2 bits 11),
                                    16 (+2 bits 10) will expand to
                                    12 code lengths of 8 (1 + 6 + 5)
                   17: Repeat a code length of 0 for 3 - 10 times.
                       (3 bits of length)
                   18: Repeat a code length of 0 for 11 - 138 times
                       (7 bits of length)
```

The code to do this in my project is a bit too long to link in this documentation, but it is located in the file `png.c`, in a function called `decode_dynamic_tree`. After you have done this, you should have arrays that contain the code lengths for the literal/length and distance trees (in that order).

### Creating dynamic trees
Now that you have the code lengths for these trees, you will follow the same steps to create each dynamic tree:
1. Use the algorithms defined [above](https://github.com/Cattimus/png_decoder/wiki/How-does-this-project-work%3F/#setup-to-huffman-trees) to find `bl_count` and `next_code`
2. Iterate sequentially through codes, for literal/length, you will start at 0 and move to 285. The code length is stored in the array you decoded earlier. If the code length for this particular code is 0, it will not be used and should be skipped. The symbol for this node is the loop counter. The code is stored in `next_code[code_length]`. Don't forget to increment `next_code[code_length]` after you have used it in this step.

This process will often be long and frustrating to debug, and very prone to simple errors, if you get stuck remember to read sections of the documentation carefully and refer to the original documentation for things which I have explained inadequately. I don't particularly claim to have more complete documentation, I just hope to create documentation that is slightly easier to understand for normal people.

## The decode loop
Now that you (hopefully) have dynamic or static huffman trees, you will start decoding actual data from the PNG! Excitement! The algorithm to decode data using these trees is the same for both dynamic and static, and is defined in RFC 1951:
```
                 loop (until end of block code recognized)
                     decode literal/length value from input stream
                     if value < 256
                        copy value (literal byte) to output stream
                     otherwise
                        if value = end of block (256)
                           break from loop
                        otherwise (value = 257..285)
                           decode distance from input stream

                           move backwards distance bytes in the output
                           stream, and copy length bytes from this
                           position to the output stream.
                  end loop
```

For a simple explanation of each case:  
`Value between 0 and 255:` place the resulting symbol into the output buffer  
`Value of 256:` block has ended, read new block  
`Value between 257 and 285:` this is a length/distance pair. Read any possible extra bits, decode distance value, decode any possible extra bits, perform copy operation

You will continue doing this until you read the end of block symbol in a block which has `bfinal` set to 1 in a header block. At that point, you have decoded all of the data held in this PNG file. If you find that you have values which don't make sense like (length,distance) pairs that point to a location before the start of the output data array or infinitely looping compressed blocks, you have made a mistake either in the construction of your huffman trees or in reading header blocks. The easiest way to verify the correctness of your program is to read many different types of PNG files and see if the output is about what you would expect. If the output makes sense, it's likely that you've correctly implemented the algorithms. However, your job still isn't done yet. PNG pixel data is filtered before it is encoded, so you will have to remove the filtering step before you will have actual pixel data.

## Removing filters
You are almost done, hooray! You now have filtered pixel data that has been decoded from the compressed block. Your job is to reverse those filtering functions, for this we will be looking to the [PNG specification](https://www.w3.org/TR/2003/REC-PNG-20031110/#9Filters) provided by W3. In it, we will find that individual "scanlines" of data have filters applied to them, and these filters are described in the byte immediately before the scanline. There are 5 filters defined by the PNG specification, but to understand them we first need to define some values:
```
x: the current byte in the unprocessed data
a: x - [length of pixel in bytes (for example 3 for RGB)] in the RECONSTRUCTED(defiltered) data
b: x - [size of a scanline in bytes (image.w * pixel_size)] in the RECONSTRUCTED(defiltered) data
c: x - [size of scanline in bytes] - [size of pixel in bytes] in the RECONSTRUCTED(defiltered) data
```

Now that we have defined what these values are mathematically, we can define them logically:   
`a` is the value in the pixel before x. For instance, if we're looking at pixel `(21,14).r` then `a` will be `(20,14).r`.  
`b` is the value "above" x. if we're looking at `(21,14).g`, this value will be `(21,13).g`.  
`c` is the value "above and behind" x. if we're looking at `(21,14).b`, this value will be `(20,13).b`.  

Remember that every value besides x corresponds to the already reconstructed data and <b>NOT</b> the same array that holds x. When I refer to "x minus something", I mean the current position in the image's pixel array.

The following will be a list of filters and how to reconstruct the original data:
```
0: none - This data is unfiltered and is copied directly
1: sub - val = x + a
2: up - val = x + b
3: average - val = floor((a + b) / 2)
4: paeth - val = x + paeth(a, b, c)
```

Paeth is a special algorithm defined by the PNG standard, and it can be referenced [here](https://www.w3.org/TR/2003/REC-PNG-20031110/#9Filter-type-4-Paeth). My implementation of this is the following code block:
```C
static int32_t paeth(int32_t a, int32_t b, int32_t c)
{
	int32_t p = a + b - c;
	int32_t pa = abs(p - a);
	int32_t pb = abs(p - b);
	int32_t pc = abs(p - c);
	if (pa <= pb && pa <= pc)
	{
		return a;
	}
	else if (pb <= pc)
	{
		return b;
	}

	return c;
}
```

Once you have fully removed the filters from each scanline, you will have your decoded pixel data. Congratulations!

## Troubleshooting
Here are some common issues you may run into in this project and how to diagnose them.

### Segfaults or access violations in the decoding loop:
Check if the copy function is accessing bounds before the start of the output array, this often happens when the huffman trees used to decode data are incorrectly constructed for whatever reason. You may have also made a mistake in the copy function itself and it's reading outside the bounds of the array even though the data is correct.

The most likely culprits are huffman trees decoding incorrect symbols and causing the copy function to read an invalid location. Check both of these carefully to ensure this is not the case. If this is not the case, it's likely you've made a mistake elsewhere in your code and should be using a memory tool like [valgrind](https://valgrind.org/) to see what's going wrong. A debugger of your choice may be substituted but this is what I recommend.

### Static huffman trees work fine but dynamic huffman trees have issues
Ensure you have followed the steps correctly for creating the "alphabet tree" to decode the code lengths for the dynamic huffman trees. This step is much harder than it should be due to the strange order of the code lengths compared to their symbols. Also ensure that you are reversing the codes so that they will read correctly.

Additionally ensure that the code to create your dynamic huffman trees is correct. This part may take quite a lot of debugging and prodding to figure out, as it's surprisingly easy to introduce bugs that aren't obvious to detect. Refer to [RFC 1951](https://tools.ietf.org/rfc/rfc1951.txt) for additional information I may have inadvertently left out in this documentation.

### Segfaults or access violation in filter removal
Make sure you're not accessing data outside of the bounds of your arrays. For instance, if you're on the first scanline and trying to fetch data for `b` or `c`, which requires a previous scanline, you will run into a segfault even if you don't use the resulting data. The same can happen with `a` if you're on the first pixel of a scanline. Carefully examine all of your indexes and calculate them out by hand to see if they are correct. Refer to the [W3 PNG specification](https://www.w3.org/TR/2003/REC-PNG-20031110/) for a more detailed but potentially harder to understand description of the requirements.

### Image is decoded successfully but it's strange and warped
This occurs most often because of mistakes in reversing the filtering algorithms used to encode the png. This can take some finesse especially in a language like C as you're accessing multiple arrays and being off by 1 can introduce some strange behavior. On the plus side, it does make some amazing digital art when you fail like this, I saved a few of my failed attempts when making this program.

Check everything extremely carefully, re-examine all the bits of your filtering code that you think are correct and verify them with a pen and paper or medium of your choice to see where in each array your index is pointing. if you're still seeing issues, ensure when writing the resulting output file on windows you're using "rb" instead of "r" to write as a binary file. Use another image writing program such as the [stb image libraries](https://github.com/nothings/stb) to see if it's a mistake in your file writing code.