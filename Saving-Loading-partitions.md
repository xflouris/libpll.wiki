Brief instructions for using the **binary** module:

Binary module provides custom functions for saving/loading partitions, CLVs and trees. Additionally, you can save/load any other type of data in custom blocks. Binary files can be defined as sequential or random access. Sequential access files are a better choice, for example, when you know beforehand which data you are persisting ad in which order.

Binary files contain the following:
* A main header
* Optionally, a map with the block offsets for random access
* A list of blocks, each one with a header

The **main header** contains the number of blocks stored and the offset to reach the first block (0 for sequential, and the size of the map for random access).

The **block header** contains the following:
* _type:_ Type of block (PLL_BINARY_BLOCK_{PARTITION|CLV|TREE|CUSTOM})
* _block_id:_ Custom block identifier. It is also the index for finding the offset in the random access map. For instance, the client can define block_id=1..10 for partitions, 11..20 for trees, etc.
* _attributes:_ Special attributes for the block. For example PLL_BINARY_ATTRIB_PARTITION_DUMP_CLV and PLL_BINARY_ATTRIB_PARTITION_DUMP_WGT determine whether CLVs and weights are saved together with the partition data.
* _alignment:_ Memory alignment of the saved data. This is useful to check whether the memory alignment when saving and loading the data is the same or not, and proceed accordingly. A mismatch in the memory alignment becomes a problem when the number of states is not a multiple of the alignment size.
* _block_len:_ Length of the data stored in the block.

Saving data