# File Compressor using  Huffman Coding

A C++ implementation of file compression and decompression using Huffman coding algorithm. This project demonstrates lossless data compression by building optimal prefix codes based on character frequency analysis.

## 🚀 Features

- **Lossless Compression**: Preserves all original data during compression/decompression
- **Huffman Coding**: Implements the optimal prefix coding algorithm
- **Frequency Analysis**: Automatically analyzes character frequencies in input files
- **Performance Metrics**: Displays compression ratio and processing time
- **Cross-platform**: Works on Windows, macOS, and Linux

## 📁 Project Structure

```
File-Compressor/
├── CMakeLists.txt          # CMake build configuration
├── main.cpp               # Main application entry point
├── FrequencyCounter.h     # Header for frequency counting
├── FrequencyCounter.cpp   # Implementation of frequency analysis
├── Huffman.h             # Header for Huffman coding
├── Huffman.cpp           # Implementation of Huffman algorithm
├── HuffmanUtility.h      # Header for utility functions
├── HuffmanUtility.cpp    # Implementation of utility functions
├── Node.h                # Header for Huffman tree nodes
├── Node.cpp              # Implementation of tree nodes
├── input.txt             # Sample input file (Adventures of Huckleberry Finn)
├── output.txt            # Compressed output file
├── output2.txt           # Decompressed output file
└── README.md             # This file
```

## 🛠️ Requirements

- **C++ Compiler**: C++14 or later (GCC, Clang, or MSVC)
- **CMake**: Version 3.10.2 or later
- **Operating System**: Windows, macOS, or Linux

## 📦 Installation & Build

### Prerequisites
Make sure you have CMake and a C++ compiler installed on your system.

### Building the Project

1. **Clone the repository**:
   ```bash
   git clone https://github.com/stevenrockzz/File-Compressor.git
   cd File-Compressor
   ```

2. **Create build directory**:
   ```bash
   mkdir build
   cd build
   ```

3. **Generate build files**:
   ```bash
   cmake ..
   ```

4. **Compile the project**:
   ```bash
   make
   ```
   (On Windows with Visual Studio, use `cmake --build .`)

5. **Run the executable**:
   ```bash
   ./HuffmanCoding
   ```

## 🎯 Usage

The program operates in two modes: compression and decompression.

### Compression Mode
```bash
./HuffmanCoding
compress
```

This will:
- Read the input file (`input.txt`)
- Analyze character frequencies
- Build a Huffman tree
- Generate optimal prefix codes
- Compress the file to `output.txt`
- Display compression statistics

### Decompression Mode
```bash
./HuffmanCoding
decompress
```

This will:
- Read the compressed file (`output.txt`)
- Reconstruct the Huffman tree
- Decompress the data to `output2.txt`
- Display decompression statistics

## 📊 Sample Output

### Compression Output:
```
Time taken: 0.123 sec
Input File Size: 1757565 bytes.
Compressed File Size: 987654 bytes.
Compression Ratio: 0.562
```

### Decompression Output:
```
Time taken: 0.089 sec
Input File (Compressed) Size: 987654 bytes.
Decompressed File Size: 1757565 bytes.
```

## 🔧 How It Works

### 1. Frequency Analysis
- The `FrequencyCounter` class reads the input file and counts the frequency of each character
- Creates a frequency map for all unique characters

### 2. Huffman Tree Construction
- Uses a priority queue (min-heap) to build the Huffman tree
- Characters with higher frequency get shorter codes
- Characters with lower frequency get longer codes

### 3. Code Generation
- Traverses the Huffman tree to generate optimal prefix codes
- No code is a prefix of another code (prefix property)

### 4. Compression
- Replaces each character with its corresponding Huffman code
- Writes the compressed data along with the tree structure (header)

### 5. Decompression
- Reads the header to reconstruct the Huffman tree
- Uses the tree to decode the compressed data back to original text

## 🧩 Core Components

### FrequencyCounter
- **Purpose**: Analyzes input files and counts character frequencies
- **Key Methods**: `readFile()`, `getFrequencyMap()`

### Huffman
- **Purpose**: Implements the core Huffman coding algorithm
- **Key Methods**: `huffer()`, `deHuffer()`, `compressTofile()`

### Node
- **Purpose**: Represents nodes in the Huffman tree
- **Properties**: Character, frequency, left/right children

## 📈 Performance

The compression ratio depends on the input file characteristics:
- **Text files**: Typically achieve 40-60% compression
- **Files with repeated patterns**: Higher compression ratios
- **Random data**: Lower compression ratios

## 🧪 Testing

The project includes a sample text file (`input.txt`) containing "Adventures of Huckleberry Finn" for testing purposes. You can:

1. Compress the sample file to see the algorithm in action
2. Decompress the output to verify lossless compression
3. Compare file sizes to measure compression effectiveness


## 👨‍💻 Author

Created as part of academic coursework demonstrating data structures and algorithms implementation.

## 🔗 References

- [Huffman Coding - Wikipedia](https://en.wikipedia.org/wiki/Huffman_coding)
- [Data Compression with Huffman Coding](https://www.geeksforgeeks.org/huffman-coding-greedy-algo-3/)
