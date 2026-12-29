---
title: Examples of Undefined Behavior for Annex J.2 in C23
---
]by David Svoboda <svoboda@sei.cmu.edu>

## Overview

The paper was created by the Undefined Behavior Study Group, in hopes of publication.  We would therefore request a vote to form an editorial group to adjust this paper for eventual publication as a white paper.

For each undefined behavior, this document provides an example of code that demonstrates this undefined behavior.

For most undefined behaviors, the example code strictly conforms to the Standard, except for the single undefined behavior. These code examples build executable code, although popular compilers may issue a warning. 

## Format

The format of this document is is:

 * Undefined Behavior Number
 * Undefined Behavior Definition (taken from Annex J.2)
 * Example(s)

### Error Handling

Proper error handling is a controversial subject, and many applications and libraries provide their own idiosyncratic error handling mechanisms.  When code examples detect that an error condition might have occurred, and handling that error condition is not endemic to the example itself, we will use the comment: `// Handle Error` . This comment implies that the error is somehow addressed, so that the code does not fall through. The comment indicates that the code may trap, or resolve the error somehow. For example:

``` c
char *str = malloc(10);
if (str == NULL) {
  // Handle Error
}

/* ... str can not be NULL here. Work with str... */
```

## Extraction

The code examples in this document can be extracted to invidious C files using the code from [the following repository](https://github.com/sei-svishnubhatla/markdown-code-extractor/tree/main).

## Legal Issues

This material is currently covered by a CC-BY license.

### Bibliography

Many code examples were provided by the following sources:

 * TS 17961: [ISO/IEC TS 17961](http://www.open-std.org/jtc1/sc22/wg14/www/docs/n1761.pdf). _Information Technology—Programming Languages, Their Environments and System Software Interfaces—C Secure Coding Rules._ Geneva, Switzerland: ISO, 2012.
 * [CERT C Rule](https://resources.sei.cmu.edu/library/asset-view.cfm?assetID=454220)
   This is the published 2016 snapshot of [SEI CERT C Rule](https://wiki.sei.cmu.edu/confluence/display/c/2+Rules).
   The CERT code examples are reproduced with permission of the owner.
 * [CERT C Recommendations](https://wiki.sei.cmu.edu/confluence/display/c/3+Recommendations)
    The CERT code examples are reproduced with permission of the owner.

## Examples

### 1\. A "shall" or "shall not" requirement that appears outside of a constraint is violated (Clause 4).

See UB#4, which violates a 'shall' statement.

Reviewers: svoboda, UBSG

### 2\. A nonempty source file does not end in a new-line character which is not immediately preceded by a backslash character or ends in a partial preprocessing token or comment (5.2.1.2).

``` c
// Undefined Behavior
/* Comment with end comment marker unintentionally omitted
security_critical_function(void);
```

Cite: CERT C Rec MSC04-C 1st NCCE

Reviewers: svoboda

### 3\. Token concatenation produces a character sequence matching the syntax of a universal character name (5.2.1.2).

``` c
#define assign(uc1, uc2, val) uc1##uc2 = val

void func(void) {
  int \u0401;
  // ...
  assign(\,u0401, 4);   // Undefined Behavior
  // ...
}
```

Cite: CERT C Rule PRE30-C 1st NCCE 2.1.1

Reviewers: svoboda, dave.banham

### 4\. A program in a hosted environment does not define a function named main using one of the specified forms (5.2.2.3.2).

``` c
#include <stdio.h>

int main(float argc) {  // Undefined Behavior
  printf("main argument count:%f\n", argc); 
  return 0;
}
```

Reviewers: s.maddanimath, svoboda, UBSG, j.myers

### 5\. The execution of a program contains a data race (5.2.2.5).

``` c
#include <stddef.h>
#include <threads.h>
#include <stdbool.h>

static bool flag;      // To eliminate undefined behavior, make this atomic

void init_flag(void) {
  flag = false;
}

// This function has a data race in the access of flag.
// This data race can be triggered by two threads invoking toggle_flag
// or one thread invoking toggle_flag while another thread invokes get_flag
// It also has a race condition in the read/modify/write sequence
// that is independent of the data race.
void toggle_flag(void) {
  flag = !flag;        // Undefined Behavior: data race
}

bool get_flag(void) {
  return flag;         // Undefined Behavior: data race
}

int worker(void *arg) {
  toggle_flag();
  return 0;
}

int main(void) {
  thrd_t thr;
  init_flag();
  if (thrd_success != thrd_create(&thr, worker, NULL)) {
    // Handle Error
  }
  bool b = get_flag(); // Not synchronized with toggle_flag() in worker
  if (thrd_success != thrd_join(thr, 0)) {
    // Handle Error
  }
  return b;
}
```

Cite: CERT C Rule CON40-C 2nd NCCE

Reviewers: svoboda, dave.banham

### 6\. A character not in the basic source character set is encountered in a source file, except in an identifier, a character constant, a string literal, a header name, a comment, or a preprocessing token that is never converted to a token (5.3.1).

``` c
// U+0000 == "^@" == \NUL, is the character after the =
int x =^@ 42;  // Undefined Behavior
```

``` c
// U+00A0 == no-break space, is the character after the =
int x = 42;    // Undefined Behavior.
// Note: Compiles on Clang 19 but not newer Clang or GCC.
```

Reviewers: svoboda

### 7\. An identifier, comment, string literal, character constant, or header name contains an invalid multibyte character or does not begin and end in the initial shift state (5.3.2).

``` c
/* In UTF-8 Lowercase n-with-tilde == ñ == U+00F1 == 0xC3 0xB1 == \303 \261 */

/* const char ma\303ana[] = "tomorrow"; */ /* invalid UTF-8, missing \261 */
/* Undefined Behavior if built in UTF-8 locale, even inside comment */
```

Reviewers: svoboda, USBG, j.myers, s.maddanimath

### 8\. The same identifier has both internal and external linkage in the same translation unit (6.2.2).

``` c
int i1 = 10;         // Definition, external linkage
static int i2 = 20;  // Definition, internal linkage
extern int i3 = 30;  // Definition, external linkage
int i4;              // Tentative definition, external linkage
static int i5;       // Tentative definition, internal linkage

int i1;              // Valid tentative definition
int i2;              // Undefined Behavior, linkage disagreement with previous
int i3;              // Valid tentative definition
int i4;              // Valid tentative definition
int i5;              // Undefined Behavior, linkage disagreement with previous
```

Note: The following is a different example which is more complex:

``` c
static int a;
void f(void) {
  int a;
  {
     extern int a; // Undefined Behavior, not internal!
  }
}
```

Cite: CERT C Rule DCL36-C 1st NCCE 3.3.1

Reviewers: svoboda, uecker, j.myers

### 9\. An object is referred to outside of its lifetime (6.2.4).

``` c
void squirrel_away(char **ptr_param) {
  char local[10];
  // Initialize array ...
  *ptr_param = local;
}

void rodent(void) {
  char *ptr;
  squirrel_away(&ptr);
  char c = *ptr;  // Undefined Behavior: referred-to object no longer exists
                  // (Using the value of ptr is also UB#10)
}
```

Cite: CERT C Rule DCL30-C 1st NCCE 3.1.1, 2nd NCCE 3.1.4, 3rd NCCE 3.1.6
Cite: CERT C Rule EXP35-C 1st NCCE 4.5.1, 2nd NCCE 4.5.3

Reviewers: svoboda

### 10\. The value of a pointer to an object whose lifetime has ended is used (6.2.4).

``` c
const char *p;
void dont_do_this(void) {
  const char c_str[] = "This will change";
  p = c_str;
}

void innocuous(void) {
  const char c_str[] = "Surprise, surprise";
  puts(c_str);
}

int main(void) {
  dont_do_this();
  innocuous();
  if (p != NULL) { // Undefined Behavior, even though p not dereferenced
    puts(p);       // On some platforms, this prints "Surprise, surprise"
  }
  return EXIT_SUCCESS;
}
```

Cite: TS17961 5.14 \[nullref\] EXAMPLE 5.15 \[addrescape\] EXAMPLE 1, 2, 3

Reviewers: svoboda

### 11\. The value of an object with automatic storage duration is used while the object has an indeterminate representation (6.2.4, 6.7.11, 6.8).

``` c
int is_vowel(unsigned char c) {
  return c != '\0' && strchr("aeiouy", c) != NULL;
}

int has_vowels(size_t max, unsigned char str[max]) {
  unsigned char c;
  for (size_t i = 0; i < max; i++) {
    if (is_vowel(c)) { // Undefined Behavior (also UB#20)
        // oops, should have used str[i]!
      return 1;
    }
  }
  return 0;
}
```

Cite: TS17961 5.35 \[uninitref\] EXAMPLE 1, 2,
CERT C Rule EXP33-C 4th NCCE 4.3.9,
CERT C Rec MSC22-C 3rd NCCE

Reviewers: svoboda

### 12\. A non-value representation is read by an lvalue expression that does not have character type (6.2.6.1).

``` c
#include <string.h>

int f(void) {
  bool b;
  memset(&b, 2, sizeof(b));  // OK, bytes are written with character type
  if (b) {   // Undefined Behavior if 2 is a non-value representation of bool
    return 1;
  }
  return 0;
}
```

Cite: TS17961 5.35 \[uninitref\] EXAMPLE 3, 4

Reviewers: svoboda

### 13\. A non-value representation is produced by a side effect that modifies any part of the object using an lvalue expression that does not have character type (6.2.6.1).

``` c
union {
  bool b;
  unsigned short s;
} u;

void func(void) {
  u.b = true;
  u.s = 0x0202;  // Undefined Behavior 
  // if this produces a non-value representation of bool in u.b
  // Reading u.b now would be UB#12.
}
```

Reviewers: svoboda

### 14\. Two declarations of the same object or function specify types that are not compatible (6.2.7).

``` c
// File: a.c
extern int i;  // Undefined Behavior

int f(void) {
  return ++i;
}
```

``` c
// File: b.c
short i;       // Undefined Behavior
```

Cite: TS17961 5.13 \[funcdecl\] EXAMPLE 1, 2, 4

Reviewers: svoboda

### 15\. A program requires the formation of a composite type from a variable length array type whose size is specified by an expression that is not evaluated (6.2.7).

``` c
void *p1(void), *p2(void);
int f(void), g(void);

void func(void) {
  int i = (f()
           ? ((int (*)[g()])p1())
           : ((int (*)[])p2()))[0][0];
  // Undefined Behavior, g() is not evaluated if f() returns 0
}
```

Reviewers: svoboda

### 16\. Conversion to or from an integer type produces a value outside the range that can be represented (6.3.2.4).

``` c
void func(float f_a) {
  int i_a;
  i_a = f_a;  // Undefined Behavior if the integral part of f_a cannot be represented.
}
```

Cite: CERT C Rule FLP34-C 1st NCCE 6.3.1, FLP36-C 1st NCCE 6.4.1

Reviewers: svoboda

### 17\. Demotion of one real floating type to another produces a value outside the range that can be represented (6.3.2.5).

``` c
// Assumes that float cannot represent infinity. If it can (as in IEC 60559),
// then no real number is outside the range of float.
void func(double d_a, long double big_d) {
  double d_b = (float)big_d;  // Undefined Behavior, if outside range
  float f_a = (float)d_a;     // Undefined Behavior, if outside range
  float f_b = (float)big_d;   // Undefined Behavior, if outside range
}
```

Cite: CERT C Rule FLP34-C 2nd NCCE 6.3.3

Reviewers: svoboda

### 18\. An lvalue does not designate an object when evaluated (6.3.3.1).

Ghost UB [N3882](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3882.htm)

### 19\. A non-array lvalue with an incomplete type is used in a context that requires the value of the designated object (6.3.3.1).

``` c
struct f;  // incomplete type
void g(struct f *p) {
  *p;      // Undefined Behavior, even if p is valid
}
```

Reviewers: svoboda

### 20\. An lvalue designating an object of automatic storage duration that could have been declared with the register storage class is used in a context that requires the value of the designated object, but the object is uninitialized. (6.3.3.1).

``` c
void f(void) {
  /* register */ int x;  // address of x not taken, so x could be stored in a register
  int y = x;             // Undefined Behavior
}
```

Reviewers: svoboda, uecker, j.myers

### 21\. An lvalue having array type is converted to a pointer to the initial element of the array, and the array object has register storage class (6.3.3.1).

``` c
// Note: Compiles on GCC but not Clang

register int a[3];
a[0] = 1;    // Undefined Behavior, subscripting  converts a to a pointer
```

Reviewers: svoboda

### 22\. An attempt is made to use the value of a void expression, or an implicit or explicit conversion (except to void) is applied to a void expression (6.3.3.2).

Ghost UB [N3409](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3409.pdf)

### 23\. Conversion of a pointer to an integer type produces a value outside the range that can be represented (6.3.3.3).

``` c
void f(void) {
  int x = 0;
  unsigned int number = (unsigned int)&x;
  // Undefined Behavior if the conversion result cannot be represented as an unsigned int.
}
```

Cite: TS17961 5.10 \[intptrconv\] EXAMPLE 1,2

Reviewers: svoboda

### 24\. Conversion between two pointer types produces a result that is incorrectly aligned (6.3.3.3).

``` c
#include <stdalign.h>

void f(void) {
  alignas(int) char buf[sizeof(int) + 1];

  if (alignof(int) > 1) {
    int *p = (int *)(buf + 1);  // Undefined Behavior
  }
}
```

Cite: TS17961 5.11 \[alignconv\] EXAMPLE 1

Reviewers: svoboda

### 25\. A pointer is used to call a function whose type is not compatible with the referenced type (6.3.3.3).

``` c
#include <string.h>

typedef char *(*fp_t)(void);
fp_t fp;

void f(void) {
  char *c;
  fp = (fp_t)strchr;  // from <string.h>
  c = fp();           // Undefined Behavior, incorrect arguments
}
```

Cite: TS17961 5.6 \[argcomp\] EXAMPLE 1

Reviewers: svoboda, dave.banham

### 26\. An unmatched ' or " character is encountered on a logical source line during tokenization (6.4).

``` c
#if 0
  This doesn't matter    // Undefined Behavior: unmatched single quote
#endif
```

Reviewers: svoboda, UBSG

### 27\. A reserved keyword token is used in translation phase 7 or 8 (5.2.1.2) for some purpose other than as a keyword (6.4.2).

``` c
// In C23: constexpr is a reserved keyword
// but not supported by Clang 18.1.8.

#include <stdio.h>

int main(void) {
  int constexpr = 42;         // Undefined Behavior
  printf("%d\n", constexpr);  // Undefined Behavior
}
```

Reviewers: svoboda

### 28\. A universal character name in an identifier does not designate a character whose encoding falls into one of the specified ranges (6.4.3.1).

``` c
// U+00B2 is SUPERSCRIPT TWO (x²)
int x\u00B2 = 42;  // Undefined Behavior
```

Reviewers: svoboda, UBSG

### 29\. The initial character of an identifier is a universal character name designating a digit (6.4.3.1).

``` c
// "１N" (U+FF11 is the full width (CJK) numeral 1 and does not have the XID_Start property.)
int \uFF11N = 1;  // Undefined Behavior
```

Reviewers: svoboda, UBSG, dave.banham

### 30\. Two identifiers differ only in nonsignificant characters (6.4.3.1).

``` c
// Assumes that the platform recognizes only 31 characters as significant
// File: bash/bashline.h

extern char *bash_groupname_completion_function(const char *, int);
// Identifier exceeds 31 characters
```

``` c
// File: a.c
#include <bashline.h>

void w(const char *s, int i) {
  bash_groupname_completion_function(s, i);
  // This function was taken from GNU Bash, version 3.2.
  // https://www.gnu.org/software/bash/
}
```

``` c
// File: b.c

int bash_groupname_completion_funct; 
// Undefined Behavior, identifier not unique within 31 characters
```

Cite: TS17961 5.13 \[funcdecl\] EXAMPLE 4

Reviewers: svoboda

### 31\. The identifier \_\_func\_\_ is explicitly declared (6.4.3.2).

``` c
void __func__(void); // Undefined Behavior
```

Reviewers: svoboda, j.myers

### 32\. The program attempts to modify a string literal (6.4.6).

``` c
void f1(void) {
  char *p = "string literal";
  p[0] = 'S';  // Undefined Behavior
  // ...
}
```

Cite: TS17961 5.28 \[strmod\] EXAMPLE 1, 2, 3, 4, 5

Reviewers: svoboda

### 33\. The characters ', \\, ", //, or /\* occur in the sequence between the \< and > delimiters, or the characters ', \\, //, or /\* occur in the sequence between the " delimiters, in a header name preprocessing token (6.4.8).

``` c
#include "dave's_hello.h"
// Undefined Behavior
```

Reviewers: svoboda, j.myers

### 34\. A side effect on a scalar object is unsequenced relative to either a different side effect on the same scalar object or a value computation using the value of the same scalar object (6.5.1).

``` c
#define CUBE(X) ((X) * (X) * (X))
 
void func(void) {
  int i = 2;
  int a = 81 / CUBE(++i);  // Undefined Behavior
  // ...
}
```

Cite: CERT C Rec PRE00-C 1st NCCE, 3rd NCCE

Reviewers: svoboda

### 35\. An exceptional condition occurs during the evaluation of an expression (6.5.1).

``` c
#include <stdio.h>

int add(void) {
  int x;
  if (scanf("%d", &x) == 1) {  // Initialize x with an untrusted value, which could be INT_MAX
    return x + 1;              // Undefined Behavior if x == INT_MAX
  }
  // ...
}
```

Cite: TS17961 5.30 \[intoflow\] EXAMPLE 1

Reviewers: svoboda

### 36\. An object has its stored value accessed other than by an lvalue of an allowable type (6.5.1).

``` c
static_assert(_Alignof(float) <= _Alignof(int));
static_assert(sizeof(float) >= sizeof(int));

void func(void) {
  alignas(int) float f = 0.0f;
  int *ip = (int *)&f;
  int x = *ip;  // Undefined Behavior
}
```

Cite: TS17961 5.1 \[ptrcomp\] EXAMPLE

Reviewers: svoboda

### 37\. A function is defined with a type that is not compatible with the type (of the expression) pointed to by the expression that denotes the called function (6.5.3.3).

``` c
// File: somefile.c:

long f(long x) {
  return x < 0 ? -x : x;
}
```

``` c
// File: otherfile.c

long f(int x);

int g(int x) {
  return f(x);  // Undefined Behavior
}
```

Cite: TS17961 5.6 \[argcomp\] EXAMPLE 4, 5.13 \[funcdecl\] EXAMPLE 3

Reviewers: svoboda

### 38\. A member of an atomic structure or union is accessed (6.5.3.4).

``` c
_Atomic struct {
  int x;
} foo;

foo.x;   // Undefined Behavior
```

Reviewers: uecker, svoboda, j.myers

### 39\. The operand of the unary \* operator has an invalid value (6.5.4.3).

``` c
char *p = NULL;
*p;   // Undefined Behavior
```

Reviewers: svoboda, j.myers

### 40\. A pointer is converted to other than an integer or pointer type (6.5.5).

``` c
struct f { struct f *x; } *p;

(struct f)p;   // Undefined Behavior
// This cast also violates a constraint.
```

Reviewers: svoboda

### 41\. The value of the second operand of the / or % operator is zero (6.5.6).

``` c
int init(void) {return 0;}

int divide(int x) {
  int y = init(); // 0
  return x / y;   // Undefined Behavior
}
```

Cite: TS17961 5.26 \[diverr\] EXAMPLE 1

Reviewers: svoboda

### 42\. If the quotient a/b is not representable, the behavior of both a/b and a%b (6.5.6).

``` c
#include <limits.h>

int init(void) {return -1;}

int compute_remainder(int x) {
  int y = init(); // -1
  return x % y;   // Undefined Behavior
}

int f(void) {
  return compute_remainder(INT_MIN);
}
```

Cite: TS17961 5.26 \[diverr\] EXAMPLE 2

Reviewers: svoboda

### 43\. Addition or subtraction of a pointer into, or just beyond, an array object and an integer type produces a result that does not point into, or just beyond, the same array object (6.5.7).

``` c
#include <stdio.h>

#define TABLESIZE 100
static int table[TABLESIZE];

int *f(int index) {
  if (index < TABLESIZE) {  // doesn't check for negative values
    return table + index;   // Undefined Behavior
  }
  return NULL;
}

int *g(void) {
  return f(getc(stdin)); // could be EOF (-1)
}
```

Cite: TS17961 5.22 \[invptr\] EXAMPLE 1

Reviewers: svoboda

### 44\. Addition or subtraction of a pointer into, or just beyond, an array object and an integer type produces a result that points just beyond the array object and is used as the operand of a unary \* operator that is evaluated (6.5.7).

``` c
#define MAX_MACHINE_NAME_LENGTH 64
char *get_machine_name(const char *path) {
  char *machine_name = malloc(MAX_MACHINE_NAME_LENGTH + 1);
  if (machine_name == NULL) {
    return NULL;
  }

  char *start = machine_name;
  while (*path != '\\') {       // Undefined Behavior, if \ not in path:
                                // dereferences pointer just beyond the string
    *machine_name++ = *path++;  // Can also overflow machine_name, if path is long
  }

  *machine_name = '\0';
  return start;
}

void f(void) {
  char *host = get_machine_name("foo");  // no '\'
  if (host == NULL) {
    // Handle Error
  }
  puts(host);
  free(host);
}
```

Cite: TS17961 5.22 \[invptr\] EXAMPLE 4, 6, 10, 12

Reviewers: svoboda

### 45\. Pointers that do not point into, or just beyond, the same array object are subtracted (6.5.7).

``` c
enum { SIZE = 32 };
 
void func(void) {
  int nums[SIZE];
  int end;
  int *next_num_ptr = nums;
  size_t free_elements;

  /* Increment next_num_ptr as array fills */

  free_elements = &end - next_num_ptr;  // Undefined Behavior
}
```

Cite: TS17961 5.36 \[ptrobj\] EXAMPLE,
CERT C Rule ARR36-C 1st NCCE 7.3.1

Reviewers: svoboda

### 46\. An array subscript is out of range, even if an object is apparently accessible with the given subscript (as in the lvalue expression a\[1\]\[7\] given the declaration int a\[4\]\[5\]) (6.5.7).

``` c
enum { COLS = 5, ROWS = 7 };
static int matrix[ROWS][COLS];

void init_matrix(int x) {
  for (size_t i = 0; i != COLS; ++i) {
    for (size_t j = 0; j != ROWS; ++j) {
      matrix[i][j] = x;  // Undefined Behavior, i and j swapped
    }
  }
}
```

Cite: TS17961 5.22 \[invptr\] EXAMPLE 8

Reviewers: svoboda

### 47\. The result of subtracting two pointers is not representable in an object of type ptrdiff\_t (6.5.7).

``` c
#include <assert.h>
#include <stdint.h>
#include <stdlib.h>
#include <stddef.h>

void func(void) {
  static_assert(SIZE_MAX > PTRDIFF_MAX);
  size_t size = (size_t)PTRDIFF_MAX + 1;
  char *x = malloc(size);  // Some implementations (e.g. glibc) always reject this size
  assert(x != NULL);
  char *start = x;
  char *too_far = x + size;
  ptrdiff_t too_big = too_far - start;  // Undefined Behavior
  free(x);
}
```

Reviewers: svoboda

### 48\. An expression is shifted by a negative number or by an amount greater than or equal to the width of the promoted expression (6.5.8).

``` c
void func(unsigned int ui_a, unsigned int ui_b) {
  unsigned int uresult1 = ui_a << ui_b;
  // Undefined Behavior if ui_b >= UINT_WIDTH
  unsigned int uresult2 = ui_a << -1; // Undefined Behavior
}
```

Cite: CERT C Rule INT35-C 1st NCCE 5.5.1, 2nd NCCE 5.5.3, 3rd NCCE 5.5.5

Reviewers: svoboda

### 49\. An expression having signed promoted type is left-shifted and either the value of the expression is negative or the result of shifting would not be representable in the promoted type (6.5.8).

``` c
#include <assert.h>
#include <limits.h>

void func(signed long si_a, signed long si_b, unsigned int ui_b) {
  assert(0 <= si_b && si_b < CHAR_BIT * sizeof(si_b));
  signed long result1;
  if (si_a > (LONG_MAX >> si_b)) {
    // Handle Error
  } else {
    result1 = si_a << si_b;           // Undefined Behavior if si_a < 0
  }

  assert(ui_b < CHAR_BIT * sizeof(ui_b));
  unsigned int uresult2 = -1 << ui_b; // Undefined Behavior, even if ui_b == 0
}
```

Cite: CERT C Rule INT32-C 6th NCCE 5.3.8.1,
CERT C Rule INT34-C 2nd NCCE 5.5.3

Reviewers: svoboda

### 50\. Pointers that do not point to the same aggregate or union (nor just beyond the same array object) are compared using relational operators (6.5.9).

``` c
struct {
  int x;
  int y;
} a, b;
if (&a.y < &b.y) {  // Undefined Behavior
  // ...
}
```

Reviewers: uecker, svoboda, j.myers

### 51\. An object is assigned to an inexactly overlapping object or to an exactly overlapping object with incompatible type (6.5.17.2).

``` c
struct S {
    unsigned char a[4];
};

union U {
    struct {
        unsigned char prefix;
        struct S s;
    } a;
    struct S b;
} u;
static_assert(offsetof(union U, a.s) < sizeof(struct S));

void func(void) {
  // Initialize u.a
  u.b = u.a.s; // Undefined Behavior
}
```

Cite: C23 s6.8.7.5 p4.

Reviewers: svoboda

### 52\. An expression that is required to be an integer constant expression does not have an integer type; has operands that are not integer constants, named constants, compound literal constants, enumeration constants, character constants, predefined constants, sizeof expressions whose results are integer constants, alignof expressions, or immediately-cast floating constants; or contains casts (outside operands to sizeof and alignof operators) other than conversions of arithmetic types to integer types (6.6).

Ghost UB [N3558](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3558.htm)

### 53\. A constant expression in an initializer is not, or does not evaluate to, one of the following: a named constant, a compound literal constant, an arithmetic constant expression, a null pointer constant, an address constant, or an address constant for a complete object type plus or minus an integer constant expression (6.6).

Ghost UB [N3558](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3558.htm)

### 54\. An arithmetic constant expression does not have arithmetic type; has operands that are not integer constants, floating constants, named and compound literal constants of arithmetic type, character constants, predefined constants, sizeof expressions whose results are integer constants, or alignof expressions; or contains casts (outside operands to sizeof or alignof operators) other than conversions of arithmetic types to arithmetic types (6.6).

Ghost UB [N3558](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3558.htm)

### 55\. The value of an object is accessed by an array-subscript \[\], member-access . or ->, address &, or indirection \* operator or a pointer cast in creating an address constant (6.6).

Ghost UB [N3558](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3558.htm)

### 56\. An identifier for an object is declared with no linkage and the type of the object is incomplete after its declarator, or after its init-declarator if it has an initializer (6.7).

Note: This UB has been eliminated by [N3244](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3244.pdf).

### 57\. A function is declared at block scope with an explicit storage-class specifier other than extern (6.7.2).

Note: This UB has been eliminated by [N3244](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3244.pdf).

### 58\. A structure or union is defined without any named members (including those specified indirectly via anonymous structures and unions) (6.7.3.2).

``` c
struct {
  int:3;    // Un-named bit-field
} myStruct; // Undefined Behavior
```

Reviewers: coates, svoboda

### 59\. An attempt is made to access, or generate a pointer to just past, a flexible array member of a structure when the referenced object provides no elements for that array (6.7.3.2).

``` c
#include <stdlib.h>

struct S {
  size_t len;
  char buf[];  // Flexible array member
};
static_assert(sizeof(struct S) == offsetof(struct S, buf));


const char *find(const struct S *s, int c) {
  const char *first = s->buf;
  const char *last = s->buf + s->len;

  do {
    if (*first == (char)c) {   // Undefined Behavior if s->len == 0
      return first;
    }
  } while (++first != last);
  return NULL;
}

void g(void) {
  struct S *s = malloc(sizeof(struct S));
  if (s == NULL) {
    // Handle Error
  }
  s->len = 0;
  find(s, 'a');
  free(s);
}
```

Cite: CERT C Rule ARR30-C 5th NCCE 7.1.10

Reviewers: svoboda

### 60\. When the complete type is needed, an incomplete structure or union type is not completed in the same scope by another declaration of the tag that defines the content (6.7.3.4).

Ghost UB [N3244](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3244.pdf)

### 61\. An attempt is made to modify an object defined with a const-qualified type through use of an lvalue with non-const-qualified type (6.7.4).

``` c
const int i = 42;
int *p = (int *)&i;
*p = 0;  // Undefined Behavior
```

Cite: CERT C Rule EXP40-C 1st NCCE 4.9.1

Reviewers: svoboda

### 62\. An attempt is made to refer to an object defined with a volatile-qualified type through use of an lvalue with non-volatile-qualified type (6.7.4).

``` c
volatile int i = 42;
int *p = (int *)&i;
int x = *p;  // Undefined Behavior
```

Cite: CERT C Rule EXP32-C 1st NCCE 4.2.1

Reviewers: svoboda

### 63\. The specification of a function type includes any type qualifiers (6.7.4).

``` c
typedef int fun_t(int);
const fun_t f;  // Undefined Behavior
```

Reviewers: uecker, svoboda, j.myers

### 64\. Two qualified types that are required to be compatible do not have the identically qualified version of a compatible type (6.7.4).

Ghost UB [N3484](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3484.pdf)

### 65\. An object which has been modified is accessed through a restrict-qualified pointer to a const-qualified type, or through a restrict-qualified pointer and another pointer that are not both based on the same object (6.7.4.2).

``` c
void f(int *restrict p, int *restrict q) {
    *p = 42;
    int x = *q;
}

void g(void) {
    int i = 0;
    f(&i, &i);  // Undefined Behavior
}
```

Cite: TS17961 5.33 \[restrict\] EXAMPLE 1, 2,
CERT C Rule EXP43-C 2st NCCE 4.11.2.1, 3rd NCCE 4.11.2.3, 5th NCCE 4.11.4.1

Reviewers: svoboda

### 66\. A restrict-qualified pointer is assigned a value based on another restricted pointer whose associated block neither began execution before the block associated with this pointer, nor ended before the assignment (6.7.4.2).

``` c
int *restrict a;
int *restrict b;
int c[2];

int main(void) {
  c[0] = 17;
  c[1] = 18;
  a = &c[0];
  b = &c[1];
  a = b;      // Undefined Behavior
  // ...
}
```

Cite: CERT C Rule EXP43-C 1st NCCE 4.11.1.1, 4th NCCE 4.11.3.1, 6th NCCE 4.11.5.1

Reviewers: svoboda

### 67\. A function with external linkage is declared with an inline function specifier, but is not also defined in the same translation unit (6.7.5).

``` c
extern inline int foo(int x);  // Undefined Behavior
```

Reviewers: svoboda, j.myers

### 68\. A function declared with a \_Noreturn function specifier returns to its caller (6.7.5).

``` c
_Noreturn void f(void) {
  return;  // Undefined Behavior at run-time
}
```

Reviewers: uecker, svoboda, j.myers

### 69\. The definition of an object has an alignment specifier and another declaration of that object has a different alignment specifier (6.7.6).

Note: This UB has been eliminated by [N3244](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3244.pdf).

### 70\. Declarations of an object in different translation units have different alignment specifiers (6.7.6).

``` c
// File: file1.c

alignas(16) int a;
```

``` c
// File: file2.c

alignas(32) extern int a; // Undefined Behavior
```

Reviewers: svoboda

### 71\. Two pointer types that are required to be compatible are not identically qualified, or are not pointers to compatible types (6.7.7.2).

Ghost UB [N3742](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3742.pdf)

### 72\. The size expression in an array declaration is not a constant expression and evaluates at program execution time to a nonpositive value (6.7.7.3).

``` c 
void func(int size) {
  // This creates a VLA if size > 0
  int arr[size];  // Undefined Behavior if size <= 0
  //  ... work with arr
}

int g(void) {
  func( getc(stdin)); // could be EOF (< 0)
  // ...
}
```

Reviewers: svoboda

### 73\. In a context requiring two array types to be compatible, they do not have compatible element types, or their size specifiers evaluate to unequal values (6.7.7.3).

``` c
void f(int n, int m) {
  int a[2][n];
  int (*p)[m] = a;  // Undefined Behavior if n != m
}

void g(void) {
  f(10, 15);
}
```

Cite: CERT C Rule EXP39-C 4th NCCE 4.8.7

Reviewers: svoboda

### 74\. A declaration of an array parameter includes the keyword static within the \[ and \] and the corresponding argument does not provide access to the first element of an array with at least the specified number of elements (6.7.7.4).

``` c
const int size = 5;

int average(int numbers[static size]) {
  int sum = 0;
  for (int i = 0; i < size; i++) {
    sum += numbers[i];
  }
  return sum / size;
}

int main(void) {
  int a[3] = { 4, 1002, 27 };
  int result = average(a);   // Undefined Behavior, array too small
  printf("Average is %d\n", result);
}
```

Reviewers: svoboda

### 75\. A storage-class specifier or type qualifier modifies the keyword void as a function parameter type list (6.7.7.4).

``` c
void f(const void);     // Undefined Behavior
void g(register void);  // Undefined Behavior
```

Reviewers: svoboda

### 76\. In a context requiring two function types to be compatible, they do not have compatible return types, or their parameters disagree in use of the ellipsis terminator or the number and type of parameters (after default argument promotion, when there is no parameter type list) (6.7.7.4).

Ghost UB [N3484](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3484.pdf)

### 77\. The value of an unnamed member of a structure or union is used (6.7.11).

Note: This UB has been eliminated by [N3245](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3245.pdf).

### 78\. The initializer for a scalar is neither a single expression, an empty initializer, nor a single expression enclosed in braces (6.7.11).

Note: This UB has been eliminated by [N3246](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3346.pdf).

### 79\. The initializer for a structure or union object is neither an initializer list nor a single expression that has compatible structure or union type (6.7.11).

Ghost UB [N3246](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3346.pdf)

### 80\. The initializer for an aggregate or union, other than an array initialized by a string literal, is not a brace-enclosed list of initializers for its elements or members (6.7.11).

``` c
struct P {
  int i1, i2;
};

struct P p = (struct P){1, 2};   // Undefined Behavior
int a[3]   = (int[3]){1, 2, 3};  // Undefined Behavior
char s[]   = ("abc");            // Undefined Behavior
```

Reviewers: svoboda

Note: This UB has been eliminated by [N3346](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3346.pdf).

### 81\. A function definition that does not have the asserted property is called by a function declaration or a function pointer with a type that has the unsequenced or reproducible attribute (6.7.13.8).

``` c
void adjust(unsigned *restrict x, unsigned *restrict y) [[reproducible]] {
  *x -= 3;  // Undefined Behavior, not reproducible
  *y += 2;  // Undefined Behavior, not reproducible
}
```

Cite: CERT C Rule DCL42-C 1st NCCE

Reviewers: svoboda

### 82\. An identifier with external linkage is used, but in the program there does not exist exactly one external definition for the identifier, or the identifier is not used and there exist multiple external definitions for the identifier (6.9).

``` c
extern int x;

x = 3;   // Undefined Behavior if x is never defined
printf("x is %d!\n", x);
```

Reviewers: svoboda

### 83\. A function that accepts a variable number of arguments is defined without a parameter type list that ends with the ellipsis notation (6.9.2).

Ghost UB [N3842](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3842.pdf)

### 84\. The } that terminates a function is reached, and the value of the function call is used by the caller (6.9.2).

``` c
#include <string.h>
#include <stdio.h>

int checkpass(const char *password) {
  if (strcmp(password, "pass") == 0) {
    return 1;
  }
  // Undefined Behavior, no return value
}

void func(const char *userinput) {
  if (checkpass(userinput)) {
    printf("Success\n");
  }
}
```

Cite: CERT C Rule MSC37-C 1st NCCE 15.4.1, 2nd NCCE 15.4.3, 3rd NCCE 15.4.3.1

Reviewers: svoboda

### 85\. An identifier for an object with internal linkage and an incomplete type is declared with a tentative definition (6.9.3).

Note: This UB has been eliminated by [N3347](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3347.pdf).

### 86\. A non-directive preprocessing directive is executed (6.10).

``` c
# 1234
// Undefined Behavior
```

Reviewers: svoboda

### 87\. The token defined is generated during the expansion of a #if or #elif preprocessing directive, or the use of the defined unary operator does not match one of the two specified forms prior to macro replacement (6.10.2).

``` c
#define FOO 1

#define concat(uc1, uc2) uc1##uc2

#if concat(def, ined) FOO
// Undefined Behavior
  // ...
#endif
```

Reviewers: svoboda

### 88\. The #include preprocessing directive that results after expansion does not match one of the two header name forms (6.10.3).

``` c
// File: config.h
#define VALUE 42
```

``` c
// File: main.c
// Note: Compiles on Clang 15, but not newer versions.

#include <stdio.h>

#define HEADER "config.h" ".bak"
#include HEADER
// Undefined Behavior: expands to  #include "config.h" ".bak"

int main(void) {
    printf("%d\n", VALUE);
}
```

Reviewers: svoboda

### 89\. The #embed preprocessing directive that results after expansion does not match any of the name forms (6.10.4).

``` c
#include <stdio.h>

#define RESOURCE "a\"b.bin"

static const unsigned char data[] = {
#embed RESOURCE    // Undefined Behavior: matches neither <...> nor "..." form
};

int main(void) {
    printf("%zu bytes: %.*s\n", sizeof data, (int)sizeof data, (const char *)data);
}
```

Reviewers: svoboda

### 90\. The character sequence in an #include preprocessing directive does not start with a letter (6.10.3).

``` c
#include "2file.h"
// Undefined Behavior
```

Reviewers: svoboda

### 91\. The character sequence in an #embed preprocessing directive does not start with a letter (6.10.4).

``` c
// Embed a text file and manually append a null-terminator
const char message[] = {
#embed "123message.txt" suffix(,) // Undefined Behavior
'\0'
};
```

Reviewers: svoboda

### 92\. There are sequences of preprocessing tokens within the list of macro arguments that would otherwise act as preprocessing directives (6.10.5).

``` c
#include <stdlib.h>
#include <string.h>

void func(const char *src) {
  // Validate the source string; calculate size
  char *dest = malloc(24);
  if (dest == NULL) {
    // Handle Error
  }
  memcpy(dest, src,
    #ifdef PLATFORM1
      12  // Undefined Behavior, if memcpy() defined as macro
    #else
      24
    #endif
  );
  // ...
  free(dest);
}
```

Cite: CERT C Rule PRE32-C 1st NCCE 2.3.1

Reviewers: svoboda

### 93\. The result of the preprocessing operator # is not a valid character string literal (6.10.5.3).

``` c
#define s(x) #x
char *x = s(\);  // Undefined Behavior, "\" is not a valid string literal
```

Reviewers: svoboda, UBSG

### 94\. The result of the preprocessing operator ## is not a valid preprocessing token (6.10.5.4).

``` c
// Note: Compiles with clang-15 -std=c2x -fms-extensions -Wno-error=invalid-token-paste

// ## tries to glue '.' and the member name into one token.
#define GET(obj, member) obj.##member

struct point { int x, y; };
struct point p = { 3, 4 };
printf("x = %d, y = %d\n", GET(p, x), GET(p, y)); // Undefined Behavior
// ".x" and ".y" are not valid preprocessing tokens.
```

Reviewers: svoboda

### 95\. The #line preprocessing directive that results after expansion does not match one of the two well-defined forms, or its digit sequence specifies zero or a number greater than 2147483647 (6.10.6).

``` c
#line 10000000000
// Undefined Behavior, > 2^31 - 1
```

Reviewers: svoboda

### 96\. A non-STDC #pragma preprocessing directive that is documented as causing translation failure or some other form of undefined behavior is encountered (6.10.8).

``` c
#pragma options align=foobar
// Undefined Behavior with GCC on Darwin platforms (i.e. MacOS). See
// https://gcc.gnu.org/onlinedocs/gcc/Darwin-Pragmas.html
```

Reviewers: svoboda

### 97\. A #pragma STDC preprocessing directive does not match one of the well-defined forms (6.10.8).

``` c
#pragma STDC FP_CONTRACT FOOBAR
// Undefined Behavior
```

Reviewers: svoboda

### 98\. The name of a predefined macro, or the identifier defined, is the subject of a #define or #undef preprocessing directive (6.10.10).

``` c
#define __FILE__ source.c
// Undefined Behavior
```

Reviewers: svoboda

### 99\. An attempt is made to copy an object to an overlapping object by use of a library function, other than as explicitly allowed (e.g., memmove) (Clause 7).

``` c
#include <string.h>

void func(void) {
  char c_str[]= "test string";
  char *ptr1 = c_str;
  char *ptr2;

  ptr2 = ptr1 + 3;
  memcpy(ptr2, ptr1, 6);  // Undefined Behavior because of overlapping objects
}
```

Cite: CERT C Rule EXP43-C 4th NCCE 4.11.3.1

Reviewers: svoboda

### 100\. A file with the same name as one of the standard headers, not provided as part of the implementation, is placed in any of the standard places that are searched for included source files (7.1.2).

``` c
#include <stdio.h>
// Undefined Behavior if a non-standard stdio.h exists in include path
```

Cite: CERT C Rec PRE04-C 1st NCCE

Reviewers: svoboda

### 101\. A header is included within an external declaration or definition (7.1.2).

``` c
struct st {
  int s;
#include <stdio.h>
// Undefined Behavior
};
```

Reviewers: svoboda

### 102\. A function, object, type, or macro that is specified as being declared or defined by some standard header is used before any header that declares or defines it is included (7.1.2).

``` c
extern double sin(double);

double f(double x) {
  return sin(x);
}

#include <math.h>
// Undefined Behavior, sin() already used
```

Reviewers: svoboda

### 103\. A standard header is included while a macro is defined with the same name as a keyword (7.1.2).

``` c
#define unsigned
#include <stdint.h>
// Undefined behavior
#undef unsigned

#include <stdio.h>

int main(void) {
  uint32_t x = 0;
  x = x - 1;
  puts(x > 0 ? "uint32_t is unsigned" : "uint32_t is signed!");
}
```

Reviewers: svoboda

### 104\. The program attempts to declare a library function itself, rather than via a standard header, but the declaration does not have external linkage (7.1.2).

``` c
#include <stddef.h>
// For size_t; does not declare malloc()

static void *malloc(size_t nbytes); // Undefined Behavior
```

Cite: CERT C Rule DCL37-C 4th NCCE 3.4.7

Reviewers: svoboda

### 105\. The program declares or defines a reserved identifier, other than as allowed by 7.1.4 (7.1.3).

``` c
// Identifiers that begin with _ are reserved at file scope.
static const unsigned int _max_limit = 1024; // Undefined Behavior
unsigned int _limit = 100; // Undefined Behavior
struct _data; // Undefined Behavior

/* Identifiers that begin with __ or _ followed by an uppercase letter
   are reserved for any use. */
unsigned int getValue(unsigned int __count) { // Undefined Behavior
  static unsigned int _CallCount; // Undefined Behavior
  _CallCount++;
  return __count < _limit ? __count : _limit;
}
```

Cite: TS17961 5.44 \[resident\] EXAMPLE 1, 2, 4, 6, 8

Reviewers: svoboda, chrisbazley

### 106\. The program removes the definition of a macro whose name begins with an underscore and either an uppercase letter or another underscore (7.1.3).

``` c
#undef _IOFBF
// Undefined Behavior
```

Reviewers: svoboda

### 107\. An argument to a library function has an invalid value or a type not expected by a function with a variable number of arguments (7.1.4).

``` c
#include <stdio.h>

printf("Hello, %s!\n", 123);  // Undefined Behavior
```

Reviewers: svoboda, j.myers

### 108\. The pointer passed to a library function array parameter does not have a value such that all address computations and object accesses are valid (7.1.4).

``` c
void f1(size_t nchars) {
  char *p = malloc(nchars);
  if (nchars == SIZE_MAX) {
    // Handle Error
  }
  const size_t n = nchars + 1;
  if (p) {
    memset(p, 0, n); // Undefined Behavior, 1-byte buffer overflow
    // ...
  }
}
```

Cite: TS17961 5.20 \[libptr\] EXAMPLE 1, 2, 3, 4, 5.22 \[invptr\] EXAMPLE 13, 5.31 \[nonnullcs\] EXAMPLE 2, 5.37 \[taintstrcpy\] EXAMPLE, 5.40 \[taintformatio\] EXAMPLE 2

Reviewers: svoboda

### 109\. The macro definition of assert is suppressed to access an actual function (7.2).

``` c
#include <assert.h>

typedef void (*handler_type)(int);

void execute_handler(handler_type handler, int value) {
  handler(value);
}

void func(int e) {
  execute_handler(&(assert), e < 0);  // Undefined Behavior
}
```

Cite: CERT C Rule MSC38-C 1st NCCE 15.5.1

Reviewers: svoboda

### 110\. The argument to the assert macro does not have a scalar type (7.2).

``` c
#include <assert.h>

struct {
  int x;
  int y;
} s;
assert(s);  // Undefined Behavior
```

Reviewers: svoboda

### 111\. The CX\_LIMITED\_RANGE, FENV\_ACCESS, or FP\_CONTRACT pragma is used in any context other than outside all external declarations or preceding all explicit declarations and statements inside a compound statement (7.3.4, 7.6.2, 7.12.3).

``` c
void f(void) {
  float a = 4.0 / 7;

  #pragma STDC FP_CONTRACT OFF
  // Undefined Behavior

  a *= 7;
  printf("A is %f\n", a);
}
```

Reviewers: svoboda

### 112\. The value of an argument to a character handling function is neither equal to the value of EOF nor representable as an unsigned char (7.4).

``` c
void count_preceding_whitespace(const char *s) {
  const char *t = s;
  size_t length = strlen(s) + 1;

  while (isspace(*t) && (t - s < length)) {  // Undefined Behavior, if char is signed and *t = -2
    ++t;
  }

  int c = EOF == -1 ? -2 : -1;
  int result = isspace(c);                    // Undefined Behavior
}
```

Cite: TS17961 5.32 \[chrsgnext\] EXAMPLE

Reviewers: svoboda

### 113\. A macro definition of errno is suppressed to access an actual object, or the program defines an identifier with the name errno (7.5).

``` c
extern int errno;  // Undefined Behavior
```

Cite: TS17961 5.44 \[resident\] EXAMPLE 1,
CERT C Rule MSC38-C 2nd NCCE 15.5.3

Reviewers: svoboda

### 114\. Part of the program tests floating-point status flags, sets floating-point control modes, or runs under non-default mode settings, but was translated with the state for the FENV\_ACCESS pragma "off" (7.6.2).

``` c
#pragma STDC FENV_ACCESS OFF

int set_excepts;
set_excepts = fetestexcept(FE_INVALID); // Undefined Behavior
if (set_excepts & FE_INVALID) {         // Assumes platform supports FE_INVALID
  puts("INVALID");
}
```

Reviewers: svoboda

### 115\. The exception-mask argument for one of the functions that provide access to the floating-point status flags has a nonzero value not obtained by bitwise OR of the floating-point exception macros (7.6.5).

``` c
#pragma STDC FENV_ACCESS ON
fetestexcept(~FE_ALL_EXCEPT);  // Undefined Behavior, no floating-point exception macros
```

Reviewers: svoboda

### 116\. The fesetexceptflag function is used to set floating-point status flags that were not specified in the call to the fegetexceptflag function that provided the value of the corresponding fexcept\_t object (7.6.5.6).

``` c
#pragma STDC FENV_ACCESS ON

fexcept_t excepts;
if (fegetexceptflag(&excepts, FE_INVALID) == 0) {
  fesetexceptflag(&excepts, FE_DIVBYZERO);  // Undefined Behavior
}
```

Reviewers: svoboda

### 117\. The argument to fesetenv or feupdateenv is neither an object set by a call to fegetenv or feholdexcept, nor is it an environment macro (7.6.7.4, 7.6.7.5).

``` c
#pragma STDC FENV_ACCESS ON

fenv_t fenv;
fesetenv(&fenv);
// Undefined Behavior, fenv not initialized
```

Reviewers: svoboda

### 118\. The value of the result of an integer arithmetic or conversion function cannot be represented (7.8.3.1, 7.8.3.2, 7.8.3.3, 7.8.3.4, 7.24.7.1, 7.24.7.2, 7.24.2).

``` c
intmax_t x = INTMAX_MIN;
intmax_t px = imaxabs(x);  // Undefined Behavior
```

Reviewers: svoboda

### 119\. The program modifies the string pointed to by the value returned by the setlocale function (7.11.2).

``` c
void f1(void) {
  char *locale = setlocale(LC_ALL, NULL);
  if (locale == NULL) {
    return;
  }

  char *cats[8];
  char *sep = locale;
  cats[0] = locale;

  for (int i = 1; i < 8 && (sep = strstr(sep, ":")) != NULL; ++i) {
    *sep = '\0';   // Undefined Behavior
    cats[i] = ++sep;
  }
}
```

Cite: TS17961 5.29 \[libmod\] EXAMPLE 1

Reviewers: svoboda

### 120\. A pointer returned by the setlocale function is used after a subsequent call to the function, or after the calling thread has exited (7.11.2).

``` c
#include <assert.h>
#include <string.h>
#include <locale.h>

char *locale1 = setlocale(LC_ALL, "");
assert(locale1);

// ...

char *locale2 = setlocale(LC_ALL, "");
int size = strlen(locale1);  // Undefined Behavior
```

Reviewers: svoboda, j.myers

### 121\. The program modifies the structure pointed to by the value returned by the localeconv function (7.11.3.1).

``` c
void f2(void) {
  struct lconv *conv = localeconv();
  if ('\0' == conv->decimal_point[0]) {
    conv->decimal_point = ".";   // Undefined Behavior
  }
  if ('\0' == conv->thousands_sep[0]) {
    conv->thousands_sep = ",";   // Undefined Behavior
  }
}
```

Cite: TS17961 5.29 \[libmod\] EXAMPLE 2

Reviewers: svoboda

### 122\. A macro definition of math\_errhandling is suppressed or the program defines an identifier with the name math\_errhandling (7.12).

``` c
int math_errhandling;  // Undefined Behavior
```

Reviewers: svoboda

### 123\. An argument to a floating-point classification or comparison macro is not of real floating type (7.12.4, 7.12.18).

``` c
#include <math.h>
#include <complex.h>

double complex p = CMPLX( 2, 3); // 2 + 3i
if (isfinite(p)) {  // Undefined Behavior
  // ...
}
```

Reviewers: svoboda

### 124\. A macro definition of setjmp is suppressed to access an actual function, or the program defines an external identifier with the name setjmp (7.13).

``` c
int setjmp(char *foo);  // Undefined Behavior
```

Reviewers: svoboda, j.myers

### 125\. An invocation of the setjmp macro occurs other than in an allowed context (7.13.3.1).

``` c
jmp_buf buf;

void g(void);

void f(void) {
  int i = setjmp(buf);  // Undefined Behavior
  if (i == 0) {
    g();
  } else {
    // longjmp was invoked
  }
}

void g(void) {
  // ...
  longjmp(buf, 1);
}
```

Cite: CERT C Rec MSC22-C 1st NCCE

Reviewers: svoboda

### 126\. The longjmp function is invoked to restore a nonexistent environment (7.13.3.1).

``` c
#include <setjmp.h>
#include <stdio.h>

static jmp_buf buf;

static void g(void) {
  if (setjmp(buf) == 0) {
    printf("setjmp() invoked\n");
  } else {
    printf("longjmp() invoked\n");
  }
}

int main(void) {
  g();
  longjmp(buf, 1);   // Undefined Behavior, g() has already returned
}
```

Cite: CERT C Rec MSC22-C,2nd NCCE

Reviewers: svoboda

### 127\. After a longjmp, there is an attempt to access the value of an object of automatic storage duration that does not have volatile-qualified type, local to the function containing the invocation of the corresponding setjmp macro, that was changed between the setjmp invocation and longjmp call (7.13.2.1).

``` c
jmp_buf buf;

void g(void);

void f(void) {
  int i = 0;
  if (setjmp(buf) != 0) {
    printf("%i\n", i);      // Undefined Behavior
    // ...
    return;
  }
  i = 2;
  g();
}

void g(void) {
  // ...
  longjmp(buf, 1);
}
```

Cite: CERT C Rec MSC22-C 3rd NCCE

Reviewers: svoboda

### 128\. The program specifies an invalid pointer to a signal handler function (7.14.2.1).

``` c
#include <signal.h>

// Note: A null pointer might be equal to SIG_DFL, which is valid.
signal(SIGFPE, (void (*)(int))12);  // Undefined Behavior, not a pointer to a function
```

Reviewers: svoboda

### 129\. A signal handler returns when the signal corresponded to a computational exception (7.14.2.1).

``` c
#include <signal.h>

void sighandle(int s) {
  // Undefined Behavior, normal return on a computational exception
}

int main(void) {
  if (signal(SIGFPE, sighandle) == SIG_ERR) {
    // Handle Error
  }
  raise(SIGFPE);  // Avoids an actual division by zero, which would be UB#41
  return 0;
}
```

Cite: CERT C Rule: SIG35-C, 1st NCCE

Reviewers: svoboda

### 130\. A signal handler called in response to SIGFPE, SIGILL, SIGSEGV, or any other implementation-defined value corresponding to a computational exception returns (7.14.2.1).

See UB#129.

Cite: CERT C Rule SIG35-C 1st NCCE 12.4.1

Reviewers: svoboda

### 131\. A signal occurs as the result of calling the abort or raise function, and the signal handler calls the raise function (7.14.2.1).

``` c
void term_handler(int signum) {
  // SIGTERM handling specific ...
}

void int_handler(int signum) {
  // SIGINT handling specific ...
  if (raise(SIGTERM) != 0) {   // Undefined Behavior
    // Handle Error
  }
}

int main(void) {
  if (signal(SIGTERM, term_handler) == SIG_ERR) {
    // Handle Error
  }
  if (signal(SIGINT, int_handler) == SIG_ERR) {
    // Handle Error
  }

  // Program code ...

  if (raise(SIGINT) != 0) {
    // Handle Error
  }

  // More code ...

  return EXIT_SUCCESS;
}
```

Cite: TS17961 5.5 \[asyncsig\] EXAMPLE 2,
CERT C Rule SIG30-C 3rd NCCE 12.1.5

Reviewers: svoboda

### 132\. A signal occurs other than as the result of calling the abort or raise function, and the signal handler refers to an object with static or thread storage duration that is not a lock-free atomic object other than by assigning a value to an object declared as volatile sig\_atomic\_t, or calls any function in the standard library other than the abort function, the \_Exit function, the quick\_exit function, the functions in \<stdatomic.h> (except where explicitly stated otherwise) when the atomic arguments are lock-free, the atomic\_is\_lock\_free function with any atomic argument, or the signal function (for the same signal number) (7.14.2.1).

``` c
#define MAX_MSG_SIZE 24
char *err_msg;

void handler(int signum) {
  if ((strcpy(err_msg, "SIGINT detected.")) == err_msg){ // Undefined Behavior
    // ...
  }
}

int main(void) {
  signal(SIGINT, handler);

  err_msg = malloc(MAX_MSG_SIZE);
  if (err_msg == NULL) {
    // Handle Error
  }
  if ((strcpy(err_msg, "No errors yet.")) == err_msg) {
    // ...
  }

  // Main code loop ...

  return EXIT_SUCCESS;
}
```

Cite: TS17961 5.3 \[accsig\] EXAMPLE, 5.5 \[asyncsig\] EXAMPLE 1, 3

Reviewers: svoboda

### 133\. The value of errno is referred to after a signal occurred other than as the result of calling the abort or raise function and the corresponding signal handler obtained a SIG\_ERR return from a call to the signal function (7.14.2.1).

``` c
#include <signal.h>
#include <stdlib.h>
#include <stdio.h>
#include <errno.h>

typedef void (*pfv)(int);

void handler(int signum) {
  pfv old_handler = signal(signum, SIG_DFL);
  if (old_handler == SIG_ERR) {
    if (errno != 0) {  // Undefined Behavior
      // ...
    }
    // Handle Error
  }
}

int main(void) {
  pfv old_handler = signal(SIGINT, handler);
  if (old_handler == SIG_ERR) {
    perror("SIGINT handler");
    // Handle Error
  }

  // Main code loop

  return EXIT_SUCCESS;
}
```

Cite: CERT C Rule ERR32-C 1st NCCE 13.2.1

Reviewers: svoboda

### 134\. A signal is generated by an asynchronous signal handler (7.14.2.1).

``` c
#include <signal.h>

void handler(int signum) {
  raise(SIGTERM);  // Undefined Behavior
}

int main(void) {
  if (signal(SIGINT, handler) == SIG_ERR) {
    // Handle Error
  }
  // ... Wait for signal
}
```

Cite: CERT C Rule SIG30-C 2nd NCCE 12.1.3

Reviewers: svoboda

### 135\. The signal function is used in a multi-threaded program (7.14.2.1).

``` c
#include <signal.h>
#include <stdatomic.h>
#include <stddef.h>
#include <threads.h>

static_assert(ATOMIC_INT_LOCK_FREE == 2);
atomic_int flag = 0;

void handler(int signum) {
  flag = 1;
}

// Runs until user sends SIGINT
int func(void *data) {
  while (!flag) {
    // ...
  }
  return 0;
}

int main(void) {
  thrd_t tid;
  if (thrd_success != thrd_create(&tid, func, NULL)) {
    // Handle Error
  }

  signal(SIGINT, handler);  // Undefined Behavior
  // ...
  return 0;
}
```

Cite: CERT C Rule CON37-C 1st NCCE 14.8.1

Reviewers: svoboda

### 136\. A function with a variable number of arguments attempts to access its varying arguments other than through a properly declared and initialized va\_list object, or before the va\_start macro is invoked (7.16, 7.16.2.2, 7.16.2.5).

``` c
#include <stdio.h>
#include <stdarg.h>

void f(int last, ...) {
  va_list args;
  int number = va_arg(args, int);  // Undefined Behavior
  va_start( args, last);           // Oops, should precede va_args!
  printf("The number is %d\n", number);
  va_end(args);
}

int main(void) {
  f(1, 2, 3);
  return 0;
}
```

Reviewers: svoboda, j.myers

### 137\. The macro va\_arg is invoked using the parameter ap that was passed to a function that invoked the macro va\_arg with the same parameter (7.16).

``` c
#include <stdio.h>
#include <stdarg.h>

void g(va_list args) {
  int number = va_arg(args, int);
  printf("The first variadic number is %d\n", number);
}

void f(int last, ...) {
  va_list args;
  va_start( args, last);
  g(args);
  int number = va_arg(args, int);  // Undefined Behavior
  printf("The next variadic number is %d\n", number);
  va_end(args);
}

int main(void) {
  f(1, 2, 3);
  return 0;
}
```

Reviewers: svoboda, j.myers

### 138\. A macro definition of va\_start, va\_arg, va\_copy, or va\_end is suppressed to access an actual function, or the program defines an external identifier with the name va\_copy or va\_end (7.16.2).

``` c
// Undefined Behavior
#undef va_end

int va_end(void) {
  return 123;
}
```

Reviewers: svoboda

### 139\. The va\_start or va\_copy macro is invoked without a corresponding invocation of the va\_end macro in the same function, or vice versa (7.16.2, 7.16.2.3, 7.16.2.4, 7.16.2.5).

``` c
void f(int last, ...) {
  va_list args;
  va_start( args, last);
  // Undefined Behavior, missing va_end(args)
}
```

Reviewers: svoboda, j.myers

### 140\. The va\_arg macro is invoked when there is no actual next argument, or with a specified type that is not compatible with the promoted type of the actual next argument, with certain exceptions (7.16.2.2).

``` c
enum { va_eol = -1 };

unsigned int average(int first, ...) {
  unsigned int count = 0;
  unsigned int sum = 0;
  int i = first;
  va_list args;

  va_start(args, first);

  while (i != va_eol) {
    sum += i;
    count++;
    i = va_arg(args, int);
  }

  va_end(args);
  return(count ? (sum / count) : 0);
}


int avg = average(1, 4, 6, 4, 1); // Undefined Behavior
```

Cite: CERT C Rec DCL10-C 1st NCCE, 
CERT C Rule MSC39-C 1st NCCE 15.6.1

Reviewers: svoboda

### 141\. The type parameter to the va\_arg macro does not name an object type (7.16.2.2).

``` c
// Note: Compiles on GCC 11, but not with newer versions of GCC or Clang

#include <stdarg.h>
#include <stdio.h>

typedef int func_t(void);                // a function type, not an object type

static int seven(void) { return 7; }

static void f(int count, ...) {
  va_list ap;
  va_start(ap, count);

  int (*p)(void) = va_arg(ap, func_t);   // Undefined Behavior: func_t not an object type

  printf("p == seven: %d\n", p == seven);
  printf("next int:   %d\n", va_arg(ap, int));
  va_end(ap);
}

int main(void) {
  f(2, seven, 42);
  return 0;
}
```

Reviewers: svoboda

### 142\. Using a null pointer constant in form of an integer expression as an argument to a ... function and then interpreting it as a void \* or char \* (7.16.2.2).

``` c
#include <stdarg.h>
#include <stdio.h>
#include <assert.h>

int print_string(va_list *ap) {
  
  char* name = va_arg(*ap, char*);  // Undefined Behavior
                                    // if next arg is (int) 0

  if (name != NULL) {
    printf("Name: %s\n", name);
    return 1;
  }
  printf("No more names\n");
  return 0;
}

int print_names(int first, ...) {
  va_list ap;
  va_start(ap);
  while (print_string(&ap)) {}
  va_end(ap);
  return 1;
}

void func() {
  print_names( 123, "Tom", "Dick", "Harry", (int) 0); // Creates Undefined Behavior
}
```

Cite: CERT C Rec DCL10-C 1st NCCE,
CERT C Rule MSC39-C 1st NCCE 15.6.1

Reviewers: svoboda

### 143\. The va\_copy or va\_start macro is invoked to initialize a va\_list that was previously initialized by either macro without an intervening invocation of the va\_end macro for the same va\_list (7.16.2.3, 7.16.2.5).

``` c
#include <stdarg.h>

void f(int last, ...) {
  va_list args;
  va_start( args, last);
  va_start( args, last);   // Undefined Behavior
  va_end(args);
}
```

Reviewers: svoboda, j.myers

### 144\. The va\_start macro is invoked with additional arguments that include unbalanced parentheses, or unrecognized preprocessing tokens (7.16.2.5).

``` c
#include <stdio.h>
#include <stdarg.h>

static int sum(int count, ...)
{
  va_list ap;
  va_start(ap, 1.2.3 @);   // Undefined Behavior: 1.2.3 and @ are not valid tokens.
  int total = 0;
  for (int i = 0; i < count; i++) {
    total += va_arg(ap, int);
  }
  va_end(ap);
  return total;
}

void func(void) {
  printf("sum = %d\n", sum(3, 10, 20, 12));
}
```

Reviewers: svoboda

### 145\. The macro definition of a generic function is suppressed to access an actual function (7.17.1, 7.18).

``` c
#include <stdbit.h>

#undef stdc_has_single_bit

bool f(unsigned int x) {
    return (stdc_has_single_bit)(x);  // Undefined Behavior
}
```

Reviewers: svoboda

### 146\. The type parameter of an offsetof macro defines a new type (7.21).

``` c
offsetof(struct S { int member; }, member);  // Undefined Behavior
```

Note: j.myers says:

    This was meant to be for a structure or union defined in offsetof, and also note that the entry in C23 Annex J was a mistake (Annex J not updated to reflect the resolution to CD2 DE-137), I fixed it to reflect the correct UB in commit 486be7314de9a103179134a0c469ee3689f8b641.

Reviewers: svoboda

### 147\. When program execution reaches an unreachable() macro invocation (7.21.2).

``` c
if (x == 0) {
  unreachable(); // Undefined Behavior
}
```

Reviewers: svoboda

### 148\. Arbitrarily copying or changing the bytes of or copying from a non-null pointer into a nullptr\_t object and then reading that object (7.21.3).

``` c
int i = 1;
void *pi = &i;
nullptr_t n = nullptr;
memcpy(&n, &pi, sizeof(n));
pi = n; // Undefined Behavior
```

Reviewers: svoboda

### 149\. The member-designator parameter of an offsetof macro is an invalid right operand of the . operator for the type parameter, or designates a bit-field (7.21).

``` c
// Note: This will only compile on a hypothetical platform 
// that allows invalid member-designator parameters in offset macros:

typedef struct st {
  int num1;
  int num2;
} binary_s;

size_t z = offsetof( binary_s, num3);   // Undefined Behavior, should be num2
```

Reviewers: svoboda, myers

### 150\. The argument in an instance of one of the integer-constant macros is not a decimal, octal, or hexadecimal constant, or it has a value that exceeds the limits for the corresponding type (7.22.5).

``` c
static_assert(8 == sizeof(uint_least8_t) * CHAR_BIT);
unsigned char i = UINT8_C(0x123); // Undefined Behavior, depends on uint_least8_t
```

Reviewers: svoboda, j.myers

### 151\. A byte input/output function is applied to a wide-oriented stream, or a wide character input/output function is applied to a byte-oriented stream (7.23.2).

``` c
#include <stdlib.h>
#include <stdio.h>
#include <wchar.h>

int main(void) {
  FILE *in = fopen("foo.txt", "r");
  if (in == NULL) {puts("Can't open file\n"); abort();}
  
  wchar_t wide_line[80];
  if (fgetws(wide_line, sizeof(wide_line) / sizeof(wchar_t), in) != NULL) {
      // The stream is now oriented for wide characters
    wprintf(L"The first line is: %ls", wide_line);
    // stdio is also now oriented for wide characters
  }
  char line[80];
  if (fgets(line, sizeof(line), in) != NULL) {  // Undefined Behavior
    printf("The second line is: %s", line);     // Undefined Behavior
  }
  
  return 0;
}
```

Reviewers: svoboda

### 152\. Use is made of any portion of a file beyond the most recent wide character written to a wide-oriented stream (7.23.2).

Note: This UB has been eliminated by [N3064](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3064.pdf).

### 153\. The value of a pointer to a FILE object is used after the associated file is closed (7.23.3).

``` c
#include <stdio.h>

int close_stdout(void) {
  if (fclose(stdout) == EOF) {
    return -1;
  }

  printf("stdout successfully closed.\n");  // Undefined Behavior
  return 0;
}
```

Cite: CERT C Rule FIO46-C 1st NCCE 10.12.1

Reviewers: svoboda

### 154\. The stream for the fflush function points to an input stream or to an update stream in which the most recent operation was input (7.23.5.2).

``` c
FILE *f = fopen("foo", "r");
if (f == NULL) {puts("Can't open foo\n"); abort();}
fflush(f);  // Undefined Behavior
```

Reviewers: svoboda, j.myers

### 155\. The string pointed to by the mode argument in a call to the fopen function does not exactly match one of the specified character sequences (7.23.5.3).

``` c
FILE *f = fopen("foo", "read");  // Undefined Behavior
```

Reviewers: svoboda, j.myers

### 156\. An output operation on an update stream is followed by an input operation without an intervening call to the fflush function or a file positioning function, or an input operation on an update stream is followed by an output operation with an intervening call to a file positioning function (7.23.5.3).

``` c
void f(const char *filename, char append_data[BUFSIZ]) {
  char data[BUFSIZ];
  FILE *file;

  file = fopen(filename, "a+");
  if (file == NULL) {puts("Can't open file\n"); abort();}
  if (fwrite(append_data, sizeof(char), BUFSIZ, file) != BUFSIZ) {
    // ...
  }
  if (fread(data, sizeof(char), BUFSIZ, file) != 0) {  // Undefined Behavior
    // ...
  }
  
  fclose(file);
}
```

Cite: TS17961 5.27 \[ioileave\] EXAMPLE

Reviewers: svoboda

### 157\. An attempt is made to use the contents of the array that was supplied in a call to the setvbuf function (7.23.5.6).

``` c
#include <stdio.h>

#define SIZE 1024
char buf[SIZE];
FILE *file = fopen("foo", "r");
if (file == NULL ||
    setvbuf(file, buf, _IOFBF, SIZE) != 0) {
  // Handle Error
}
// ...
putchar(buf[0]);  // Undefined Behavior
```

Reviewers: svoboda, j.myers, chrisbazley

### 158\. There are insufficient arguments for the format in a call to one of the formatted input/output functions, or an argument does not have an appropriate type (7.23.6.2, 7.23.6.3, 7.31.2.2, 7.31.2.3).

``` c
void f(void) {
  const char *error_msg = "Resource not available to user.";
  int error_type = 3;
  // ...
  printf("Error (type %s): %d\n", error_type, error_msg);  // Undefined Behavior
}
```

Cite: TS17961 5.45 \[invfmtstr\] EXAMPLE, CERT C Rec DCL10-C 2nd NCCE

Reviewers: svoboda

### 159\. The format in a call to one of the formatted input/output functions or to the strftime or wcsftime function is not a valid multibyte character sequence that begins and ends in its initial shift state (7.23.6.2, 7.23.6.3, 7.29.3.6, 7.31.2.2, 7.31.2.3, 7.31.5.1).

``` c
#include <stdio.h>
#include <locale.h>

if (setlocale(LC_ALL, "C.UTF-8") != NULL) {  // Locale name is platform-specific
  // In UTF-8: the Euro symbol == '€' == U+20AC == \xE2 \x82 \xAC == \342 \202 \254
  const char s[] = {'\xE2', '\0'};  // invalid UTF-8
  printf(s);   // Undefined Behavior in UTF-8 locale
}
```

Reviewers: svoboda, UBSG, j.myers

### 160\. In a call to one of the formatted output functions, a precision appears with a conversion specifier other than those described (7.23.6.2, 7.31.2.2).

``` c
void f(char c) {
  printf("%.3c", c);  // Undefined Behavior
}
```

Reviewers: svoboda, j.myers

### 161\. A conversion specification for a formatted output function uses an asterisk to denote an argument-supplied field width or precision, but the corresponding argument is not provided (7.23.6.2, 7.31.2.2).

``` c
printf("%*d");  // Undefined Behavior, no argument for the field width
```

Reviewers: svoboda

### 162\. A conversion specification for a formatted output function uses a # or 0 flag with a conversion specifier other than those described (7.23.6.2, 7.31.2.2).

``` c
void f(char *s) {
  printf("%0s", s);  // Undefined Behavior
}
```

Reviewers: svoboda, j.myers

### 163\. A conversion specification for one of the formatted input/output functions uses a length modifier with a conversion specifier other than those described (7.23.6.2, 7.23.6.3, 7.31.2.2, 7.31.2.3).

``` c
void f(void *pi) {
  printf("%lp", pi);  // Undefined Behavior, 'l' not defined for %p
}
```

Reviewers: svoboda, j.myers

### 164\. An s conversion specifier is encountered by one of the formatted output functions, and the argument is missing the null terminator (unless a precision is specified that does not require null termination) (7.23.6.2, 7.31.2.2).

``` c
char str[3] = "abc";  // str not null-terminated!
printf("%s\n", str);  // Undefined Behavior
```

Cite: TS17961 5.31 \[nonnullcs\] EXAMPLE 1

Reviewers: svoboda

### 165\. An n conversion specification for one of the formatted input/output functions includes any flags, an assignment-suppressing character, a field width, or a precision (7.23.6.2, 7.23.6.3, 7.31.2.2, 7.31.2.3).

``` c
void f(int *pi) {
  printf("%-n", pi);  // Undefined Behavior
}
```

Reviewers: svoboda, j.myers

### 166\. A % conversion specifier is encountered by one of the formatted input/output functions, but the complete conversion specification is not exactly %% (7.23.6.2, 7.23.6.3, 7.31.2.2, 7.31.2.3).

``` c
void f(void) {
  printf("%-%");  // Undefined Behavior
}
```

Reviewers: svoboda, j.myers

### 167\. An invalid conversion specification is found in the format for one of the formatted input/output functions, or the strftime or wcsftime function (7.23.6.2, 7.23.6.3, 7.29.3.6, 7.31.2.2, 7.31.2.3, 7.31.5.1).

``` c
void f(int i) {
  printf("%q", i);  // Undefined behavior, %q not defined
}
```

Reviewers: svoboda, j.myers

### 168\. The number of characters or wide characters transmitted by a formatted output function (or written to an array, or that would have been written to an array) is greater than INT\_MAX (7.23.6.2, 7.31.2.2).

``` c
#include <stdio.h>
#include <limits.h>

char dest[10];

int f(int i) {
  return snprintf(dest, 10, "%*iX", INT_MAX, i);  // Undefined Behavior
}
```

Reviewers: svoboda, j.myers

### 169\. The number of input items assigned by a formatted input function is greater than INT\_MAX (7.23.6.3, 7.31.2.3).

``` c
#include <stdlib.h>
#include <stdio.h>
#include <stdarg.h>
#include <assert.h>
#include <limits.h>

// Assume this function is called with >INT_MAX arguments
void f(int unused, ...) {
  va_list args;
  va_start( args, unused);

  static_assert(sizeof(unsigned long long) > sizeof(unsigned int));

  static unsigned long long size = (unsigned long long) INT_MAX + 1U;

  // This assumes that SIZE_MAX > 2*size
  char *format_string = malloc(size*2 + 1); // will be "%c%c%c..."
  if (format_string == NULL) {
    // Handle Error
  }
  for (unsigned long long i = 0; i < size; ++i) {
    format_string[2 * i] = '%';
    format_string[2 * i + 1] = 'c';
  }
  format_string[2*size] = '\0';

  vscanf(format_string, args);    // Undefined Behavior
  va_end(args);
  free(format_string);
}
```

Reviewers: svoboda

### 170\. The result of a conversion by one of the formatted input functions cannot be represented in the corresponding object, or the receiving object does not have an appropriate type (7.23.6.3, 7.31.2.3).

``` c
long num_long;

if (scanf("%ld", &num_long) != 1) { // Undefined Behavior if input > LONG_MAX or input < LONG_MIN
  // Handle Error
}
```

Cite: CERT C Rec INT05-C 1st NCCE

Reviewers: svoboda

### 171\. A c, s, or \[ conversion specifier is encountered by one of the formatted input functions, and the array pointed to by the corresponding argument is not large enough to accept the input sequence (and a null terminator if the conversion specifier is s or \[) (7.23.6.3, 7.31.2.3).

``` c
#define BUF_LENGTH 64
char buf[BUF_LENGTH];
fscanf(stdin, "%s", buf);  // Undefined Behavior if 
       // the matched sequence contains at least BUF_LENGTH characters.
```

Cite: TS17961 5.40 \[taintformatio\] EXAMPLE 1

Reviewers: svoboda

### 172\. A c, s, or \[ conversion specifier with an l qualifier is encountered by one of the formatted input functions, but the input is not a valid multibyte character sequence that begins in the initial shift state (7.23.6.3, 7.31.2.3).

``` c
#include <wchar.h>
#include <stdio.h>
#include <locale.h>

if (setlocale(LC_ALL, "C.UTF-8") != NULL) {  // Locale name is platform-specific
  // In UTF-8: the Euro symbol == '€' == U+20AC == \xE2 \x82 \xAC == \342 \202 \254
  const char invalid[] = {'\xE2', '\0'};  // invalid UTF-8
  wchar_t wc;
  sscanf(invalid, "%lc", &wc);  // Undefined Behavior
}
```

Reviewers: svoboda, j.myers

### 173\. The input item for a %p conversion by one of the formatted input functions is not a value converted earlier during the same program execution (7.23.6.2, 7.31.2.2).

``` c
#include <stdio.h>

char addr[] = "0x12345678"; // not produced by this code
void *ptr;
sscanf( addr, "%p", &ptr);  // Undefined Behavior
```

Reviewers: svoboda, j.myers

### 174\. The vfprintf, vfscanf, vprintf, vscanf, vsnprintf, vsprintf, vsscanf, vfwprintf, vfwscanf, vswprintf, vswscanf, vwprintf, or vwscanf function is called with an improperly initialized va\_list argument, or the argument is used (other than in an invocation of va\_end) after the function returns (7.23.6.9, 7.23.6.10, 7.23.6.11, 7.23.6.12, 7.23.6.13, 7.23.6.14, 7.23.6.15, 7.31.2.6, 7.31.2.7, 7.31.2.8, 7.31.2.9, 7.31.2.10, 7.31.2.11).

``` c
#include <stdio.h>
#include <stdarg.h>

void f(int first, ...) {
  va_list args;
  va_start( args);
  vprintf("Hello, %s\n", args);    // OK
  printf("First arg is %d\n", first);
  vprintf("Goodbye, %s\n", args);  // Undefined Behavior, args already used by vprintf()
  va_end(args);
}
```

Reviewers: svoboda

### 175\. The contents of the array supplied in a call to the fgets or fgetws function are used after a read error occurred (7.23.7.2, 7.31.3.2).

``` c
const int buf_size = 100;
char buf[buf_size];
FILE *f = fopen("foo", "r");
if (f == NULL) {puts("Can't open file\n"); abort();}
if (fgets(buf, sizeof buf, f) == NULL && ferror(f)) {
  printf("Buf is now %s\n", buf);  // Undefined Behavior
}
```

Reviewers: svoboda

### 176\. The n parameter is negative or zero for a call to fgets or fgetws. (7.23.7.2, 7.31.3.2).

``` c
char buf[10];
FILE *f = fopen("foo", "r");
if (f == NULL) {puts("Can't open file\n"); abort();}
const int buf_size = 0;       // Oops, meant to be 10!
fgets( buf, buf_size, f);     // Undefined Behavior
```

Reviewers: svoboda

### 177\. The file position indicator for a binary stream is used after a call to the ungetc function where its value was zero before the call (7.23.7.10).

``` c
FILE *f = fopen("foo", "rb");
if (f == NULL) {puts("Can't open file\n"); abort();}
assert(ftell( f) == 0);
int c = 'A';
c = ungetc( c, f);
printf("The file is now at position %ld\n", ftell(f));   // Undefined Behavior
```

Reviewers: svoboda

### 178\. The file position indicator for a stream is used after an error occurred during a call to the fread or fwrite function (7.23.8.1, 7.23.8.2).

``` c
FILE *f = fopen("foo", "rb");
if (f == NULL) {puts("Can't open file\n"); abort();}
const int buf_size = 125;
char buffer[buf_size];
size_t elements = fread( buffer, 1, buf_size, f); 
printf("Read %zu elements\n", elements);
if (ferror(f)) {
  long pos = ftell( f);   // Undefined Behavior if fread() had error
  printf("File is at %ld position \n", pos);
}
```

Reviewers: svoboda

### 179\. A partial element read by a call to the fread function is used (7.23.8.1).

``` c
FILE *f = fopen("foo", "rb");
if (f == NULL) {puts("Can't open file\n"); abort();}
const int buf_size = 250;
wchar_t buffer[buf_size];
for (size_t i = 0; i < buf_size; i++) {
  buffer[i] = 0;
}
size_t elements = fread( buffer, sizeof(wchar_t), buf_size, f);
printf("%zu elements read\n", elements);
if (elements < buf_size) { // hmmm, less elements read than expected
  printf("Possible partial element read is %.02lx, %lc\n",
         (unsigned long)buffer[elements], (wint_t)buffer[elements]);
  // Undefined Behavior if buffer has partially-read character
}
```

Reviewers: svoboda

### 180\. The fseek function is called for a text stream with a nonzero offset and either the offset was not returned by a previous successful call to the ftell function on a stream associated with the same file or whence is not SEEK\_SET (7.23.9.2).

``` c
FILE *f = fopen("foo", "r");
if (f == NULL) {puts("Can't open file\n"); abort();}
fseek(f, 5, SEEK_CUR);  // Undefined behavior
```

Reviewers: svoboda

### 181\. The fsetpos function is called to set a position that was not returned by a previous successful call to the fgetpos function on a stream associated with the same file (7.23.9.3).

``` c
FILE *opener(const char *filename) {
  fpos_t offset;
  if (filename == NULL) {
    // ...
  }

  FILE *file = fopen(filename, "r");
  if (file == NULL) {puts("Can't open file\n"); abort();}

  memset(&offset, 0, sizeof(offset));
  if (fsetpos(file, &offset) != 0) {  // Undefined Behavior
    // ...
  }

  return file;
}
```

Cite: TS17961 5.41 \[xfilepos\] EXAMPLE

Reviewers: svoboda

### 182\. A non-null pointer returned by a call to the calloc, malloc, realloc, or aligned\_alloc function with a zero requested size is used to access an object (7.24.4).

``` c
#include <stdlib.h>
#include <assert.h>

size_t size = 0;
int *array = malloc(size * sizeof(int));
assert(array);
array[0] = 123;  // Undefined Behavior, out-of-bounds write
```

Reviewers: svoboda, j.myers

### 183\. The value of a pointer that refers to space deallocated by a call to the free or realloc function is used (7.24.4).

``` c
struct List { struct List *next; /* ... */};

void free_list(struct List *head) {
  for (; head != NULL; head = head->next) {  // Undefined Behavior
    free(head);
  }
}
```

Cite: TS17961 5.2 \[accfree\] EXAMPLE 1,2,3

Reviewers: svoboda

### 184\. The pointer argument to the free or realloc function is unequal to a null pointer and does not match a pointer earlier returned by a memory management function, or the space has been deallocated by a call to free or realloc (7.24.4.4, 7.24.4.8).

``` c
void f(size_t num_elem, int error_condition) {
  int *x = malloc(num_elem * sizeof(int));
  if (x == NULL) {
    // ...
  }
  // ... This code might modify error_condition
  if (error_condition == 1) {
    // ...
    free(x);
  }
  // ...
  free(x);   // Undefined Behavior, double-free
  x = NULL;
}
```

Cite: TS17961 5.23 \[dblfree\] EXAMPLE 1, 2,
Cite: TS17961 5.34 \[xfree\] EXAMPLE 1, 2

Reviewers: svoboda

### 185\. The value of the object allocated by the malloc function is used (7.24.4.7).

Ghost UB [N3448](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3448.htm)

### 186\. The values of any bytes in a new object allocated by the realloc function beyond the size of the old object are used (7.24.4.8).

Ghost UB [N3448](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3448.htm)

### 187\. The program calls the exit or quick\_exit function more than once, or calls both functions (7.24.5.4, 7.24.5.7).

``` c
#include <stdlib.h>

void exit1(void) {
  // Cleanup code ...
  return;
}

void exit2(void) {
  extern int some_condition;
  if (some_condition) {
    // More cleanup code ...
    exit(0);  // Undefined Behavior when invoked within exit()
  }
  return;
}

int main(void) {
  if (atexit(exit1) != 0) {
    // Handle Error
  }
  if (atexit(exit2) != 0) {
    // Handle Error
  }
  // Program code ...
  return 0;
}
```

Cite: CERT C Rule ENV32-C 1st NCCE 11.3.1

Reviewers: svoboda

### 188\. During the call to a function registered with the atexit or at\_quick\_exit function, a call is made to the longjmp function that would terminate the call to the registered function (7.24.5.4, 7.24.5.7).

``` c
#include <stdlib.h>
#include <setjmp.h>

jmp_buf env;
int val;

void exit1(void) {
  longjmp(env, 1);  // Undefined Behavior
}

int main(void) {
  if (atexit(exit1) != 0) {
    // Handle Error
  }
  if (setjmp(env) == 0) {
    exit(0);
  } else {
    return 0;
  }
}
```

Cite: CERT C Rule ENV32-C 2nd NCCE 11.3.3

Reviewers: svoboda

### 189\. The string set up by the getenv or strerror function is modified by the program (7.24.5.6, 7.26.6.3).

``` c
void f3(void) {
  char *shell_dir = getenv("SHELL");

  if (shell_dir != NULL) {
    char *slash = strrchr(shell_dir, '/');
    if (slash) {
      *slash = '\0';  // Undefined Behavior
    }
    // Use shell_dir...
  }
}
```

Cite: TS17961 5.29 \[libmod\] EXAMPLE 3, 4

Reviewers: svoboda

### 190\. A signal is raised while the quick\_exit function is executing (7.24.5.7).

``` c
void exit_handler(void) {
  raise(SIGINT);   // Undefined Behavior
}

int main(void) {
  if (at_quick_exit(exit_handler) != 0) {
    // Handle Error
  }
  quick_exit(0);
  return 0;
}
```

Reviewers: svoboda

### 191\. A command is executed through the system function in a way that is documented as causing termination or some other form of undefined behavior (7.24.5.8).

``` c
// POSIX program that uses system() to kill itself.

#include <stdio.h>
#include <stdlib.h>

static void cleanup(void) {
  puts("atexit handler ran");
}

int main(void) {
  if (!system(NULL)) {
    puts("no command processor available");
    return 0;
  }

  atexit(cleanup);
  puts("before system()");
  fflush(stdout);

  // Kill the shell's parent process, which should be this program.
  int status = system("kill -KILL $PPID"); // Undefined Behavior

  printf("after system(), status = %d\n", status);
  return 0;
}
```

Reviewers: svoboda

### 192\. A searching or sorting utility function is called with an invalid pointer argument, even if the number of elements is zero (7.24.6).

``` c
#include <stdlib.h>

int compare(const void *a, const void *b) {
    return (*(int *)a - *(int *)b);
}

int *arr = NULL;
qsort(arr, 0, sizeof(int), compare);  // Undefined Behavior
```

Reviewers: coates, svoboda

### 193\. The comparison function called by a searching or sorting utility function alters the contents of the array being searched or sorted, or returns ordering values inconsistently (7.24.6).

``` c
#include <stdlib.h>

int compare(const void *a, const void *b) {
    *(int *)a = *(int *)a + 1;        // Modify array contents!
    return (*(int *)a - *(int *)b);
}

int arr[] = {2, 1, 4, 1, 5, 9, 2, 6};
size_t n = sizeof(arr) / sizeof(arr[0]);
qsort(arr, n, sizeof(int), compare);  // Undefined Behavior
```

Reviewers: coates, svoboda

### 194\. The array being searched by the bsearch function does not have its elements in proper order (7.24.6.2).

``` c
int compare(const void *a, const void *b) {
  return *(int *)a - *(int *)b;
}

int arr[] = {2, 3, 5, 11, 7}; // Oops, mis-ordered array!
int n = sizeof(arr)/sizeof(arr[0]);
int key = 7;
int *result = (int *)bsearch(&key, arr, n, sizeof(int), compare);
// Undefined Behavior
```

Reviewers: svoboda

### 195\. The current conversion state is used by a multibyte/wide character conversion function after changing the LC\_CTYPE category (7.24.8).

``` c
// C23, subclause 7.23.6.2, paragraph 23 describes a hypothetical encoding
// with shift states, which we will use for this example.
// The "HYPO" locale represents this hypothetical encoding.

#include <stdio.h>
#include <stdlib.h>
#include <wchar.h>
#include <string.h>
#include <locale.h>

char str[50];
wchar_t wstr[50];
memset(wstr, 0, sizeof(wstr));
int counter = 0;
if (setlocale(LC_ALL, "HYPO") != NULL) {      // Use hypothetical encoding
  // Suppose standard input contains the single line: ↑□X□Y↓
  fgets(str, sizeof(str), stdin);             // str == "↑□X□Y↓"
  counter += mbtowc(wstr, str, 4);            // wstr == "□X", upper state
  setlocale(LC_CTYPE, "C");                   // state changed
  counter += mbtowc(wstr, &str[counter], 4);  // Undefined Behavior
}
```

Reviewers: svoboda, j.myers

### 196\. A string or wide string utility function is instructed to access an array beyond the end of an object (7.26.1, 7.31.4).

``` c
#include <string.h>

void func(void) {
  char str1[] = "0123456789";
  char str2[10];      // Oops, one char too few

  strcpy(str2, str1); // Undefined Behavior
}
```

Cite: CERT C Rule STR38-C 1st NCCE 8.6.1, 2nd NCCE 8.6.2, 3rd NCCE 8.6.4

Reviewers: svoboda

### 197\. A string or wide string utility function is called with an invalid pointer argument, even if the length is zero (7.26.1, 7.31.4).

``` c
#include <string.h>

char str[] = "abc";
char *p = &(str[4]);    // Valid as long as p is not dereferenced.
strcmp(str, p);         // Undefined Behavior
strncmp(NULL, "a", 0);  // Undefined Behavior, even though the length is zero
```

Reviewers: svoboda, j.myers

### 198\. The contents of the destination array are used after a call to the strxfrm, strftime, wcsxfrm, or wcsftime function in which the specified length was too small to hold the entire null-terminated result (7.26.4.6, 7.29.3.6, 7.31.4.5.5, 7.31.5.1).

``` c
char src[] = "This is a test";
const size_t string_size = strlen(src);            // Oops, one too small!
char dest[string_size];
size_t length = strxfrm(dest, src, string_size);
if (length >= string_size) {
  fprintf(stderr,"Transform error on %s\n", dest); // Undefined Behavior
}
```

Reviewers: svoboda

### 199\. A sequence of calls of the strtok function is made from different threads (7.26.5.9).

``` c
#include <string.h>
#include <threads.h>

int bar(void *) {
  char *t = strtok(NULL, "#,"); // Undefined Behavior
  return t ? t[0] : -1;
}

int main() {
  int retval;
  char str[] = "?a???b,,,#c";
  char *t = strtok(str, "?");
  t = strtok(NULL, ",");

  thrd_t thr;
  if (thrd_success != thrd_create(&thr, bar, 0)) {
    // Handle Error
  }

  if (thrd_success != thrd_join(thr, &retval)) {
    // Handle Error
  }
  
  return 0;
}
```

Reviewers: svoboda, CliveP, robin-rowe, j.myers

### 200\. The first argument in the very first call to the strtok or wcstok is a null pointer (7.26.5.9, 7.31.4.6.8).

``` c
#include <string.h>

static char str[] = "?a???b,,,#c";
char *t;
t = strtok(NULL, "?");  // Undefined Behavior
```

Reviewers: svoboda, j.myers

### 201\. A pointer returned by the strerror function is used after a subsequent call to the function, or after the calling thread has exited (7.26.6.3).

``` c
#include <string.h>
#include <stdio.h>
#include <errno.h>

void func(void) {
  char *dom = strerror(EDOM);
  char *range = strerror(ERANGE);
  printf("Domain: %s\n", dom);  // Undefined Behavior, invalidated by range
  printf("Range: %s\n", range);
}
```

Reviewers: svoboda, j.myers

### 202\. The type of an argument to a type-generic macro is not compatible with the type of the corresponding parameter of the selected function (7.27).

``` c
#include <stdio.h>
#include <tgmath.h>

double x = 1.0;
long long n = 4294967299;   // 2^32 + 3: does not fit in a 32-bit int
double r = ldexp(x, n);     // Undefined Behavior
// ldexp(double, int) is selected, but n is an incompatible type.
printf("ldexp(1.0, 2^32 + 3) = %g\n", r);
```

Reviewers: svoboda

### 203\. Arguments for generic parameters of a type-generic macro are such that some argument has a corresponding real type that is of standard floating type and another argument is of decimal floating type (7.27).

``` c
double d = 3.0;
_Decimal64 d64 = 2.0;
double result = remainder(d64, d);   // Undefined Behavior
```

Reviewers: svoboda

### 204\. Arguments for generic parameters of a type-generic macro are such that neither \<math.h> and \<complex.h> define a function whose generic parameters have the determined corresponding real type (7.27).

``` c
// Note: Compiles on Clang 19, but not on GCC 14.
// Depends on _Float32 and the extended floating-point types
_Float32 f = 2.0;
long double d = 3.0;
double result = nexttoward(f, d);   // Undefined Behavior
```

Reviewers: svoboda

### 205\. A complex argument is supplied for a generic parameter of a type-generic macro that has no corresponding complex function (7.27).

``` c
float complex fc = CMPLX(2, 3); // 2 + 3i
double result = ceil(fc);       // Undefined Behavior
```

Reviewers: svoboda

### 206\. A decimal floating argument is supplied for a generic parameter of a type-generic macro that expects a complex argument (7.27).

``` c
_Decimal64 d64 = 2.0;
double result = carg(d64);   // Undefined Behavior
```

Reviewers: svoboda

### 207\. A standard floating or complex argument is supplied for a generic parameter of a type-generic macro that expects a decimal floating type argument (7.27).

``` c
double d = 3.0;
_Decimal64 result = d64sqrt(d);  // Undefined Behavior
```

Reviewers: svoboda

### 208\. A non-recursive mutex passed to mtx\_lock is locked by the calling thread (7.28.4.4).

``` c
void func(void) {
  mtx_t m;
  if (thrd_success != mtx_init(&m, mtx_plain)) {
    // Handle Error
  }

  if (thrd_success != mtx_lock(&m)) {
    // Handle Error
  }

  if (thrd_success != mtx_lock(&m)) {  // Undefined Behavior
    // Handle Error
  }

  mtx_destroy(&m);
}
```

Reviewers: svoboda, j.myers

### 209\. The mutex passed to mtx\_timedlock does not support timeout (7.28.4.5).

``` c
#include <threads.h>
#include <time.h>

void func(void) {
  mtx_t m;
  if (thrd_success != mtx_init(&m, mtx_plain)) { // Oops, should be mtx_timed!
    // Handle Error
  }

  struct timespec ts;
  if (0 == timespec_get(&ts, TIME_UTC)) {
    // Handle Error
  }
  ts.tv_sec += 1; // 1 second from now

  if (thrd_success != mtx_timedlock(&m, &ts)) { // Undefined Behavior
    // Handle Error
  }

  mtx_destroy(&m);
}
```

Reviewers: svoboda, j.myers

### 210\. The mutex passed to mtx\_unlock is not locked by the calling thread (7.28.4.7).

``` c
mtx_t m;
if (thrd_success != mtx_init(&m, mtx_plain)) {
  // Handle Error
}

if (thrd_success != mtx_unlock(&m)) {   // Undefined Behavior
  // Handle Error
}

mtx_destroy(&m);
```

Reviewers: svoboda, j.myers

### 211\. The thread passed to thrd\_detach or thrd\_join was previously detached or joined with another thread (7.28.5.3, 7.28.5.6).

``` c
#include <stddef.h>
#include <threads.h>

int thread_func(void *arg) {
  // Do work ...
  thrd_detach(thrd_current());
  return 0;
}

int main(void) {
  thrd_t t;

  if (thrd_success != thrd_create(&t, thread_func, NULL)) {
    // Handle Error
  }

  if (thrd_success != thrd_join(t, 0)) {  // Undefined Behavior
    // Handle Error
  }
  return 0;
}
```

Cite: CERT C Rule CON39-C 1st NCCE 14.10.1

Reviewers: svoboda

### 212\. The tss\_create function is called from within a destructor (7.28.6.1).

``` c
#include <threads.h>

void destructor(void *arg) {
  tss_t key;
  if (thrd_success != tss_create(&key, 0)) { // Undefined Behavior
    // Handle Error
  }
}

int func(void *) {
  tss_t key;
  if (thrd_success != tss_create(&key, destructor)) {
    // Handle Error
  }
  static char str[] = "Hello";
  tss_set(key, str);
  return 0;
}

int foo(void *) {
  thrd_t thr;
  if (thrd_success != thrd_create(&thr, func, 0)) {
    // Handle Error
  }

  int retval;
  if (thrd_success != thrd_join(thr, &retval)) {
    // Handle Error
  }
  return 0;
}
```

Reviewers: svoboda, j.myers

### 213\. The key passed to tss\_delete, tss\_get, or tss\_set was not returned by a call to tss\_create before the thread commenced executing destructors (7.28.6.2, 7.28.6.3, 7.28.6.4).

``` c
#include <threads.h>

int func(void *) {
  tss_t key = {};
  static char str[] = "Hello";
  tss_set(key, str); // Undefined Behavior
  return 0;
}

int foo(void *) {
  thrd_t thr;
  if (thrd_success != thrd_create(&thr, func, 0)) {
    // Handle Error
  }

  int retval;
  if (thrd_success != thrd_join(thr, &retval)) {
    // Handle Error
  }
  return 0;
}
```

Reviewers: svoboda, j.myers

### 214\. An attempt is made to access the pointer returned by the time conversion functions after the thread that originally called the function to obtain it has exited (7.29.3).

``` c
#include <stdio.h>
#include <threads.h>
#include <time.h>

struct tm *now = NULL;

int how_soon_is_now(void *) {
  time_t n1;
  if ((time_t) -1 == time(&n1)) {
    // Handle Error
  }
  now = localtime(&n1);
  if (now == NULL) {
    // Handle Error
  }
  return 0;
}

int main(void) {
  thrd_t thr;
  if (thrd_success != thrd_create(&thr, how_soon_is_now, 0)) {
    // Handle Error
  }

  int retval;
  if (thrd_success != thrd_join(thr, &retval)) {
    // Handle Error
  }

  char buf[1024];
  puts("The time is: ");
  if (strftime(buf, sizeof buf, "%Y-%m-%d %H:%M:%S %Z",
               now) > 0) { // Undefined Behavior
    puts(buf);
  }
  return 0;
}
```

Reviewers: svoboda

### 215\. At least one member of the broken-down time passed to asctime contains a value outside its normal range, or the calculated year exceeds four digits or is less than the year 1000 (7.29.3.2).

``` c
#include <time.h>

void func(struct tm *time_tm) {
  time_tm->tm_sec = 61;  // Invalid value, 0 <= tm_sec <= 60
  char *time = asctime(time_tm);  // Undefined Behavior
  // ...
}
```

Cite: CERT C Rule MSC33-C 1st NCCE 15.3.1

Reviewers: svoboda

### 216\. The argument corresponding to an s specifier without an l qualifier in a call to the fwprintf function does not point to a valid multibyte character sequence that begins in the initial shift state (7.31.2.12).

``` c
#include <stdio.h>
#include <wchar.h>
#include <locale.h>

if (setlocale(LC_ALL, "C.UTF-8") != NULL) {  // Locale name is platform-specific
  // In UTF-8: the Euro symbol == '€' == U+20AC == \xE2 \x82 \xAC == \342 \202 \254
  const char invalid[] = {'\xE2', '\0'};   // invalid UTF-8
  fwprintf(stdout, L"The string is %s\n", invalid);
  // Undefined Behavior in UTF-8 locale
}
```

Reviewers: svoboda, j.myers

### 217\. In a call to the wcstok function, the object pointed to by ptr does not have the value stored by the previous call for the same wide string (7.31.4.6.8).

``` c
#include <wchar.h>
#include <stdio.h>

wchar_t input[20] = L"foo bar baz";
wchar_t *buffer;
wchar_t *token = wcstok(input, L" ", &buffer);
if (token != NULL) {
  wprintf(L"%ls\n", token);
  buffer = input;                       // value stored by wcstok() changed
  token = wcstok(NULL, L" ", &buffer);  // Undefined Behavior
}
```

Reviewers: svoboda, j.myers

### 218\. An mbstate\_t object is used inappropriately (7.31.6).

``` c
#include <string.h>
#include <wchar.h>

void func(const char *mbs) {
  size_t len;
  mbstate_t state;
  len = mbrlen(mbs, strlen(mbs), &state);  // Undefined Behavior
}
```

Cite: CERT C Rule EXP33-C 3rd NCCE 4.3.7

Reviewers: svoboda

### 219\. The value of an argument of type wint\_t to a wide character classification or case mapping function is neither equal to the value of WEOF nor representable as a wchar\_t (7.32.1).

``` c
#include <stdint.h>
#include <wchar.h>
#include <wctype.h>

static_assert(WINT_MAX - 1 > WCHAR_MAX);
static_assert(WINT_MAX - 1 != WEOF);

wint_t c = WINT_MAX - 1;

void func(void) {
  iswalpha(c);  // Undefined Behavior
}
```

Reviewers: svoboda

### 220\. The iswctype function is called using a different LC\_CTYPE category from the one in effect for the call to the wctype function that returned the description (7.32.2.3.2).

See UB#195 for background on LC\_CTYPE categories.

``` c
#include <wchar.h>
#include <string.h>
#include <wctype.h>
#include <locale.h>

int f(wint_t wc) {
  const char *loc = setlocale(LC_CTYPE, "");
  if (loc == NULL || strcmp(loc, "C") == 0) {
    return 0;                   // Example requires a locale other than "C"
  }
  wctype_t alpha = wctype("alpha");
  setlocale(LC_CTYPE, "C");     // state changed
  return iswctype(wc, alpha);   // Undefined Behavior
}
```

Reviewers: svoboda, j.myers

### 221\. The towctrans function is called using a different LC\_CTYPE category from the one in effect for the call to the wctrans function that returned the description (7.32.3.2.2).

``` c
#include <wchar.h>
#include <string.h>
#include <wctype.h>
#include <locale.h>

wint_t f(wint_t wc) {
  const char *loc = setlocale(LC_CTYPE, "");
  if (loc == NULL || strcmp(loc, "C") == 0) {
    return wc;                  // Example requires a locale other than "C"
  }
  wctrans_t lower = wctrans("tolower");
  setlocale(LC_CTYPE, "C");     // state changed
  return towctrans(wc, lower);  // Undefined Behavior
}
```

Reviewers: svoboda, j.myers
