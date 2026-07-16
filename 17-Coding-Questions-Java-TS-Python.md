# Coding Interview Questions — Java, TypeScript & Python

*Part of the QA/SDET Interview Guide (ShapeMyInterview "Coding" category). AI Testing questions are covered separately in the AI/Agentic/MCP guide.*

Every question below includes: a one-line understanding of the problem, a working solution in **Java**, **TypeScript**, and **Python**, and its **time/space complexity**. For simple OOP-demonstration questions (encapsulation, inheritance, etc.) complexity is trivial (O(1)) since the point of the exercise is the design, not algorithmic efficiency — this is noted explicitly rather than forced.

**Difficulty tiers (matches the source site):** Easy (39) → Medium (106) → Hard (69) → Expert (6) = 220 questions total.

---

## EASY (1–39)

### 1. Capitalize the first letter of each word

**Understanding:** Split the sentence into words, uppercase each word's first character, rejoin with spaces.

**Java:**
```java
public static String capitalizeWords(String s) {
    String[] words = s.split(" ");
    StringBuilder sb = new StringBuilder();
    for (String w : words) {
        if (!w.isEmpty()) {
            sb.append(Character.toUpperCase(w.charAt(0)))
              .append(w.substring(1))
              .append(" ");
        }
    }
    return sb.toString().trim();
}
```
**TypeScript:**
```typescript
function capitalizeWords(s: string): string {
  return s
    .split(" ")
    .map(w => w.length ? w[0].toUpperCase() + w.slice(1) : w)
    .join(" ");
}
```
**Python:**
```python
def capitalize_words(s: str) -> str:
    return " ".join(word.capitalize() for word in s.split(" "))
```
**Complexity:** Time: O(n) where n = string length. Space: O(n) for the output string.

---

### 2. Check whether a number is a palindrome

**Understanding:** A number reads the same forwards and backwards (e.g., 121). Reverse the number and compare to the original.

**Java:**
```java
public static boolean isPalindrome(int num) {
    int original = num, reversed = 0;
    while (num != 0) {
        reversed = reversed * 10 + num % 10;
        num /= 10;
    }
    return original == reversed;
}
```
**TypeScript:**
```typescript
function isPalindrome(num: number): boolean {
  const original = num;
  let reversed = 0;
  while (num !== 0) {
    reversed = reversed * 10 + (num % 10);
    num = Math.trunc(num / 10);
  }
  return original === reversed;
}
```
**Python:**
```python
def is_palindrome(num: int) -> bool:
    return str(num) == str(num)[::-1]
```
**Complexity:** Time: O(d) where d = number of digits. Space: O(1) (O(d) for the Python string approach).

---

### 3. Check whether a number is a perfect number

**Understanding:** A perfect number equals the sum of its proper divisors (e.g., 28 = 1+2+4+7+14).

**Java:**
```java
public static boolean isPerfectNumber(int n) {
    if (n <= 1) return false;
    int sum = 1;
    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0) {
            sum += i;
            if (i != n / i) sum += n / i;
        }
    }
    return sum == n;
}
```
**TypeScript:**
```typescript
function isPerfectNumber(n: number): boolean {
  if (n <= 1) return false;
  let sum = 1;
  for (let i = 2; i * i <= n; i++) {
    if (n % i === 0) {
      sum += i;
      if (i !== n / i) sum += n / i;
    }
  }
  return sum === n;
}
```
**Python:**
```python
def is_perfect_number(n: int) -> bool:
    if n <= 1:
        return False
    total = 1
    i = 2
    while i * i <= n:
        if n % i == 0:
            total += i
            if i != n // i:
                total += n // i
        i += 1
    return total == n
```
**Complexity:** Time: O(√n) — only check divisors up to √n. Space: O(1).

---

### 4. Check whether a number is an Armstrong number

**Understanding:** A number equals the sum of its own digits each raised to the power of the digit count (e.g., 153 = 1³+5³+3³).

**Java:**
```java
public static boolean isArmstrong(int num) {
    int original = num, digits = String.valueOf(num).length(), sum = 0;
    while (num != 0) {
        int d = num % 10;
        sum += Math.pow(d, digits);
        num /= 10;
    }
    return sum == original;
}
```
**TypeScript:**
```typescript
function isArmstrong(num: number): boolean {
  const original = num;
  const digits = String(num).length;
  let sum = 0, n = num;
  while (n !== 0) {
    const d = n % 10;
    sum += Math.pow(d, digits);
    n = Math.trunc(n / 10);
  }
  return sum === original;
}
```
**Python:**
```python
def is_armstrong(num: int) -> bool:
    digits = len(str(num))
    return sum(int(d) ** digits for d in str(num)) == num
```
**Complexity:** Time: O(d) where d = number of digits. Space: O(1).

---

### 5. Check whether a number is even or odd

**Understanding:** Use the modulo operator; a number is even if divisible by 2 with no remainder.

**Java:**
```java
public static String evenOrOdd(int n) {
    return (n % 2 == 0) ? "Even" : "Odd";
}
```
**TypeScript:**
```typescript
function evenOrOdd(n: number): string {
  return n % 2 === 0 ? "Even" : "Odd";
}
```
**Python:**
```python
def even_or_odd(n: int) -> str:
    return "Even" if n % 2 == 0 else "Odd"
```
**Complexity:** Time: O(1). Space: O(1).

---

### 6. Check whether a number is prime

**Understanding:** A prime number has no divisors other than 1 and itself; test divisibility only up to √n.

**Java:**
```java
public static boolean isPrime(int n) {
    if (n < 2) return false;
    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0) return false;
    }
    return true;
}
```
**TypeScript:**
```typescript
function isPrime(n: number): boolean {
  if (n < 2) return false;
  for (let i = 2; i * i <= n; i++) {
    if (n % i === 0) return false;
  }
  return true;
}
```
**Python:**
```python
def is_prime(n: int) -> bool:
    if n < 2:
        return False
    return all(n % i != 0 for i in range(2, int(n ** 0.5) + 1))
```
**Complexity:** Time: O(√n). Space: O(1).

---

### 7. Check whether a string contains only digits

**Understanding:** Verify every character in the string is a numeral 0-9.

**Java:**
```java
public static boolean isAllDigits(String s) {
    return !s.isEmpty() && s.chars().allMatch(Character::isDigit);
}
```
**TypeScript:**
```typescript
function isAllDigits(s: string): boolean {
  return s.length > 0 && /^[0-9]+$/.test(s);
}
```
**Python:**
```python
def is_all_digits(s: str) -> bool:
    return s.isdigit()
```
**Complexity:** Time: O(n). Space: O(1).

---

### 8. Check whether a string is palindrome

**Understanding:** Compare the string to its reverse.

**Java:**
```java
public static boolean isStringPalindrome(String s) {
    String clean = s.toLowerCase().replaceAll("[^a-z0-9]", "");
    return clean.equals(new StringBuilder(clean).reverse().toString());
}
```
**TypeScript:**
```typescript
function isStringPalindrome(s: string): boolean {
  const clean = s.toLowerCase().replace(/[^a-z0-9]/g, "");
  return clean === clean.split("").reverse().join("");
}
```
**Python:**
```python
def is_string_palindrome(s: str) -> bool:
    clean = "".join(ch.lower() for ch in s if ch.isalnum())
    return clean == clean[::-1]
```
**Complexity:** Time: O(n). Space: O(n) for the cleaned/reversed copy.

---

### 9. Check whether two strings are anagrams

**Understanding:** Two strings are anagrams if they contain exactly the same characters with the same frequencies, just rearranged.

**Java:**
```java
public static boolean areAnagrams(String a, String b) {
    if (a.length() != b.length()) return false;
    char[] c1 = a.toCharArray(), c2 = b.toCharArray();
    Arrays.sort(c1);
    Arrays.sort(c2);
    return Arrays.equals(c1, c2);
}
```
**TypeScript:**
```typescript
function areAnagrams(a: string, b: string): boolean {
  if (a.length !== b.length) return false;
  const sort = (s: string) => s.split("").sort().join("");
  return sort(a) === sort(b);
}
```
**Python:**
```python
def are_anagrams(a: str, b: str) -> bool:
    return sorted(a) == sorted(b)
```
**Complexity:** Time: O(n log n) due to sorting (O(n) possible using frequency counting arrays). Space: O(n).

---

### 10. Count frequency of each character in a string

**Understanding:** Build a map of character → occurrence count.

**Java:**
```java
public static Map<Character, Integer> charFrequency(String s) {
    Map<Character, Integer> freq = new LinkedHashMap<>();
    for (char c : s.toCharArray()) {
        freq.merge(c, 1, Integer::sum);
    }
    return freq;
}
```
**TypeScript:**
```typescript
function charFrequency(s: string): Map<string, number> {
  const freq = new Map<string, number>();
  for (const c of s) {
    freq.set(c, (freq.get(c) ?? 0) + 1);
  }
  return freq;
}
```
**Python:**
```python
from collections import Counter

def char_frequency(s: str) -> dict:
    return dict(Counter(s))
```
**Complexity:** Time: O(n). Space: O(k) where k = number of distinct characters.

---

### 11. Count occurrences of a substring in a string

**Understanding:** Count non-overlapping occurrences of a substring within a larger string.

**Java:**
```java
public static int countOccurrences(String str, String sub) {
    int count = 0, idx = 0;
    while ((idx = str.indexOf(sub, idx)) != -1) {
        count++;
        idx += sub.length();
    }
    return count;
}
```
**TypeScript:**
```typescript
function countOccurrences(str: string, sub: string): number {
  let count = 0, idx = 0;
  while ((idx = str.indexOf(sub, idx)) !== -1) {
    count++;
    idx += sub.length;
  }
  return count;
}
```
**Python:**
```python
def count_occurrences(s: str, sub: str) -> int:
    return s.count(sub)
```
**Complexity:** Time: O(n·m) worst case (n = string length, m = substring length) with naive search. Space: O(1).

---

### 12. Count the number of digits in a number

**Understanding:** Repeatedly divide by 10 until zero, counting iterations.

**Java:**
```java
public static int countDigits(int n) {
    n = Math.abs(n);
    if (n == 0) return 1;
    int count = 0;
    while (n != 0) {
        count++;
        n /= 10;
    }
    return count;
}
```
**TypeScript:**
```typescript
function countDigits(n: number): number {
  n = Math.abs(n);
  return n === 0 ? 1 : Math.floor(Math.log10(n)) + 1;
}
```
**Python:**
```python
def count_digits(n: int) -> int:
    return len(str(abs(n)))
```
**Complexity:** Time: O(d) (or O(1) for the log10 approach). Space: O(1).

---

### 13. Count the number of words in a sentence

**Understanding:** Split the sentence on whitespace and count non-empty tokens.

**Java:**
```java
public static int countWords(String sentence) {
    String trimmed = sentence.trim();
    if (trimmed.isEmpty()) return 0;
    return trimmed.split("\\s+").length;
}
```
**TypeScript:**
```typescript
function countWords(sentence: string): number {
  const trimmed = sentence.trim();
  return trimmed === "" ? 0 : trimmed.split(/\s+/).length;
}
```
**Python:**
```python
def count_words(sentence: str) -> int:
    return len(sentence.split())
```
**Complexity:** Time: O(n). Space: O(w) where w = number of words.

---

### 14. Count vowels and consonants in a string

**Understanding:** Iterate through the string, classifying each alphabetic character as a vowel or consonant.

**Java:**
```java
public static int[] countVowelsConsonants(String s) {
    int vowels = 0, consonants = 0;
    String vowelSet = "aeiouAEIOU";
    for (char c : s.toCharArray()) {
        if (Character.isLetter(c)) {
            if (vowelSet.indexOf(c) != -1) vowels++;
            else consonants++;
        }
    }
    return new int[]{vowels, consonants};
}
```
**TypeScript:**
```typescript
function countVowelsConsonants(s: string): { vowels: number; consonants: number } {
  const vowelSet = new Set("aeiouAEIOU");
  let vowels = 0, consonants = 0;
  for (const c of s) {
    if (/[a-zA-Z]/.test(c)) {
      vowelSet.has(c) ? vowels++ : consonants++;
    }
  }
  return { vowels, consonants };
}
```
**Python:**
```python
def count_vowels_consonants(s: str) -> tuple[int, int]:
    vowels = sum(1 for c in s if c.lower() in "aeiou")
    consonants = sum(1 for c in s if c.isalpha() and c.lower() not in "aeiou")
    return vowels, consonants
```
**Complexity:** Time: O(n). Space: O(1).

---

### 15. Demonstrate method overloading in a class

**Understanding:** Method overloading = defining multiple methods with the same name but different parameter lists (types/count), resolved at compile time. Java supports true overloading; TypeScript simulates it with union types or optional params; Python has no native overloading (last definition wins) — it's simulated with default/variadic arguments or `@typing.overload` for type-checking only.

**Java:**
```java
class Calculator {
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }
    int add(int a, int b, int c) { return a + b + c; }
}
```
**TypeScript:**
```typescript
class Calculator {
  add(a: number, b: number): number;
  add(a: number, b: number, c: number): number;
  add(a: number, b: number, c?: number): number {
    return c !== undefined ? a + b + c : a + b;
  }
}
```
**Python:**
```python
class Calculator:
    # Python has no true overloading; simulate with default/optional args
    def add(self, a, b, c=None):
        return a + b + c if c is not None else a + b
```
**Complexity:** N/A — this is a language-feature/design demonstration, not an algorithm. Each `add` call itself is O(1) time and space.

---

### 16. Find duplicate characters in a string

**Understanding:** Track character counts and report which characters appear more than once.

**Java:**
```java
public static Set<Character> findDuplicateChars(String s) {
    Map<Character, Integer> freq = new HashMap<>();
    for (char c : s.toCharArray()) freq.merge(c, 1, Integer::sum);
    Set<Character> duplicates = new LinkedHashSet<>();
    for (var entry : freq.entrySet()) {
        if (entry.getValue() > 1) duplicates.add(entry.getKey());
    }
    return duplicates;
}
```
**TypeScript:**
```typescript
function findDuplicateChars(s: string): string[] {
  const freq = new Map<string, number>();
  for (const c of s) freq.set(c, (freq.get(c) ?? 0) + 1);
  return [...freq.entries()].filter(([, count]) => count > 1).map(([c]) => c);
}
```
**Python:**
```python
from collections import Counter

def find_duplicate_chars(s: str) -> list[str]:
    return [ch for ch, count in Counter(s).items() if count > 1]
```
**Complexity:** Time: O(n). Space: O(k) where k = distinct characters.

---

### 17. Find the GCD of two numbers

**Understanding:** The Greatest Common Divisor is found efficiently via the Euclidean algorithm: `gcd(a, b) = gcd(b, a % b)` until b is 0.

**Java:**
```java
public static int gcd(int a, int b) {
    return b == 0 ? a : gcd(b, a % b);
}
```
**TypeScript:**
```typescript
function gcd(a: number, b: number): number {
  return b === 0 ? a : gcd(b, a % b);
}
```
**Python:**
```python
def gcd(a: int, b: int) -> int:
    return a if b == 0 else gcd(b, a % b)
```
**Complexity:** Time: O(log(min(a,b))). Space: O(log(min(a,b))) for recursion stack (O(1) if written iteratively).

---

### 18. Find the LCM of two numbers

**Understanding:** LCM(a,b) = (a × b) / GCD(a,b) — leverages the GCD relationship to avoid brute-force searching.

**Java:**
```java
public static int lcm(int a, int b) {
    return (a / gcd(a, b)) * b;
}
```
**TypeScript:**
```typescript
function lcm(a: number, b: number): number {
  return (a / gcd(a, b)) * b;
}
```
**Python:**
```python
def lcm(a: int, b: int) -> int:
    return (a // gcd(a, b)) * b
```
**Complexity:** Time: O(log(min(a,b))) — dominated by the GCD call. Space: O(1).

---

### 19. Find the factorial of a number

**Understanding:** n! = n × (n-1) × ... × 1. Compute iteratively to avoid deep recursion for large n.

**Java:**
```java
public static long factorial(int n) {
    long result = 1;
    for (int i = 2; i <= n; i++) result *= i;
    return result;
}
```
**TypeScript:**
```typescript
function factorial(n: number): number {
  let result = 1;
  for (let i = 2; i <= n; i++) result *= i;
  return result;
}
```
**Python:**
```python
import math

def factorial(n: int) -> int:
    return math.factorial(n)
```
**Complexity:** Time: O(n). Space: O(1).

---

### 20. Find the first non-repeated character in a string

**Understanding:** Count frequencies first, then scan left-to-right to find the first character with a count of exactly 1 (preserves original order).

**Java:**
```java
public static Character firstNonRepeated(String s) {
    Map<Character, Integer> freq = new LinkedHashMap<>();
    for (char c : s.toCharArray()) freq.merge(c, 1, Integer::sum);
    for (char c : s.toCharArray()) {
        if (freq.get(c) == 1) return c;
    }
    return null;
}
```
**TypeScript:**
```typescript
function firstNonRepeated(s: string): string | null {
  const freq = new Map<string, number>();
  for (const c of s) freq.set(c, (freq.get(c) ?? 0) + 1);
  for (const c of s) {
    if (freq.get(c) === 1) return c;
  }
  return null;
}
```
**Python:**
```python
from collections import Counter

def first_non_repeated(s: str) -> str | None:
    freq = Counter(s)
    for ch in s:
        if freq[ch] == 1:
            return ch
    return None
```
**Complexity:** Time: O(n). Space: O(k) distinct characters.

---

### 21. Find the largest and smallest number in an array

**Understanding:** Single pass tracking running min and max.

**Java:**
```java
public static int[] minMax(int[] arr) {
    int min = arr[0], max = arr[0];
    for (int n : arr) {
        if (n < min) min = n;
        if (n > max) max = n;
    }
    return new int[]{min, max};
}
```
**TypeScript:**
```typescript
function minMax(arr: number[]): [number, number] {
  let min = arr[0], max = arr[0];
  for (const n of arr) {
    if (n < min) min = n;
    if (n > max) max = n;
  }
  return [min, max];
}
```
**Python:**
```python
def min_max(arr: list[int]) -> tuple[int, int]:
    return min(arr), max(arr)
```
**Complexity:** Time: O(n). Space: O(1).

---

### 22. Find the largest digit in a number

**Understanding:** Break the number into digits and track the maximum.

**Java:**
```java
public static int largestDigit(int n) {
    n = Math.abs(n);
    int max = 0;
    while (n != 0) {
        max = Math.max(max, n % 10);
        n /= 10;
    }
    return max;
}
```
**TypeScript:**
```typescript
function largestDigit(n: number): number {
  n = Math.abs(n);
  let max = 0;
  while (n !== 0) {
    max = Math.max(max, n % 10);
    n = Math.trunc(n / 10);
  }
  return max;
}
```
**Python:**
```python
def largest_digit(n: int) -> int:
    return max(int(d) for d in str(abs(n)))
```
**Complexity:** Time: O(d). Space: O(1).

---

### 23. Find the longest word in a sentence

**Understanding:** Split into words and track the one with maximum length.

**Java:**
```java
public static String longestWord(String sentence) {
    String[] words = sentence.split("\\s+");
    String longest = "";
    for (String w : words) {
        if (w.length() > longest.length()) longest = w;
    }
    return longest;
}
```
**TypeScript:**
```typescript
function longestWord(sentence: string): string {
  return sentence.split(/\s+/).reduce((a, b) => (b.length > a.length ? b : a), "");
}
```
**Python:**
```python
def longest_word(sentence: str) -> str:
    return max(sentence.split(), key=len)
```
**Complexity:** Time: O(n). Space: O(w) for the split words array.

---

### 24. Generate the Fibonacci series up to N terms

**Understanding:** Each term is the sum of the two preceding ones (0, 1, 1, 2, 3, 5, ...). Iterative generation avoids exponential-time naive recursion.

**Java:**
```java
public static List<Long> fibonacci(int n) {
    List<Long> series = new ArrayList<>();
    long a = 0, b = 1;
    for (int i = 0; i < n; i++) {
        series.add(a);
        long next = a + b;
        a = b;
        b = next;
    }
    return series;
}
```
**TypeScript:**
```typescript
function fibonacci(n: number): number[] {
  const series: number[] = [];
  let a = 0, b = 1;
  for (let i = 0; i < n; i++) {
    series.push(a);
    [a, b] = [b, a + b];
  }
  return series;
}
```
**Python:**
```python
def fibonacci(n: int) -> list[int]:
    series = []
    a, b = 0, 1
    for _ in range(n):
        series.append(a)
        a, b = b, a + b
    return series
```
**Complexity:** Time: O(n). Space: O(n) to store the series (O(1) if only the last value is needed).

---

### 25. Implement linear search on an array

**Understanding:** Scan every element sequentially until a match is found — no assumption of sorted order.

**Java:**
```java
public static int linearSearch(int[] arr, int target) {
    for (int i = 0; i < arr.length; i++) {
        if (arr[i] == target) return i;
    }
    return -1;
}
```
**TypeScript:**
```typescript
function linearSearch(arr: number[], target: number): number {
  return arr.indexOf(target);
}
```
**Python:**
```python
def linear_search(arr: list[int], target: int) -> int:
    for i, val in enumerate(arr):
        if val == target:
            return i
    return -1
```
**Complexity:** Time: O(n) worst case. Space: O(1).

---

### 26. Print all prime numbers between 1 and N

**Understanding:** Use the Sieve of Eratosthenes for efficiency — mark multiples of each prime as non-prime.

**Java:**
```java
public static List<Integer> primesUpTo(int n) {
    boolean[] isComposite = new boolean[n + 1];
    List<Integer> primes = new ArrayList<>();
    for (int i = 2; i <= n; i++) {
        if (!isComposite[i]) {
            primes.add(i);
            for (int j = i * 2; j <= n; j += i) isComposite[j] = true;
        }
    }
    return primes;
}
```
**TypeScript:**
```typescript
function primesUpTo(n: number): number[] {
  const isComposite = new Array(n + 1).fill(false);
  const primes: number[] = [];
  for (let i = 2; i <= n; i++) {
    if (!isComposite[i]) {
      primes.push(i);
      for (let j = i * 2; j <= n; j += i) isComposite[j] = true;
    }
  }
  return primes;
}
```
**Python:**
```python
def primes_up_to(n: int) -> list[int]:
    is_composite = [False] * (n + 1)
    primes = []
    for i in range(2, n + 1):
        if not is_composite[i]:
            primes.append(i)
            for j in range(i * 2, n + 1, i):
                is_composite[j] = True
    return primes
```
**Complexity:** Time: O(n log log n) — the Sieve of Eratosthenes. Space: O(n) for the boolean array.

---

### 27. Remove all spaces from a string

**Understanding:** Filter out whitespace characters.

**Java:**
```java
public static String removeSpaces(String s) {
    return s.replaceAll("\\s", "");
}
```
**TypeScript:**
```typescript
function removeSpaces(s: string): string {
  return s.replace(/\s/g, "");
}
```
**Python:**
```python
def remove_spaces(s: str) -> str:
    return "".join(s.split())
```
**Complexity:** Time: O(n). Space: O(n).

---

### 28. Remove duplicate characters from a string

**Understanding:** Keep only the first occurrence of each character, preserving original order.

**Java:**
```java
public static String removeDuplicateChars(String s) {
    LinkedHashSet<Character> seen = new LinkedHashSet<>();
    for (char c : s.toCharArray()) seen.add(c);
    StringBuilder sb = new StringBuilder();
    for (char c : seen) sb.append(c);
    return sb.toString();
}
```
**TypeScript:**
```typescript
function removeDuplicateChars(s: string): string {
  return [...new Set(s)].join("");
}
```
**Python:**
```python
def remove_duplicate_chars(s: str) -> str:
    return "".join(dict.fromkeys(s))
```
**Complexity:** Time: O(n). Space: O(k) distinct characters.

---

### 29. Remove duplicates from a list using set

**Understanding:** A set only holds unique elements — converting a list through a set removes duplicates (order not preserved unless a dict-based/ordered structure is used).

**Java:**
```java
public static List<Integer> removeDuplicates(List<Integer> list) {
    return new ArrayList<>(new LinkedHashSet<>(list)); // LinkedHashSet preserves order
}
```
**TypeScript:**
```typescript
function removeDuplicates(list: number[]): number[] {
  return [...new Set(list)];
}
```
**Python:**
```python
def remove_duplicates(lst: list) -> list:
    return list(dict.fromkeys(lst))  # preserves order (plain set() would not)
```
**Complexity:** Time: O(n). Space: O(n).

---

### 30. Remove duplicates from an array using Set

**Understanding:** Same technique as #29, applied to arrays specifically — this is effectively a duplicate of the previous question under a different label.

**Java:**
```java
public static int[] removeDuplicatesArray(int[] arr) {
    Set<Integer> set = new LinkedHashSet<>();
    for (int n : arr) set.add(n);
    return set.stream().mapToInt(Integer::intValue).toArray();
}
```
**TypeScript:**
```typescript
function removeDuplicatesArray(arr: number[]): number[] {
  return Array.from(new Set(arr));
}
```
**Python:**
```python
def remove_duplicates_array(arr: list) -> list:
    return list(dict.fromkeys(arr))
```
**Complexity:** Time: O(n). Space: O(n).

---

### 31. Reverse a number

**Understanding:** Repeatedly extract the last digit and build the reversed number.

**Java:**
```java
public static int reverseNumber(int n) {
    int reversed = 0;
    while (n != 0) {
        reversed = reversed * 10 + n % 10;
        n /= 10;
    }
    return reversed;
}
```
**TypeScript:**
```typescript
function reverseNumber(n: number): number {
  let reversed = 0;
  while (n !== 0) {
    reversed = reversed * 10 + (n % 10);
    n = Math.trunc(n / 10);
  }
  return reversed;
}
```
**Python:**
```python
def reverse_number(n: int) -> int:
    sign = -1 if n < 0 else 1
    return sign * int(str(abs(n))[::-1])
```
**Complexity:** Time: O(d). Space: O(1).

---

### 32. Reverse a string

