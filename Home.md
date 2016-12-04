# 1 Arrays and Strings

[[HashTable]]

---

### 1. Implement an algorithm to determine if a string has all unique characters. What if you cannot use additional data structures?

Ascii code는 0-127까지 크기는 128 bit 그리고 extended Ascii code는 0-255 까지이므로 1 Byte로 맵을 만들어 풀 수 있다. 

    unsigned char map = 0;
    #define CHK_CHR(c) map & (1 << (unsigned char)c)
    #define SET_CHR(c) map |= 1 << (unsigned char)c 

---

### 2. Implement a function void reverse(char* str) in C or C++ which reverses a null-terminated string.

---

### 3. Given two strings, write a method to decide if one is a permutation of the other

---

