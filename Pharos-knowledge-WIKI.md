# Pharos Knowledge WIKI
## Introduction
### Environment
* The pharos tools are well dockerized and could run inside docker containers on any operating system.
### Target
* The main target of pharos tools are 32-bit windows executable whose suffix is ".exe". However, pharos could also be used to analyze UNIX executable or 64-bit executable.
### Test
* Pharos provides test program with ".exe" suffix inside the "/test" directory.
## Tools
### APIAnalyer
* Used to detect if target API is been called in this program
* Execution time is relatively long.
* Verbose logging level 1-14 (default 3)
* Inputs
   * Executable
   * Signature file in JSON format (default windows system API)
* Outputs
   * Output file in text or JSON format (not working)
   * Graphviz file in text format

### OOanalyer
* Used to analysis and recovery of object-oriented constructs program
* Execution time is relatively long.
* Input executable should be written in C++
* Inputs
   * Executable
* Outputs
   * Output file in JSON format
   * Prolog facts in text format
   * Prolog results in text format

### PathAnalyzer
* Used to find paths between start address to goal address
* Execution time is relatively long.
* Inputs
   * Executable
   * Start address (Optional)
   * Goal address (Optional)
* Outputs
   * Z3 file in text format

### CallAnalyzer
* Used for reporting the static parameters to API calls in a binary program
* Execution time is relatively short.
* Inputs
   * Executable
   * File contains call list (Optional)
* Outputs
   * Output file in JSON format

### FN2Yara
* Used for generating YARA signatures of functions, could be used to compare the similarity of programs
* Execution time is almost instant
* Inputs
   * Executable
* Outputs
   * YARA file in text format

### FN2Hash
* Used for generating hashes of functions, could be used to compare the similarity of programs
* Execution time is almost instant
* Inputs
   * Executable
* Outputs
   * hash file in JSON format




