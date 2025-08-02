# Algorithms
Initialize counters:

char_count ← 0  // Counts total characters

word_count ← 1 // Starts at 1 assuming sentence has at least one word

vowel_count ← 0 // Counts vowels

Define vowels:

vowels ← { 'a', 'e', 'i', 'o', 'u', 'A', 'E', 'I', 'O', 'U' }

Input sentence:

Read sentence from user (sentence must end with a period)

Process each character in the sentence:

For each character ch in the sentence:

Increment char_count by 1

If ch is a space:

Increment word_count by 1

Else if ch is in vowels:

Increment vowel_count by 1

Output the results:

Print char_count as total number of characters

Print word_count as total number of words

Print vowel_count as total number of vowels
