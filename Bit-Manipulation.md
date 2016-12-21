
##### 1. You  are  given  two  32-bit  numbers,  N  and  M,  and  two  bit  positions, i and j. Write  a method to set all bits between i and j in N equal to M (e.g., M becomes a substring of N located at i and starting at j).

    EXAMPLE:
    Input: N = 10000000000, M = 10101, i = 2, j = 6
    Output: N = 10001010100

머리 속으로 떠오르는 방법은 

(1) N의 i에서 j까지 비트를 0으로 만든 후 <br>
(2) M을 i만큼 레프트 시프트 한 후 i부터 j까지 N과 OR하는 것

##### 2. Given a (decimal - e.g. 3.72) number that is passed in as a string, print the binary representation. If the number can not be represented accurately in binary, print “ERROR"

#### 3. Given an integer, print the next smallest and next largest number that have the same number of 1 bits in their binary representation.