**Understanding:** General-purpose string reversal (each language's idiomatic built-in approach).

**Java:**
```java
public static String reverseString(String s) {
    return new StringBuilder(s).reverse().toString();
}
```
**TypeScript:**
```typescript
function reverseString(s: string): string {
  return s.split("").reverse().join("");
}
```
**Python:**
```python
def reverse_string(s: str) -> str:
    return s[::-1]
```
**Complexity:** Time: O(n). Space: O(n).

---

### 33. Reverse a string in JavaScript without using built-in reverse()

**Understanding:** Manually swap characters from both ends toward the middle (two-pointer technique), since `.reverse()` is disallowed.

**TypeScript (primary — question is JS-specific):**
```typescript
function reverseStringManual(s: string): string {
  const chars = s.split("");
  let left = 0, right = chars.length - 1;
  while (left < right) {
    [chars[left], chars[right]] = [chars[right], chars[left]];
    left++;
    right--;
  }
  return chars.join("");
}
```
**Java (equivalent, without StringBuilder.reverse()):**
```java
public static String reverseStringManual(String s) {
    char[] chars = s.toCharArray();
    int left = 0, right = chars.length - 1;
    while (left < right) {
        char temp = chars[left];
        chars[left] = chars[right];
        chars[right] = temp;
        left++; right--;
    }
    return new String(chars);
}
```
**Python (equivalent, without slicing):**
```python
def reverse_string_manual(s: str) -> str:
    chars = list(s)
    left, right = 0, len(chars) - 1
    while left < right:
        chars[left], chars[right] = chars[right], chars[left]
        left += 1
        right -= 1
    return "".join(chars)
```
**Complexity:** Time: O(n). Space: O(n) (a new character array is needed since strings are immutable in all three languages).

---

### 34. Reverse a string using Python slicing

**Understanding:** Python-specific idiom — `s[::-1]` uses slice notation with a step of -1 to walk the string backwards.

**Python (primary):**
```python
def reverse_string_slicing(s: str) -> str:
    return s[::-1]
```
**Java (closest equivalent idiom — StringBuilder.reverse()):**
```java
public static String reverseString(String s) {
    return new StringBuilder(s).reverse().toString();
}
```
**TypeScript (closest equivalent idiom — spread + reverse):**
```typescript
function reverseString(s: string): string {
  return [...s].reverse().join("");
}
```
**Complexity:** Time: O(n). Space: O(n).

---

### 35. Reverse an array

**Understanding:** Swap elements from both ends toward the center.

**Java:**
```java
public static void reverseArray(int[] arr) {
    int left = 0, right = arr.length - 1;
    while (left < right) {
        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;
        left++; right--;
    }
}
```
**TypeScript:**
```typescript
function reverseArray(arr: number[]): number[] {
  return arr.reverse();
}
```
**Python:**
```python
def reverse_array(arr: list) -> list:
    return arr[::-1]
```
**Complexity:** Time: O(n). Space: O(1) in-place for Java; O(n) for the copying approaches in TS/Python.

---

### 36. Reverse each word in a sentence

**Understanding:** Split into words, reverse each word individually, keep word order unchanged.

**Java:**
```java
public static String reverseEachWord(String sentence) {
    String[] words = sentence.split(" ");
    StringBuilder result = new StringBuilder();
    for (String w : words) {
        result.append(new StringBuilder(w).reverse()).append(" ");
    }
    return result.toString().trim();
}
```
**TypeScript:**
```typescript
function reverseEachWord(sentence: string): string {
  return sentence.split(" ").map(w => w.split("").reverse().join("")).join(" ");
}
```
**Python:**
```python
def reverse_each_word(sentence: str) -> str:
    return " ".join(word[::-1] for word in sentence.split(" "))
```
**Complexity:** Time: O(n). Space: O(n).

---

### 37. Sum of all elements of an array

**Understanding:** Accumulate a running total over the array.

**Java:**
```java
public static int sumArray(int[] arr) {
    int sum = 0;
    for (int n : arr) sum += n;
    return sum;
}
```
**TypeScript:**
```typescript
function sumArray(arr: number[]): number {
  return arr.reduce((sum, n) => sum + n, 0);
}
```
**Python:**
```python
def sum_array(arr: list[int]) -> int:
    return sum(arr)
```
**Complexity:** Time: O(n). Space: O(1).

---

### 38. Sum of digits of a number

**Understanding:** Extract each digit via modulo/division and accumulate.

**Java:**
```java
public static int sumOfDigits(int n) {
    n = Math.abs(n);
    int sum = 0;
    while (n != 0) {
        sum += n % 10;
        n /= 10;
    }
    return sum;
}
```
**TypeScript:**
```typescript
function sumOfDigits(n: number): number {
  n = Math.abs(n);
  let sum = 0;
  while (n !== 0) {
    sum += n % 10;
    n = Math.trunc(n / 10);
  }
  return sum;
}
```
**Python:**
```python
def sum_of_digits(n: int) -> int:
    return sum(int(d) for d in str(abs(n)))
```
**Complexity:** Time: O(d). Space: O(1).

---

### 39. Swap two numbers without using a third variable

**Understanding:** Use arithmetic (addition/subtraction) or XOR bitwise tricks, or language-level tuple unpacking, to swap without a temp variable.

**Java:**
```java
public static int[] swapNumbers(int a, int b) {
    a = a + b;
    b = a - b;
    a = a - b;
    return new int[]{a, b};
}
```
**TypeScript:**
```typescript
function swapNumbers(a: number, b: number): [number, number] {
  [a, b] = [b, a]; // destructuring swap — idiomatic "no third variable"
  return [a, b];
}
```
**Python:**
```python
def swap_numbers(a: int, b: int) -> tuple[int, int]:
    a, b = b, a  # tuple unpacking swap
    return a, b
```
**Complexity:** Time: O(1). Space: O(1).

---

## MEDIUM (40–145)

### 40. Async / await coding problem: fetch and combine two APIs

**Understanding:** Call two independent APIs concurrently (not sequentially) and merge their results once both resolve — using `Promise.all`/`asyncio.gather`/parallel futures instead of awaiting one after another, which would double the latency unnecessarily.

**Java (using CompletableFuture):**
```java
public static Map<String, Object> fetchAndCombine() throws Exception {
    CompletableFuture<String> userFuture = CompletableFuture.supplyAsync(() -> fetchUser());
    CompletableFuture<String> ordersFuture = CompletableFuture.supplyAsync(() -> fetchOrders());
    CompletableFuture.allOf(userFuture, ordersFuture).join();

    Map<String, Object> combined = new HashMap<>();
    combined.put("user", userFuture.get());
    combined.put("orders", ordersFuture.get());
    return combined;
}
```
**TypeScript:**
```typescript
async function fetchAndCombine(): Promise<{ user: unknown; orders: unknown }> {
  const [user, orders] = await Promise.all([
    fetch("/api/user").then(r => r.json()),
    fetch("/api/orders").then(r => r.json()),
  ]);
  return { user, orders };
}
```
**Python:**
```python
import asyncio
import aiohttp

async def fetch_and_combine():
    async with aiohttp.ClientSession() as session:
        user_task = session.get("/api/user")
        orders_task = session.get("/api/orders")
        user_resp, orders_resp = await asyncio.gather(user_task, orders_task)
        return {"user": await user_resp.json(), "orders": await orders_resp.json()}
```
**Complexity:** Time: O(max(t1, t2)) — bounded by the slower of the two calls, not their sum, because they run concurrently. Space: O(1) beyond the response payload sizes.

---

### 41. Average salary per department

**Understanding:** Group employee records by department, then compute the mean salary within each group.

**Java (Streams):**
```java
Map<String, Double> avgSalaryByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDepartment,
              Collectors.averagingDouble(Employee::getSalary)));
```
**TypeScript:**
```typescript
function averageSalaryByDept(employees: { department: string; salary: number }[]): Record<string, number> {
  const totals = new Map<string, { sum: number; count: number }>();
  for (const e of employees) {
    const t = totals.get(e.department) ?? { sum: 0, count: 0 };
    t.sum += e.salary; t.count += 1;
    totals.set(e.department, t);
  }
  const result: Record<string, number> = {};
  for (const [dept, { sum, count }] of totals) result[dept] = sum / count;
  return result;
}
```
**Python:**
```python
from collections import defaultdict

def average_salary_by_dept(employees: list[dict]) -> dict:
    totals = defaultdict(lambda: [0, 0])  # [sum, count]
    for e in employees:
        totals[e["department"]][0] += e["salary"]
        totals[e["department"]][1] += 1
    return {dept: s / c for dept, (s, c) in totals.items()}
```
**Complexity:** Time: O(n) where n = number of employees. Space: O(d) where d = number of distinct departments.

---

### 42. Check balanced parentheses using a stack

**Understanding:** Push opening brackets onto a stack; on a closing bracket, pop and verify it matches the corresponding opener. Balanced if the stack is empty at the end.

**Java:**
```java
public static boolean isBalanced(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    Map<Character, Character> pairs = Map.of(')', '(', ']', '[', '}', '{');
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '[' || c == '{') {
            stack.push(c);
        } else if (pairs.containsKey(c)) {
            if (stack.isEmpty() || stack.pop() != pairs.get(c)) return false;
        }
    }
    return stack.isEmpty();
}
```
**TypeScript:**
```typescript
function isBalanced(s: string): boolean {
  const stack: string[] = [];
  const pairs: Record<string, string> = { ")": "(", "]": "[", "}": "{" };
  for (const c of s) {
    if (c === "(" || c === "[" || c === "{") {
      stack.push(c);
    } else if (c in pairs) {
      if (stack.pop() !== pairs[c]) return false;
    }
  }
  return stack.length === 0;
}
```
**Python:**
```python
def is_balanced(s: str) -> bool:
    stack = []
    pairs = {")": "(", "]": "[", "}": "{"}
    for c in s:
        if c in "([{":
            stack.append(c)
        elif c in pairs:
            if not stack or stack.pop() != pairs[c]:
                return False
    return not stack
```
**Complexity:** Time: O(n). Space: O(n) worst case (all openers, e.g., `"((((("`).

---

### 43. Check whether brackets in a string are balanced

**Understanding:** Same stack-based technique as #42 — this is the identical problem under a slightly different title, so the solution above applies unchanged. The key insight worth stating in an interview: balance-checking generalizes to *any* set of paired delimiters (brackets, HTML tags, XML nodes) using the same stack pattern.

**Complexity:** Time: O(n). Space: O(n). *(See #42 for full code in all three languages.)*

---

### 44. Check whether brackets in a string are balanced (Cross-Language)

**Understanding:** Same algorithm as #42/#43 — the "Cross-Language" label simply asks for the identical bracket-balance check implemented across multiple languages, which this guide already provides for every problem. See #42 for the Java, TypeScript, and Python implementations.

**Complexity:** Time: O(n). Space: O(n).

---

### 45. Check whether two sentences contain the same words

**Understanding:** Split both sentences into word sets (or sorted lists, if duplicates/counts matter) and compare for equality.

**Java:**
```java
public static boolean sameWords(String s1, String s2) {
    Set<String> set1 = new HashSet<>(Arrays.asList(s1.toLowerCase().split("\\s+")));
    Set<String> set2 = new HashSet<>(Arrays.asList(s2.toLowerCase().split("\\s+")));
    return set1.equals(set2);
}
```
**TypeScript:**
```typescript
function sameWords(s1: string, s2: string): boolean {
  const set1 = new Set(s1.toLowerCase().split(/\s+/));
  const set2 = new Set(s2.toLowerCase().split(/\s+/));
  return set1.size === set2.size && [...set1].every(w => set2.has(w));
}
```
**Python:**
```python
def same_words(s1: str, s2: str) -> bool:
    return set(s1.lower().split()) == set(s2.lower().split())
```
**Complexity:** Time: O(n + m). Space: O(n + m).

---

### 46. Compress a string (run-length encoding)

**Understanding:** Replace consecutive repeated characters with the character followed by its run length (e.g., "aaabbc" → "a3b2c1").

**Java:**
```java
public static String compress(String s) {
    if (s.isEmpty()) return s;
    StringBuilder sb = new StringBuilder();
    int count = 1;
    for (int i = 1; i <= s.length(); i++) {
        if (i < s.length() && s.charAt(i) == s.charAt(i - 1)) {
            count++;
        } else {
            sb.append(s.charAt(i - 1)).append(count);
            count = 1;
        }
    }
    return sb.toString();
}
```
**TypeScript:**
```typescript
function compress(s: string): string {
  if (!s.length) return s;
  let result = "", count = 1;
  for (let i = 1; i <= s.length; i++) {
    if (i < s.length && s[i] === s[i - 1]) {
      count++;
    } else {
      result += s[i - 1] + count;
      count = 1;
    }
  }
  return result;
}
```
**Python:**
```python
def compress(s: str) -> str:
    if not s:
        return s
    result = []
    count = 1
    for i in range(1, len(s) + 1):
        if i < len(s) and s[i] == s[i - 1]:
            count += 1
        else:
            result.append(s[i - 1] + str(count))
            count = 1
    return "".join(result)
```
**Complexity:** Time: O(n). Space: O(n) for the output.

---

### 47. Convert CSV rows into a list of Employee objects

**Understanding:** Parse each CSV line, split on commas, and map fields positionally into a structured object/class instance.

**Java:**
```java
record Employee(String id, String name, double salary) {}

public static List<Employee> parseCsv(List<String> lines) {
    List<Employee> employees = new ArrayList<>();
    for (String line : lines) {
        String[] parts = line.split(",");
        employees.add(new Employee(parts[0], parts[1], Double.parseDouble(parts[2])));
    }
    return employees;
}
```
**TypeScript:**
```typescript
interface Employee { id: string; name: string; salary: number; }

function parseCsv(lines: string[]): Employee[] {
  return lines.map(line => {
    const [id, name, salary] = line.split(",");
    return { id, name, salary: Number(salary) };
  });
}
```
**Python:**
```python
import csv
from dataclasses import dataclass

@dataclass
class Employee:
    id: str
    name: str
    salary: float

def parse_csv(rows: list[str]) -> list[Employee]:
    return [Employee(id=r[0], name=r[1], salary=float(r[2])) for r in csv.reader(rows)]
```
**Complexity:** Time: O(n·f) where n = rows, f = fields per row. Space: O(n).

---

### 48. Convert a list of objects to a map keyed by id

**Understanding:** Build a lookup dictionary/map for O(1) access by id, instead of O(n) linear scans through a list.

**Java:**
```java
Map<String, Employee> byId = employees.stream()
    .collect(Collectors.toMap(Employee::id, e -> e));
```
**TypeScript:**
```typescript
function toMapById<T extends { id: string }>(items: T[]): Map<string, T> {
  return new Map(items.map(item => [item.id, item]));
}
```
**Python:**
```python
def to_map_by_id(items: list[dict]) -> dict:
    return {item["id"]: item for item in items}
```
**Complexity:** Time: O(n). Space: O(n).

---

### 49. Convert an object to a JSON string

**Understanding:** Serialize an in-memory object/struct into its JSON text representation, typically via a standard library serializer.

**Java (using Jackson):**
```java
ObjectMapper mapper = new ObjectMapper();
String json = mapper.writeValueAsString(employee);
```
**TypeScript:**
```typescript
const json: string = JSON.stringify(employee);
```
**Python:**
```python
import json as json_lib
from dataclasses import asdict

json_str = json_lib.dumps(asdict(employee))
```
**Complexity:** Time: O(n) where n = total size of the object graph. Space: O(n) for the resulting string.

---

### 50. Count Employees per department

**Understanding:** Group by department and count how many employees fall into each group.

**Java (Streams):**
```java
Map<String, Long> countByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDepartment, Collectors.counting()));
```
**TypeScript:**
```typescript
function countByDept(employees: { department: string }[]): Record<string, number> {
  const counts: Record<string, number> = {};
  for (const e of employees) counts[e.department] = (counts[e.department] ?? 0) + 1;
  return counts;
}
```
**Python:**
```python
from collections import Counter

def count_by_dept(employees: list[dict]) -> dict:
    return dict(Counter(e["department"] for e in employees))
```
**Complexity:** Time: O(n). Space: O(d) distinct departments.

---

### 51. Count character frequency using collections.Counter

**Understanding:** Python-specific idiom question — `collections.Counter` is a dict subclass purpose-built for frequency counting.

**Python (primary):**
```python
from collections import Counter

def char_frequency(s: str) -> Counter:
    return Counter(s)
```
**Java (closest equivalent idiom):**
```java
Map<Character, Long> freq = s.chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(c -> c, Collectors.counting()));
```
**TypeScript (closest equivalent idiom):**
```typescript
function charFrequency(s: string): Map<string, number> {
  return [...s].reduce((map, c) => map.set(c, (map.get(c) ?? 0) + 1), new Map<string, number>());
}
```
**Complexity:** Time: O(n). Space: O(k) distinct characters.

---

### 52. Count word frequency in a sentence using a map

**Understanding:** Same frequency-counting pattern as #51, applied at word granularity instead of character granularity.

**Java:**
```java
Map<String, Long> wordFreq = Arrays.stream(sentence.toLowerCase().split("\\s+"))
    .collect(Collectors.groupingBy(w -> w, Collectors.counting()));
```
**TypeScript:**
```typescript
function wordFrequency(sentence: string): Map<string, number> {
  const map = new Map<string, number>();
  for (const w of sentence.toLowerCase().split(/\s+/)) {
    map.set(w, (map.get(w) ?? 0) + 1);
  }
  return map;
}
```
**Python:**
```python
from collections import Counter

def word_frequency(sentence: str) -> Counter:
    return Counter(sentence.lower().split())
```
**Complexity:** Time: O(n). Space: O(w) distinct words.

---

### 53. Demonstrate Extension Methods on string

**Understanding:** Extension methods (a C#/.NET feature) let you "add" a method to an existing type without modifying its source. Java has no true extension methods (simulated via static utility methods); TypeScript can patch a prototype (generally discouraged) or use a wrapper/free function; Python commonly uses a free function or monkey-patching (also generally discouraged) since built-ins can't be subclassed easily.

**Java (closest equivalent — static utility method):**
```java
public class StringExtensions {
    public static boolean isPalindromeExt(String s) {
        return s.equals(new StringBuilder(s).reverse().toString());
    }
}
// Usage: StringExtensions.isPalindromeExt("level");
```
**TypeScript (true prototype extension — use sparingly):**
```typescript
declare global {
  interface String {
    isPalindromeExt(): boolean;
  }
}
String.prototype.isPalindromeExt = function (): boolean {
  return this === [...this].reverse().join("");
};
// Usage: "level".isPalindromeExt();
```
**Python (closest equivalent — free function; str can't be subclassed for this purpose):**
```python
def is_palindrome_ext(s: str) -> bool:
    return s == s[::-1]
# Usage: is_palindrome_ext("level")
```
**Complexity:** N/A — a language-feature demonstration. The underlying palindrome check is O(n) time, O(n) space.

---

### 54. Demonstrate abstraction using an abstract Shape class

**Understanding:** Abstraction defines a common contract (abstract method) that concrete subclasses must implement, hiding the "how" behind a shared "what."

**Java:**
```java
abstract class Shape {
    abstract double area();
}
class Circle extends Shape {
    private final double radius;
    Circle(double radius) { this.radius = radius; }
    double area() { return Math.PI * radius * radius; }
}
class Rectangle extends Shape {
    private final double width, height;
    Rectangle(double w, double h) { width = w; height = h; }
    double area() { return width * height; }
}
```
**TypeScript:**
```typescript
abstract class Shape {
  abstract area(): number;
}
class Circle extends Shape {
  constructor(private radius: number) { super(); }
  area(): number { return Math.PI * this.radius ** 2; }
}
class Rectangle extends Shape {
  constructor(private width: number, private height: number) { super(); }
  area(): number { return this.width * this.height; }
}
```
**Python:**
```python
from abc import ABC, abstractmethod
import math

class Shape(ABC):
    @abstractmethod
    def area(self) -> float: ...

class Circle(Shape):
    def __init__(self, radius: float):
        self.radius = radius
    def area(self) -> float:
        return math.pi * self.radius ** 2

class Rectangle(Shape):
    def __init__(self, width: float, height: float):
        self.width = width
        self.height = height
    def area(self) -> float:
        return self.width * self.height
```
**Complexity:** N/A — design demonstration. Each `area()` call is O(1).

---

### 55. Demonstrate encapsulation with getters and setters

**Understanding:** Encapsulation hides internal state behind private fields, exposing controlled access via public getter/setter methods (which can add validation).

**Java:**
```java
class BankAccount {
    private double balance;
    public double getBalance() { return balance; }
    public void setBalance(double balance) {
        if (balance < 0) throw new IllegalArgumentException("Balance cannot be negative");
        this.balance = balance;
    }
}
```
**TypeScript:**
```typescript
class BankAccount {
  private _balance: number = 0;
  get balance(): number { return this._balance; }
  set balance(value: number) {
    if (value < 0) throw new Error("Balance cannot be negative");
    this._balance = value;
  }
}
```
**Python:**
```python
class BankAccount:
    def __init__(self):
        self._balance = 0

    @property
    def balance(self) -> float:
        return self._balance

    @balance.setter
    def balance(self, value: float):
        if value < 0:
            raise ValueError("Balance cannot be negative")
        self._balance = value
```
**Complexity:** N/A — design demonstration; each accessor is O(1).

---

### 56. Demonstrate inheritance between two classes

**Understanding:** A subclass inherits fields/methods from a parent class and can extend or override its behavior.

**Java:**
```java
class Animal {
    String name;
    Animal(String name) { this.name = name; }
    String makeSound() { return "..."; }
}
class Dog extends Animal {
    Dog(String name) { super(name); }
    @Override String makeSound() { return "Woof"; }
}
```
**TypeScript:**
```typescript
class Animal {
  constructor(protected name: string) {}
  makeSound(): string { return "..."; }
}
class Dog extends Animal {
  makeSound(): string { return "Woof"; }
}
```
**Python:**
```python
class Animal:
    def __init__(self, name: str):
        self.name = name
    def make_sound(self) -> str:
        return "..."

class Dog(Animal):
    def make_sound(self) -> str:
        return "Woof"
```
**Complexity:** N/A — design demonstration.

---

### 57. Demonstrate interface implementation

**Understanding:** An interface defines a contract of method signatures with no implementation; any class implementing it must provide concrete bodies for all its methods.

**Java:**
```java
interface Payable {
    double calculatePay();
}
class Employee implements Payable {
    private double hours, rate;
    Employee(double hours, double rate) { this.hours = hours; this.rate = rate; }
    public double calculatePay() { return hours * rate; }
}
```
**TypeScript:**
```typescript
interface Payable {
  calculatePay(): number;
}
class Employee implements Payable {
  constructor(private hours: number, private rate: number) {}
  calculatePay(): number { return this.hours * this.rate; }
}
```
**Python (via ABC, since Python has no native `interface` keyword):**
```python
from abc import ABC, abstractmethod

class Payable(ABC):
    @abstractmethod
    def calculate_pay(self) -> float: ...

class Employee(Payable):
    def __init__(self, hours: float, rate: float):
        self.hours = hours
        self.rate = rate
    def calculate_pay(self) -> float:
        return self.hours * self.rate
```
**Complexity:** N/A — design demonstration.

---

### 58. Demonstrate method overriding via inheritance

**Understanding:** A subclass provides its own implementation of a method already defined in its parent, replacing the parent's behavior when called on a subclass instance (runtime/dynamic dispatch) — contrast with overloading (#15), which is resolved at compile time by signature.

**Java:**
```java
class Vehicle {
    String describe() { return "A generic vehicle"; }
}
class Car extends Vehicle {
    @Override String describe() { return "A car with 4 wheels"; }
}
// Vehicle v = new Car(); v.describe() -> "A car with 4 wheels" (runtime dispatch)
```
**TypeScript:**
```typescript
class Vehicle {
  describe(): string { return "A generic vehicle"; }
}
class Car extends Vehicle {
  override describe(): string { return "A car with 4 wheels"; }
}
```
**Python:**
```python
class Vehicle:
    def describe(self) -> str:
        return "A generic vehicle"

class Car(Vehicle):
    def describe(self) -> str:
        return "A car with 4 wheels"
```
**Complexity:** N/A — design demonstration.

---

### 59. Demonstrate the use of Optional<T>

**Understanding:** `Optional<T>` explicitly represents "a value that might be absent," forcing callers to handle the empty case instead of risking a silent `NullPointerException`. TypeScript's structural equivalent is `T | undefined`/`T | null`; Python's is `Optional[T]` from `typing` (which is just `T | None`).

**Java:**
```java
public static Optional<String> findUserEmail(String userId) {
    Map<String, String> emails = Map.of("u1", "a@x.com");
    return Optional.ofNullable(emails.get(userId));
}
// Usage:
String email = findUserEmail("u2").orElse("no-email@default.com");
```
**TypeScript:**
```typescript
function findUserEmail(userId: string): string | undefined {
  const emails: Record<string, string> = { u1: "a@x.com" };
  return emails[userId];
}
// Usage:
const email = findUserEmail("u2") ?? "no-email@default.com";
```
**Python:**
```python
from typing import Optional

def find_user_email(user_id: str) -> Optional[str]:
    emails = {"u1": "a@x.com"}
    return emails.get(user_id)  # returns None if missing

# Usage:
email = find_user_email("u2") or "no-email@default.com"
```
**Complexity:** Time: O(1) for the lookup. Space: O(1).

---

### 60. Design a Bank Account class with deposit, withdraw, balance

**Understanding:** Encapsulate balance as private state; expose controlled mutation methods that enforce invariants (e.g., can't withdraw more than the balance, can't deposit a negative amount).

**Java:**
```java
class BankAccount {
    private double balance;

    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Deposit must be positive");
        balance += amount;
    }
    public void withdraw(double amount) {
        if (amount > balance) throw new IllegalStateException("Insufficient funds");
        balance -= amount;
    }
    public double getBalance() { return balance; }
}
```
**TypeScript:**
```typescript
class BankAccount {
  private balance = 0;

  deposit(amount: number): void {
    if (amount <= 0) throw new Error("Deposit must be positive");
    this.balance += amount;
  }
  withdraw(amount: number): void {
    if (amount > this.balance) throw new Error("Insufficient funds");
    this.balance -= amount;
  }
  getBalance(): number { return this.balance; }
}
```
**Python:**
```python
class BankAccount:
    def __init__(self):
        self._balance = 0.0

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Deposit must be positive")
        self._balance += amount

    def withdraw(self, amount: float) -> None:
        if amount > self._balance:
            raise ValueError("Insufficient funds")
        self._balance -= amount

    def get_balance(self) -> float:
        return self._balance
```
**Complexity:** Time: O(1) per operation. Space: O(1).

---

### 61. Design a Config Manager that reads env-specific properties

**Understanding:** Load key-value configuration for the active environment (dev/staging/prod), typically from files or environment variables, exposed via a single access point (often a Singleton — see #191).

**Java:**
```java
class ConfigManager {
    private static final Properties props = new Properties();
    static {
        String env = System.getProperty("env", "dev");
        try (InputStream in = ConfigManager.class.getResourceAsStream("/" + env + ".properties")) {
            props.load(in);
        } catch (IOException e) { throw new RuntimeException(e); }
    }
    public static String get(String key) { return props.getProperty(key); }
}
```
**TypeScript:**
```typescript
import fs from "fs";

class ConfigManager {
  private static config: Record<string, string> = {};
  static load(env: string): void {
    const raw = fs.readFileSync(`./config/${env}.json`, "utf-8");
    ConfigManager.config = JSON.parse(raw);
  }
  static get(key: string): string {
    return ConfigManager.config[key];
  }
}
```
**Python:**
```python
import json
import os

class ConfigManager:
    _config: dict = {}

    @classmethod
    def load(cls, env: str = "dev") -> None:
        with open(f"config/{env}.json") as f:
            cls._config = json.load(f)

    @classmethod
    def get(cls, key: str) -> str:
        return cls._config.get(key)
```
**Complexity:** Time: O(1) for lookups after an O(k) one-time load (k = number of config keys). Space: O(k).

---

### 62. Design a Logger utility (debug / info / warn / error)

**Understanding:** A leveled logger that only emits messages at or above a configured minimum severity, with a consistent output format.

**Java:**
```java
enum LogLevel { DEBUG, INFO, WARN, ERROR }

class Logger {
    private LogLevel minLevel = LogLevel.INFO;

    public void log(LogLevel level, String message) {
        if (level.ordinal() >= minLevel.ordinal()) {
            System.out.printf("[%s] %s%n", level, message);
        }
    }
    public void debug(String msg) { log(LogLevel.DEBUG, msg); }
    public void info(String msg) { log(LogLevel.INFO, msg); }
    public void warn(String msg) { log(LogLevel.WARN, msg); }
    public void error(String msg) { log(LogLevel.ERROR, msg); }
}
```
**TypeScript:**
```typescript
enum LogLevel { DEBUG, INFO, WARN, ERROR }

class Logger {
  constructor(private minLevel: LogLevel = LogLevel.INFO) {}

  private log(level: LogLevel, message: string): void {
    if (level >= this.minLevel) {
      console.log(`[${LogLevel[level]}] ${message}`);
    }
  }
  debug(msg: string) { this.log(LogLevel.DEBUG, msg); }
  info(msg: string) { this.log(LogLevel.INFO, msg); }
  warn(msg: string) { this.log(LogLevel.WARN, msg); }
  error(msg: string) { this.log(LogLevel.ERROR, msg); }
}
```
**Python:**
```python
import logging

logger = logging.getLogger("app")
logger.setLevel(logging.INFO)
handler = logging.StreamHandler()
handler.setFormatter(logging.Formatter("[%(levelname)s] %(message)s"))
logger.addHandler(handler)

# Usage:
logger.debug("debug message")   # suppressed, below INFO
logger.info("info message")
logger.warning("warn message")
logger.error("error message")
```
**Complexity:** Time: O(1) per log call. Space: O(1) (excluding accumulated log storage).

---

### 63. Design a Shopping Cart with add / remove / total

**Understanding:** Maintain a collection of line items (product + quantity + price); support add/remove mutations and a total calculation.

**Java:**
```java
record CartItem(String name, double price, int quantity) {}

class ShoppingCart {
    private final List<CartItem> items = new ArrayList<>();

    public void add(CartItem item) { items.add(item); }
    public void remove(String name) { items.removeIf(i -> i.name().equals(name)); }
    public double total() {
        return items.stream().mapToDouble(i -> i.price() * i.quantity()).sum();
    }
}
```
**TypeScript:**
```typescript
interface CartItem { name: string; price: number; quantity: number; }

class ShoppingCart {
  private items: CartItem[] = [];

  add(item: CartItem): void { this.items.push(item); }
  remove(name: string): void { this.items = this.items.filter(i => i.name !== name); }
  total(): number { return this.items.reduce((sum, i) => sum + i.price * i.quantity, 0); }
}
```
**Python:**
```python
from dataclasses import dataclass

@dataclass
class CartItem:
    name: str
    price: float
    quantity: int

class ShoppingCart:
    def __init__(self):
        self.items: list[CartItem] = []

    def add(self, item: CartItem) -> None:
        self.items.append(item)

    def remove(self, name: str) -> None:
        self.items = [i for i in self.items if i.name != name]

    def total(self) -> float:
        return sum(i.price * i.quantity for i in self.items)
```
**Complexity:** Time: O(1) for add, O(n) for remove/total. Space: O(n).

---

### 64. Design an Employee class with appropriate fields and methods

**Understanding:** A general-purpose Employee model with representative fields (id, name, salary, department) plus behavior methods (e.g., a raise operation) — broader than #65's minimal-field version.

**Java:**
```java
class Employee {
    private final String id, name, department;
    private double salary;

    public Employee(String id, String name, String department, double salary) {
        this.id = id; this.name = name; this.department = department; this.salary = salary;
    }
    public void giveRaise(double percent) { salary += salary * percent / 100; }
    public double getSalary() { return salary; }
    public String getDepartment() { return department; }
}
```
**TypeScript:**
```typescript
class Employee {
  constructor(
    public id: string,
    public name: string,
    public department: string,
    private salary: number
  ) {}
  giveRaise(percent: number): void { this.salary += (this.salary * percent) / 100; }
  getSalary(): number { return this.salary; }
}
```
**Python:**
```python
class Employee:
    def __init__(self, id: str, name: str, department: str, salary: float):
        self.id = id
        self.name = name
        self.department = department
        self._salary = salary

    def give_raise(self, percent: float) -> None:
        self._salary += self._salary * percent / 100

    def get_salary(self) -> float:
        return self._salary
```
**Complexity:** N/A — design demonstration; each method is O(1).

---

### 65. Design an Employee class with id, name, salary

**Understanding:** The minimal-field version of #64 — a plain data-holder class, useful as the basis for sorting/grouping exercises used throughout this guide (#81, #96, #126-128, #177-178, #201, #205).

**Java (using a record for conciseness):**
```java
record Employee(String id, String name, double salary) {}
```
**TypeScript:**
```typescript
interface Employee {
  id: string;
  name: string;
  salary: number;
}
```
**Python (using a dataclass):**
```python
from dataclasses import dataclass

@dataclass
class Employee:
    id: str
    name: str
    salary: float
```
**Complexity:** N/A — data model definition, O(1) to construct.

---

### 66. Expand a compressed (run-length encoded) string

**Understanding:** The inverse of #46 — parse character+count pairs and repeat each character that many times.

**Java:**
```java
public static String expand(String s) {
    StringBuilder sb = new StringBuilder();
    int i = 0;
    while (i < s.length()) {
        char c = s.charAt(i++);
        StringBuilder numStr = new StringBuilder();
        while (i < s.length() && Character.isDigit(s.charAt(i))) {
            numStr.append(s.charAt(i++));
        }
        int count = Integer.parseInt(numStr.toString());
        sb.append(String.valueOf(c).repeat(count));
    }
    return sb.toString();
}
```
**TypeScript:**
```typescript
function expand(s: string): string {
  let result = "", i = 0;
  while (i < s.length) {
    const c = s[i++];
    let numStr = "";
    while (i < s.length && /\d/.test(s[i])) numStr += s[i++];
    result += c.repeat(Number(numStr));
  }
  return result;
}
```
**Python:**
```python
import re

def expand(s: str) -> str:
    return "".join(char * int(count) for char, count in re.findall(r"([a-zA-Z])(\d+)", s))
```
**Complexity:** Time: O(n) where n = length of the *decompressed* output. Space: O(n).

---

### 67. Explain the JS event loop with a small async snippet

**Understanding:** JavaScript/Node.js is single-threaded but non-blocking: synchronous code runs first, then microtasks (Promises) run, then macrotasks (setTimeout, I/O callbacks) run — this ordering is the "event loop."

**TypeScript (the concept is JS/TS-specific; shown with output order annotated):**
```typescript
console.log("1: sync start");

setTimeout(() => console.log("4: macrotask (setTimeout)"), 0);

Promise.resolve().then(() => console.log("3: microtask (Promise)"));

console.log("2: sync end");

// Output order: 1, 2, 3, 4
// Sync code always finishes first; microtasks (Promises) drain before
// the next macrotask (setTimeout/I/O) is picked up, even with a 0ms delay.
```
**Java (closest conceptual analog — CompletableFuture callbacks run on a different execution model, no true event loop, but illustrates async ordering):**
```java
System.out.println("1: sync start");
CompletableFuture.runAsync(() -> System.out.println("3: async task"));
System.out.println("2: sync end");
// Java has no single event loop by default; async work runs on a separate thread pool.
```
**Python (closest analog — asyncio's event loop):**
```python
import asyncio

async def main():
    print("1: sync start")
    asyncio.get_event_loop().call_soon(lambda: print("3: scheduled callback"))
    await asyncio.sleep(0)  # yields control back to the event loop
    print("2: after yielding")

asyncio.run(main())
```
**Complexity:** N/A — a runtime/concurrency-model explanation, not an algorithm.

---

### 68. Filter CSV records by a condition

**Understanding:** Parse CSV rows, then keep only those matching a predicate (e.g., salary > 50000).

**Java:**
```java
public static List<Employee> filterBySalary(List<Employee> employees, double minSalary) {
    return employees.stream()
        .filter(e -> e.salary() > minSalary)
        .collect(Collectors.toList());
}
```
**TypeScript:**
```typescript
function filterBySalary(employees: Employee[], minSalary: number): Employee[] {
  return employees.filter(e => e.salary > minSalary);
}
```
**Python:**
```python
def filter_by_salary(employees: list[Employee], min_salary: float) -> list[Employee]:
    return [e for e in employees if e.salary > min_salary]
```
**Complexity:** Time: O(n). Space: O(k) where k = matching records.

---

### 69. Find a missing number from 1 to N in an array

**Understanding:** The sum of 1..N is a known closed-form formula (`N*(N+1)/2`); subtract the actual array sum to find the single missing value in O(n) time without sorting.

**Java:**
```java
public static int findMissingNumber(int[] arr, int n) {
    int expectedSum = n * (n + 1) / 2;
    int actualSum = 0;
    for (int num : arr) actualSum += num;
    return expectedSum - actualSum;
}
```
**TypeScript:**
```typescript
function findMissingNumber(arr: number[], n: number): number {
  const expectedSum = (n * (n + 1)) / 2;
  const actualSum = arr.reduce((a, b) => a + b, 0);
  return expectedSum - actualSum;
}
```
**Python:**
```python
def find_missing_number(arr: list[int], n: int) -> int:
    expected_sum = n * (n + 1) // 2
    return expected_sum - sum(arr)
```
**Complexity:** Time: O(n). Space: O(1).

---

### 70. Find all pairs in an array with a given target sum

**Understanding:** Use a hash set of "numbers seen so far" — for each element, check if `target - element` was already seen, giving O(n) instead of the O(n²) brute-force nested loop.

**Java:**
```java
public static List<int[]> findPairs(int[] arr, int target) {
    List<int[]> result = new ArrayList<>();
    Set<Integer> seen = new HashSet<>();
    for (int num : arr) {
        int complement = target - num;
        if (seen.contains(complement)) result.add(new int[]{complement, num});
        seen.add(num);
    }
    return result;
}
```
**TypeScript:**
```typescript
function findPairs(arr: number[], target: number): [number, number][] {
  const result: [number, number][] = [];
  const seen = new Set<number>();
  for (const num of arr) {
    const complement = target - num;
    if (seen.has(complement)) result.push([complement, num]);
    seen.add(num);
  }
  return result;
}
```
**Python:**
```python
def find_pairs(arr: list[int], target: int) -> list[tuple[int, int]]:
    result = []
    seen = set()
    for num in arr:
        complement = target - num
        if complement in seen:
            result.append((complement, num))
        seen.add(num)
    return result
```
**Complexity:** Time: O(n). Space: O(n) for the seen-set.

---

### 71. Find common elements between two arrays

**Understanding:** The intersection of two collections — elements present in both. Using a set for one array gives O(n+m) instead of an O(n·m) nested-loop comparison.

**Java:**
```java
public static Set<Integer> commonElements(int[] a, int[] b) {
    Set<Integer> setA = new HashSet<>();
    for (int n : a) setA.add(n);
    Set<Integer> result = new LinkedHashSet<>();
    for (int n : b) if (setA.contains(n)) result.add(n);
    return result;
}
```
**TypeScript:**
```typescript
function commonElements(a: number[], b: number[]): number[] {
  const setA = new Set(a);
  return [...new Set(b.filter(n => setA.has(n)))];
}
```
**Python:**
```python
def common_elements(a: list[int], b: list[int]) -> set[int]:
    return set(a) & set(b)
```
**Complexity:** Time: O(n + m). Space: O(n + m).

---

### 72. Find common objects between two lists

**Understanding:** Same intersection idea as #71, but comparing objects by a key (e.g., id) rather than primitive equality, since two object instances are rarely `==` even with identical data.

**Java:**
```java
public static List<Employee> commonEmployees(List<Employee> a, List<Employee> b) {
    Set<String> idsInA = a.stream().map(Employee::id).collect(Collectors.toSet());
    return b.stream().filter(e -> idsInA.contains(e.id())).collect(Collectors.toList());
}
```
**TypeScript:**
```typescript
function commonEmployees(a: Employee[], b: Employee[]): Employee[] {
  const idsInA = new Set(a.map(e => e.id));
  return b.filter(e => idsInA.has(e.id));
}
```
**Python:**
```python
def common_employees(a: list[Employee], b: list[Employee]) -> list[Employee]:
    ids_in_a = {e.id for e in a}
    return [e for e in b if e.id in ids_in_a]
```
**Complexity:** Time: O(n + m). Space: O(n).

---

### 73. Find duplicate characters in a string using HashMap

**Understanding:** Identical technique to #16, explicitly naming the HashMap/frequency-map approach — count each character, then report those with count > 1.

**Java:**
```java
public static List<Character> duplicateCharsHashMap(String s) {
    Map<Character, Integer> freq = new LinkedHashMap<>();
    for (char c : s.toCharArray()) freq.merge(c, 1, Integer::sum);
    List<Character> duplicates = new ArrayList<>();
    for (var e : freq.entrySet()) if (e.getValue() > 1) duplicates.add(e.getKey());
    return duplicates;
}
```
**TypeScript:**
```typescript
function duplicateCharsHashMap(s: string): string[] {
  const freq = new Map<string, number>();
  for (const c of s) freq.set(c, (freq.get(c) ?? 0) + 1);
  return [...freq].filter(([, count]) => count > 1).map(([c]) => c);
}
```
**Python:**
```python
def duplicate_chars_hashmap(s: str) -> list[str]:
    freq = {}
    for c in s:
        freq[c] = freq.get(c, 0) + 1
    return [c for c, count in freq.items() if count > 1]
```
**Complexity:** Time: O(n). Space: O(k) distinct characters.

---

### 74. Find duplicate elements in a list using LINQ

**Understanding:** LINQ (C#/.NET) is a fluent query API over collections. The equivalent "group and filter by count" query translates directly to Java Streams and Python's `Counter`/comprehensions.

**Java (Streams — LINQ's closest equivalent):**
```java
List<Integer> duplicates = list.stream()
    .collect(Collectors.groupingBy(x -> x, Collectors.counting()))
    .entrySet().stream()
    .filter(e -> e.getValue() > 1)
    .map(Map.Entry::getKey)
    .collect(Collectors.toList());
```
**TypeScript:**
```typescript
function findDuplicates(list: number[]): number[] {
  const counts = new Map<number, number>();
  list.forEach(n => counts.set(n, (counts.get(n) ?? 0) + 1));
  return [...counts.entries()].filter(([, c]) => c > 1).map(([n]) => n);
}
```
**Python:**
```python
from collections import Counter

def find_duplicates(lst: list) -> list:
    return [item for item, count in Counter(lst).items() if count > 1]
```
**Complexity:** Time: O(n). Space: O(n).

---

### 75. Find duplicate elements in an array

**Understanding:** Same frequency-counting technique as #74, framed generically for arrays rather than a specific language API.

**Complexity:** Time: O(n). Space: O(n). *(Identical solution to #74 — see above for Java, TypeScript, and Python code.)*

---

### 76. Find duplicate objects in an array by id

**Understanding:** Duplicate detection at the object level, keyed by a specific field (id) rather than the whole object's value.

**Java:**
```java
public static List<Employee> duplicatesById(List<Employee> list) {
    Map<String, Long> counts = list.stream()
        .collect(Collectors.groupingBy(Employee::id, Collectors.counting()));
    return list.stream().filter(e -> counts.get(e.id()) > 1).collect(Collectors.toList());
}
```
**TypeScript:**
```typescript
function duplicatesById(list: Employee[]): Employee[] {
  const counts = new Map<string, number>();
  list.forEach(e => counts.set(e.id, (counts.get(e.id) ?? 0) + 1));
  return list.filter(e => (counts.get(e.id) ?? 0) > 1);
}
```
**Python:**
```python
from collections import Counter

def duplicates_by_id(items: list[Employee]) -> list[Employee]:
    counts = Counter(e.id for e in items)
    return [e for e in items if counts[e.id] > 1]
```
**Complexity:** Time: O(n). Space: O(n).

---

### 77. Find duplicate values in a list

**Understanding:** Same frequency-counting pattern as #74/#75, phrased generically for any list of values.

**Complexity:** Time: O(n). Space: O(n). *(Identical solution to #74 — see above.)*

---

### 78. Find missing characters needed to make a pangram

**Understanding:** A pangram uses every letter of the alphabet at least once; find which of the 26 letters are absent from the input.

**Java:**
```java
public static Set<Character> missingForPangram(String s) {
    Set<Character> present = s.toLowerCase().chars()
        .filter(Character::isLetter)
        .mapToObj(c -> (char) c)
        .collect(Collectors.toSet());
    Set<Character> missing = new TreeSet<>();
    for (char c = 'a'; c <= 'z'; c++) if (!present.contains(c)) missing.add(c);
    return missing;
}
```
**TypeScript:**
```typescript
function missingForPangram(s: string): string[] {
  const present = new Set(s.toLowerCase().replace(/[^a-z]/g, ""));
  const missing: string[] = [];
  for (let i = 97; i <= 122; i++) {
    const c = String.fromCharCode(i);
    if (!present.has(c)) missing.push(c);
  }
  return missing;
}
```
**Python:**
```python
import string

def missing_for_pangram(s: str) -> set[str]:
    present = {c for c in s.lower() if c.isalpha()}
    return set(string.ascii_lowercase) - present
```
**Complexity:** Time: O(n + 26) = O(n). Space: O(1) (bounded by the 26-letter alphabet).

---

### 79. Find the first duplicate element in an array

**Understanding:** Scan left to right, tracking seen elements; return the first one encountered a second time (the *first* duplicate by position of its second occurrence).

**Java:**
```java
public static Integer firstDuplicate(int[] arr) {
    Set<Integer> seen = new HashSet<>();
    for (int n : arr) {
        if (!seen.add(n)) return n;
    }
    return null;
}
```
**TypeScript:**
```typescript
function firstDuplicate(arr: number[]): number | null {
  const seen = new Set<number>();
  for (const n of arr) {
    if (seen.has(n)) return n;
    seen.add(n);
  }
  return null;
}
```
**Python:**
```python
def first_duplicate(arr: list[int]) -> int | None:
    seen = set()
    for n in arr:
        if n in seen:
            return n
        seen.add(n)
    return None
```
**Complexity:** Time: O(n). Space: O(n).

---

### 80. Find the first repeated word in a sentence

**Understanding:** Same "first duplicate" pattern as #79, applied to words instead of array elements (typically case-insensitive).

**Java:**
```java
public static String firstRepeatedWord(String sentence) {
    Set<String> seen = new HashSet<>();
    for (String w : sentence.toLowerCase().split("\\s+")) {
        if (!seen.add(w)) return w;
    }
    return null;
}
```
**TypeScript:**
```typescript
function firstRepeatedWord(sentence: string): string | null {
  const seen = new Set<string>();
  for (const w of sentence.toLowerCase().split(/\s+/)) {
    if (seen.has(w)) return w;
    seen.add(w);
  }
  return null;
}
```
**Python:**
```python
def first_repeated_word(sentence: str) -> str | None:
    seen = set()
    for w in sentence.lower().split():
        if w in seen:
            return w
        seen.add(w)
    return None
```
**Complexity:** Time: O(n). Space: O(w) distinct words.

---

### 81. Find the highest-paid Employee from a list

**Understanding:** A single-pass max-by-field reduction over the Employee collection.

**Java:**
```java
public static Employee highestPaid(List<Employee> employees) {
    return employees.stream().max(Comparator.comparingDouble(Employee::salary)).orElseThrow();
}
```
**TypeScript:**
```typescript
function highestPaid(employees: Employee[]): Employee {
  return employees.reduce((max, e) => (e.salary > max.salary ? e : max));
}
```
**Python:**
```python
def highest_paid(employees: list[Employee]) -> Employee:
    return max(employees, key=lambda e: e.salary)
```
**Complexity:** Time: O(n). Space: O(1).

---

### 82. Find the intersection of two arrays (multiset)

**Understanding:** Unlike #71's set-based intersection (which drops duplicate counts), a *multiset* intersection preserves the minimum count of each shared element across both arrays (e.g., `[1,1,2]` ∩ `[1,2,2]` = `[1,2]`, and `[1,1,2,2]` ∩ `[1,1,2]` = `[1,1,2]`).

**Java:**
```java
public static List<Integer> intersectMultiset(int[] a, int[] b) {
    Map<Integer, Integer> freqA = new HashMap<>();
    for (int n : a) freqA.merge(n, 1, Integer::sum);
    List<Integer> result = new ArrayList<>();
    for (int n : b) {
        if (freqA.getOrDefault(n, 0) > 0) {
            result.add(n);
            freqA.put(n, freqA.get(n) - 1);
        }
    }
    return result;
}
```
**TypeScript:**
```typescript
function intersectMultiset(a: number[], b: number[]): number[] {
  const freqA = new Map<number, number>();
  a.forEach(n => freqA.set(n, (freqA.get(n) ?? 0) + 1));
  const result: number[] = [];
  for (const n of b) {
    const count = freqA.get(n) ?? 0;
    if (count > 0) {
      result.push(n);
      freqA.set(n, count - 1);
    }
  }
  return result;
}
```
**Python:**
```python
from collections import Counter

def intersect_multiset(a: list[int], b: list[int]) -> list[int]:
    freq_a = Counter(a)
    result = []
    for n in b:
        if freq_a[n] > 0:
            result.append(n)
            freq_a[n] -= 1
    return result
```
**Complexity:** Time: O(n + m). Space: O(n).

---

### 83. Find the key with the highest value in a map

**Understanding:** Iterate entries and track the maximum by value.

**Java:**
```java
public static String keyWithHighestValue(Map<String, Integer> map) {
    return map.entrySet().stream()
        .max(Map.Entry.comparingByValue())
        .map(Map.Entry::getKey)
        .orElse(null);
}
```
**TypeScript:**
```typescript
function keyWithHighestValue(map: Map<string, number>): string | null {
  let best: string | null = null, bestVal = -Infinity;
  for (const [key, val] of map) {
    if (val > bestVal) { best = key; bestVal = val; }
  }
  return best;
}
```
**Python:**
```python
def key_with_highest_value(d: dict) -> str | None:
    return max(d, key=d.get, default=None)
```
**Complexity:** Time: O(n). Space: O(1).

---

### 84. Find the longest line in a file

**Understanding:** Read the file line by line, tracking the line with maximum length, without loading the whole file into memory at once for very large files.

**Java:**
```java
public static String longestLine(Path path) throws IOException {
    try (var lines = Files.lines(path)) {
        return lines.max(Comparator.comparingInt(String::length)).orElse("");
    }
}
```
**TypeScript (Node.js):**
```typescript
import fs from "fs";

function longestLine(filePath: string): string {
  const lines = fs.readFileSync(filePath, "utf-8").split("\n");
  return lines.reduce((longest, line) => (line.length > longest.length ? line : longest), "");
}
```
**Python:**
```python
def longest_line(file_path: str) -> str:
    with open(file_path) as f:
        return max(f, key=len, default="")
```
**Complexity:** Time: O(total characters in file). Space: O(1) extra (O(longest line length) to hold the result) with the streaming Java/Python approaches; O(n) for the Node example, which reads the whole file first.

---

### 85. Find the maximum difference between two elements

**Understanding:** Find `max(arr[j] - arr[i])` for `j > i` (i.e., buy-low-sell-high) — track the minimum seen so far and the best difference in one pass, rather than checking all O(n²) pairs.

**Java:**
```java
public static int maxDifference(int[] arr) {
    int minSoFar = arr[0], maxDiff = Integer.MIN_VALUE;
    for (int i = 1; i < arr.length; i++) {
        maxDiff = Math.max(maxDiff, arr[i] - minSoFar);
        minSoFar = Math.min(minSoFar, arr[i]);
    }
    return maxDiff;
}
```
**TypeScript:**
```typescript
function maxDifference(arr: number[]): number {
  let minSoFar = arr[0], maxDiff = -Infinity;
  for (let i = 1; i < arr.length; i++) {
    maxDiff = Math.max(maxDiff, arr[i] - minSoFar);
    minSoFar = Math.min(minSoFar, arr[i]);
  }
  return maxDiff;
}
```
**Python:**
```python
def max_difference(arr: list[int]) -> int:
    min_so_far = arr[0]
    max_diff = float("-inf")
    for n in arr[1:]:
        max_diff = max(max_diff, n - min_so_far)
        min_so_far = min(min_so_far, n)
    return max_diff
```
**Complexity:** Time: O(n). Space: O(1).

---

### 86. Find the middle node of a singly linked list

**Understanding:** The classic "slow/fast pointer" (tortoise and hare) technique: advance a fast pointer 2 steps for every 1 step of a slow pointer; when fast reaches the end, slow is at the middle — all in a single pass, no need to count the list length first.

**Java:**
```java
class ListNode { int val; ListNode next; ListNode(int val) { this.val = val; } }

public static ListNode findMiddle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
```
**TypeScript:**
```typescript
class ListNode {
  next: ListNode | null = null;
  constructor(public val: number) {}
}

function findMiddle(head: ListNode | null): ListNode | null {
  let slow = head, fast = head;
  while (fast?.next) {
    slow = slow!.next;
    fast = fast.next.next;
  }
  return slow;
}
```
**Python:**
```python
class ListNode:
    def __init__(self, val: int, next: "ListNode | None" = None):
        self.val = val
        self.next = next

def find_middle(head: ListNode | None) -> ListNode | None:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow
```
**Complexity:** Time: O(n). Space: O(1).

---

### 87. Find the most repeated word in a sentence

**Understanding:** Frequency-count words, then find the max by count — the "mode" of the word distribution.

**Java:**
```java
public static String mostRepeatedWord(String sentence) {
    Map<String, Long> freq = Arrays.stream(sentence.toLowerCase().split("\\s+"))
        .collect(Collectors.groupingBy(w -> w, Collectors.counting()));
    return freq.entrySet().stream().max(Map.Entry.comparingByValue()).map(Map.Entry::getKey).orElse("");
}
```
**TypeScript:**
```typescript
function mostRepeatedWord(sentence: string): string {
  const freq = new Map<string, number>();
  for (const w of sentence.toLowerCase().split(/\s+/)) freq.set(w, (freq.get(w) ?? 0) + 1);
  return [...freq.entries()].reduce((a, b) => (b[1] > a[1] ? b : a))[0];
}
```
**Python:**
```python
from collections import Counter

def most_repeated_word(sentence: str) -> str:
    return Counter(sentence.lower().split()).most_common(1)[0][0]
```
**Complexity:** Time: O(n). Space: O(w).

---

### 88. Find the second-largest number in an array

**Understanding:** Track the top two distinct values in a single pass — avoids sorting the whole array just to get one value.

**Java:**
```java
public static int secondLargest(int[] arr) {
    int first = Integer.MIN_VALUE, second = Integer.MIN_VALUE;
    for (int n : arr) {
        if (n > first) { second = first; first = n; }
        else if (n > second && n != first) { second = n; }
    }
    return second;
}
```
**TypeScript:**
```typescript
function secondLargest(arr: number[]): number {
  let first = -Infinity, second = -Infinity;
  for (const n of arr) {
    if (n > first) { second = first; first = n; }
    else if (n > second && n !== first) { second = n; }
  }
  return second;
}
```
**Python:**
```python
def second_largest(arr: list[int]) -> int:
    first = second = float("-inf")
    for n in arr:
        if n > first:
            first, second = n, first
        elif second < n < first:
            second = n
    return second
```
**Complexity:** Time: O(n). Space: O(1).

---

### 89. Find the second-smallest number in an array

**Understanding:** Mirror image of #88 — track the bottom two distinct values in one pass.

**Java:**
```java
public static int secondSmallest(int[] arr) {
    int first = Integer.MAX_VALUE, second = Integer.MAX_VALUE;
    for (int n : arr) {
        if (n < first) { second = first; first = n; }
        else if (n < second && n != first) { second = n; }
    }
    return second;
}
```
**TypeScript:**
```typescript
function secondSmallest(arr: number[]): number {
  let first = Infinity, second = Infinity;
  for (const n of arr) {
    if (n < first) { second = first; first = n; }
    else if (n < second && n !== first) { second = n; }
  }
  return second;
}
```
**Python:**
```python
def second_smallest(arr: list[int]) -> int:
    first = second = float("inf")
    for n in arr:
        if n < first:
            first, second = n, first
        elif first < n < second:
            second = n
    return second
```
**Complexity:** Time: O(n). Space: O(1).

---

### 90. Find the union of two arrays

**Understanding:** All distinct elements present in either array — a set union.

**Java:**
```java
public static Set<Integer> union(int[] a, int[] b) {
    Set<Integer> result = new LinkedHashSet<>();
    for (int n : a) result.add(n);
    for (int n : b) result.add(n);
    return result;
}
```
**TypeScript:**
```typescript
function union(a: number[], b: number[]): number[] {
  return [...new Set([...a, ...b])];
}
```
**Python:**
```python
def union(a: list[int], b: list[int]) -> set[int]:
    return set(a) | set(b)
```
**Complexity:** Time: O(n + m). Space: O(n + m).

---

### 91. Find unique elements between two arrays

**Understanding:** The symmetric difference — elements present in exactly one of the two arrays, not both (contrast with #71's intersection and #90's union).

**Java:**
```java
public static Set<Integer> uniqueElements(int[] a, int[] b) {
    Set<Integer> setA = new HashSet<>();
    for (int n : a) setA.add(n);
    Set<Integer> setB = new HashSet<>();
    for (int n : b) setB.add(n);
    Set<Integer> result = new LinkedHashSet<>();
    for (int n : setA) if (!setB.contains(n)) result.add(n);
    for (int n : setB) if (!setA.contains(n)) result.add(n);
    return result;
}
```
**TypeScript:**
```typescript
function uniqueElements(a: number[], b: number[]): number[] {
  const setA = new Set(a), setB = new Set(b);
  return [...setA].filter(n => !setB.has(n)).concat([...setB].filter(n => !setA.has(n)));
}
```
**Python:**
```python
def unique_elements(a: list[int], b: list[int]) -> set[int]:
    return set(a) ^ set(b)  # symmetric difference
```
**Complexity:** Time: O(n + m). Space: O(n + m).

---

### 92. Find unique objects between two lists

**Understanding:** Object-level version of #91 — symmetric difference keyed by id instead of primitive value equality.

**Java:**
```java
public static List<Employee> uniqueEmployees(List<Employee> a, List<Employee> b) {
    Set<String> idsA = a.stream().map(Employee::id).collect(Collectors.toSet());
    Set<String> idsB = b.stream().map(Employee::id).collect(Collectors.toSet());
    List<Employee> result = new ArrayList<>();
    a.forEach(e -> { if (!idsB.contains(e.id())) result.add(e); });
    b.forEach(e -> { if (!idsA.contains(e.id())) result.add(e); });
    return result;
}
```
**TypeScript:**
```typescript
function uniqueEmployees(a: Employee[], b: Employee[]): Employee[] {
  const idsA = new Set(a.map(e => e.id));
  const idsB = new Set(b.map(e => e.id));
  return [...a.filter(e => !idsB.has(e.id)), ...b.filter(e => !idsA.has(e.id))];
}
```
**Python:**
```python
def unique_employees(a: list[Employee], b: list[Employee]) -> list[Employee]:
    ids_a = {e.id for e in a}
    ids_b = {e.id for e in b}
    return [e for e in a if e.id not in ids_b] + [e for e in b if e.id not in ids_a]
```
**Complexity:** Time: O(n + m). Space: O(n + m).

---

### 93. Flatten a nested array recursively

**Understanding:** Walk the (arbitrarily deep) nested array structure, recursing into any element that is itself an array, and collecting all leaf (non-array) values into a single flat list.

**Java (nested lists via List<Object>):**
```java
public static List<Object> flatten(List<Object> nested) {
    List<Object> result = new ArrayList<>();
    for (Object item : nested) {
        if (item instanceof List<?> sub) {
            result.addAll(flatten((List<Object>) sub));
        } else {
            result.add(item);
        }
    }
    return result;
}
```
**TypeScript:**
```typescript
function flatten(nested: any[]): any[] {
  return nested.reduce((flat: any[], item) => {
    return flat.concat(Array.isArray(item) ? flatten(item) : item);
  }, []);
}
```
**Python:**
```python
def flatten(nested: list) -> list:
    result = []
    for item in nested:
        if isinstance(item, list):
            result.extend(flatten(item))
        else:
            result.append(item)
    return result
```
**Complexity:** Time: O(n) where n = total number of leaf elements. Space: O(d) recursion depth + O(n) for the output.

---

### 94. Frequency of each element in an array

**Understanding:** Same frequency-map pattern as #10/#74, applied to a generic array of elements.

**Complexity:** Time: O(n). Space: O(k) distinct elements. *(Identical technique to #10 — build a HashMap/Map/Counter of element → count.)*

---

### 95. Given the user is on the Login page

**Understanding:** This reads as a Cucumber/Gherkin `Given` step text — the task is to write the matching step-definition method that Cucumber calls when this line appears in a `.feature` file (e.g., navigating the browser to the login URL).

**Java (Cucumber-JVM):**
```java
@Given("the user is on the Login page")
public void the_user_is_on_the_login_page() {
    driver.get("https://app.example.com/login");
}
```
**TypeScript (cucumber-js):**
```typescript
import { Given } from "@cucumber/cucumber";

Given("the user is on the Login page", async function () {
  await this.page.goto("https://app.example.com/login");
});
```
**Python (behave):**
```python
from behave import given

@given("the user is on the Login page")
def step_impl(context):
    context.driver.get("https://app.example.com/login")
```
**Complexity:** N/A — a BDD step-definition binding, not an algorithm.

---

### 96. Group Employees by their department

**Understanding:** Same grouping pattern as #50, returning full Employee records per group rather than just counts.

**Java:**
```java
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::department));
```
**TypeScript:**
```typescript
function groupByDept(employees: Employee[]): Map<string, Employee[]> {
  const map = new Map<string, Employee[]>();
  for (const e of employees) {
    if (!map.has(e.department)) map.set(e.department, []);
    map.get(e.department)!.push(e);
  }
  return map;
}
```
**Python:**
```python
from collections import defaultdict

def group_by_dept(employees: list[Employee]) -> dict:
    groups = defaultdict(list)
    for e in employees:
        groups[e.department].append(e)
    return dict(groups)
```
**Complexity:** Time: O(n). Space: O(n).

---

### 97. Group employees by department using LINQ

**Understanding:** The LINQ-specific framing of #96 — `employees.GroupBy(e => e.Department)` in C#. The Java Streams / TypeScript / Python equivalents are identical to #96.

**Complexity:** Time: O(n). Space: O(n). *(See #96 for the Java, TypeScript, and Python code.)*

---

### 98. How would you convert a Cucumber DataTable into a List<Map<String, String>> in Java?

**Understanding:** Cucumber's `DataTable` represents a table from a `.feature` file; `.asMaps()` converts each row into a `Map<String, String>` keyed by the header row, giving a `List<Map<String, String>>` for the whole table.

**Java (Cucumber-JVM — primary, question is Java-specific):**
```java
@Given("the following users exist:")
public void the_following_users_exist(DataTable dataTable) {
    List<Map<String, String>> rows = dataTable.asMaps(String.class, String.class);
    for (Map<String, String> row : rows) {
        System.out.println(row.get("name") + " - " + row.get("role"));
    }
}
```
**TypeScript (cucumber-js equivalent — DataTable.hashes()):**
```typescript
import { Given, DataTable } from "@cucumber/cucumber";

Given("the following users exist:", function (dataTable: DataTable) {
  const rows: Record<string, string>[] = dataTable.hashes();
  rows.forEach(row => console.log(`${row.name} - ${row.role}`));
});
```
**Python (behave equivalent — table iteration):**
```python
from behave import given

@given("the following users exist:")
def step_impl(context):
    for row in context.table:
        print(row["name"], "-", row["role"])
```
**Complexity:** Time: O(r·c) where r = rows, c = columns. Space: O(r·c).

---

### 99. How would you implement a Cucumber DataTable for a scenario that supplies users as | name | role | rows?

**Understanding:** Companion to #98 — define the `.feature` file's table syntax itself, which the step definition in #98 then consumes.

**Feature file (Gherkin — same across all Cucumber implementations):**
```gherkin
Scenario: Create multiple users
  Given the following users exist:
    | name  | role  |
    | Alice | admin |
    | Bob   | user  |
```
**Java / TypeScript / Python:** consume this table exactly as shown in #98 (`dataTable.asMaps()` / `dataTable.hashes()` / `context.table` respectively).

**Complexity:** N/A — test-data/table definition, not an algorithm.

---

### 100. Implement Binary Search on a sorted array

**Understanding:** Repeatedly halve the search range by comparing the target to the middle element — only works on sorted data, but is exponentially faster than linear search.

**Java:**
```java
public static int binarySearch(int[] arr, int target) {
    int low = 0, high = arr.length - 1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) low = mid + 1;
        else high = mid - 1;
    }
    return -1;
}
```
**TypeScript:**
```typescript
function binarySearch(arr: number[], target: number): number {
  let low = 0, high = arr.length - 1;
  while (low <= high) {
    const mid = Math.floor(low + (high - low) / 2);
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) low = mid + 1;
    else high = mid - 1;
  }
  return -1;
}
```
**Python:**
```python
def binary_search(arr: list[int], target: int) -> int:
    low, high = 0, len(arr) - 1
    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1
```
**Complexity:** Time: O(log n). Space: O(1) iterative (O(log n) if implemented recursively).

---

### 101. Implement a Queue with enqueue and dequeue

**Understanding:** FIFO (first-in-first-out) structure — `enqueue` adds to the back, `dequeue` removes from the front.

**Java:**
```java
class Queue<T> {
    private final LinkedList<T> items = new LinkedList<>();
    public void enqueue(T item) { items.addLast(item); }
    public T dequeue() { return items.removeFirst(); }
    public boolean isEmpty() { return items.isEmpty(); }
}
```
**TypeScript:**
```typescript
class Queue<T> {
  private items: T[] = [];
  enqueue(item: T): void { this.items.push(item); }
  dequeue(): T | undefined { return this.items.shift(); }
  isEmpty(): boolean { return this.items.length === 0; }
}
```
**Python:**
```python
from collections import deque

class Queue:
    def __init__(self):
        self._items = deque()

    def enqueue(self, item) -> None:
        self._items.append(item)

    def dequeue(self):
        return self._items.popleft()

    def is_empty(self) -> bool:
        return len(self._items) == 0
```
**Complexity:** Time: O(1) for both enqueue and dequeue (using a linked list/deque; a plain JS array's `.shift()` is technically O(n) — a real production TS queue should use a proper ring buffer/linked list for true O(1)). Space: O(n).

---

### 102. Implement a Stack with push and pop

**Understanding:** LIFO (last-in-first-out) structure — both operations act on the same end ("top") of the collection.

**Java:**
```java
class Stack<T> {
    private final Deque<T> items = new ArrayDeque<>();
    public void push(T item) { items.push(item); }
    public T pop() { return items.pop(); }
    public boolean isEmpty() { return items.isEmpty(); }
}
```
**TypeScript:**
```typescript
class Stack<T> {
  private items: T[] = [];
  push(item: T): void { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
  isEmpty(): boolean { return this.items.length === 0; }
}
```
**Python:**
```python
class Stack:
    def __init__(self):
        self._items = []

    def push(self, item) -> None:
        self._items.append(item)

    def pop(self):
        return self._items.pop()

    def is_empty(self) -> bool:
        return len(self._items) == 0
```
**Complexity:** Time: O(1) for both push and pop. Space: O(n).

---

### 103. Implement a custom checked Exception

**Understanding:** Java distinguishes checked exceptions (must be declared/caught, extend `Exception`) from unchecked ones (extend `RuntimeException`). TypeScript/Python have no checked/unchecked distinction — all exceptions are effectively "unchecked" — so the equivalent there is simply a custom Error/Exception subclass.

**Java (primary — checked exceptions are Java-specific):**
```java
class InsufficientFundsException extends Exception {
    public InsufficientFundsException(String message) { super(message); }
}
// Usage: any method that can throw it must declare "throws InsufficientFundsException"
public void withdraw(double amount) throws InsufficientFundsException {
    if (amount > balance) throw new InsufficientFundsException("Not enough funds");
}
```
**TypeScript (closest equivalent — custom Error class, unchecked):**
```typescript
class InsufficientFundsError extends Error {
  constructor(message: string) {
    super(message);
    this.name = "InsufficientFundsError";
  }
}
```
**Python (closest equivalent — custom Exception subclass, unchecked):**
```python
class InsufficientFundsError(Exception):
    pass

# Usage:
def withdraw(amount, balance):
    if amount > balance:
        raise InsufficientFundsError("Not enough funds")
```
**Complexity:** N/A — language-feature demonstration.

---

### 104. Implement a generic Queue data structure

**Understanding:** The type-parameterized version of #101 (already generic in the TypeScript/Java code shown there via `<T>`) — this question is essentially asking for the same thing.

**Complexity:** Time: O(1) per operation. Space: O(n). *(Identical to #101 — the Java/TypeScript solutions there already use generics `<T>`; the Python version is dynamically typed and generic by default.)*

---

### 105. Implement a generic Stack data structure

**Understanding:** Same relationship as #104 — the generic version of #102.

**Complexity:** Time: O(1) per operation. Space: O(n). *(Identical to #102 — already generic via `<T>`.)*

---

### 106. Implement binary search on a sorted array

**Understanding:** Identical problem to #100 (capitalization is the only difference in the title).

**Complexity:** Time: O(log n). Space: O(1). *(See #100 for the full Java, TypeScript, and Python implementations.)*

---

### 107. Implement the Singleton design pattern

**Understanding:** Ensure a class has exactly one instance across the entire application, with a single global access point — commonly used for things like a shared ConfigManager (#61) or DB connection pool.

**Java (thread-safe via static holder):**
```java
class Singleton {
    private static final Singleton INSTANCE = new Singleton();
    private Singleton() {}
    public static Singleton getInstance() { return INSTANCE; }
}
```
**TypeScript:**
```typescript
class Singleton {
  private static instance: Singleton;
  private constructor() {}
  static getInstance(): Singleton {
    if (!Singleton.instance) Singleton.instance = new Singleton();
    return Singleton.instance;
  }
}
```
**Python (module-level instance is the idiomatic Python approach):**
```python
class _Singleton:
    def __init__(self):
        self.value = None

_instance = _Singleton()

def get_instance() -> _Singleton:
    return _instance
```
**Complexity:** Time: O(1) to access. Space: O(1) — exactly one instance exists.

---

### 108. Merge two maps into one

**Understanding:** Combine key-value entries from both maps; define a policy for key collisions (here: the second map's value wins).

**Java:**
```java
public static Map<String, Integer> mergeMaps(Map<String, Integer> a, Map<String, Integer> b) {
    Map<String, Integer> result = new HashMap<>(a);
    result.putAll(b); // b's values overwrite a's on key collision
    return result;
}
```
**TypeScript:**
```typescript
function mergeMaps(a: Map<string, number>, b: Map<string, number>): Map<string, number> {
  return new Map([...a, ...b]); // b overwrites a on collision
}
```
**Python:**
```python
def merge_maps(a: dict, b: dict) -> dict:
    return {**a, **b}  # b overwrites a on collision
```
**Complexity:** Time: O(n + m). Space: O(n + m).

---

### 109. Merge two sorted arrays into one sorted array

**Understanding:** The core "merge" step of merge sort — walk both arrays with two pointers, always taking the smaller current element, producing a single sorted result in one linear pass.

**Java:**
```java
public static int[] mergeSorted(int[] a, int[] b) {
    int[] result = new int[a.length + b.length];
    int i = 0, j = 0, k = 0;
    while (i < a.length && j < b.length) {
        result[k++] = (a[i] <= b[j]) ? a[i++] : b[j++];
    }
    while (i < a.length) result[k++] = a[i++];
    while (j < b.length) result[k++] = b[j++];
    return result;
}
```
**TypeScript:**
```typescript
function mergeSorted(a: number[], b: number[]): number[] {
  const result: number[] = [];
  let i = 0, j = 0;
  while (i < a.length && j < b.length) {
    result.push(a[i] <= b[j] ? a[i++] : b[j++]);
  }
  return result.concat(a.slice(i)).concat(b.slice(j));
}
```
**Python:**
```python
def merge_sorted(a: list[int], b: list[int]) -> list[int]:
    result = []
    i, j = 0, 0
    while i < len(a) and j < len(b):
        if a[i] <= b[j]:
            result.append(a[i]); i += 1
        else:
            result.append(b[j]); j += 1
    result.extend(a[i:])
    result.extend(b[j:])
    return result
```
**Complexity:** Time: O(n + m). Space: O(n + m).

---

### 110. Move all zeros to the end of an array

**Understanding:** A two-pointer, in-place partitioning technique: maintain a "write pointer" for the next non-zero slot, shift all non-zero elements forward, then fill the remainder with zeros.

**Java:**
```java
public static void moveZeros(int[] arr) {
    int writeIdx = 0;
    for (int n : arr) {
        if (n != 0) arr[writeIdx++] = n;
    }
    while (writeIdx < arr.length) arr[writeIdx++] = 0;
}
```
**TypeScript:**
```typescript
function moveZeros(arr: number[]): number[] {
  const nonZeros = arr.filter(n => n !== 0);
  const zerosCount = arr.length - nonZeros.length;
  return [...nonZeros, ...Array(zerosCount).fill(0)];
}
```
**Python:**
```python
def move_zeros(arr: list[int]) -> list[int]:
    non_zeros = [n for n in arr if n != 0]
    return non_zeros + [0] * (len(arr) - len(non_zeros))
```
**Complexity:** Time: O(n). Space: O(1) for the in-place Java version; O(n) for the TS/Python versions shown.

---

### 111. Override equals() and hashCode() correctly

**Understanding:** Two objects that are logically "equal" (same field values) must return `true` from `.equals()` **and** the same value from `.hashCode()` — violating this contract silently breaks hash-based collections (`HashSet`, `HashMap`), which use the hash code to pick a bucket before ever calling `.equals()`.

**Java:**
```java
class Employee {
    private final String id;
    private final String name;
    Employee(String id, String name) { this.id = id; this.name = name; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Employee other)) return false;
        return Objects.equals(id, other.id) && Objects.equals(name, other.name);
    }
    @Override
    public int hashCode() {
        return Objects.hash(id, name);
    }
}
```
**TypeScript (no built-in equals()/hashCode() — implement explicitly since === is reference equality):**
```typescript
class Employee {
  constructor(public id: string, public name: string) {}
  equals(other: Employee): boolean {
    return this.id === other.id && this.name === other.name;
  }
  hashCode(): string {
    return `${this.id}:${this.name}`; // used as a Map/Set key surrogate
  }
}
```
**Python (frozen dataclass auto-generates both from fields):**
```python
from dataclasses import dataclass

@dataclass(frozen=True)  # auto-generates a correct __eq__ and __hash__ from fields
class Employee:
    id: str
    name: str
```
**Complexity:** Time: O(f) where f = number of fields compared/hashed. Space: O(1).

---

### 112. Read CSV records into objects

**Understanding:** Same task as #47 — parsing CSV rows into structured objects. See #47 for the full Java, TypeScript, and Python solutions.

**Complexity:** Time: O(n·f). Space: O(n). *(Identical to #47.)*

---

### 113. Read a CSV file and filter rows by a condition

**Understanding:** Combines file I/O with the filtering logic from #68 — read the CSV directly from disk, parse each row, and keep only rows matching a predicate.

**Java:**
```java
public static List<Employee> readAndFilter(Path csvPath, double minSalary) throws IOException {
    try (var lines = Files.lines(csvPath)) {
        return lines.skip(1) // skip header
            .map(line -> line.split(","))
            .map(p -> new Employee(p[0], p[1], Double.parseDouble(p[2])))
            .filter(e -> e.salary() > minSalary)
            .collect(Collectors.toList());
    }
}
```
**TypeScript (Node.js):**
```typescript
import fs from "fs";

function readAndFilter(csvPath: string, minSalary: number): Employee[] {
  const lines = fs.readFileSync(csvPath, "utf-8").split("\n").slice(1);
  return lines
    .filter(l => l.trim())
    .map(line => {
      const [id, name, salary] = line.split(",");
      return { id, name, salary: Number(salary) };
    })
    .filter(e => e.salary > minSalary);
}
```
**Python:**
```python
import csv

def read_and_filter(csv_path: str, min_salary: float) -> list[dict]:
    with open(csv_path) as f:
        reader = csv.DictReader(f)
        return [row for row in reader if float(row["salary"]) > min_salary]
```
**Complexity:** Time: O(n·f). Space: O(k) matching records.

---

### 114. Read a JSON file and convert it to a Python object

**Understanding:** Python-specific framing — deserialize JSON text into native Python objects (dicts/lists), or into a typed object via `dataclasses`.

**Python (primary):**
```python
import json
from dataclasses import dataclass

@dataclass
class Employee:
    id: str
    name: str
    salary: float

def read_json_to_object(file_path: str) -> Employee:
    with open(file_path) as f:
        data = json.load(f)
    return Employee(**data)
```
**Java (equivalent — deserialize to an object via Jackson):**
```java
ObjectMapper mapper = new ObjectMapper();
Employee employee = mapper.readValue(new File("employee.json"), Employee.class);
```
**TypeScript (equivalent — parse and cast to a typed interface):**
```typescript
import fs from "fs";

function readJsonToObject(filePath: string): Employee {
  const raw = fs.readFileSync(filePath, "utf-8");
  return JSON.parse(raw) as Employee;
}
```
**Complexity:** Time: O(n) where n = JSON size. Space: O(n).

---

### 115. Read a JSON file and extract a specific value

**Understanding:** Parse the JSON, then navigate to a specific nested key (e.g., `data.user.email`).

**Java:**
```java
ObjectMapper mapper = new ObjectMapper();
JsonNode root = mapper.readTree(new File("response.json"));
String email = root.path("data").path("user").path("email").asText();
```
**TypeScript:**
```typescript
import fs from "fs";

function extractValue(filePath: string): string {
  const data = JSON.parse(fs.readFileSync(filePath, "utf-8"));
  return data.data.user.email;
}
```
**Python:**
```python
import json

def extract_value(file_path: str) -> str:
    with open(file_path) as f:
        data = json.load(f)
    return data["data"]["user"]["email"]
```
**Complexity:** Time: O(n) to parse (extraction itself is O(1) once parsed). Space: O(n).

---

### 116. Read a file and count the number of lines

**Understanding:** Stream through the file counting newline-delimited lines, without necessarily loading the entire file into memory for very large files.

**Java:**
```java
public static long countLines(Path path) throws IOException {
    try (var lines = Files.lines(path)) {
        return lines.count();
    }
}
```
**TypeScript (Node.js):**
```typescript
import fs from "fs";

function countLines(filePath: string): number {
  return fs.readFileSync(filePath, "utf-8").split("\n").length;
}
```
**Python:**
```python
def count_lines(file_path: str) -> int:
    with open(file_path) as f:
        return sum(1 for _ in f)
```
**Complexity:** Time: O(n) where n = file size. Space: O(1) for the streaming Java/Python approaches.

---

### 117. Read a file and count word frequency

**Understanding:** Combines file reading with the word-frequency pattern from #52.

**Java:**
```java
public static Map<String, Long> countWordsInFile(Path path) throws IOException {
    String content = Files.readString(path);
    return Arrays.stream(content.toLowerCase().split("\\s+"))
        .collect(Collectors.groupingBy(w -> w, Collectors.counting()));
}
```
**TypeScript:**
```typescript
import fs from "fs";

function countWordsInFile(filePath: string): Map<string, number> {
  const content = fs.readFileSync(filePath, "utf-8");
  const freq = new Map<string, number>();
  for (const w of content.toLowerCase().split(/\s+/)) {
    freq.set(w, (freq.get(w) ?? 0) + 1);
  }
  return freq;
}
```
**Python:**
```python
from collections import Counter

def count_words_in_file(file_path: str) -> Counter:
    with open(file_path) as f:
        return Counter(f.read().lower().split())
```
**Complexity:** Time: O(n). Space: O(w) distinct words.

---

### 118. Remove duplicate elements from a List using LinkedHashSet

**Understanding:** Java-specific framing of #29 — `LinkedHashSet` specifically preserves insertion order while removing duplicates (a plain `HashSet` does not guarantee order).

**Java (primary):**
```java
public static List<Integer> removeDuplicatesOrdered(List<Integer> list) {
    return new ArrayList<>(new LinkedHashSet<>(list));
}
```
**TypeScript (JS `Set` already preserves insertion order):**
```typescript
function removeDuplicatesOrdered(list: number[]): number[] {
  return [...new Set(list)];
}
```
**Python (dict preserves insertion order since 3.7+):**
```python
def remove_duplicates_ordered(lst: list) -> list:
    return list(dict.fromkeys(lst))
```
**Complexity:** Time: O(n). Space: O(n).

---

### 119. Remove duplicate objects from a list using equals()

**Understanding:** Relies on a correct `.equals()`/`__eq__` implementation (#111) to determine object-level duplicates, as opposed to primitive value duplicates.

**Java:**
```java
public static List<Employee> removeDuplicateObjects(List<Employee> list) {
    List<Employee> result = new ArrayList<>();
    for (Employee e : list) {
        if (!result.contains(e)) result.add(e); // uses Employee.equals()
    }
    return result;
}
```
**TypeScript:**
```typescript
function removeDuplicateObjects(list: Employee[]): Employee[] {
  const result: Employee[] = [];
  for (const e of list) {
    if (!result.some(r => r.equals(e))) result.push(e); // uses Employee.equals()
  }
  return result;
}
```
**Python:**
```python
def remove_duplicate_objects(items: list) -> list:
    result = []
    for item in items:
        if item not in result:  # uses Employee.__eq__
            result.append(item)
    return result
```
**Complexity:** Time: O(n²) with this linear "contains" check (O(n) achievable using a set, provided hashing is also correctly implemented per #111). Space: O(n).

---

### 120. Remove duplicate words from a sentence

**Understanding:** Same ordered-deduplication pattern as #118, applied to words split from a sentence.

**Java:**
```java
public static String removeDuplicateWords(String sentence) {
    LinkedHashSet<String> unique = new LinkedHashSet<>(Arrays.asList(sentence.split("\\s+")));
    return String.join(" ", unique);
}
```
**TypeScript:**
```typescript
function removeDuplicateWords(sentence: string): string {
  return [...new Set(sentence.split(/\s+/))].join(" ");
}
```
**Python:**
```python
def remove_duplicate_words(sentence: str) -> str:
    return " ".join(dict.fromkeys(sentence.split()))
```
**Complexity:** Time: O(n). Space: O(w).

---

### 121. Remove duplicates from an array

**Understanding:** Same core technique as #29/#30 — generic framing for arrays.

**Complexity:** Time: O(n). Space: O(n). *(Identical to #29/#30 — see above for code.)*

---

### 122. Reverse a singly linked list

**Understanding:** Walk the list once, re-pointing each node's `next` to its predecessor instead of its successor, tracking `prev`/`curr`/`next` as you go — the classic iterative in-place reversal.

**Java:**
```java
public static ListNode reverseList(ListNode head) {
    ListNode prev = null, curr = head;
    while (curr != null) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```
**TypeScript:**
```typescript
function reverseList(head: ListNode | null): ListNode | null {
  let prev: ListNode | null = null, curr = head;
  while (curr) {
    const next: ListNode | null = curr.next;
    curr.next = prev;
    prev = curr;
    curr = next;
  }
  return prev;
}
```
**Python:**
```python
def reverse_list(head: ListNode | None) -> ListNode | None:
    prev, curr = None, head
    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node
    return prev
```
**Complexity:** Time: O(n). Space: O(1).

---

### 123. Reverse a string in Java without using StringBuilder.reverse()

**Understanding:** Java-specific framing of the manual two-pointer reversal already shown in #33 (there demonstrated for the JS-specific variant) — same technique applies directly.

**Complexity:** Time: O(n). Space: O(n). *(See #33 for the full manual two-pointer implementation in Java, TypeScript, and Python.)*

---

### 124. Reverse a string using LINQ

**Understanding:** C#-specific idiom (`new string(s.Reverse().ToArray())`). The equivalent idiomatic one-liners in the requested languages are shown in #32/#34.

**Complexity:** Time: O(n). Space: O(n). *(See #32 for Java's `StringBuilder.reverse()`/TypeScript's `.split("").reverse().join("")`, and #34 for Python's slicing idiom `s[::-1]`.)*

---

### 125. Rotate an array by K positions

**Understanding:** Shift every element K positions to the right (wrapping around), most efficiently done by splitting the array into two slices at the rotation point and swapping their order — no need for K individual single-step rotations.

**Java:**
```java
public static int[] rotate(int[] arr, int k) {
    int n = arr.length;
    k = k % n;
    int[] result = new int[n];
    for (int i = 0; i < n; i++) {
        result[(i + k) % n] = arr[i];
    }
    return result;
}
```
**TypeScript:**
```typescript
function rotate(arr: number[], k: number): number[] {
  const n = arr.length;
  k = k % n;
  return [...arr.slice(n - k), ...arr.slice(0, n - k)];
}
```
**Python:**
```python
def rotate(arr: list[int], k: int) -> list[int]:
    n = len(arr)
    k = k % n
    return arr[n - k:] + arr[:n - k]
```
**Complexity:** Time: O(n). Space: O(n) (O(1) achievable with the "reverse three times" in-place trick).

---

### 126. Sort a list of Employee objects using Comparator

**Understanding:** A `Comparator` (Java) / comparator function (TS/Python) defines a custom ordering rule passed to a generic sort routine, rather than relying on natural/default ordering.

**Java:**
```java
List<Employee> sorted = employees.stream()
    .sorted(Comparator.comparing(Employee::salary).reversed()
        .thenComparing(Employee::name))
    .collect(Collectors.toList());
```
**TypeScript:**
```typescript
const sorted = [...employees].sort((a, b) => b.salary - a.salary || a.name.localeCompare(b.name));
```
**Python:**
```python
sorted_employees = sorted(employees, key=lambda e: (-e.salary, e.name))
```
**Complexity:** Time: O(n log n). Space: O(n) for the sorted copy.

---

### 127. Sort a list of Employees by name

**Understanding:** Specific instance of #126's Comparator pattern, ordering by the `name` field alone (lexicographic/alphabetical).

**Java:**
```java
List<Employee> byName = employees.stream()
    .sorted(Comparator.comparing(Employee::name))
    .collect(Collectors.toList());
```
**TypeScript:**
```typescript
const byName = [...employees].sort((a, b) => a.name.localeCompare(b.name));
```
**Python:**
```python
by_name = sorted(employees, key=lambda e: e.name)
```
**Complexity:** Time: O(n log n). Space: O(n).

---

### 128. Sort a list of Employees by salary

**Understanding:** Same pattern as #127, ordering by `salary` (numeric) instead of `name`.

**Java:**
```java
List<Employee> bySalary = employees.stream()
    .sorted(Comparator.comparingDouble(Employee::salary))
    .collect(Collectors.toList());
```
**TypeScript:**
```typescript
const bySalary = [...employees].sort((a, b) => a.salary - b.salary);
```
**Python:**
```python
by_salary = sorted(employees, key=lambda e: e.salary)
```
**Complexity:** Time: O(n log n). Space: O(n).

---

### 129. Sort a list of dictionaries by a key

**Understanding:** Python-idiom framing of the same Comparator-by-field pattern (#126-128), applied to plain dicts instead of typed objects.

**Python (primary):**
```python
def sort_by_key(items: list[dict], key: str) -> list[dict]:
    return sorted(items, key=lambda d: d[key])
```
**Java (closest equivalent — sorting a List<Map<String, Object>>):**
```java
list.sort(Comparator.comparing(m -> (Comparable) m.get("key")));
```
**TypeScript (closest equivalent — sorting an array of Record objects):**
```typescript
function sortByKey(items: Record<string, any>[], key: string): Record<string, any>[] {
  return [...items].sort((a, b) => (a[key] > b[key] ? 1 : a[key] < b[key] ? -1 : 0));
}
```
**Complexity:** Time: O(n log n). Space: O(n).

---

### 130. Sort a map by keys

**Understanding:** Extract entries, sort by the key component, and rebuild an ordered map/structure (plain hash maps have no defined iteration order in Java; insertion order in JS/Python but not sorted order).

**Java:**
```java
Map<String, Integer> sortedByKey = new TreeMap<>(map); // TreeMap auto-sorts by key
```
**TypeScript:**
```typescript
function sortMapByKey(map: Map<string, number>): Map<string, number> {
  return new Map([...map.entries()].sort(([k1], [k2]) => k1.localeCompare(k2)));
}
```
**Python:**
```python
def sort_map_by_key(d: dict) -> dict:
    return dict(sorted(d.items()))
```
**Complexity:** Time: O(n log n). Space: O(n).

---

### 131. Sort a map by values

**Understanding:** Same idea as #130, but the sort key is the value component of each entry instead of the key.

**Java:**
```java
Map<String, Integer> sortedByValue = map.entrySet().stream()
    .sorted(Map.Entry.comparingByValue())
    .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue, (a, b) -> a, LinkedHashMap::new));
```
**TypeScript:**
```typescript
function sortMapByValue(map: Map<string, number>): Map<string, number> {
  return new Map([...map.entries()].sort(([, v1], [, v2]) => v1 - v2));
}
```
**Python:**
```python
def sort_map_by_value(d: dict) -> dict:
    return dict(sorted(d.items(), key=lambda item: item[1]))
```
**Complexity:** Time: O(n log n). Space: O(n).

---

### 132. Sort an array without using a built-in sort

**Understanding:** Implement a sorting algorithm manually — bubble sort is the simplest to demonstrate (though O(n²); see #182 for an O(n log n) Merge Sort implementation).

**Java:**
```java
public static void bubbleSort(int[] arr) {
    int n = arr.length;
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}
```
**TypeScript:**
```typescript
function bubbleSort(arr: number[]): number[] {
  const n = arr.length;
  for (let i = 0; i < n - 1; i++) {
    for (let j = 0; j < n - i - 1; j++) {
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
      }
    }
  }
  return arr;
}
```
**Python:**
```python
def bubble_sort(arr: list[int]) -> list[int]:
    n = len(arr)
    for i in range(n - 1):
        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
    return arr
```
**Complexity:** Time: O(n²) worst/average case, O(n) best case (already sorted). Space: O(1) — sorts in place.

---

### 133. Validate the format of an email address

**Understanding:** Apply a regular expression that checks for the general `local-part@domain.tld` shape. No regex perfectly validates every RFC 5322-compliant email — the pragmatic standard is a "good enough" pattern combined with an actual verification email in production systems.

**Java:**
```java
public static boolean isValidEmail(String email) {
    String pattern = "^[\\w.+-]+@[\\w-]+\\.[a-zA-Z]{2,}$";
    return email.matches(pattern);
}
```
**TypeScript:**
```typescript
function isValidEmail(email: string): boolean {
  const pattern = /^[\w.+-]+@[\w-]+\.[a-zA-Z]{2,}$/;
  return pattern.test(email);
}
```
**Python:**
```python
import re

def is_valid_email(email: str) -> bool:
    pattern = r"^[\w.+-]+@[\w-]+\.[a-zA-Z]{2,}$"
    return bool(re.match(pattern, email))
```
**Complexity:** Time: O(n) where n = string length (this particular pattern has no nested quantifiers, so it stays linear rather than risking catastrophic backtracking). Space: O(1).

---

### 134. When the user enters username "admin" and password "admin123"

**Understanding:** Another Gherkin step fragment (like #95) — a `When` step with parameters that Cucumber extracts from the quoted strings in the feature file and passes as method arguments.

**Java (Cucumber-JVM):**
```java
@When("the user enters username {string} and password {string}")
public void the_user_enters_credentials(String username, String password) {
    driver.findElement(By.id("username")).sendKeys(username);
    driver.findElement(By.id("password")).sendKeys(password);
}
```
**TypeScript (cucumber-js):**
```typescript
import { When } from "@cucumber/cucumber";

When("the user enters username {string} and password {string}", async function (username: string, password: string) {
  await this.page.fill("#username", username);
  await this.page.fill("#password", password);
});
```
**Python (behave):**
```python
from behave import when

@when('the user enters username "{username}" and password "{password}"')
def step_impl(context, username, password):
    context.driver.find_element("id", "username").send_keys(username)
    context.driver.find_element("id", "password").send_keys(password)
```
**Complexity:** N/A — a BDD step-definition binding.

---

### 135. Write a query to delete duplicate records.

**Understanding:** Keep one representative row per duplicate group (typically the lowest primary key) and delete the rest — usually done via a window function that ranks duplicates within each group.

**SQL (ROW_NUMBER() window function — PostgreSQL, SQL Server, Oracle, MySQL 8+):**
```sql
WITH ranked AS (
  SELECT id,
         ROW_NUMBER() OVER (PARTITION BY name, email ORDER BY id) AS rn
  FROM customers
)
DELETE FROM customers
WHERE id IN (SELECT id FROM ranked WHERE rn > 1);
```
**Explanation:** `PARTITION BY name, email` groups rows considered "duplicates" of each other; `ROW_NUMBER()` assigns 1 to the row you want to keep (lowest `id`) and 2, 3, ... to the rest, which then get deleted.

**Complexity:** Time: O(n log n) — dominated by the partition/sort inside the window function (a naive self-join approach is O(n²) worst case without a supporting index). Space: O(n) for the temporary ranked result set.

---

### 136. Write a query to find customers who have never placed an order. Tables: Customers (CustomerID, Name), Orders (OrderID, CustomerID).

**Understanding:** A classic **anti-join** — find rows in `Customers` with no matching row in `Orders`, using `LEFT JOIN ... WHERE ... IS NULL` or `NOT EXISTS`.

**SQL (LEFT JOIN approach):**
```sql
SELECT c.CustomerID, c.Name
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE o.OrderID IS NULL;
```
**SQL (NOT EXISTS approach — often better-optimized by query planners):**
```sql
SELECT c.CustomerID, c.Name
FROM Customers c
WHERE NOT EXISTS (
  SELECT 1 FROM Orders o WHERE o.CustomerID = c.CustomerID
);
```
**Complexity:** Time: O(n + m) with a proper index on `Orders.CustomerID` (hash/merge anti-join); O(n·m) worst case without an index. Space: O(n) for the result set.

---

### 137. Write a query to find customers who never placed an order.

**Understanding:** Identical problem to #136, just without the explicit table-schema restatement.

**Complexity:** Time: O(n + m) with an index. Space: O(n). *(See #136 for the full query.)*

---

### 138. Write a query to find duplicate records.

**Understanding:** Group by the columns that define "duplicate" and keep only groups with `COUNT(*) > 1` — the read-only counterpart to #135's delete operation.

**SQL:**
```sql
SELECT name, email, COUNT(*) AS occurrences
FROM customers
GROUP BY name, email
HAVING COUNT(*) > 1;
```
**Complexity:** Time: O(n log n) (grouping requires a sort or hash-aggregate). Space: O(g) where g = number of distinct groups.

---

### 139. Write a query to retrieve records between two dates.

**Understanding:** Range-filter on a date column using `BETWEEN` (inclusive) or explicit `>=`/`<=` comparisons.

**SQL:**
```sql
SELECT *
FROM orders
WHERE order_date BETWEEN '2026-01-01' AND '2026-01-31';
-- Equivalent, and often preferred for clarity with timestamps:
-- WHERE order_date >= '2026-01-01' AND order_date < '2026-02-01';
```
**Complexity:** Time: O(log n + k) with an index on `order_date` (index range scan, k = matching rows); O(n) full table scan without one. Space: O(k) for the result set.

---

### 140. Write a step definition for a Scenario Outline using placeholders, for: When the user searches for "<product>"

**Understanding:** A `Scenario Outline` runs the same steps multiple times, substituting values from an `Examples` table for each `<placeholder>`. The step definition itself just declares a parameter — Cucumber handles substituting each example row automatically.

**Feature file (Gherkin):**
```gherkin
Scenario Outline: Search for a product
  When the user searches for "<product>"
  Then results for "<product>" should be displayed

  Examples:
    | product    |
    | Laptop     |
    | Headphones |
```
**Java (Cucumber-JVM):**
```java
@When("the user searches for {string}")
public void the_user_searches_for(String product) {
    driver.findElement(By.id("search")).sendKeys(product);
    driver.findElement(By.id("search-btn")).click();
}
```
**TypeScript (cucumber-js):**
```typescript
When("the user searches for {string}", async function (product: string) {
  await this.page.fill("#search", product);
  await this.page.click("#search-btn");
});
```
**Python (behave — Examples tables work the same way):**
```python
@when('the user searches for "{product}"')
def step_impl(context, product):
    context.driver.find_element("id", "search").send_keys(product)
    context.driver.find_element("id", "search-btn").click()
```
**Complexity:** N/A — a BDD step-definition binding; the *test* runs once per Examples row, so total execution time is O(rows × scenario cost).

---

### 141. Write data to a new file

**Understanding:** Open a file handle in write mode and write string/byte content, ensuring the handle is properly closed even if an error occurs mid-write.

**Java:**
```java
public static void writeToFile(String path, String content) throws IOException {
    Files.writeString(Path.of(path), content);
}
```
**TypeScript (Node.js):**
```typescript
import fs from "fs";

function writeToFile(path: string, content: string): void {
  fs.writeFileSync(path, content, "utf-8");
}
```
**Python:**
```python
def write_to_file(path: str, content: str) -> None:
    with open(path, "w") as f:
        f.write(content)
```
**Complexity:** Time: O(n) where n = content size. Space: O(1) extra.

---

### 142. build a counter factory

**Understanding:** A "factory" function that returns a new, independent counter each time it's called — each returned counter closes over its own private state (a classic closure demonstration), so multiple counters don't interfere with each other.

**Java (no true closures over mutable primitives — simulate with a small stateful class):**
```java
class Counter {
    private int count = 0;
    public int increment() { return ++count; }
}
class CounterFactory {
    public static Counter create() { return new Counter(); }
}
// Usage: Counter c1 = CounterFactory.create(); c1.increment(); // 1
```
**TypeScript (true closure):**
```typescript
function createCounter(): () => number {
  let count = 0;
  return () => ++count;
}
// Usage:
const counter1 = createCounter();
counter1(); // 1
counter1(); // 2
const counter2 = createCounter();
counter2(); // 1 — independent state from counter1
```
**Python (true closure via nonlocal):**
```python
def create_counter():
    count = 0
    def increment():
        nonlocal count
        count += 1
        return count
    return increment

# Usage:
counter1 = create_counter()
counter1()  # 1
counter1()  # 2
counter2 = create_counter()
counter2()  # 1 — independent state from counter1
```
**Complexity:** Time: O(1) per call to the returned counter function. Space: O(1) per counter instance created.

---

### 143. invert a dict

**Understanding:** Swap keys and values, so each original value becomes a key mapping back to its original key. Requires original values to be unique (and hashable) — if not, later entries silently overwrite earlier ones during inversion.

**Java:**
```java
public static Map<String, String> invertMap(Map<String, String> map) {
    Map<String, String> inverted = new LinkedHashMap<>();
    for (var entry : map.entrySet()) {
        inverted.put(entry.getValue(), entry.getKey());
    }
    return inverted;
}
```
**TypeScript:**
```typescript
function invertMap(map: Record<string, string>): Record<string, string> {
  return Object.fromEntries(Object.entries(map).map(([k, v]) => [v, k]));
}
```
**Python (primary — "dict" is the Python term):**
```python
def invert_dict(d: dict) -> dict:
    return {v: k for k, v in d.items()}
```
**Complexity:** Time: O(n). Space: O(n).

---

### 144. square all even numbers in a range

**Understanding:** Filter a numeric range down to even values, then map each to its square — a filter+map pipeline (or, idiomatically in Python, a single list comprehension).

**Java (Streams):**
```java
public static List<Integer> squareEvensInRange(int start, int end) {
    return IntStream.rangeClosed(start, end)
        .filter(n -> n % 2 == 0)
        .map(n -> n * n)
        .boxed()
        .collect(Collectors.toList());
}
```
**TypeScript:**
```typescript
function squareEvensInRange(start: number, end: number): number[] {
  const result: number[] = [];
  for (let n = start; n <= end; n++) {
    if (n % 2 === 0) result.push(n * n);
  }
  return result;
}
```
**Python:**
```python
def square_evens_in_range(start: int, end: int) -> list[int]:
    return [n * n for n in range(start, end + 1) if n % 2 == 0]
```
**Complexity:** Time: O(r) where r = size of the range. Space: O(r/2) for the output.

---

### 145. when to use each?

**Understanding:** This title is a fragment as it appears on the source site (likely the tail end of a longer, paywall-truncated prompt such as "Array vs. Set vs. Map — when to use each?"). Rather than skip it, here is the most common version of that comparison interviewers ask for — the three data structures used throughout this guide:

| Structure | Use when... | Avoid when... |
|---|---|---|
| **List/Array** (Java `ArrayList`, TS `Array`, Python `list`) | Order matters; duplicates are allowed; you need index-based access | You need fast "does X exist?" checks on large data (O(n) scan) |
| **Set** (Java `HashSet`, TS `Set`, Python `set`) | You need O(1) membership checks and automatic de-duplication; order doesn't matter (or use `LinkedHashSet`/insertion-ordered `Set` if it does) | You need to preserve duplicate counts, or need index-based positional access |
| **Map/Dictionary** (Java `HashMap`, TS `Map`, Python `dict`) | You need O(1) key → value lookups (id → object, word → count) | You need sorted-order iteration without an extra sort step (use `TreeMap`, or sort entries explicitly) |

**Complexity comparison for the core operations:**

| Operation | List/Array | Set | Map |
|---|---|---|---|
| Lookup by value/key | O(n) | O(1) avg | O(1) avg |
| Insert | O(1) amortized (end) / O(n) (middle) | O(1) avg | O(1) avg |
| Ordered iteration | O(n), already ordered | Not guaranteed (unless Linked-/Tree- variant) | Not guaranteed (unless Linked-/Tree- variant) |

---

## HARD (146–214)

### 146. Async / await example in C#

**Understanding:** C#-specific framing of asynchronous programming (`async`/`await` keywords, `Task<T>`). The equivalent concurrency models in the requested languages are Java's `CompletableFuture`, TypeScript's native `async`/`await` over `Promise`, and Python's `asyncio`.

**TypeScript (closest direct equivalent — native async/await):**
```typescript
async function fetchData(): Promise<string> {
  const response = await fetch("/api/data");
  return response.text();
}
```
**Java (Task<T> ≈ CompletableFuture<T>):**
```java
public static CompletableFuture<String> fetchData() {
    return CompletableFuture.supplyAsync(() -> callApi());
}
```
**Python (asyncio ≈ Task-based concurrency):**
```python
import asyncio

async def fetch_data() -> str:
    await asyncio.sleep(0.1)  # simulates an awaited I/O call
    return "data"
```
**Complexity:** Time: O(1) additional overhead for the async wrapper itself; actual time is bounded by the awaited I/O operation. Space: O(1).

---

### 147. Compare two files line by line and report matches / mismatches

**Understanding:** Read both files as line sequences and compare positionally, reporting each line number where they differ (a simplified diff, without alignment/insertion detection).

**Java:**
```java
public static List<String> compareFiles(Path file1, Path file2) throws IOException {
    List<String> lines1 = Files.readAllLines(file1);
    List<String> lines2 = Files.readAllLines(file2);
    List<String> report = new ArrayList<>();
    int max = Math.max(lines1.size(), lines2.size());
    for (int i = 0; i < max; i++) {
        String l1 = i < lines1.size() ? lines1.get(i) : "<no line>";
        String l2 = i < lines2.size() ? lines2.get(i) : "<no line>";
        report.add(l1.equals(l2) ? "Line " + (i + 1) + ": MATCH" : "Line " + (i + 1) + ": MISMATCH");
    }
    return report;
}
```
**TypeScript (Node.js):**
```typescript
import fs from "fs";

function compareFiles(file1: string, file2: string): string[] {
  const lines1 = fs.readFileSync(file1, "utf-8").split("\n");
  const lines2 = fs.readFileSync(file2, "utf-8").split("\n");
  const max = Math.max(lines1.length, lines2.length);
  const report: string[] = [];
  for (let i = 0; i < max; i++) {
    const l1 = lines1[i] ?? "<no line>", l2 = lines2[i] ?? "<no line>";
    report.push(`Line ${i + 1}: ${l1 === l2 ? "MATCH" : "MISMATCH"}`);
  }
  return report;
}
```
**Python:**
```python
def compare_files(file1: str, file2: str) -> list[str]:
    with open(file1) as f1, open(file2) as f2:
        lines1, lines2 = f1.readlines(), f2.readlines()
    report = []
    for i in range(max(len(lines1), len(lines2))):
        l1 = lines1[i] if i < len(lines1) else "<no line>"
        l2 = lines2[i] if i < len(lines2) else "<no line>"
        report.append(f"Line {i + 1}: {'MATCH' if l1 == l2 else 'MISMATCH'}")
    return report
```
**Complexity:** Time: O(n) where n = total lines across both files. Space: O(n) to hold both files' lines in memory.

---

### 148. Create an Immutable class in Java

**Understanding:** An immutable object's state cannot change after construction: declare the class `final`, all fields `private final`, provide no setters, and defensively copy any mutable field (like a `List` or `Date`) on both input and output so external code can't mutate internal state through a returned reference.

**Java (primary — the question is Java-specific):**
```java
final class ImmutablePoint {
    private final int x;
    private final int y;

    public ImmutablePoint(int x, int y) {
        this.x = x;
        this.y = y;
    }
    public int getX() { return x; }
    public int getY() { return y; }
    // "Mutating" methods return a new instance instead of changing state
    public ImmutablePoint withX(int newX) { return new ImmutablePoint(newX, this.y); }
}
```
**TypeScript (equivalent — readonly fields, no setters):**
```typescript
class ImmutablePoint {
  readonly x: number;
  readonly y: number;
  constructor(x: number, y: number) { this.x = x; this.y = y; }
  withX(newX: number): ImmutablePoint { return new ImmutablePoint(newX, this.y); }
}
```
**Python (equivalent — frozen dataclass):**
```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class ImmutablePoint:
    x: int
    y: int

    def with_x(self, new_x: int) -> "ImmutablePoint":
        return replace(self, x=new_x)
```
**Complexity:** Time: O(1) to construct/read. Space: O(1) per instance (each "mutation" allocates a new instance rather than modifying in place).

---

### 149. Currying implementation for an n-arg function

**Understanding:** Currying transforms a function taking multiple arguments into a sequence of functions, each taking a single argument, that together produce the same result once all arguments are supplied (`f(a, b, c)` becomes `f(a)(b)(c)`).

**Java (no native currying — closest equivalent uses nested Function interfaces):**
```java
Function<Integer, Function<Integer, Function<Integer, Integer>>> curriedAdd =
    a -> b -> c -> a + b + c;
// Usage: curriedAdd.apply(1).apply(2).apply(3); // 6
```
**TypeScript:**
```typescript
function curry<A, B, C, R>(fn: (a: A, b: B, c: C) => R) {
  return (a: A) => (b: B) => (c: C) => fn(a, b, c);
}
const curriedAdd = curry((a: number, b: number, c: number) => a + b + c);
curriedAdd(1)(2)(3); // 6
```
**Python:**
```python
def curry_add(a):
    def inner1(b):
        def inner2(c):
            return a + b + c
        return inner2
    return inner1

# Usage: curry_add(1)(2)(3)  # 6
```
**Complexity:** Time: O(1) per partial application, O(n) total for an n-argument curried call chain. Space: O(n) for the chain of closures held until fully applied.

---

### 150. Deep clone an object (handles nested objects + arrays)

**Understanding:** A shallow copy duplicates only the top-level fields, leaving nested objects/arrays shared by reference with the original — a deep clone recursively duplicates every nested structure so the clone is fully independent.

**Java (no built-in deep clone — via serialization or manual recursion; shown here using Jackson for simplicity):**
```java
public static <T> T deepClone(T obj, Class<T> clazz) throws Exception {
    ObjectMapper mapper = new ObjectMapper();
    String json = mapper.writeValueAsString(obj);
    return mapper.readValue(json, clazz);
}
```
**TypeScript:**
```typescript
function deepClone<T>(obj: T): T {
  return structuredClone(obj); // native deep clone, handles nested objects/arrays/dates/maps
}
```
**Python:**
```python
import copy

def deep_clone(obj):
    return copy.deepcopy(obj)
```
**Complexity:** Time: O(n) where n = total number of fields/elements across the whole object graph. Space: O(n) for the fully independent copy.

---

### 151. Demonstrate Delegates with a sample use case

**Understanding:** A Delegate (C#) is a type-safe reference to a method that can be passed around and invoked indirectly — conceptually a strongly-typed function pointer. The direct equivalents are Java's functional interfaces (`Function<T,R>`, method references), TypeScript's function types, and Python's first-class functions.

**Java (closest equivalent — functional interface holding a method reference):**
```java
Function<Integer, Integer> square = x -> x * x;
System.out.println(square.apply(5)); // 25 — "square" acts like a delegate to this logic
```
**TypeScript (function type is the native delegate-equivalent):**
```typescript
type MathOperation = (x: number) => number;
const square: MathOperation = x => x * x;
console.log(square(5)); // 25
```
**Python (functions are first-class objects by default — no special syntax needed):**
```python
def square(x: int) -> int:
    return x * x

operation = square  # "operation" now holds a reference to the function, like a delegate
print(operation(5))  # 25
```
**Complexity:** Time: O(1) to invoke the referenced function (plus whatever the function itself does). Space: O(1).

---

### 152. Demonstrate Events using a publisher-subscriber example

**Understanding:** The Observer/pub-sub pattern: a publisher (event source) maintains a list of subscriber callbacks and invokes all of them whenever an event fires, decoupling the publisher from knowing exactly who's listening.

**Java:**
```java
class EventPublisher {
    private final List<Consumer<String>> subscribers = new ArrayList<>();
    public void subscribe(Consumer<String> subscriber) { subscribers.add(subscriber); }
    public void publish(String event) { subscribers.forEach(s -> s.accept(event)); }
}
// Usage: publisher.subscribe(msg -> System.out.println("Got: " + msg));
```
**TypeScript:**
```typescript
class EventPublisher {
  private subscribers: ((event: string) => void)[] = [];
  subscribe(callback: (event: string) => void): void { this.subscribers.push(callback); }
  publish(event: string): void { this.subscribers.forEach(cb => cb(event)); }
}
```
**Python:**
```python
class EventPublisher:
    def __init__(self):
        self._subscribers = []

    def subscribe(self, callback) -> None:
        self._subscribers.append(callback)

    def publish(self, event) -> None:
        for callback in self._subscribers:
            callback(event)
```
**Complexity:** Time: O(s) per publish, where s = number of subscribers. Space: O(s).

---

### 153. Demonstrate multiprocessing with the multiprocessing module

**Understanding:** Python-specific framing — `multiprocessing` runs work in separate OS processes (each with its own Python interpreter and memory space), sidestepping the GIL to achieve true CPU-bound parallelism, unlike `threading` (#155), which is better suited to I/O-bound concurrency.

**Python (primary — the module is Python-specific):**
```python
from multiprocessing import Pool

def square(n: int) -> int:
    return n * n

if __name__ == "__main__":
    with Pool(processes=4) as pool:
        results = pool.map(square, [1, 2, 3, 4, 5])
    print(results)  # [1, 4, 9, 16, 25], computed across 4 OS processes
```
**Java (closest equivalent — true parallelism across CPU cores via a fixed thread pool, since Java threads aren't GIL-limited):**
```java
ExecutorService executor = Executors.newFixedThreadPool(4);
List<Future<Integer>> futures = Stream.of(1, 2, 3, 4, 5)
    .map(n -> executor.submit(() -> n * n))
    .collect(Collectors.toList());
```
**TypeScript (closest equivalent — Node.js worker_threads or child_process for true parallelism, since JS is single-threaded by default):**
```typescript
import { Worker } from "worker_threads";
// Each Worker runs in its own thread/V8 isolate, analogous to a Python process
const worker = new Worker("./square-worker.js", { workerData: 5 });
```
**Complexity:** Time: O(n/p) with p processes for perfectly parallelizable work (plus process-spawning overhead). Space: O(p) for the process pool, plus each process's own memory copy.

---

### 154. Demonstrate multithreading using Thread / Task

**Understanding:** C#-style framing (`Thread`/`Task`) of running work concurrently. Java has native `Thread`/`ExecutorService`; the closest JS/TS analog is `worker_threads` (JS's main execution is single-threaded); Python's is the `threading` module (#155).

**Java (primary — Thread is a direct, named equivalent):**
```java
Thread thread = new Thread(() -> System.out.println("Running in a separate thread"));
thread.start();
thread.join(); // wait for completion

// Task-like equivalent using ExecutorService:
ExecutorService executor = Executors.newSingleThreadExecutor();
Future<Integer> future = executor.submit(() -> 42);
```
**TypeScript (Node.js worker_threads, the closest analog to a background Thread/Task):**
```typescript
import { Worker } from "worker_threads";
const worker = new Worker("./task-worker.js");
worker.on("message", (result) => console.log("Task result:", result));
```
**Python (threading module):**
```python
import threading

def task():
    print("Running in a separate thread")

thread = threading.Thread(target=task)
thread.start()
thread.join()
```
**Complexity:** Time: O(1) overhead to spawn a thread (actual work time depends on the task). Space: O(1) per thread (stack + bookkeeping).

---

### 155. Demonstrate multithreading with the threading module

**Understanding:** Same concept as #154, but specifically naming Python's `threading` module — see the Python example above. Important caveat worth mentioning in an interview: due to Python's GIL, `threading` helps with I/O-bound concurrency (waiting on network/disk) but does **not** achieve true CPU-bound parallelism — for that, use `multiprocessing` (#153).

**Complexity:** Time: O(1) overhead to spawn; effective speedup for I/O-bound work only, not CPU-bound. Space: O(1) per thread. *(See #154 for the full Python `threading` code.)*

---

### 156. Design a Dynamic Object Repository (locators loaded at runtime)

**Understanding:** Instead of hard-coding element locators in test code (Page Object Model), load them from an external source (JSON/properties file/database) at runtime — this lets locators be updated without recompiling/redeploying the test suite, and supports environment-specific locator variants.

**Java:**
```java
class ObjectRepository {
    private final Properties locators = new Properties();

    public ObjectRepository(String propertiesFile) throws IOException {
        try (InputStream in = new FileInputStream(propertiesFile)) {
            locators.load(in);
        }
    }
    public By getLocator(String key) {
        return By.cssSelector(locators.getProperty(key));
    }
}
// locators.properties: loginButton=#login-btn
// Usage: driver.findElement(repo.getLocator("loginButton"));
```
**TypeScript:**
```typescript
import fs from "fs";

class ObjectRepository {
  private locators: Record<string, string>;
  constructor(jsonFile: string) {
    this.locators = JSON.parse(fs.readFileSync(jsonFile, "utf-8"));
  }
  getLocator(key: string): string {
    return this.locators[key];
  }
}
// Usage: await page.click(repo.getLocator("loginButton"));
```
**Python:**
```python
import json

class ObjectRepository:
    def __init__(self, json_file: str):
        with open(json_file) as f:
            self._locators = json.load(f)

    def get_locator(self, key: str) -> str:
        return self._locators[key]

# Usage: driver.find_element("css selector", repo.get_locator("loginButton"))
```
**Complexity:** Time: O(1) lookup after an O(k) one-time load (k = number of locators). Space: O(k).

---

### 157. Design a Feature Toggle Utility for gating tests on / off

**Understanding:** A feature flag/toggle utility lets tests (or application code) be conditionally enabled/disabled without code changes — commonly backed by a config file, environment variable, or remote flag service, checked at runtime before executing gated logic.

**Java:**
```java
class FeatureToggle {
    private final Map<String, Boolean> flags;
    public FeatureToggle(Map<String, Boolean> flags) { this.flags = flags; }
    public boolean isEnabled(String feature) {
        return flags.getOrDefault(feature, false);
    }
}
// Usage in a test:
if (featureToggle.isEnabled("newCheckoutFlow")) {
    // run the new-flow test
}
```
**TypeScript:**
```typescript
class FeatureToggle {
  constructor(private flags: Record<string, boolean>) {}
  isEnabled(feature: string): boolean {
    return this.flags[feature] ?? false;
  }
}
```
**Python:**
```python
class FeatureToggle:
    def __init__(self, flags: dict):
        self._flags = flags

    def is_enabled(self, feature: str) -> bool:
        return self._flags.get(feature, False)

# Usage with pytest:
# @pytest.mark.skipif(not toggle.is_enabled("newCheckoutFlow"), reason="feature disabled")
```
**Complexity:** Time: O(1) per check. Space: O(f) where f = number of flags.

---

### 158. Design a Generic API Client (GET / POST / PUT / DELETE)

**Understanding:** A reusable HTTP client wrapper that centralizes base URL, headers, and error handling, exposing simple verb-named methods instead of repeating boilerplate request-building code in every test.

**Java (using Java's built-in HttpClient):**
```java
class ApiClient {
    private final HttpClient client = HttpClient.newHttpClient();
    private final String baseUrl;
    ApiClient(String baseUrl) { this.baseUrl = baseUrl; }

    public HttpResponse<String> get(String path) throws Exception {
        HttpRequest request = HttpRequest.newBuilder(URI.create(baseUrl + path)).GET().build();
        return client.send(request, HttpResponse.BodyHandlers.ofString());
    }
    public HttpResponse<String> post(String path, String body) throws Exception {
        HttpRequest request = HttpRequest.newBuilder(URI.create(baseUrl + path))
            .POST(HttpRequest.BodyPublishers.ofString(body)).build();
        return client.send(request, HttpResponse.BodyHandlers.ofString());
    }
}
```
**TypeScript:**
```typescript
class ApiClient {
  constructor(private baseUrl: string) {}
  async get(path: string) { return fetch(`${this.baseUrl}${path}`); }
  async post(path: string, body: unknown) {
    return fetch(`${this.baseUrl}${path}`, { method: "POST", body: JSON.stringify(body) });
  }
  async put(path: string, body: unknown) {
    return fetch(`${this.baseUrl}${path}`, { method: "PUT", body: JSON.stringify(body) });
  }
  async delete(path: string) {
    return fetch(`${this.baseUrl}${path}`, { method: "DELETE" });
  }
}
```
**Python (using requests):**
```python
import requests

class ApiClient:
    def __init__(self, base_url: str):
        self.base_url = base_url

    def get(self, path: str):
        return requests.get(f"{self.base_url}{path}")

    def post(self, path: str, body: dict):
        return requests.post(f"{self.base_url}{path}", json=body)

    def put(self, path: str, body: dict):
        return requests.put(f"{self.base_url}{path}", json=body)

    def delete(self, path: str):
        return requests.delete(f"{self.base_url}{path}")
```
**Complexity:** Time: O(1) client-side overhead per call (dominated by network latency, not computation). Space: O(1).

---

### 159. Design a Library Management System (books, members, borrow / return)

**Understanding:** Model the core entities (Book, Member) and the borrowing workflow (check availability → assign to member → mark returned), enforcing the invariant that a book can't be borrowed twice simultaneously.

**Java:**
```java
class Book {
    String isbn, title;
    boolean available = true;
    Book(String isbn, String title) { this.isbn = isbn; this.title = title; }
}
class Library {
    private final Map<String, Book> books = new HashMap<>();
    private final Map<String, String> borrowedBy = new HashMap<>(); // isbn -> memberId

    public void addBook(Book book) { books.put(book.isbn, book); }
    public boolean borrow(String isbn, String memberId) {
        Book book = books.get(isbn);
        if (book == null || !book.available) return false;
        book.available = false;
        borrowedBy.put(isbn, memberId);
        return true;
    }
    public void returnBook(String isbn) {
        Book book = books.get(isbn);
        if (book != null) { book.available = true; borrowedBy.remove(isbn); }
    }
}
```
**TypeScript:**
```typescript
interface Book { isbn: string; title: string; available: boolean; }

class Library {
  private books = new Map<string, Book>();
  private borrowedBy = new Map<string, string>();

  addBook(book: Book): void { this.books.set(book.isbn, book); }
  borrow(isbn: string, memberId: string): boolean {
    const book = this.books.get(isbn);
    if (!book || !book.available) return false;
    book.available = false;
    this.borrowedBy.set(isbn, memberId);
    return true;
  }
  returnBook(isbn: string): void {
    const book = this.books.get(isbn);
    if (book) { book.available = true; this.borrowedBy.delete(isbn); }
  }
}
```
**Python:**
```python
class Book:
    def __init__(self, isbn: str, title: str):
        self.isbn = isbn
        self.title = title
        self.available = True

class Library:
    def __init__(self):
        self._books: dict[str, Book] = {}
        self._borrowed_by: dict[str, str] = {}

    def add_book(self, book: Book) -> None:
        self._books[book.isbn] = book

    def borrow(self, isbn: str, member_id: str) -> bool:
        book = self._books.get(isbn)
        if not book or not book.available:
            return False
        book.available = False
        self._borrowed_by[isbn] = member_id
        return True

    def return_book(self, isbn: str) -> None:
        book = self._books.get(isbn)
        if book:
            book.available = True
            self._borrowed_by.pop(isbn, None)
```
**Complexity:** Time: O(1) per operation (hash-map lookups). Space: O(b) where b = number of books.

---

### 160. Design a Log Aggregation Utility (capture + correlate test logs)

**Understanding:** Collect log entries from multiple sources (test framework, application under test, browser console) and correlate them by a shared identifier (e.g., a test-run/trace ID) so a failure's full context can be reconstructed in one place — directly supports the observability practices described in the AI-testing guide's Section 15.

**Java:**
```java
class LogAggregator {
    private final Map<String, List<String>> logsByTraceId = new ConcurrentHashMap<>();

    public void log(String traceId, String message) {
        logsByTraceId.computeIfAbsent(traceId, k -> new CopyOnWriteArrayList<>()).add(message);
    }
    public List<String> getCorrelatedLogs(String traceId) {
        return logsByTraceId.getOrDefault(traceId, Collections.emptyList());
    }
}
```
**TypeScript:**
```typescript
class LogAggregator {
  private logsByTraceId = new Map<string, string[]>();

  log(traceId: string, message: string): void {
    if (!this.logsByTraceId.has(traceId)) this.logsByTraceId.set(traceId, []);
    this.logsByTraceId.get(traceId)!.push(message);
  }
  getCorrelatedLogs(traceId: string): string[] {
    return this.logsByTraceId.get(traceId) ?? [];
  }
}
```
**Python:**
```python
from collections import defaultdict

class LogAggregator:
    def __init__(self):
        self._logs_by_trace_id = defaultdict(list)

    def log(self, trace_id: str, message: str) -> None:
        self._logs_by_trace_id[trace_id].append(message)

    def get_correlated_logs(self, trace_id: str) -> list[str]:
        return self._logs_by_trace_id.get(trace_id, [])
```
**Complexity:** Time: O(1) to log, O(k) to retrieve (k = log entries for that trace). Space: O(n) total logs stored.

---

### 161. Design a Parking Lot system (spots, vehicles, allocate / release)

**Understanding:** Model a pool of parking spots as available/occupied, allocate the next free spot to an arriving vehicle, and release it back to the pool when the vehicle leaves — a bounded-resource allocation problem.

**Java:**
```java
class ParkingLot {
    private final Deque<Integer> availableSpots = new ArrayDeque<>();
    private final Map<String, Integer> occupiedBy = new HashMap<>(); // vehicleId -> spot

    public ParkingLot(int totalSpots) {
        for (int i = 1; i <= totalSpots; i++) availableSpots.push(i);
    }
    public Integer allocate(String vehicleId) {
        if (availableSpots.isEmpty()) return null;
        int spot = availableSpots.pop();
        occupiedBy.put(vehicleId, spot);
        return spot;
    }
    public void release(String vehicleId) {
        Integer spot = occupiedBy.remove(vehicleId);
        if (spot != null) availableSpots.push(spot);
    }
}
```
**TypeScript:**
```typescript
class ParkingLot {
  private availableSpots: number[];
  private occupiedBy = new Map<string, number>();

  constructor(totalSpots: number) {
    this.availableSpots = Array.from({ length: totalSpots }, (_, i) => i + 1);
  }
  allocate(vehicleId: string): number | null {
    const spot = this.availableSpots.pop();
    if (spot === undefined) return null;
    this.occupiedBy.set(vehicleId, spot);
    return spot;
  }
  release(vehicleId: string): void {
    const spot = this.occupiedBy.get(vehicleId);
    if (spot !== undefined) {
      this.availableSpots.push(spot);
      this.occupiedBy.delete(vehicleId);
    }
  }
}
```
**Python:**
```python
class ParkingLot:
    def __init__(self, total_spots: int):
        self._available = list(range(1, total_spots + 1))
        self._occupied_by: dict[str, int] = {}

    def allocate(self, vehicle_id: str) -> int | None:
        if not self._available:
            return None
        spot = self._available.pop()
        self._occupied_by[vehicle_id] = spot
        return spot

    def release(self, vehicle_id: str) -> None:
        spot = self._occupied_by.pop(vehicle_id, None)
        if spot is not None:
            self._available.append(spot)
```
**Complexity:** Time: O(1) for allocate/release. Space: O(n) where n = total spots.

---

### 162. Design a Performance Test Data Generator for 100k virtual users

**Understanding:** Generate large volumes of realistic, varied test data (usernames, payloads) efficiently — the key design concern at this scale is generating data in a streaming/lazy fashion rather than materializing all 100k records in memory at once.

**Java (streaming generation):**
```java
public static Stream<String> generateVirtualUsers(int count) {
    return IntStream.range(0, count)
        .mapToObj(i -> "user" + i + "@loadtest.com");
}
// Usage: generateVirtualUsers(100_000).forEach(email -> sendRequest(email));
```
**TypeScript (using a generator function for lazy evaluation):**
```typescript
function* generateVirtualUsers(count: number): Generator<string> {
  for (let i = 0; i < count; i++) {
    yield `user${i}@loadtest.com`;
  }
}
// Usage: for (const email of generateVirtualUsers(100_000)) { sendRequest(email); }
```
**Python (generator — memory-efficient for 100k+ items):**
```python
def generate_virtual_users(count: int):
    for i in range(count):
        yield f"user{i}@loadtest.com"

# Usage: for email in generate_virtual_users(100_000): send_request(email)
```
**Complexity:** Time: O(n) to generate n users. Space: O(1) with lazy generators/streams (vs. O(n) if fully materialized into a list upfront).

---

### 163. Design a Retry Mechanism with classification of retryable failures

**Understanding:** Not all failures should be retried (per Section 12.13 of the Agentic-AI guide) — classify exceptions/status codes as retryable (timeouts, 5xx, connection resets) or non-retryable (4xx validation errors), and only retry the former, typically with exponential backoff (full backoff implementation in #187).

**Java:**
```java
public static <T> T retryable(Supplier<T> action, int maxAttempts) {
    RuntimeException lastError = null;
    for (int attempt = 1; attempt <= maxAttempts; attempt++) {
        try {
            return action.get();
        } catch (RetryableException e) {
            lastError = e;
        } catch (NonRetryableException e) {
            throw e; // fail fast, don't retry
        }
    }
    throw lastError;
}
```
**TypeScript:**
```typescript
async function retryable<T>(action: () => Promise<T>, maxAttempts: number): Promise<T> {
  let lastError: Error | undefined;
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await action();
    } catch (e) {
      if (e instanceof NonRetryableError) throw e;
      lastError = e as Error;
    }
  }
  throw lastError;
}
```
**Python:**
```python
def retryable(action, max_attempts: int):
    last_error = None
    for attempt in range(1, max_attempts + 1):
        try:
            return action()
        except NonRetryableError:
            raise
        except RetryableError as e:
            last_error = e
    raise last_error
```
**Complexity:** Time: O(k) where k = number of attempts made (bounded by `maxAttempts`). Space: O(1).

---

### 164. Design a Test Automation Framework (UI + API + DB) from scratch

**Understanding:** A layered architecture where each layer (UI driver, API client, DB client) is independently usable, with a shared reporting/config layer on top — the same architecture pattern discussed in depth in the AI-testing guide's Section 16.2-16.3, applied here without the AI-agent-specific layers.

**Java (skeleton showing the layering):**
```java
class TestFramework {
    final WebDriver uiDriver;
    final ApiClient apiClient;      // from #158
    final DatabaseClient dbClient;
    final ConfigManager config;     // from #61
    final Logger logger;            // from #62

    TestFramework() {
        config = new ConfigManager();
        uiDriver = new ChromeDriver();
        apiClient = new ApiClient(config.get("baseUrl"));
        dbClient = new DatabaseClient(config.get("dbUrl"));
        logger = new Logger();
    }
}
```
**TypeScript:**
```typescript
class TestFramework {
  uiDriver: import("playwright").Page;
  apiClient: ApiClient;
  dbClient: DatabaseClient;
  config: ConfigManager;

  constructor(page: import("playwright").Page) {
    this.uiDriver = page;
    this.config = new ConfigManager();
    this.apiClient = new ApiClient(this.config.get("baseUrl"));
    this.dbClient = new DatabaseClient(this.config.get("dbUrl"));
  }
}
```
**Python:**
```python
class TestFramework:
    def __init__(self):
        self.config = ConfigManager()
        self.ui_driver = webdriver.Chrome()
        self.api_client = ApiClient(self.config.get("base_url"))
        self.db_client = DatabaseClient(self.config.get("db_url"))
```
**Complexity:** N/A — architectural composition; each layer's operations retain their own individual complexity (UI actions are latency-bound, API calls are network-bound, DB queries per the earlier SQL complexity discussions).

---

### 165. Design a Test Data Factory for Employee objects

**Understanding:** The Factory pattern (full generic implementation in #194) applied specifically to generating Employee test fixtures with sensible defaults, overridable per test — avoids every test manually constructing full Employee objects field-by-field.

**Java (using the Builder-like factory-method style):**
```java
class EmployeeFactory {
    public static Employee create() {
        return create(Map.of());
    }
    public static Employee create(Map<String, Object> overrides) {
        String id = (String) overrides.getOrDefault("id", UUID.randomUUID().toString());
        String name = (String) overrides.getOrDefault("name", "Test Employee");
        double salary = (double) overrides.getOrDefault("salary", 50000.0);
        return new Employee(id, name, salary);
    }
}
```
**TypeScript:**
```typescript
function createTestEmployee(overrides: Partial<Employee> = {}): Employee {
  return {
    id: crypto.randomUUID(),
    name: "Test Employee",
    salary: 50000,
    ...overrides,
  };
}
```
**Python:**
```python
import uuid
from dataclasses import dataclass, field

def create_test_employee(**overrides) -> Employee:
    defaults = {"id": str(uuid.uuid4()), "name": "Test Employee", "salary": 50000.0}
    defaults.update(overrides)
    return Employee(**defaults)
```
**Complexity:** Time: O(1) per generated object. Space: O(1) per object.

---

### 166. Design a Test Data Generator (faker-style)

**Understanding:** Generate randomized-but-realistic fake data (names, emails, addresses) for populating test fixtures at scale, typically leveraging a dedicated faker library rather than hand-rolled randomness.

**Java (using the DataFaker library):**
```java
import net.datafaker.Faker;

Faker faker = new Faker();
String name = faker.name().fullName();
String email = faker.internet().emailAddress();
```
**TypeScript (using @faker-js/faker):**
```typescript
import { faker } from "@faker-js/faker";

const name = faker.person.fullName();
const email = faker.internet.email();
```
**Python (using the Faker library):**
```python
from faker import Faker

fake = Faker()
name = fake.name()
email = fake.email()
```
**Complexity:** Time: O(1) per generated field. Space: O(1) per record (O(n) for n generated records).

---

### 167. Design a Thread-safe Resource Manager (drivers, ports, fixtures)

**Understanding:** When tests run in parallel, shared resources (WebDriver instances, network ports, test fixtures) must be allocated without two threads grabbing the same one — guard the allocation pool with a lock/concurrent-safe collection (specialized to WebDriver instances specifically in #169).

**Java:**
```java
class ResourceManager<T> {
    private final BlockingQueue<T> pool;
    public ResourceManager(List<T> resources) { pool = new LinkedBlockingQueue<>(resources); }
    public T acquire() throws InterruptedException { return pool.take(); } // blocks if none free
    public void release(T resource) { pool.offer(resource); }
}
```
**TypeScript (Node.js — a simple mutex-guarded pool, since JS has no built-in blocking queue):**
```typescript
class ResourceManager<T> {
  private pool: T[];
  private waiting: ((resource: T) => void)[] = [];

  constructor(resources: T[]) { this.pool = [...resources]; }

  async acquire(): Promise<T> {
    if (this.pool.length > 0) return this.pool.pop()!;
    return new Promise(resolve => this.waiting.push(resolve));
  }
  release(resource: T): void {
    const next = this.waiting.shift();
    next ? next(resource) : this.pool.push(resource);
  }
}
```
**Python:**
```python
import queue

class ResourceManager:
    def __init__(self, resources: list):
        self._pool = queue.Queue()
        for r in resources:
            self._pool.put(r)

    def acquire(self):
        return self._pool.get()  # blocks if none available

    def release(self, resource) -> None:
        self._pool.put(resource)
```
**Complexity:** Time: O(1) for acquire/release (amortized; may block waiting for availability). Space: O(n) where n = pool size.

---

### 168. Design a generic Reporting Framework with HTML + JSON outputs

**Understanding:** Decouple test-result *collection* from *rendering* — collect results into a neutral in-memory model, then support multiple output renderers (HTML for humans, JSON for CI/dashboards) from that same model, so adding a third format later doesn't require touching collection logic.

**Java:**
```java
record TestResult(String name, boolean passed, long durationMs) {}

class ReportGenerator {
    private final List<TestResult> results = new ArrayList<>();
    public void addResult(TestResult result) { results.add(result); }

    public String toJson() throws Exception {
        return new ObjectMapper().writeValueAsString(results);
    }
    public String toHtml() {
        StringBuilder html = new StringBuilder("<table>");
        for (TestResult r : results) {
            html.append("<tr><td>").append(r.name()).append("</td><td>")
                .append(r.passed() ? "PASS" : "FAIL").append("</td></tr>");
        }
        return html.append("</table>").toString();
    }
}
```
**TypeScript:**
```typescript
interface TestResult { name: string; passed: boolean; durationMs: number; }

class ReportGenerator {
  private results: TestResult[] = [];
  addResult(result: TestResult): void { this.results.push(result); }

  toJson(): string { return JSON.stringify(this.results); }
  toHtml(): string {
    const rows = this.results.map(r => `<tr><td>${r.name}</td><td>${r.passed ? "PASS" : "FAIL"}</td></tr>`);
    return `<table>${rows.join("")}</table>`;
  }
}
```
**Python:**
```python
import json
from dataclasses import dataclass, asdict

@dataclass
class TestResult:
    name: str
    passed: bool
    duration_ms: int

class ReportGenerator:
    def __init__(self):
        self._results: list[TestResult] = []

    def add_result(self, result: TestResult) -> None:
        self._results.append(result)

    def to_json(self) -> str:
        return json.dumps([asdict(r) for r in self._results])

    def to_html(self) -> str:
        rows = "".join(f"<tr><td>{r.name}</td><td>{'PASS' if r.passed else 'FAIL'}</td></tr>" for r in self._results)
        return f"<table>{rows}</table>"
```
**Complexity:** Time: O(1) to add a result, O(n) to render any format. Space: O(n).

---

### 169. Design a thread-safe Driver Manager (WebDriver per thread)

**Understanding:** For parallel UI test execution, each thread needs its *own* WebDriver instance (WebDriver is not thread-safe to share) — `ThreadLocal` (Java) is the idiomatic mechanism for this; the TS/Python equivalents use worker-scoped or async-context-scoped storage since their concurrency models differ.

**Java (ThreadLocal is the canonical solution here):**
```java
class DriverManager {
    private static final ThreadLocal<WebDriver> driverThreadLocal = new ThreadLocal<>();

    public static WebDriver getDriver() {
        if (driverThreadLocal.get() == null) {
            driverThreadLocal.set(new ChromeDriver());
        }
        return driverThreadLocal.get();
    }
    public static void quitDriver() {
        WebDriver driver = driverThreadLocal.get();
        if (driver != null) { driver.quit(); driverThreadLocal.remove(); }
    }
}
```
**TypeScript (Playwright's test runner already provides an isolated `page` per parallel worker natively, so a manual ThreadLocal-equivalent is rarely needed — shown here for the general pattern using a Map keyed by worker id):**
```typescript
class DriverManager {
  private static drivers = new Map<number, import("playwright").Page>();
  static getDriver(workerId: number, page: import("playwright").Page) {
    if (!this.drivers.has(workerId)) this.drivers.set(workerId, page);
    return this.drivers.get(workerId)!;
  }
}
```
**Python (thread-local storage via `threading.local()`):**
```python
import threading

_local = threading.local()

def get_driver():
    if not hasattr(_local, "driver"):
        _local.driver = webdriver.Chrome()
    return _local.driver

def quit_driver() -> None:
    if hasattr(_local, "driver"):
        _local.driver.quit()
        del _local.driver
```
**Complexity:** Time: O(1) per get/quit. Space: O(t) where t = number of parallel threads/workers, each holding one driver instance.

---

### 170. Design an API Contract Validator (OpenAPI schema check)

**Understanding:** Verify that an actual API response conforms to its documented OpenAPI/JSON-Schema contract (correct fields, types, required properties) — this is the automated-testing implementation of the "Contract Testing" category referenced throughout the QA guide, catching breaking API changes before consumers do.

**Java (using a JSON Schema validator library):**
```java
JsonSchemaFactory factory = JsonSchemaFactory.getInstance(SpecVersion.VersionFlag.V7);
JsonSchema schema = factory.getSchema(new File("order-schema.json").toURI());
JsonNode responseJson = new ObjectMapper().readTree(apiResponseBody);
Set<ValidationMessage> errors = schema.validate(responseJson);
assertTrue(errors.isEmpty(), "Schema violations: " + errors);
```
**TypeScript (using ajv):**
```typescript
import Ajv from "ajv";
import schema from "./order-schema.json";

const ajv = new Ajv();
const validate = ajv.compile(schema);
const valid = validate(apiResponseBody);
if (!valid) console.error(validate.errors);
```
**Python (using jsonschema):**
```python
import jsonschema
import json

with open("order-schema.json") as f:
    schema = json.load(f)

def validate_contract(response_body: dict) -> list[str]:
    validator = jsonschema.Draft7Validator(schema)
    return [e.message for e in validator.iter_errors(response_body)]
```
**Complexity:** Time: O(n) where n = size of the response/schema being validated. Space: O(n).

---

### 171. Design an Environment Manager that swaps URLs / credentials / data

**Understanding:** Extends the Config Manager (#61) with explicit environment-switching — a single call changes the *active* environment (dev/staging/prod), and all subsequent config reads transparently resolve to that environment's values, so tests don't hard-code environment-specific values anywhere.

**Java:**
```java
class EnvironmentManager {
    private static String activeEnv = "dev";
    private static final Map<String, Map<String, String>> envConfigs = Map.of(
        "dev", Map.of("baseUrl", "https://dev.example.com", "dbUrl", "jdbc:dev"),
        "staging", Map.of("baseUrl", "https://staging.example.com", "dbUrl", "jdbc:staging")
    );
    public static void setEnvironment(String env) { activeEnv = env; }
    public static String get(String key) { return envConfigs.get(activeEnv).get(key); }
}
```
**TypeScript:**
```typescript
class EnvironmentManager {
  private static activeEnv = "dev";
  private static configs: Record<string, Record<string, string>> = {
    dev: { baseUrl: "https://dev.example.com" },
    staging: { baseUrl: "https://staging.example.com" },
  };
  static setEnvironment(env: string): void { this.activeEnv = env; }
  static get(key: string): string { return this.configs[this.activeEnv][key]; }
}
```
**Python:**
```python
class EnvironmentManager:
    _active_env = "dev"
    _configs = {
        "dev": {"base_url": "https://dev.example.com"},
        "staging": {"base_url": "https://staging.example.com"},
    }

    @classmethod
    def set_environment(cls, env: str) -> None:
        cls._active_env = env

    @classmethod
    def get(cls, key: str) -> str:
        return cls._configs[cls._active_env][key]
```
**Complexity:** Time: O(1) per read/switch. Space: O(e·k) where e = environments, k = keys per environment.

---

### 172. Design an immutable Person class

**Understanding:** Same principle as #148's `ImmutablePoint`, applied to a `Person` entity — all fields final/readonly/frozen, no setters, "mutations" return a new instance.

**Java:**
```java
final class Person {
    private final String name;
    private final int age;
    public Person(String name, int age) { this.name = name; this.age = age; }
    public String getName() { return name; }
    public int getAge() { return age; }
    public Person withAge(int newAge) { return new Person(this.name, newAge); }
}
```
**TypeScript:**
```typescript
class Person {
  readonly name: string;
  readonly age: number;
  constructor(name: string, age: number) { this.name = name; this.age = age; }
  withAge(newAge: number): Person { return new Person(this.name, newAge); }
}
```
**Python:**
```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Person:
    name: str
    age: int

    def with_age(self, new_age: int) -> "Person":
        return replace(self, age=new_age)
```
**Complexity:** Time: O(1) to construct/read. Space: O(1) per instance.

---

### 173. Detect a cycle in a linked list

**Understanding:** Floyd's cycle-detection algorithm ("tortoise and hare") — the same slow/fast pointer technique as #86, but here checking whether the fast pointer ever catches up to the slow one, which is only possible if a cycle exists (an acyclic list lets fast simply run off the end).

**Java:**
```java
public static boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```
**TypeScript:**
```typescript
function hasCycle(head: ListNode | null): boolean {
  let slow = head, fast = head;
  while (fast?.next) {
    slow = slow!.next;
    fast = fast.next.next;
    if (slow === fast) return true;
  }
  return false;
}
```
**Python:**
```python
def has_cycle(head: ListNode | None) -> bool:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True
    return False
```
**Complexity:** Time: O(n). Space: O(1).

---

### 174. Filter objects using multiple conditions

**Understanding:** Combine several predicates with logical AND/OR — typically implemented as a chain of `&&`/`and` conditions, or by composing individual predicate functions for reusability.

**Java:**
```java
public static List<Employee> filterMultiple(List<Employee> employees, double minSalary, String department) {
    return employees.stream()
        .filter(e -> e.salary() > minSalary && e.department().equals(department))
        .collect(Collectors.toList());
}
```
**TypeScript:**
```typescript
function filterMultiple(employees: Employee[], minSalary: number, department: string): Employee[] {
  return employees.filter(e => e.salary > minSalary && e.department === department);
}
```
**Python:**
```python
def filter_multiple(employees: list[Employee], min_salary: float, department: str) -> list[Employee]:
    return [e for e in employees if e.salary > min_salary and e.department == department]
```
**Complexity:** Time: O(n). Space: O(k) matching records.

---

### 175. Find all permutations of a string

**Understanding:** Recursively fix one character at each position and permute the rest — classic backtracking: for each character, swap it into the current position, recurse on the remainder, then swap back (backtrack) before trying the next character.

**Java:**
```java
public static List<String> permutations(String s) {
    List<String> result = new ArrayList<>();
    permuteHelper(s.toCharArray(), 0, result);
    return result;
}
private static void permuteHelper(char[] chars, int start, List<String> result) {
    if (start == chars.length - 1) {
        result.add(new String(chars));
        return;
    }
    for (int i = start; i < chars.length; i++) {
        swap(chars, start, i);
        permuteHelper(chars, start + 1, result);
        swap(chars, start, i); // backtrack
    }
}
private static void swap(char[] arr, int i, int j) {
    char temp = arr[i]; arr[i] = arr[j]; arr[j] = temp;
}
```
**TypeScript:**
```typescript
function permutations(s: string): string[] {
  const result: string[] = [];
  const chars = s.split("");

  function permute(start: number): void {
    if (start === chars.length - 1) {
      result.push(chars.join(""));
      return;
    }
    for (let i = start; i < chars.length; i++) {
      [chars[start], chars[i]] = [chars[i], chars[start]];
      permute(start + 1);
      [chars[start], chars[i]] = [chars[i], chars[start]]; // backtrack
    }
  }
  permute(0);
  return result;
}
```
**Python:**
```python
from itertools import permutations as _permutations

def permutations(s: str) -> list[str]:
    return ["".join(p) for p in _permutations(s)]
```
**Complexity:** Time: O(n! · n) — n! permutations, each taking O(n) to build/copy. Space: O(n! · n) to store all results.

---

### 176. Find the longest substring without repeating characters

**Understanding:** The sliding-window technique: expand a window to the right; whenever a repeated character is seen inside the current window, shrink the window from the left until the duplicate is removed — this gives O(n) instead of checking every O(n²) substring individually.

**Java:**
```java
public static int longestUniqueSubstring(String s) {
    Set<Character> window = new HashSet<>();
    int left = 0, maxLen = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        while (window.contains(c)) {
            window.remove(s.charAt(left));
            left++;
        }
        window.add(c);
        maxLen = Math.max(maxLen, right - left + 1);
    }
    return maxLen;
}
```
**TypeScript:**
```typescript
function longestUniqueSubstring(s: string): number {
  const window = new Set<string>();
  let left = 0, maxLen = 0;
  for (let right = 0; right < s.length; right++) {
    while (window.has(s[right])) {
      window.delete(s[left]);
      left++;
    }
    window.add(s[right]);
    maxLen = Math.max(maxLen, right - left + 1);
  }
  return maxLen;
}
```
**Python:**
```python
def longest_unique_substring(s: str) -> int:
    window = set()
    left = max_len = 0
    for right, c in enumerate(s):
        while c in window:
            window.remove(s[left])
            left += 1
        window.add(c)
        max_len = max(max_len, right - left + 1)
    return max_len
```
**Complexity:** Time: O(n). Space: O(min(n, alphabet size)) for the window set.

---

### 177. Find the second-highest salary using LINQ

**Understanding:** C#/LINQ framing of a common "second highest value" query. The Java Streams equivalent (#178) and Python/TS idioms below apply the same "distinct, sort descending, skip 1, take 1" logic.

**Java (Streams — see #178 for full explanation):**
```java
Optional<Double> secondHighest = employees.stream()
    .map(Employee::salary).distinct()
    .sorted(Comparator.reverseOrder())
    .skip(1).findFirst();
```
**TypeScript:**
```typescript
function secondHighestSalary(employees: Employee[]): number | undefined {
  const distinctSorted = [...new Set(employees.map(e => e.salary))].sort((a, b) => b - a);
  return distinctSorted[1];
}
```
**Python:**
```python
def second_highest_salary(employees: list[Employee]) -> float | None:
    distinct_sorted = sorted({e.salary for e in employees}, reverse=True)
    return distinct_sorted[1] if len(distinct_sorted) > 1 else None
```
**Complexity:** Time: O(n log n) (dominated by the sort). Space: O(n).

---

### 178. Find the second-highest salary using Streams

**Understanding:** The Java-Streams-specific framing of #177 — identical logic, explicitly naming the Streams API. `distinct()` removes duplicate salary values (so two employees tied for highest don't crowd out the true second-highest *value*), `sorted(reverseOrder())` orders descending, `skip(1)` discards the highest, and `findFirst()` takes what remains at the top.

**Complexity:** Time: O(n log n). Space: O(n). *(See #177 for the full Java code and the TypeScript/Python equivalents.)*

---

### 179. Find the top K most frequent elements in an array

**Understanding:** Count frequencies, then select the K elements with the highest counts — using a min-heap of size K keeps this at O(n log k) instead of fully sorting all distinct elements (O(n log n)), which matters when k is small relative to the number of distinct elements.

**Java:**
```java
public static List<Integer> topKFrequent(int[] arr, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : arr) freq.merge(n, 1, Integer::sum);

    PriorityQueue<Integer> minHeap = new PriorityQueue<>(Comparator.comparingInt(freq::get));
    for (int key : freq.keySet()) {
        minHeap.offer(key);
        if (minHeap.size() > k) minHeap.poll();
    }
    return new ArrayList<>(minHeap);
}
```
**TypeScript (simpler O(n log n) approach — sort distinct elements by frequency):**
```typescript
function topKFrequent(arr: number[], k: number): number[] {
  const freq = new Map<number, number>();
  arr.forEach(n => freq.set(n, (freq.get(n) ?? 0) + 1));
  return [...freq.entries()].sort((a, b) => b[1] - a[1]).slice(0, k).map(([n]) => n);
}
```
**Python (using Counter.most_common, which is heap-based internally):**
```python
from collections import Counter

def top_k_frequent(arr: list[int], k: int) -> list[int]:
    return [item for item, _ in Counter(arr).most_common(k)]
```
**Complexity:** Time: O(n log k) with the heap approach (O(n log n) with the simpler full-sort approach). Space: O(n) for the frequency map.

---

### 180. Group employees by department using Streams

**Understanding:** The Java-Streams-specific framing of #96's grouping pattern — `Collectors.groupingBy` is the Streams API's dedicated grouping collector.

**Complexity:** Time: O(n). Space: O(n). *(See #96 for the full Java `groupingBy` code and the TypeScript/Python equivalents — identical logic.)*

---

### 181. How would you share test data between step definition classes in Cucumber without using global variables?

**Understanding:** Cucumber instantiates a fresh instance of each step-definition class per scenario, but multiple step classes within the *same* scenario need to share state (e.g., a login step sets a user ID that a later assertion step needs) — the standard solution is a shared "World"/context object injected into each step class via dependency injection, rather than static/global fields (which leak state across scenarios and break parallel execution).

**Java (Cucumber-JVM with PicoContainer/Spring DI — a shared "TestContext" object):**
```java
class TestContext {
    private final Map<String, Object> data = new HashMap<>();
    public void put(String key, Object value) { data.put(key, value); }
    public Object get(String key) { return data.get(key); }
}

class LoginSteps {
    private final TestContext context;
    LoginSteps(TestContext context) { this.context = context; } // injected by Cucumber's DI
    @When("the user logs in") public void login() { context.put("userId", "u123"); }
}

class OrderSteps {
    private final TestContext context;
    OrderSteps(TestContext context) { this.context = context; } // same instance, same scenario
    @Then("an order is created for that user")
    public void verifyOrder() { assertNotNull(context.get("userId")); }
}
```
**TypeScript (cucumber-js — the built-in `World` object serves this exact purpose natively):**
```typescript
import { setWorldConstructor, World } from "@cucumber/cucumber";

class CustomWorld extends World {
  data: Record<string, unknown> = {};
}
setWorldConstructor(CustomWorld);

// In any step definition, `this` is the shared World instance for that scenario:
// Given(..., function (this: CustomWorld) { this.data.userId = "u123"; });
```
**Python (behave — the built-in `context` object serves this exact purpose natively):**
```python
@when("the user logs in")
def step_login(context):
    context.user_id = "u123"  # attached directly to behave's shared context

@then("an order is created for that user")
def step_verify_order(context):
    assert context.user_id is not None
```
**Complexity:** N/A — a test-framework state-sharing pattern, not an algorithm.

---

### 182. Implement Merge Sort

**Understanding:** A divide-and-conquer sort: recursively split the array in half until each half has one element, then merge sorted halves back together (using the same merge routine as #109) — this guarantees O(n log n) even in the worst case, unlike bubble sort's O(n²) (#132) or quicksort's O(n²) worst case.

**Java:**
```java
public static int[] mergeSort(int[] arr) {
    if (arr.length <= 1) return arr;
    int mid = arr.length / 2;
    int[] left = mergeSort(Arrays.copyOfRange(arr, 0, mid));
    int[] right = mergeSort(Arrays.copyOfRange(arr, mid, arr.length));
    return mergeSorted(left, right); // merge routine from #109
}
```
**TypeScript:**
```typescript
function mergeSort(arr: number[]): number[] {
  if (arr.length <= 1) return arr;
  const mid = Math.floor(arr.length / 2);
  const left = mergeSort(arr.slice(0, mid));
  const right = mergeSort(arr.slice(mid));
  return mergeSorted(left, right); // merge routine from #109
}
```
**Python:**
```python
def merge_sort(arr: list[int]) -> list[int]:
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    return merge_sorted(left, right)  # merge routine from #109
```
**Complexity:** Time: O(n log n) in all cases (best, average, worst). Space: O(n) for the temporary arrays created during merging.

---

### 183. Implement Producer-Consumer using Threads

**Understanding:** One or more producer threads add items to a shared, bounded buffer; one or more consumer threads remove and process them — a blocking queue naturally handles the synchronization (producers block when the buffer is full, consumers block when it's empty), avoiding manual lock/condition-variable bookkeeping.

**Java:**
```java
BlockingQueue<Integer> queue = new ArrayBlockingQueue<>(10);

Runnable producer = () -> {
    for (int i = 0; i < 100; i++) {
        try { queue.put(i); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
};
Runnable consumer = () -> {
    while (true) {
        try { Integer item = queue.take(); process(item); }
        catch (InterruptedException e) { break; }
    }
};
new Thread(producer).start();
new Thread(consumer).start();
```
**TypeScript (Node.js has no native blocking queue — worker_threads with a message channel is the closest equivalent):**
```typescript
import { Worker, parentPort } from "worker_threads";
// Producer posts messages; consumer worker listens via parentPort.on("message", ...)
// True OS-level blocking queues aren't native to JS's event-loop concurrency model —
// an async queue (e.g., a Promise-based buffer) is the idiomatic substitute here.
```
**Python (queue.Queue is thread-safe and blocking by default):**
```python
import threading
import queue

q = queue.Queue(maxsize=10)

def producer():
    for i in range(100):
        q.put(i)  # blocks if the queue is full

def consumer():
    while True:
        item = q.get()  # blocks if the queue is empty
        process(item)

threading.Thread(target=producer).start()
threading.Thread(target=consumer, daemon=True).start()
```
**Complexity:** Time: O(1) per put/take operation. Space: O(b) where b = buffer capacity.

---

### 184. Implement a Circuit Breaker (closed → open → half-open)

**Understanding:** A resilience pattern that stops calling a failing downstream service after repeated failures ("open" state, fail fast without even attempting the call), then periodically allows a single trial call through ("half-open") to check if the service has recovered before fully resuming ("closed").

**Java:**
```java
class CircuitBreaker {
    private enum State { CLOSED, OPEN, HALF_OPEN }
    private State state = State.CLOSED;
    private int failureCount = 0;
    private final int threshold = 3;
    private long openedAt;
    private final long resetTimeoutMs = 5000;

    public <T> T call(Supplier<T> action) throws Exception {
        if (state == State.OPEN) {
            if (System.currentTimeMillis() - openedAt > resetTimeoutMs) {
                state = State.HALF_OPEN;
            } else {
                throw new RuntimeException("Circuit is OPEN — failing fast");
            }
        }
        try {
            T result = action.get();
            reset();
            return result;
        } catch (Exception e) {
            recordFailure();
            throw e;
        }
    }
    private void recordFailure() {
        failureCount++;
        if (failureCount >= threshold) { state = State.OPEN; openedAt = System.currentTimeMillis(); }
    }
    private void reset() { failureCount = 0; state = State.CLOSED; }
}
```
**TypeScript:**
```typescript
type State = "CLOSED" | "OPEN" | "HALF_OPEN";

class CircuitBreaker {
  private state: State = "CLOSED";
  private failureCount = 0;
  private readonly threshold = 3;
  private openedAt = 0;
  private readonly resetTimeoutMs = 5000;

  async call<T>(action: () => Promise<T>): Promise<T> {
    if (this.state === "OPEN") {
      if (Date.now() - this.openedAt > this.resetTimeoutMs) this.state = "HALF_OPEN";
      else throw new Error("Circuit is OPEN — failing fast");
    }
    try {
      const result = await action();
      this.failureCount = 0; this.state = "CLOSED";
      return result;
    } catch (e) {
      this.failureCount++;
      if (this.failureCount >= this.threshold) { this.state = "OPEN"; this.openedAt = Date.now(); }
      throw e;
    }
  }
}
```
**Python:**
```python
import time

class CircuitBreaker:
    def __init__(self, threshold: int = 3, reset_timeout: float = 5.0):
        self.state = "CLOSED"
        self.failure_count = 0
        self.threshold = threshold
        self.reset_timeout = reset_timeout
        self.opened_at = 0.0

    def call(self, action):
        if self.state == "OPEN":
            if time.time() - self.opened_at > self.reset_timeout:
                self.state = "HALF_OPEN"
            else:
                raise RuntimeError("Circuit is OPEN — failing fast")
        try:
            result = action()
            self.failure_count = 0
            self.state = "CLOSED"
            return result
        except Exception:
            self.failure_count += 1
            if self.failure_count >= self.threshold:
                self.state = "OPEN"
                self.opened_at = time.time()
            raise
```
**Complexity:** Time: O(1) per call (state-check overhead only; actual latency depends on the wrapped action). Space: O(1).

---

### 185. Implement a Generic Repository<T>

**Understanding:** A data-access abstraction that provides standard CRUD operations for *any* entity type via generics, so you don't hand-write near-identical `UserRepository`, `OrderRepository`, etc. classes for each entity.

**Java:**
```java
class Repository<T, ID> {
    private final Map<ID, T> store = new HashMap<>();
    public void save(ID id, T entity) { store.put(id, entity); }
    public Optional<T> findById(ID id) { return Optional.ofNullable(store.get(id)); }
    public List<T> findAll() { return new ArrayList<>(store.values()); }
    public void deleteById(ID id) { store.remove(id); }
}
// Usage: Repository<Employee, String> employeeRepo = new Repository<>();
```
**TypeScript:**
```typescript
class Repository<T, ID extends string | number> {
  private store = new Map<ID, T>();
  save(id: ID, entity: T): void { this.store.set(id, entity); }
  findById(id: ID): T | undefined { return this.store.get(id); }
  findAll(): T[] { return [...this.store.values()]; }
  deleteById(id: ID): void { this.store.delete(id); }
}
```
**Python (using typing.Generic and TypeVar):**
```python
from typing import Generic, TypeVar

T = TypeVar("T")
ID = TypeVar("ID")

class Repository(Generic[T, ID]):
    def __init__(self):
        self._store: dict[ID, T] = {}

    def save(self, id: ID, entity: T) -> None:
        self._store[id] = entity

    def find_by_id(self, id: ID) -> T | None:
        return self._store.get(id)

    def find_all(self) -> list[T]:
        return list(self._store.values())

    def delete_by_id(self, id: ID) -> None:
        self._store.pop(id, None)
```
**Complexity:** Time: O(1) for save/findById/deleteById, O(n) for findAll. Space: O(n).

---

### 186. Implement a Rate Limiter (token bucket OR sliding window)

**Understanding:** Restrict how many operations are allowed within a time period. The token bucket algorithm: a bucket holds up to N tokens, refilling at a fixed rate; each request consumes one token, and requests are rejected once the bucket is empty — directly relevant to the token/rate-limit testing covered in the AI-testing guide's Section 8.9.

**Java:**
```java
class TokenBucketRateLimiter {
    private final int capacity;
    private double tokens;
    private final double refillRatePerSecond;
    private long lastRefillTime;

    public TokenBucketRateLimiter(int capacity, double refillRatePerSecond) {
        this.capacity = capacity;
        this.tokens = capacity;
        this.refillRatePerSecond = refillRatePerSecond;
        this.lastRefillTime = System.nanoTime();
    }
    public synchronized boolean allowRequest() {
        refill();
        if (tokens >= 1) { tokens--; return true; }
        return false;
    }
    private void refill() {
        long now = System.nanoTime();
        double elapsedSeconds = (now - lastRefillTime) / 1_000_000_000.0;
        tokens = Math.min(capacity, tokens + elapsedSeconds * refillRatePerSecond);
        lastRefillTime = now;
    }
}
```
**TypeScript:**
```typescript
class TokenBucketRateLimiter {
  private tokens: number;
  private lastRefillTime = Date.now();

  constructor(private capacity: number, private refillRatePerSecond: number) {
    this.tokens = capacity;
  }
  allowRequest(): boolean {
    this.refill();
    if (this.tokens >= 1) { this.tokens--; return true; }
    return false;
  }
  private refill(): void {
    const now = Date.now();
    const elapsedSeconds = (now - this.lastRefillTime) / 1000;
    this.tokens = Math.min(this.capacity, this.tokens + elapsedSeconds * this.refillRatePerSecond);
    this.lastRefillTime = now;
  }
}
```
**Python:**
```python
import time

class TokenBucketRateLimiter:
    def __init__(self, capacity: int, refill_rate_per_second: float):
        self.capacity = capacity
        self.tokens = float(capacity)
        self.refill_rate = refill_rate_per_second
        self.last_refill_time = time.monotonic()

    def allow_request(self) -> bool:
        self._refill()
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False

    def _refill(self) -> None:
        now = time.monotonic()
        elapsed = now - self.last_refill_time
        self.tokens = min(self.capacity, self.tokens + elapsed * self.refill_rate)
        self.last_refill_time = now
```
**Complexity:** Time: O(1) per request check. Space: O(1) per limiter instance (O(u) for u users if rate-limiting per-user with one bucket each).

---

### 187. Implement a Retry mechanism with exponential backoff

**Understanding:** Extends the retryable-failure classification from #163 with a specific backoff strategy: wait longer between each successive retry (typically doubling), which reduces load on a struggling downstream service instead of hammering it at a constant interval.

**Java:**
```java
public static <T> T retryWithBackoff(Supplier<T> action, int maxAttempts) throws InterruptedException {
    long delayMs = 100;
    for (int attempt = 1; attempt <= maxAttempts; attempt++) {
        try {
            return action.get();
        } catch (RuntimeException e) {
            if (attempt == maxAttempts) throw e;
            Thread.sleep(delayMs);
            delayMs *= 2; // exponential backoff
        }
    }
    throw new IllegalStateException("Unreachable");
}
```
**TypeScript:**
```typescript
async function retryWithBackoff<T>(action: () => Promise<T>, maxAttempts: number): Promise<T> {
  let delayMs = 100;
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await action();
    } catch (e) {
      if (attempt === maxAttempts) throw e;
      await new Promise(resolve => setTimeout(resolve, delayMs));
      delayMs *= 2;
    }
  }
  throw new Error("Unreachable");
}
```
**Python:**
```python
import time

def retry_with_backoff(action, max_attempts: int):
    delay = 0.1
    for attempt in range(1, max_attempts + 1):
        try:
            return action()
        except Exception:
            if attempt == max_attempts:
                raise
            time.sleep(delay)
            delay *= 2
```
**Complexity:** Time: O(k) attempts, with total wait time growing as O(2^k) (geometric series) — this is precisely why a max-attempts cap is essential. Space: O(1).

---

### 188. Implement a context manager using a class

**Understanding:** Python-specific framing — a context manager (used with `with`) guarantees setup/teardown code runs even if an exception occurs inside the block, by implementing `__enter__`/`__exit__`. The closest equivalents are Java's try-with-resources (`AutoCloseable`) and TypeScript's `using` declarations (or a manual try/finally).

**Python (primary — the question is Python-specific):**
```python
class DatabaseConnection:
    def __enter__(self):
        self.conn = connect_to_db()
        return self.conn

    def __exit__(self, exc_type, exc_value, traceback):
        self.conn.close()
        return False  # propagate any exception, don't suppress it

# Usage:
with DatabaseConnection() as conn:
    conn.execute("SELECT 1")
# conn.close() is guaranteed to run here, even if the query raised an exception
```
**Java (closest equivalent — try-with-resources with AutoCloseable):**
```java
class DatabaseConnection implements AutoCloseable {
    private final Connection conn = connectToDb();
    public Connection get() { return conn; }
    @Override public void close() { conn.close(); }
}
// Usage:
try (DatabaseConnection db = new DatabaseConnection()) {
    db.get().execute("SELECT 1");
} // close() is called automatically, even on exception
```
**TypeScript (closest equivalent — `using` declarations, ES2023+/TS 5.2+):**
```typescript
class DatabaseConnection implements Disposable {
  private conn = connectToDb();
  [Symbol.dispose](): void { this.conn.close(); }
}
// Usage:
{
  using db = new DatabaseConnection();
  db.conn.execute("SELECT 1");
} // [Symbol.dispose]() is called automatically at block exit
```
**Complexity:** Time: O(1) overhead for enter/exit (actual work time depends on the wrapped operations). Space: O(1).

---

### 189. Implement a custom decorator that logs function calls

**Understanding:** A decorator wraps a function to add cross-cutting behavior (logging, timing, caching) without modifying the function's own code — Python has first-class `@decorator` syntax; Java/TypeScript achieve the same effect via method interception (AOP/proxies) or manual higher-order-function wrapping.

**Python (primary — `@decorator` syntax is Python-specific):**
```python
import functools

def log_calls(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__} with args={args}, kwargs={kwargs}")
        result = func(*args, **kwargs)
        print(f"{func.__name__} returned {result}")
        return result
    return wrapper

@log_calls
def add(a, b):
    return a + b
```
**TypeScript (closest equivalent — a higher-order function wrapper, since TS decorators target classes/methods, not plain functions):**
```typescript
function logCalls<T extends (...args: any[]) => any>(fn: T): T {
  return ((...args: any[]) => {
    console.log(`Calling ${fn.name} with args=${JSON.stringify(args)}`);
    const result = fn(...args);
    console.log(`${fn.name} returned ${result}`);
    return result;
  }) as T;
}
const add = logCalls((a: number, b: number) => a + b);
```
**Java (closest equivalent — a wrapping functional interface, since Java has no decorator syntax for plain methods):**
```java
public static <A, B, R> BiFunction<A, B, R> logCalls(BiFunction<A, B, R> fn, String name) {
    return (a, b) -> {
        System.out.printf("Calling %s with args=(%s, %s)%n", name, a, b);
        R result = fn.apply(a, b);
        System.out.printf("%s returned %s%n", name, result);
        return result;
    };
}
// Usage: BiFunction<Integer, Integer, Integer> add = logCalls(Integer::sum, "add");
```
**Complexity:** Time: O(1) added overhead per call (plus whatever the wrapped function itself costs). Space: O(1).

---

### 190. Implement a generator that yields Fibonacci numbers

**Understanding:** A generator produces values lazily, one at a time, on demand — ideal for a theoretically infinite sequence like Fibonacci, since it never needs to materialize the whole sequence in memory (contrast with #24's list-returning version, which requires knowing N upfront).

**Python (primary — `yield` is the idiomatic generator syntax):**
```python
def fibonacci_generator():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

# Usage: take the first 10 values
fib = fibonacci_generator()
first_10 = [next(fib) for _ in range(10)]
```
**TypeScript (native generator function syntax):**
```typescript
function* fibonacciGenerator(): Generator<number> {
  let [a, b] = [0, 1];
  while (true) {
    yield a;
    [a, b] = [b, a + b];
  }
}
// Usage:
const fib = fibonacciGenerator();
const first10 = Array.from({ length: 10 }, () => fib.next().value);
```
**Java (no native generator syntax — simulate with an Iterator):**
```java
class FibonacciIterator implements Iterator<Long> {
    private long a = 0, b = 1;
    public boolean hasNext() { return true; } // infinite sequence
    public Long next() {
        long result = a;
        long next = a + b;
        a = b; b = next;
        return result;
    }
}
```
**Complexity:** Time: O(1) per value produced (O(n) to produce n values). Space: O(1) — only the last two values are retained, regardless of how many have been generated so far.

---

### 191. Implement a thread-safe Singleton (double-checked locking)

**Understanding:** Extends the plain Singleton (#107) to guarantee correctness under concurrent access — double-checked locking avoids acquiring an expensive lock on *every* access by first checking (unsynchronized) whether the instance already exists, only synchronizing on the rare first-creation path.

**Java (primary — double-checked locking is a Java-specific idiom due to the JVM memory model; `volatile` is required for correctness):**
```java
class Singleton {
    private static volatile Singleton instance;
    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {                 // first check (no lock, fast path)
            synchronized (Singleton.class) {
                if (instance == null) {          // second check (inside the lock)
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```
**TypeScript (Node.js's single-threaded event loop means true race conditions on this pattern don't occur the same way — module-level initialization is already effectively thread-safe/singleton by default):**
```typescript
class Singleton {
  private static instance: Singleton;
  private constructor() {}
  static getInstance(): Singleton {
    if (!Singleton.instance) Singleton.instance = new Singleton();
    return Singleton.instance;
  }
}
```
**Python (the GIL makes simple attribute checks effectively atomic, but an explicit lock is still the correct, portable approach):**
```python
import threading

class Singleton:
    _instance = None
    _lock = threading.Lock()

    def __new__(cls):
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:
                    cls._instance = super().__new__(cls)
        return cls._instance
```
**Complexity:** Time: O(1) amortized (lock only contested during the very first creation). Space: O(1) — exactly one instance.

---

### 192. Implement an LRU Cache with capacity K

**Understanding:** A Least-Recently-Used cache evicts the least-recently-accessed item once it exceeds capacity K. A doubly-linked list + hash map combination gives O(1) for both `get` and `put` — Java's `LinkedHashMap` (with access-order mode) provides this built-in; other languages need it composed manually or via an ordered-dict-like structure.

**Java (LinkedHashMap with access-order mode does this natively):**
```java
class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    public LRUCache(int capacity) {
        super(capacity, 0.75f, true); // true = access-order
        this.capacity = capacity;
    }
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```
**TypeScript (Map preserves insertion order; re-inserting on access simulates LRU order):**
```typescript
class LRUCache<K, V> {
  private cache = new Map<K, V>();
  constructor(private capacity: number) {}

  get(key: K): V | undefined {
    if (!this.cache.has(key)) return undefined;
    const value = this.cache.get(key)!;
    this.cache.delete(key);
    this.cache.set(key, value); // move to "most recently used" end
    return value;
  }
  put(key: K, value: V): void {
    if (this.cache.has(key)) this.cache.delete(key);
    else if (this.cache.size >= this.capacity) {
      this.cache.delete(this.cache.keys().next().value); // evict least-recently-used
    }
    this.cache.set(key, value);
  }
}
```
**Python (OrderedDict.move_to_end() provides this directly):**
```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = OrderedDict()

    def get(self, key):
        if key not in self.cache:
            return None
        self.cache.move_to_end(key)
        return self.cache[key]

    def put(self, key, value) -> None:
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)  # evict least-recently-used (front)
```
**Complexity:** Time: O(1) for both get and put. Space: O(k) where k = capacity.

---

### 193. Implement debounce()

**Understanding:** Debouncing delays invoking a function until a specified quiet period has passed since the *last* call — every new call resets the timer, so the function only fires once activity has stopped (classic use case: firing a search API call only after the user stops typing).

**TypeScript (primary — debounce is a JS/frontend-idiom question):**
```typescript
function debounce<T extends (...args: any[]) => void>(fn: T, delayMs: number): T {
  let timer: ReturnType<typeof setTimeout>;
  return ((...args: any[]) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delayMs);
  }) as T;
}
// Usage: const debouncedSearch = debounce(searchApi, 300);
```
**Java (closest equivalent — a scheduled executor cancelling/rescheduling a pending task):**
```java
class Debouncer {
    private final ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
    private ScheduledFuture<?> pending;

    public void debounce(Runnable task, long delayMs) {
        if (pending != null) pending.cancel(false);
        pending = scheduler.schedule(task, delayMs, TimeUnit.MILLISECONDS);
    }
}
```
**Python (using threading.Timer):**
```python
import threading

class Debouncer:
    def __init__(self):
        self._timer: threading.Timer | None = None

    def debounce(self, func, delay_seconds: float, *args) -> None:
        if self._timer:
            self._timer.cancel()
        self._timer = threading.Timer(delay_seconds, func, args)
        self._timer.start()
```
**Complexity:** Time: O(1) per call to schedule/reschedule. Space: O(1) — only one pending invocation is ever tracked at a time.

---

### 194. Implement the Builder design pattern

**Understanding:** Constructs a complex object step by step via chained method calls, avoiding constructors with many (often optional) parameters — each `with...`/setter call returns the builder itself, and a final `build()` produces the finished object.

**Java:**
```java
class Employee {
    private final String name;
    private final String department;
    private final double salary;

    private Employee(Builder b) { name = b.name; department = b.department; salary = b.salary; }

    static class Builder {
        private String name, department;
        private double salary;
        Builder withName(String name) { this.name = name; return this; }
        Builder withDepartment(String department) { this.department = department; return this; }
        Builder withSalary(double salary) { this.salary = salary; return this; }
        Employee build() { return new Employee(this); }
    }
}
// Usage: new Employee.Builder().withName("Alice").withSalary(60000).build();
```
**TypeScript:**
```typescript
class EmployeeBuilder {
  private employee: Partial<Employee> = {};
  withName(name: string): this { this.employee.name = name; return this; }
  withDepartment(dept: string): this { this.employee.department = dept; return this; }
  withSalary(salary: number): this { this.employee.salary = salary; return this; }
  build(): Employee { return this.employee as Employee; }
}
```
**Python (fluent builder returning self):**
```python
class EmployeeBuilder:
    def __init__(self):
        self._data = {}

    def with_name(self, name: str) -> "EmployeeBuilder":
        self._data["name"] = name
        return self

    def with_salary(self, salary: float) -> "EmployeeBuilder":
        self._data["salary"] = salary
        return self

    def build(self) -> Employee:
        return Employee(**self._data)
```
**Complexity:** Time: O(1) per builder method call, O(1) to build. Space: O(1).

---

### 195. Implement the Decorator design pattern

**Understanding:** Wrap an object to add new behavior at runtime without modifying its class or affecting other instances — the wrapper implements the same interface as the wrapped object and delegates to it, adding logic before/after the delegated call.

**Java:**
```java
interface Coffee { double cost(); }

class SimpleCoffee implements Coffee {
    public double cost() { return 2.0; }
}
class MilkDecorator implements Coffee {
    private final Coffee wrapped;
    MilkDecorator(Coffee coffee) { this.wrapped = coffee; }
    public double cost() { return wrapped.cost() + 0.5; }
}
// Usage: Coffee order = new MilkDecorator(new SimpleCoffee()); order.cost(); // 2.5
```
**TypeScript:**
```typescript
interface Coffee { cost(): number; }

class SimpleCoffee implements Coffee {
  cost(): number { return 2.0; }
}
class MilkDecorator implements Coffee {
  constructor(private wrapped: Coffee) {}
  cost(): number { return this.wrapped.cost() + 0.5; }
}
```
**Python:**
```python
class SimpleCoffee:
    def cost(self) -> float:
        return 2.0

class MilkDecorator:
    def __init__(self, wrapped):
        self._wrapped = wrapped

    def cost(self) -> float:
        return self._wrapped.cost() + 0.5

# Usage: order = MilkDecorator(SimpleCoffee()); order.cost()  # 2.5
```
**Complexity:** Time: O(d) per call where d = number of stacked decorators. Space: O(d).

---

### 196. Implement the Factory design pattern

**Understanding:** Centralizes object creation behind a single method, so calling code depends on an interface/abstract type rather than concrete classes — new types can be added later without changing every call site that creates objects.

**Java:**
```java
interface Shape { double area(); }
class Circle implements Shape { double r; Circle(double r) { this.r = r; } public double area() { return Math.PI * r * r; } }
class Square implements Shape { double s; Square(double s) { this.s = s; } public double area() { return s * s; } }

class ShapeFactory {
    public static Shape create(String type, double size) {
        return switch (type) {
            case "circle" -> new Circle(size);
            case "square" -> new Square(size);
            default -> throw new IllegalArgumentException("Unknown shape: " + type);
        };
    }
}
```
**TypeScript:**
```typescript
interface Shape { area(): number; }
class Circle implements Shape { constructor(private r: number) {} area() { return Math.PI * this.r ** 2; } }
class Square implements Shape { constructor(private s: number) {} area() { return this.s ** 2; } }

class ShapeFactory {
  static create(type: string, size: number): Shape {
    switch (type) {
      case "circle": return new Circle(size);
      case "square": return new Square(size);
      default: throw new Error(`Unknown shape: ${type}`);
    }
  }
}
```
**Python:**
```python
class Circle:
    def __init__(self, r: float): self.r = r
    def area(self) -> float: return 3.14159 * self.r ** 2

class Square:
    def __init__(self, s: float): self.s = s
    def area(self) -> float: return self.s ** 2

def shape_factory(shape_type: str, size: float):
    factories = {"circle": Circle, "square": Square}
    if shape_type not in factories:
        raise ValueError(f"Unknown shape: {shape_type}")
    return factories[shape_type](size)
```
**Complexity:** Time: O(1) to create an instance. Space: O(1).

---

### 197. Implement the Observer design pattern

**Understanding:** The general form of #152's pub-sub example — a Subject maintains a list of Observers and notifies all of them when its state changes, without the Subject needing to know anything about the Observers' concrete types (only that they implement the Observer interface).

**Java:**
```java
interface Observer { void update(String event); }

class Subject {
    private final List<Observer> observers = new ArrayList<>();
    public void addObserver(Observer o) { observers.add(o); }
    public void notifyAll(String event) { observers.forEach(o -> o.update(event)); }
}
```
**TypeScript:**
```typescript
interface Observer { update(event: string): void; }

class Subject {
  private observers: Observer[] = [];
  addObserver(o: Observer): void { this.observers.push(o); }
  notifyAll(event: string): void { this.observers.forEach(o => o.update(event)); }
}
```
**Python:**
```python
class Subject:
    def __init__(self):
        self._observers = []

    def add_observer(self, observer) -> None:
        self._observers.append(observer)

    def notify_all(self, event) -> None:
        for observer in self._observers:
            observer.update(event)
```
**Complexity:** Time: O(o) per notification, where o = number of observers. Space: O(o).

---

### 198. Implement the Strategy design pattern

**Understanding:** Encapsulate interchangeable algorithms behind a common interface, and let the calling context swap which concrete strategy it uses at runtime — avoids a large if/else or switch block choosing behavior inline.

**Java:**
```java
interface DiscountStrategy { double apply(double price); }

class NoDiscount implements DiscountStrategy { public double apply(double price) { return price; } }
class PercentageDiscount implements DiscountStrategy {
    private final double percent;
    PercentageDiscount(double percent) { this.percent = percent; }
    public double apply(double price) { return price - (price * percent / 100); }
}

class Checkout {
    private DiscountStrategy strategy;
    Checkout(DiscountStrategy strategy) { this.strategy = strategy; }
    double total(double price) { return strategy.apply(price); }
}
```
**TypeScript:**
```typescript
interface DiscountStrategy { apply(price: number): number; }

class NoDiscount implements DiscountStrategy { apply(price: number) { return price; } }
class PercentageDiscount implements DiscountStrategy {
  constructor(private percent: number) {}
  apply(price: number) { return price - (price * this.percent) / 100; }
}

class Checkout {
  constructor(private strategy: DiscountStrategy) {}
  total(price: number): number { return this.strategy.apply(price); }
}
```
**Python:**
```python
class NoDiscount:
    def apply(self, price: float) -> float:
        return price

class PercentageDiscount:
    def __init__(self, percent: float):
        self.percent = percent
    def apply(self, price: float) -> float:
        return price - (price * self.percent / 100)

class Checkout:
    def __init__(self, strategy):
        self.strategy = strategy
    def total(self, price: float) -> float:
        return self.strategy.apply(price)
```
**Complexity:** Time: O(1) to swap strategies; per-call cost depends on the chosen strategy's own complexity. Space: O(1).

---

### 199. Implement throttle()

**Understanding:** Throttling ensures a function fires at most once per fixed time interval, no matter how many times it's invoked — unlike debounce (#193), which *delays* until calls stop, throttle guarantees regular, capped-frequency execution *during* continuous activity (classic use case: limiting how often a scroll-position handler runs).

**TypeScript (primary — throttle is a JS/frontend-idiom question):**
```typescript
function throttle<T extends (...args: any[]) => void>(fn: T, intervalMs: number): T {
  let lastCall = 0;
  return ((...args: any[]) => {
    const now = Date.now();
    if (now - lastCall >= intervalMs) {
      lastCall = now;
      fn(...args);
    }
  }) as T;
}
```
**Java (closest equivalent — tracking the last-invoked timestamp):**
```java
class Throttler {
    private long lastCallTime = 0;
    private final long intervalMs;
    Throttler(long intervalMs) { this.intervalMs = intervalMs; }

    public void throttle(Runnable action) {
        long now = System.currentTimeMillis();
        if (now - lastCallTime >= intervalMs) {
            lastCallTime = now;
            action.run();
        }
    }
}
```
**Python:**
```python
import time

class Throttler:
    def __init__(self, interval_seconds: float):
        self.interval = interval_seconds
        self.last_call_time = 0.0

    def throttle(self, action) -> None:
        now = time.monotonic()
        if now - self.last_call_time >= self.interval:
            self.last_call_time = now
            action()
```
**Complexity:** Time: O(1) per call attempt. Space: O(1).

---

### 200. Merge two sorted singly linked lists

**Understanding:** The linked-list analog of #109's array merge — walk both lists with two pointers, always splicing the smaller current node into the result, reusing existing nodes rather than allocating new ones.

**Java:**
```java
public static ListNode mergeTwoLists(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0);
    ListNode tail = dummy;
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) { tail.next = l1; l1 = l1.next; }
        else { tail.next = l2; l2 = l2.next; }
        tail = tail.next;
    }
    tail.next = (l1 != null) ? l1 : l2;
    return dummy.next;
}
```
**TypeScript:**
```typescript
function mergeTwoLists(l1: ListNode | null, l2: ListNode | null): ListNode | null {
  const dummy = new ListNode(0);
  let tail = dummy;
  while (l1 && l2) {
    if (l1.val <= l2.val) { tail.next = l1; l1 = l1.next; }
    else { tail.next = l2; l2 = l2.next; }
    tail = tail.next;
  }
  tail.next = l1 ?? l2;
  return dummy.next;
}
```
**Python:**
```python
def merge_two_lists(l1: ListNode | None, l2: ListNode | None) -> ListNode | None:
    dummy = ListNode(0)
    tail = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            tail.next, l1 = l1, l1.next
        else:
            tail.next, l2 = l2, l2.next
        tail = tail.next
    tail.next = l1 or l2
    return dummy.next
```
**Complexity:** Time: O(n + m). Space: O(1) extra — reuses existing nodes rather than allocating new ones.

---

### 201. Override equals() and hashCode() on an Employee class

**Understanding:** The concrete Employee-specific application of #111's general equals()/hashCode() contract — see #111 for the full code and explanation of *why* both must be overridden together.

**Complexity:** Time: O(f) where f = number of fields. Space: O(1). *(See #111 for the complete Java, TypeScript, and Python implementations, using Employee's `id` and `name` fields.)*

---

### 202. Polyfill for Array.prototype.filter

**Understanding:** A polyfill reimplements a built-in method from scratch (here, for environments/exercises where the native version can't be used) — `filter` iterates the array, applying a predicate to each element, and collects those for which the predicate returns true. This is a JS/TS-specific exercise; the Java/Python equivalents show the same "manual filter" logic without relying on their own built-ins (`.stream().filter()` / list comprehension), since the point of a polyfill exercise is implementing the iteration yourself.

**TypeScript (primary — polyfilling Array.prototype methods is JS/TS-specific):**
```typescript
Array.prototype.myFilter = function <T>(predicate: (item: T, index: number) => boolean): T[] {
  const result: T[] = [];
  for (let i = 0; i < this.length; i++) {
    if (predicate(this[i], i)) result.push(this[i]);
  }
  return result;
};
// Usage: [1, 2, 3, 4].myFilter(n => n % 2 === 0); // [2, 4]
```
**Java (manual iteration, not using Stream.filter, to mirror the "implement it yourself" spirit):**
```java
public static <T> List<T> manualFilter(List<T> list, Predicate<T> predicate) {
    List<T> result = new ArrayList<>();
    for (T item : list) {
        if (predicate.test(item)) result.add(item);
    }
    return result;
}
```
**Python (manual loop, not using a list comprehension, for the same reason):**
```python
def manual_filter(items: list, predicate) -> list:
    result = []
    for item in items:
        if predicate(item):
            result.append(item)
    return result
```
**Complexity:** Time: O(n). Space: O(k) where k = number of elements passing the predicate.

---

### 203. Polyfill for Array.prototype.map

**Understanding:** Same polyfill spirit as #202, for `map`: transform each element via a callback and collect the transformed results, preserving order and length (unlike `filter`, `map`'s output is always the same length as the input).

**TypeScript (primary):**
```typescript
Array.prototype.myMap = function <T, R>(callback: (item: T, index: number) => R): R[] {
  const result: R[] = [];
  for (let i = 0; i < this.length; i++) {
    result.push(callback(this[i], i));
  }
  return result;
};
// Usage: [1, 2, 3].myMap(n => n * 2); // [2, 4, 6]
```
**Java (manual iteration, not using Stream.map):**
```java
public static <T, R> List<R> manualMap(List<T> list, Function<T, R> mapper) {
    List<R> result = new ArrayList<>();
    for (T item : list) {
        result.add(mapper.apply(item));
    }
    return result;
}
```
**Python (manual loop, not using a list comprehension):**
```python
def manual_map(items: list, mapper) -> list:
    result = []
    for item in items:
        result.append(mapper(item))
    return result
```
**Complexity:** Time: O(n). Space: O(n) — the output is always the same length as the input.

---

### 204. Polyfill for Promise.all

**Understanding:** `Promise.all` takes an array of promises and resolves with an array of all their results, in the same order, once *every* promise has settled — but rejects immediately if *any* single promise rejects. A polyfill must track how many have resolved and preserve result ordering even though promises can resolve out of order.

**TypeScript (primary — Promise.all is a JS/TS-specific API):**
```typescript
function myPromiseAll<T>(promises: Promise<T>[]): Promise<T[]> {
  return new Promise((resolve, reject) => {
    const results: T[] = new Array(promises.length);
    let completed = 0;
    if (promises.length === 0) { resolve([]); return; }
    promises.forEach((p, index) => {
      p.then(value => {
        results[index] = value; // preserve original order regardless of completion order
        completed++;
        if (completed === promises.length) resolve(results);
      }).catch(reject); // reject immediately on any failure
    });
  });
}
```
**Java (closest equivalent — CompletableFuture.allOf, which has the same "wait for all, order preserved by holding the original futures" semantics):**
```java
public static <T> CompletableFuture<List<T>> allOf(List<CompletableFuture<T>> futures) {
    return CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]))
        .thenApply(v -> futures.stream().map(CompletableFuture::join).collect(Collectors.toList()));
}
```
**Python (closest equivalent — asyncio.gather, which has the same semantics natively):**
```python
import asyncio

async def my_gather(*coroutines):
    results = [None] * len(coroutines)

    async def run_indexed(index, coro):
        results[index] = await coro  # preserve original order

    await asyncio.gather(*(run_indexed(i, c) for i, c in enumerate(coroutines)))
    return results
```
**Complexity:** Time: O(n) bookkeeping overhead, bounded by the slowest individual promise's own time. Space: O(n) for the results array.

---

### 205. Sort a list of Employees by salary using Java 8 Streams

**Understanding:** The Java-Streams-specific framing of #128 — identical logic, explicitly naming Streams. See #128 for the full code (already written using `Comparator.comparingDouble` + `.sorted()` via Streams) and the TypeScript/Python equivalents.

**Complexity:** Time: O(n log n). Space: O(n). *(Identical to #128.)*

---

### 206. Use Pandas to find duplicate rows in a CSV

**Understanding:** Python-specific framing — pandas' `.duplicated()` flags rows that are exact repeats of an earlier row (by default, across all columns), letting you filter them out in one line instead of hand-rolling a frequency-map loop.

**Python (primary — pandas is a Python-specific library):**
```python
import pandas as pd

def find_duplicate_rows(csv_path: str) -> pd.DataFrame:
    df = pd.read_csv(csv_path)
    return df[df.duplicated(keep=False)]  # keep=False flags ALL copies, not just later ones
```
**Java (closest equivalent — manual frequency-map approach over parsed CSV rows, since Java has no pandas-equivalent DataFrame library in common use):**
```java
public static List<List<String>> findDuplicateRows(List<List<String>> rows) {
    Map<List<String>, Long> counts = rows.stream()
        .collect(Collectors.groupingBy(r -> r, Collectors.counting()));
    return rows.stream().filter(r -> counts.get(r) > 1).collect(Collectors.toList());
}
```
**TypeScript (closest equivalent — manual frequency-map over parsed CSV rows):**
```typescript
function findDuplicateRows(rows: string[][]): string[][] {
  const counts = new Map<string, number>();
  const keyOf = (r: string[]) => r.join(",");
  rows.forEach(r => counts.set(keyOf(r), (counts.get(keyOf(r)) ?? 0) + 1));
  return rows.filter(r => (counts.get(keyOf(r)) ?? 0) > 1);
}
```
**Complexity:** Time: O(n·c) where n = rows, c = columns (each row must be hashed/compared in full). Space: O(n·c).

---

### 207. Use flatMap() to flatten a list of lists

**Understanding:** `flatMap` combines mapping and flattening in one step — unlike `map` (#203), which would produce a list-of-lists, `flatMap` merges each inner list directly into a single flat output, useful when each input element expands into zero or more output elements.

**Java (Streams):**
```java
List<Integer> flat = listOfLists.stream()
    .flatMap(List::stream)
    .collect(Collectors.toList());
```
**TypeScript:**
```typescript
const flat = listOfLists.flatMap(list => list);
// or equivalently: listOfLists.flat()
```
**Python (no native flatMap — itertools.chain is the idiomatic equivalent):**
```python
from itertools import chain

def flat_map(list_of_lists: list[list]) -> list:
    return list(chain.from_iterable(list_of_lists))
```
**Complexity:** Time: O(n) where n = total number of elements across all inner lists. Space: O(n).

---

### 208. Write a custom ParameterType in Cucumber for handling currency values.

**Understanding:** Cucumber's built-in parameter types (`{string}`, `{int}`) don't understand domain-specific formats like `"$49.99"` — a custom `ParameterType` teaches Cucumber to recognize a pattern (e.g., `\$\d+\.\d{2}`) in step text and automatically convert it into a typed value (e.g., a `BigDecimal`/`number`/`Decimal`) before it reaches your step-definition method.

**Java (Cucumber-JVM):**
```java
@ParameterType("\\$\\d+\\.\\d{2}")
public BigDecimal currency(String value) {
    return new BigDecimal(value.substring(1)); // strip the "$" and parse
}

@Then("the total should be {currency}")
public void the_total_should_be(BigDecimal expected) {
    assertEquals(expected, actualTotal);
}
```
**TypeScript (cucumber-js):**
```typescript
import { defineParameterType, Then } from "@cucumber/cucumber";

defineParameterType({
  name: "currency",
  regexp: /\$\d+\.\d{2}/,
  transformer: (value: string) => parseFloat(value.replace("$", "")),
});

Then("the total should be {currency}", function (expected: number) {
  assert.strictEqual(expected, this.actualTotal);
});
```
**Python (behave — custom type registered via a type converter):**
```python
from behave import register_type, then
import parse

@parse.with_pattern(r"\$\d+\.\d{2}")
def parse_currency(text):
    return float(text.replace("$", ""))

register_type(currency=parse_currency)

@then('the total should be {expected:currency}')
def step_impl(context, expected):
    assert expected == context.actual_total
```
**Complexity:** N/A — a BDD parameter-parsing binding, not an algorithm.

---

### 209. Write a query to find customers who have placed more than 5 orders. Use JOIN, GROUP BY, and HAVING.

**Understanding:** Join Customers to Orders, group by customer, count orders per group, and filter groups (`HAVING`, not `WHERE`, since the filter is on an aggregate) to those exceeding the threshold.

**SQL:**
```sql
SELECT c.CustomerID, c.Name, COUNT(o.OrderID) AS order_count
FROM Customers c
JOIN Orders o ON c.CustomerID = o.CustomerID
GROUP BY c.CustomerID, c.Name
HAVING COUNT(o.OrderID) > 5;
```
**Complexity:** Time: O(n log n) for the join + group-by (with appropriate indexes on the join/group keys; O(n·m) worst case without them). Space: O(g) where g = number of distinct customers.

---

### 210. Write a query to find employees with salaries above the department average.

**Understanding:** A correlated subquery: for each employee, compare their salary against the average salary computed *within that same employee's department* — the subquery re-executes conceptually once per outer row, correlated by department.

**SQL:**
```sql
SELECT e.EmployeeID, e.Name, e.Department, e.Salary
FROM Employees e
WHERE e.Salary > (
  SELECT AVG(e2.Salary)
  FROM Employees e2
  WHERE e2.Department = e.Department
);
```
**SQL (equivalent, often more efficient — window function avoids the per-row correlated subquery):**
```sql
SELECT * FROM (
  SELECT EmployeeID, Name, Department, Salary,
         AVG(Salary) OVER (PARTITION BY Department) AS dept_avg
  FROM Employees
) t
WHERE Salary > dept_avg;
```
**Complexity:** Time: O(n²) worst case for the naive correlated-subquery form without indexing (re-scans per outer row); O(n log n) for the window-function form (single pass with partitioned sort). Space: O(n).

---

### 211. Write a query to find the nth highest salary.

**Understanding:** Generalizes #177/#178's "second highest" to an arbitrary N — `DENSE_RANK()` correctly handles tied salaries (two employees tied for 1st both get rank 1, and the next distinct salary is rank 2), which a naive `LIMIT`/`OFFSET` approach would get wrong in the presence of ties.

**SQL (using DENSE_RANK() window function):**
```sql
SELECT Salary FROM (
  SELECT Salary, DENSE_RANK() OVER (ORDER BY Salary DESC) AS rnk
  FROM Employees
) ranked
WHERE rnk = :n; -- e.g., :n = 3 for the 3rd highest
```
**SQL (portable alternative without window functions — DISTINCT + LIMIT/OFFSET):**
```sql
SELECT DISTINCT Salary FROM Employees
ORDER BY Salary DESC
LIMIT 1 OFFSET (:n - 1); -- :n = 3 -> OFFSET 2, skips the top 2 distinct salaries
```
**Complexity:** Time: O(n log n) (dominated by the sort/rank). Space: O(n).

---

### 212. Write a query to identify missing sequence numbers.

**Understanding:** Given a column that's supposed to be a contiguous sequence (e.g., invoice numbers 1, 2, 3, ...), find the gaps — compare each row's value to the value expected at that row's position, using a window function to generate the "expected" sequence inline.

**SQL (using ROW_NUMBER() to detect gaps):**
```sql
WITH numbered AS (
  SELECT invoice_number,
         ROW_NUMBER() OVER (ORDER BY invoice_number) AS expected_position
  FROM invoices
)
SELECT expected_position AS missing_number
FROM numbered
WHERE invoice_number != expected_position
-- (this finds the first divergence point; a full gap-list typically also
--  generates the full expected range and uses a LEFT JOIN / EXCEPT against it)
```
**SQL (more complete — generate the full expected range and find what's missing via EXCEPT/LEFT JOIN, PostgreSQL syntax shown):**
```sql
SELECT gs.seq AS missing_number
FROM generate_series(1, (SELECT MAX(invoice_number) FROM invoices)) AS gs(seq)
LEFT JOIN invoices i ON i.invoice_number = gs.seq
WHERE i.invoice_number IS NULL;
```
**Complexity:** Time: O(n log n) for the window-function approach; O(n) for the generate-series + anti-join approach (given an index on `invoice_number`). Space: O(n).

---

### 213. Write a query to retrieve Customer Name, Order ID, and Payment Status from three related tables (Customers, Orders, Payments). Use multiple JOINs and validate the data relationship.

**Understanding:** Chain two joins (Customers → Orders → Payments) to pull fields spread across three related tables into one result row; "validate the data relationship" means also checking for orphaned rows (orders with no payment record, etc.) as part of the same investigation — an inner join alone would silently *hide* such orphans rather than surfacing them.

**SQL (the main retrieval query — INNER JOINs, since all three fields are expected to exist together):**
```sql
SELECT c.Name AS CustomerName, o.OrderID, p.PaymentStatus
FROM Customers c
JOIN Orders o ON c.CustomerID = o.CustomerID
JOIN Payments p ON o.OrderID = p.OrderID;
```
**SQL (the "validate the relationship" companion query — LEFT JOIN surfaces orders with no matching payment, which the INNER JOIN above would have silently dropped):**
```sql
SELECT o.OrderID, c.Name
FROM Orders o
JOIN Customers c ON o.CustomerID = c.CustomerID
LEFT JOIN Payments p ON o.OrderID = p.OrderID
WHERE p.PaymentID IS NULL; -- orders with a data-integrity gap: no payment record
```
**Complexity:** Time: O(n + m + k) with proper indexes on all join keys (hash/merge joins); O(n·m·k) worst case without them. Space: O(result size).

---

### 214. Write a query using Window Functions to rank employees.

**Understanding:** Window functions compute a value (rank, running total, moving average) across a set of rows related to the current row, *without* collapsing those rows into groups the way `GROUP BY` does — the individual employee rows are preserved in the output, each annotated with its rank.

**SQL:**
```sql
SELECT EmployeeID, Name, Department, Salary,
       RANK() OVER (PARTITION BY Department ORDER BY Salary DESC) AS dept_rank,
       DENSE_RANK() OVER (ORDER BY Salary DESC) AS overall_dense_rank
FROM Employees;
```
**Explanation:** `RANK()` leaves gaps after ties (1, 2, 2, 4); `DENSE_RANK()` does not (1, 2, 2, 3) — the choice matters for exactly the kind of tie-handling correctness discussed in #211. `PARTITION BY Department` resets the ranking within each department, analogous to a `GROUP BY` but without discarding the individual rows.

**Complexity:** Time: O(n log n) — the window function requires sorting within each partition. Space: O(n).

---

## EXPERT (215–220)

### 215. Design a Parallel Execution Engine for 10k tests

**Understanding:** At 10k-test scale, the core engineering problem shifts from "run a test" to **scheduling and resource management**: distribute tests across a bounded worker pool, isolate each test's resources (browser/driver instances, per #169), collect results as they complete (not necessarily in submission order), and fail gracefully when individual workers crash without taking down the whole run.

**Java (a thread-pool-based engine using a bounded `ExecutorService` and `CompletableFuture` per test — the same building blocks as #154's Task pattern, applied at scale):**
```java
class ParallelExecutionEngine {
    private final ExecutorService pool;

    ParallelExecutionEngine(int workerCount) {
        this.pool = Executors.newFixedThreadPool(workerCount); // bounded — avoids resource exhaustion
    }

    public List<TestResult> runAll(List<Supplier<TestResult>> tests) {
        List<CompletableFuture<TestResult>> futures = tests.stream()
            .map(test -> CompletableFuture.supplyAsync(() -> {
                try {
                    return test.get();
                } catch (Exception e) {
                    return new TestResult("unknown", false, 0); // isolate one failure from the batch
                }
            }, pool))
            .collect(Collectors.toList());

        return futures.stream().map(CompletableFuture::join).collect(Collectors.toList());
    }
}
// Usage: new ParallelExecutionEngine(50).runAll(tenThousandTestSuppliers);
```
**TypeScript (Node.js — a worker_threads pool, since single-threaded JS needs true OS threads/processes for CPU-bound parallel test execution, not just async concurrency):**
```typescript
import { Worker } from "worker_threads";

class ParallelExecutionEngine {
  constructor(private workerCount: number) {}

  async runAll(testFiles: string[]): Promise<TestResult[]> {
    const queue = [...testFiles];
    const results: TestResult[] = [];
    const runWorker = async (): Promise<void> => {
      while (queue.length > 0) {
        const testFile = queue.shift()!;
        results.push(await this.runInWorker(testFile)); // one worker processes tests from the shared queue
      }
    };
    await Promise.all(Array.from({ length: this.workerCount }, runWorker));
    return results;
  }
  private runInWorker(testFile: string): Promise<TestResult> {
    return new Promise((resolve) => {
      const worker = new Worker(testFile);
      worker.on("message", resolve);
      worker.on("error", () => resolve({ name: testFile, passed: false, durationMs: 0 }));
    });
  }
}
```
**Python (a process pool, since CPU-bound parallel execution needs multiprocessing (#153) to escape the GIL):**
```python
from multiprocessing import Pool

def run_single_test(test_id: str) -> dict:
    try:
        return execute_test(test_id)
    except Exception:
        return {"name": test_id, "passed": False, "duration_ms": 0}

def run_all(test_ids: list[str], worker_count: int = 50) -> list[dict]:
    with Pool(processes=worker_count) as pool:
        return pool.map(run_single_test, test_ids)
```
**Complexity:** Time: O(n/w) where n = 10,000 tests and w = worker count, assuming roughly uniform test duration (plus scheduling/aggregation overhead). Space: O(n) to hold all results, O(w) for the active worker pool.

---

### 216. Design a Plugin-Based Framework (extend via plugins)

**Understanding:** Allow third-party or team-specific extensions to hook into a framework's core lifecycle (e.g., "before test," "after suite") without modifying the framework's own source — the core defines a Plugin interface/contract; each plugin implements it and registers itself; the core invokes all registered plugins at the appropriate lifecycle points (this is the Observer pattern from #197, specialized for framework extensibility).

**Java:**
```java
interface Plugin {
    void onTestStart(String testName);
    void onTestEnd(String testName, boolean passed);
}

class PluginRegistry {
    private final List<Plugin> plugins = new ArrayList<>();
    public void register(Plugin plugin) { plugins.add(plugin); }
    public void fireTestStart(String testName) { plugins.forEach(p -> p.onTestStart(testName)); }
    public void fireTestEnd(String testName, boolean passed) { plugins.forEach(p -> p.onTestEnd(testName, passed)); }
}
// A team adds a plugin without touching framework code:
class SlackNotifierPlugin implements Plugin {
    public void onTestStart(String testName) {}
    public void onTestEnd(String testName, boolean passed) {
        if (!passed) sendSlackAlert("Test failed: " + testName);
    }
}
```
**TypeScript:**
```typescript
interface Plugin {
  onTestStart(testName: string): void;
  onTestEnd(testName: string, passed: boolean): void;
}

class PluginRegistry {
  private plugins: Plugin[] = [];
  register(plugin: Plugin): void { this.plugins.push(plugin); }
  fireTestStart(testName: string): void { this.plugins.forEach(p => p.onTestStart(testName)); }
  fireTestEnd(testName: string, passed: boolean): void { this.plugins.forEach(p => p.onTestEnd(testName, passed)); }
}
```
**Python (using an abstract base class as the plugin contract):**
```python
from abc import ABC, abstractmethod

class Plugin(ABC):
    @abstractmethod
    def on_test_start(self, test_name: str) -> None: ...
    @abstractmethod
    def on_test_end(self, test_name: str, passed: bool) -> None: ...

class PluginRegistry:
    def __init__(self):
        self._plugins: list[Plugin] = []

    def register(self, plugin: Plugin) -> None:
        self._plugins.append(plugin)

    def fire_test_start(self, test_name: str) -> None:
        for plugin in self._plugins:
            plugin.on_test_start(test_name)

    def fire_test_end(self, test_name: str, passed: bool) -> None:
        for plugin in self._plugins:
            plugin.on_test_end(test_name, passed)
```
**Complexity:** Time: O(p) per lifecycle event, where p = number of registered plugins. Space: O(p).

---

### 217. Design a Scalable Test Execution Platform serving multiple teams

**Understanding:** Beyond #215's single-run parallelism, a *platform* serving multiple teams needs: a job queue so teams' test runs don't block each other, per-team resource quotas (so one team's 10k-test run can't starve another team), and centralized result storage/reporting — this is a distributed-systems design question more than a single-function coding question, so the code below shows the core queuing/quota mechanism rather than a full platform implementation.

**Java (a priority/fair queue with per-team quota enforcement):**
```java
class TestExecutionPlatform {
    private final Map<String, Integer> teamQuotas = new ConcurrentHashMap<>(); // team -> max concurrent
    private final Map<String, AtomicInteger> teamActiveCount = new ConcurrentHashMap<>();
    private final BlockingQueue<TestJob> queue = new LinkedBlockingQueue<>();

    public boolean submit(TestJob job) {
        int active = teamActiveCount.computeIfAbsent(job.teamId(), k -> new AtomicInteger()).get();
        if (active >= teamQuotas.getOrDefault(job.teamId(), 100)) {
            return false; // reject or hold in a per-team backlog — team has hit its quota
        }
        queue.offer(job);
        return true;
    }
}
```
**TypeScript (a conceptual sketch — in practice this tier is usually backed by a real message queue like SQS/Kafka rather than an in-process queue):**
```typescript
class TestExecutionPlatform {
  private teamQuotas = new Map<string, number>();
  private teamActiveCount = new Map<string, number>();

  submit(job: { teamId: string }): boolean {
    const active = this.teamActiveCount.get(job.teamId) ?? 0;
    const quota = this.teamQuotas.get(job.teamId) ?? 100;
    if (active >= quota) return false;
    // enqueue to a real distributed queue (SQS/Kafka/Redis) in a production system
    return true;
  }
}
```
**Python:**
```python
from collections import defaultdict

class TestExecutionPlatform:
    def __init__(self):
        self.team_quotas: dict[str, int] = {}
        self.team_active_count: dict[str, int] = defaultdict(int)

    def submit(self, job) -> bool:
        active = self.team_active_count[job.team_id]
        quota = self.team_quotas.get(job.team_id, 100)
        if active >= quota:
            return False
        # enqueue to a real distributed queue in a production system
        return True
```
**Complexity:** Time: O(1) per submission check (quota lookup). Space: O(t) where t = number of teams, plus O(j) for queued jobs — the real scaling bottleneck in production is the distributed queue/worker infrastructure, not this in-memory logic.

---

### 218. Design a thread-safe WebDriver manager for parallel execution.

**Understanding:** The Expert-tier restatement of #169 — same `ThreadLocal`/thread-local-storage mechanism, with the additional Expert-level concerns of **guaranteed cleanup** even when a test throws, and **pool sizing** matched to available system resources (each browser instance is memory/CPU-heavy, so unbounded parallel drivers can exhaust the host machine).

**Java (adds guaranteed cleanup via a JUnit/TestNG lifecycle hook on top of #169's ThreadLocal):**
```java
class DriverManager {
    private static final ThreadLocal<WebDriver> driverThreadLocal = new ThreadLocal<>();

    public static WebDriver getDriver() {
        if (driverThreadLocal.get() == null) driverThreadLocal.set(new ChromeDriver());
        return driverThreadLocal.get();
    }
    // Called from an @AfterEach/@AfterMethod hook — guarantees cleanup even if the test threw
    public static void quitDriver() {
        WebDriver driver = driverThreadLocal.get();
        if (driver != null) {
            try { driver.quit(); } finally { driverThreadLocal.remove(); } // remove() prevents ThreadLocal memory leaks in pooled threads
        }
    }
}
```
**Complexity:** Time: O(1) per get/quit. Space: O(min(t, r)) where t = requested thread/worker count and r = resource-bound maximum concurrent drivers the host machine can actually support — sizing the thread pool to `r`, not just `t`, is the Expert-level design decision. *(See #169 for the TypeScript and Python equivalents of the underlying thread-local pattern.)*

---

### 219. Design an automation framework supporting UI + API + DB in one suite

**Understanding:** The Expert-tier restatement of #164 — same layered architecture (UI driver, API client, DB client, shared config/logging), with the Expert-level addition of **cross-layer test orchestration utilities** that make it easy to combine layers within a single test (e.g., a helper that creates data via the API layer, then verifies it through the UI layer, then confirms persistence via the DB layer — exactly the kind of cross-layer flow demonstrated in the AI-testing guide's Section 6.1).

**Java (adds a cross-layer orchestration helper on top of #164's layered skeleton):**
```java
class E2EFlowHelper {
    private final ApiClient api;      // #158
    private final DatabaseClient db;
    private final WebDriver ui;

    public String createOrderAndVerifyEverywhere(String product) throws Exception {
        String orderId = api.post("/orders", "{\"product\":\"" + product + "\"}").body(); // API layer
        ui.get("/orders/" + orderId);
        assert ui.getPageSource().contains(product); // UI layer
        var dbRow = db.query("SELECT * FROM orders WHERE id = ?", orderId);
        assert dbRow != null; // DB layer
        return orderId;
    }
}
```
**Complexity:** N/A — architectural composition. *(See #164 for the TypeScript and Python layered-framework skeletons; the cross-layer helper pattern applies identically in both.)*

---

### 220. How would you structure a framework that supports Android, iOS, Native Apps, Hybrid Apps, and Mobile Web using the same codebase?

**Understanding:** The key design move is a **driver-abstraction layer**: test logic (Page Objects, assertions, business flows) is written once against a common interface; platform-specific driver setup (Appium capabilities for Android vs. iOS, native vs. hybrid webview context switching, mobile browser sessions) is isolated behind that interface, so a single test can run across platforms by swapping only the underlying driver configuration.

**Java (Appium-based abstraction — the dominant real-world tool for exactly this cross-platform mobile testing problem):**
```java
interface MobileDriverFactory {
    AppiumDriver createDriver();
}
class AndroidNativeDriverFactory implements MobileDriverFactory {
    public AppiumDriver createDriver() {
        UiAutomator2Options options = new UiAutomator2Options().setApp("app.apk");
        return new AndroidDriver(options);
    }
}
class IOSNativeDriverFactory implements MobileDriverFactory {
    public AppiumDriver createDriver() {
        XCUITestOptions options = new XCUITestOptions().setApp("app.ipa");
        return new IOSDriver(options);
    }
}
class MobileWebDriverFactory implements MobileDriverFactory {
    public AppiumDriver createDriver() {
        UiAutomator2Options options = new UiAutomator2Options().setBrowserName("Chrome");
        return new AndroidDriver(options); // mobile browser session via Appium
    }
}
// Test code is written once against AppiumDriver / a Page Object interface,
// and the factory injected at runtime determines which platform actually runs:
class LoginTest {
    void run(MobileDriverFactory factory) {
        AppiumDriver driver = factory.createDriver();
        driver.findElement(loginPage.usernameField()).sendKeys("user"); // same test logic, any platform
    }
}
```
**Key structural principles (apply regardless of language):**
1. **Common test/business-logic layer** — Page Objects and test flows reference elements by *role/purpose*, never by platform-specific locator syntax directly.
2. **Platform-specific locator strategy layer** — a locator-resolution layer maps each logical element to the correct platform-specific selector (Android `resource-id`, iOS `accessibility id`, web CSS selector), similar in spirit to the Dynamic Object Repository in #156.
3. **Driver-factory layer** (shown above) — isolates *how* a session is created per platform/app-type behind one interface.
4. **Context-switching helpers for hybrid apps** — a hybrid app mixes native and WebView content; the framework needs a helper to switch Appium's context (`NATIVE_APP` vs. `WEBVIEW_*`) transparently within a single test flow.
5. **Shared configuration/reporting layers** — reused unchanged from the general framework design in #164/#219, since these concerns are platform-agnostic.

**Complexity:** N/A — architectural design question. Each individual driver action's complexity is O(1) (bounded by device/network latency, not computation); the value of this design is reduced *maintenance* cost (one test suite, five platform targets) rather than algorithmic efficiency.

---
