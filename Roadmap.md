This is a rough plan of the next versions of jutils. This module is intended to be as useful and accessible as possible.

## Upcoming releases

### `0.3.0` - _The Time Flies update_ (tbc)

- Timer class
  - `start()`, `stop()`, and `reset()` functions
  - Dunder functions for naming and representation
- Stopwatch class
  - `start()`, `lap()`, `stop()`, and `reset()` functions
  - Dunder functions for naming, representation and length

### `0.4.0` - _The Pipeline update_ (tbc)

- Pipelining classes
  - SIMD, MISD, and MIMD architectures
  - `function_list` attribute for instruction ordering
  - `threads` parameter for parallel processing
  - Dunder functions for naming, representation and length

### `0.5.0` - _The Sorted update_ (tbc)

- Sorting algorithm functions
  - Selection of algorithm implementations
  - Support for sorting various data types

## Intended features

### Averages

- [ ] Write average calculation functions
  - [ ] [Cubic mean](https://en.wikipedia.org/wiki/Cubic_mean)
  - [ ] [Interquartile mean](https://en.wikipedia.org/wiki/Interquartile_mean)
  - [ ] [Mean](https://en.wikipedia.org/wiki/Mean)
  - [ ] [Median](https://en.wikipedia.org/wiki/Median)
  - [ ] [Midrange](https://en.wikipedia.org/wiki/Mid-range)
  - [ ] [Mode](https://en.wikipedia.org/wiki/Mode_(statistics))
  - [ ] [Quadratic mean (Root mean square)](https://en.wikipedia.org/wiki/Root_mean_square)
  - [ ] [Range](https://en.wikipedia.org/wiki/Range_(statistics))
  - [ ] [Weighted mean](https://en.wikipedia.org/wiki/Weighted_arithmetic_mean)

### Calculators

- [ ] Create calculator classes
  - [ ] [Astrological Sign](https://www.tenthousandvillages.com/mosaic/your-guide-to-the-12-zodiac-dates-traits/) calculator
  - [ ] [Body Mass Index (BMI)](https://www.cdc.gov/healthyweight/assessing/bmi/adult_bmi/english_bmi_calculator/bmi_calculator.html) calculator
  - [ ] Common denominator calculator
  - [ ] Date difference
  - [ ] [Pythagorean theorem](https://en.wikipedia.org/wiki/Pythagorean_theorem) calculator
  - [ ] [Quartile](https://en.wikipedia.org/wiki/Quartile) calculator
  - [ ] Speed of sound calculator
  - [ ] Time difference
  - [ ] Timezone time calculator

### Converters

- [ ] Write [conversion](https://pesticidestewardship.org/calibration/measurements-conversions-and-formulas/) functions
  - [ ] Angle [degree](https://en.wikipedia.org/wiki/Degree_(angle)) conversions
  - [ ] Area conversions
  - [ ] Density conversions
  - [ ] Distance conversions
  - [ ] Force conversions
  - [ ] Heat conversions
  - [ ] Mass conversions
  - [ ] Pressure conversions
  - [ ] Temperature conversions
  - [ ] Time conversions
  - [ ] Viscosity conversions
  - [ ] Volume conversions
- [ ] Implement common BASE classes
  - [ ] BASE-1 [(Unary)](https://en.wikipedia.org/wiki/Unary_numeral_system)
  - [ ] BASE-2 [(Binary)](https://en.wikipedia.org/wiki/Binary_number)
  - [ ] BASE-8 [(Octal)](https://en.wikipedia.org/wiki/Octal)
  - [ ] BASE-10 [(Decimal)](https://en.wikipedia.org/wiki/Decimal)
  - [ ] BASE-16 [(Hexadecimal)](https://en.wikipedia.org/wiki/Hexadecimal)
  - [ ] Implement functions for respective classes
    - [ ] Addition
    - [ ] Subtraction
    - [ ] Multiplication
    - [ ] Division
- [ ] Implement color conversion functions
  - [ ] (R, G, B) to #Hex
  - [ ] #Hex to (R, G, B)
  - [ ] (R, G, B) to (C, M, Y, K)
  - [ ] (C, M, Y, K) to (R, G, B)
  - [ ] (R, G, B) to (H, S, L)
  - [ ] (H, S, L) to (R, G, B)
  - [ ] (R, G, B) to (H, S, V)
  - [ ] (H, S, V) to (R, G, B)

### Cryptography

- [ ] Implement [ciphers](https://www.techtarget.com/whatis/definition/ciphertext)
  - [ ] Alphabetic reversal cipher
  - [ ] [Caesar cipher](https://en.wikipedia.org/wiki/Caesar_cipher)
  - [ ] Polygraphic cypher
  - [ ] Substitution cipher
  - [ ] Transposition cipher
  - [ ] XOR cipher
- [ ] Implement cryptography algorithms

### Data structures

- [ ] Implement [data structures](https://www.geeksforgeeks.org/data-structures/)
  - [ ] Circular buffer
  - [ ] Graph
  - [ ] Hashmap
  - [ ] Heap
  - [ ] Linked list
  - [ ] Multimap
  - [ ] Multiset (Bag)
  - [ ] Queue
  - [ ] Self-organizing list
  - [ ] Skip list
  - [ ] Stack
  - [ ] Tree
  - [ ] Trie

### Language

- [ ] Implement [language games](https://en.wikipedia.org/wiki/Language_game)
  - [ ] [Anadrome (reverse word)](https://en.wikipedia.org/wiki/Anadrome) translator
  - [ ] [Back language](https://en.wikipedia.org/wiki/Back_slang) translator
  - [ ] Backtalk (reverse sentence) translator
  - [ ] [Braille](https://en.wikipedia.org/wiki/English_Braille#System) translator
  - [ ] [Gibberish](https://en.wikipedia.org/wiki/Gibberish_(game)) translator
  - [ ] [Inflationary English](https://en.wikipedia.org/wiki/Victor_Borge#Style) translator
  - [ ] [Kuş dili (Turkish Bird Language)](https://en.wikipedia.org/wiki/Turkish_bird_language) translator
  - [ ] [Leet (1337)](https://en.wikipedia.org/wiki/Leet) translator
  - [ ] [Pig Latin](https://en.wikipedia.org/wiki/Pig_Latin) translator
  - [ ] [Rövarspråket (Robber Language)](https://en.wikipedia.org/wiki/R%C3%B6varspr%C3%A5ket) translator
  - [ ] Scrambler [(Anagram translator)](https://en.wikipedia.org/wiki/Anagram)
  - [ ] [Shakespeare pronoun](https://academia.com.sg/basics-of-shakespeare-pronouns/) translator
  - [ ] [Tutnese (double-Dutch)](https://en.wikipedia.org/wiki/Tutnese) translator
  - [ ] [Vesre (reverse-syllable)](https://en.wikipedia.org/wiki/Vesre) translator

### Logic gates

- [ ] Implement [logic gate](https://en.wikipedia.org/wiki/Logic_gate) classes
  - [ ] [AND](https://en.wikipedia.org/wiki/AND_gate) [(conjunction)](https://en.wikipedia.org/wiki/Logical_conjunction) gate
  - [ ] [BUF (buffer)](https://en.wikipedia.org/wiki/Digital_buffer) gate
  - [ ] [OR](https://en.wikipedia.org/wiki/OR_gate) [(disjunction)](https://en.wikipedia.org/wiki/Logical_disjunction) gate
  - [ ] [NAND](https://en.wikipedia.org/wiki/NAND_gate) [(Alternative denial)](https://en.wikipedia.org/wiki/Sheffer_stroke) gate
  - [ ] [NOR](https://en.wikipedia.org/wiki/NOR_gate) [(Joint Denial)](https://en.wikipedia.org/wiki/Logical_NOR) gate
  - [ ] [NOT (inverter)](https://en.wikipedia.org/wiki/Inverter_(logic_gate)) gate
  - [ ] [XOR](https://en.wikipedia.org/wiki/XOR_gate) [(Exclusive or)](https://en.wikipedia.org/wiki/Exclusive_or) gate
  - [ ] [XNOR](https://en.wikipedia.org/wiki/XNOR_gate) [(Biconditional)](https://en.wikipedia.org/wiki/Logical_biconditional) gate

### Pipelining
- [ ] Implement a pipeline framework
  - [ ] [Data pipeline](https://en.wikipedia.org/wiki/Pipeline_(computing)) [(SIMD)](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data)
  - [ ] [Instruction pipeline](https://en.wikipedia.org/wiki/Pipeline_(software)) [(MISD)](https://en.wikipedia.org/wiki/Multiple_instruction,_single_data)

### Sorters

- [ ] Implement [sorting algorithms](https://www.geeksforgeeks.org/sorting-algorithms/)
  - [ ] Bingo sort
  - [ ] Bubble sort
  - [ ] Bucket sort
  - [ ] Counting sort
  - [ ] Heap sort
  - [ ] Insertion sort
  - [ ] Merge sort
  - [ ] Quicksort
  - [ ] Radix sort
  - [ ] Selection sort
  - [ ] Shell sort
- [ ] Write language sorting algorithms
  - [ ] Sentence-word sorter
  - [ ] Word-letter sorter

### Terminal formatting

- [x] Implement text formatting classes for terminal output
  - [x] Background [colors](https://en.wikipedia.org/wiki/ANSI_escape_code#Colors)
  - [X] Text [colors](https://en.wikipedia.org/wiki/ANSI_escape_code#Colors)
  - [x] Text [formatting](https://stackoverflow.com/a/39452138) (Bold, Italic, Underline, etc.)
- [ ] Implement different solutions for different platforms

### Timers

- [ ] Create timer classes
  - [ ] Timer
  - [ ] Stopwatch

### Utilities

- [ ] Write utility functions
  - [ ] Array reverser
  - [ ] Binary [adder](https://en.wikipedia.org/wiki/Adder_(electronics))
  - [ ] Binary [subtractor](https://en.wikipedia.org/wiki/Subtractor)
  - [ ] [Decibel equivalence](https://ehs.yale.edu/sites/default/files/files/decibel-level-chart.pdf) tool
  - [ ] [Egyptian numeral](https://en.wikipedia.org/wiki/Egyptian_numerals) converter
  - [ ] [Happy number](https://en.wikipedia.org/wiki/Happy_number) checker
  - [x] [Hello, World!](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program) function
  - [ ] [Linked list](https://en.wikipedia.org/wiki/Linked_list) reverser
  - [ ] List duplicate remover
  - [ ] [Palindrome](https://en.wikipedia.org/wiki/Palindrome) checker (both string and integer)
  - [ ] [Parentheses](https://en.wikipedia.org/wiki/Bracket#Parentheses) validation checker
  - [ ] [Prime number](https://en.wikipedia.org/wiki/Prime_number) checker
  - [ ] [Roman numeral](https://en.wikipedia.org/wiki/Roman_numerals) converter
  - [ ] Implement array/set operators
    - [ ] Complement (NOT) - return list
    - [ ] Difference/subtraction (XOR) - return list
    - [ ] Disjoint/mutually exclusive (AND = null) - return boolean
    - [ ] Intersection (AND) - return list
    - [ ] Union (OR) - return list