# CS201 — Lecture 1 to 18 Important Revision Notes

## 1. Header Files (Important)

| Header File | Purpose |
|---|---|
| `<iostream.h>` | Input and Output (VU old compiler) |
| `<stdlib.h>` | rand(), srand(), atoi(), atof() |
| `<ctype.h>` | Character checking functions |
| `<string.h>` | C-string functions |
| `<fstream.h>` | File handling |
| `<math.h>` | Mathematical functions |
| `<string>` | C++ string data type |

### Modern C++ Header Names

| Old VU Header | Modern C++ Header |
|---|---|
| `<iostream.h>` | `<iostream>` |
| `<stdlib.h>` | `<cstdlib>` |
| `<ctype.h>` | `<cctype>` |
| `<string.h>` | `<cstring>` |
| `<fstream.h>` | `<fstream>` |
| `<math.h>` | `<cmath>` |
| Not applicable | `<string>` |

Note: VU handouts may use old `.h` headers. Modern C++ compilers generally use the second column.

## 2. PI Value

PI = 3.1 (as used in your notes)

```cpp
float pi = 3.1;
float radius = 5;

float area = pi * radius * radius;
```

Area = 3.1 × 5 × 5 = 77.5

Note: More accurate PI value is 3.14.

## 3. Even and Odd Numbers

Even Numbers: 2, 4, 6, 8, 10

Odd Numbers: 1, 3, 5, 7, 9

```cpp
number % 2 == 0  // Even
number % 2 != 0  // Odd
```

## 4. Modulus (%) — Remainder

Example: 4 % 3

```text
4 ÷ 3 = 1
3 × 1 = 3
4 - 3 = 1

Answer: 4 % 3 = 1
```

Another example: 10 % 3

```text
10 ÷ 3 = 3
3 × 3 = 9
10 - 9 = 1

Answer: 10 % 3 = 1
```

Important:
- `/` gives quotient (integer division).
- `%` gives remainder.

## 5. Do-While Loop

Important: Do-while ke end par semicolon (;) lagta hai.

```cpp
do
{
    // Statements

} while (condition);
```

Difference:
- while: Pehle condition check hoti hai.
- do-while: Pehle code execute hota hai, phir condition check hoti hai.
- do-while at least one time execute hota hai.

## 6. stdlib.h — Random Function

```cpp
#include <stdlib.h>
```

| Function | Purpose |
|---|---|
| rand() | Random number generate karta hai |
| srand() | Random number generator ko seed deta hai |
| atoi() | String to integer |
| atof() | String to float/double |
| atol() | String to long |

Example:

```cpp
#include <iostream>
#include <stdlib.h>
using namespace std;

int main()
{
    int number = rand();

    cout << number;

    return 0;
}
```

## 7. ctype.h — Character Functions

```cpp
#include <ctype.h>
```

| Function | Kaam |
|---|---|
| isalpha() | Letter check |
| isdigit() | Digit check |
| isalnum() | Letter ya digit check |
| islower() | Small letter check |
| isupper() | Capital letter check |
| toupper() | Small letter ko capital karta hai |
| tolower() | Capital letter ko small karta hai |
| isspace() | Space check |

Example:

```cpp
char ch = '5';

if (isdigit(ch))
{
    cout << "Digit";
}
```

Important MCQ: `isdigit()` parameter = Character variable.

## 8. String Header Files

Old VU header:

```cpp
#include <string.h>
```

Modern C++:

```cpp
#include <cstring>
```

| Function | Purpose |
|---|---|
| strlen() | String length |
| strcpy() | String copy |
| strcat() | Two strings join |
| strncat() | Limited characters join |
| strcmp() | Two strings compare |
| strchr() | Character search |
| strstr() | String search |
| strtok() | String ko tokens mein divide |

Example:

```cpp
char dest[50] = "Hello ";
char src[50] = "World";

strcat(dest, src);

cout << dest;
```

Output:

```text
Hello World
```

### C++ String Data Type

Header:

```cpp
#include <string>
```

Example:

```cpp
string name = "Haseeb";

cout << name;
```

Important:
- C-string: char array, ends with `'\0'`.
- C++ string: string data type.
- `char ch = 'H';` stores one character.

## 9. File Handling Header

Old VU header:

```cpp
#include <fstream.h>
```

Modern C++:

```cpp
#include <fstream>
```

### Streams

| Stream | Purpose |
|---|---|
| ifstream | File se data read |
| ofstream | File mein data write |
| fstream | Read and Write |

Remember:
- ifstream = Input = Read
- ofstream = Output = Write
- fstream = Both Read + Write

### File Handling Steps

1. Open the file.
2. Read or write data.
3. Close the file.

Example:

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    ofstream file("data.txt");

    file << "Hello VU";

    file.close();

    return 0;
}
```

Important:
- `open()` = File open
- `close()` = File close
- `<<` = Write data
- `>>` = Read data

## 10. CHAR AND POINTER SIZE

### Character (char)

```cpp
char a = 'H';
```

- `char` size = 1 byte.
- Stores one character.

### Character Pointer

```cpp
char a = 'H';
char *ptr = &a;
```

- `char` variable = 1 byte.
- `char*` pointer variable address store karta hai.
- Pointer ka size system architecture par depend karta hai.

### Pointer Size Table

| Data Type | 32-bit System | 64-bit System |
|---|---:|---:|
| char | 1 byte | 1 byte |
| char* | 4 bytes | 8 bytes |
| int* | 4 bytes | 8 bytes |
| float* | 4 bytes | 8 bytes |
| double* | 4 bytes | 8 bytes |

### Example

```cpp
#include <iostream>
using namespace std;

int main()
{
    char a = 'H';
    char *ptr = &a;

    cout << sizeof(a) << endl;
    cout << sizeof(ptr);

    return 0;
}
```

Output on a typical 64-bit build:

```text
1
8
```

Important MCQ Points:
- `sizeof(char)` = 1 byte.
- Pointer stores an address.
- Typical 32-bit pointer = 4 bytes.
- Typical 64-bit pointer = 8 bytes.
- Pointer size depends on the system/compiler architecture.
- `char` and `char*` have different sizes.

## 11. Programmer Skills

Question: How many skills should a programmer focus on?

Answer: 5 skills.

1. Paying attention to detail.
2. Think about reusability.
3. Think about user interface.
4. Understand that computers are stupid.
5. Comment the code liberally.

### Easy Meaning

1. Attention to detail = Choti mistakes par focus.
2. Reusability = Code dobara use karna.
3. User interface = User ke liye easy interface.
4. Computers are stupid = Computer sirf diye gaye instructions follow karta hai.
5. Comment liberally = Code mein comments likhna.

## 12. Important Programming Operators

| Operator | Meaning |
|---|---|
| + | Addition |
| - | Subtraction |
| * | Multiplication |
| / | Division |
| % | Modulus |
| ++ | Increment |
| -- | Decrement |
| == | Equal to |
| != | Not equal |
| && | AND |
| \|\| | OR |

### Operator Precedence

High to Low:

1. `()`
2. `++`, `--`
3. `*`, `/`, `%`
4. `+`, `-`
5. `<`, `>`, `<=`, `>=`
6. `==`, `!=`
7. `&&`
8. `||`
9. Assignment (`=`)

Same precedence mein associativity bhi check karni hoti hai.