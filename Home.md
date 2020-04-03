# Reasearch for Theory of Algorithms
## MD5
### WHAT IS MD5 ?
_The MD5 message-digest algorithm is a widely used hash function producing a 128-bit hash value. Although MD5 was initially designed to be used as a cryptographic hash function, it has been found to suffer from extensive vulnerabilities._

_The MD5 hash function was originally designed for use as a secure cryptographic hash algorithm for authenticating digital signatures_

_Plain text => 512 bits MD5 = 128 bits_

![MD%](https://zdnet4.cbsistatic.com/hub/i/r/2014/10/04/f680563a-4b5d-11e4-b6a0-d4ae52e95e57/resize/370xauto/a1b02cbb47b7dec7939c2576574576bc/screen-shot-2012-06-07-at-140213.png)

### What is it used for ?
_To store data save in a database for example._

_If you save your password using md5 and you compare it with the password you enter in a form and hash it, it is still the same password but you can't see it in clear text in the database._

`password = 123`
 
`md5(123) === "202cb962ac59075b964b07152d234b70"`

_MD5 is mainly used to maintain the integrity of files when it is send from 1 machine to another machine,to detect whether any man in middle third party have not modify the contents of files._

_Basic example is : When you download any file from server server has MD5 calculated when it comes to you it again check for md5 values if md5 hash matches file is not corrupted or not modified by any third person._

### Steps of the Algorithm
1. **Append Padding => if less than 512 bits has to be 64 bits less than multiple of 512**
1. **Append 64 bit Representation**
1. **plain text length => multiple of 512**
1. **Initialize the md buffers (size 32 bits) need 4 buffers**
1. **Process each block (512)**
1. **output (message Digest in buffers)**

<img src="https://github.com/ArekMamala/Theory-of-algorithms/blob/master/Md5/Assets/MessageAndDiggest.png" width="1000" height="400" />

### Example:
* if the plain text is 512_
* 512 - 64 = 448_
* => 448+64 = 512 therefore its a multiple of 512_
* if the plain text is 1024_
* 1024 -54 = 960_
* => 960+64 = 1024 therefore its a multiple of 512_

### Message Processing
#### Reasearch on message digestion on paper drawn out bellow 
<img src="https://github.com/ArekMamala/Theory-of-algorithms/blob/master/Md5/Assets/ProccessingOfInputPart1.jpg" width="400" height="400" />

<img src="https://github.com/ArekMamala/Theory-of-algorithms/blob/master/Md5/Assets/ProccessingOfInputPart2.jpg" width="400" height="400" />

## Coding Up The Algorithm
* Constants for MD5Transform routine.
```
#define S11 7
#define S12 12
#define S13 17
#define S14 22
#define S21 5
#define S22 9
#define S23 14
#define S24 20
#define S31 4
#define S32 11
#define S33 16
#define S34 23
#define S41 6
#define S42 10
#define S43 15
#define S44 21
```

* Auxiliary functions that each take as input three 32-bit words and produce as output one 32-bit word  
```
F(X,Y,Z) = XY v not(X) z;   
G(X,Y,Z) = XZ v Y not(Z);    
H(X,Y,Z) = X xor Y xor Z;    
I(X,Y,Z) = Y xor (X v not(Z));
```  
* Constants for MD5Transform routine.

Pre defined constants which are used in the md5 hash functions
```
const uint32_t k[] = {
    0xd76aa478, 0xe8c7b756, 0x242070db, 0xc1bdceee,
    0xf57c0faf, 0x4787c62a, 0xa8304613, 0xfd469501,
    0x698098d8, 0x8b44f7af, 0xffff5bb1, 0x895cd7be,
    0x6b901122, 0xfd987193, 0xa679438e, 0x49b40821,
    0xf61e2562, 0xc040b340, 0x265e5a51, 0xe9b6c7aa,
    0xd62f105d, 0x02441453, 0xd8a1e681, 0xe7d3fbc8,
    0x21e1cde6, 0xc33707d6, 0xf4d50d87, 0x455a14ed,
    0xa9e3e905, 0xfcefa3f8, 0x676f02d9, 0x8d2a4c8a,
    0xfffa3942, 0x8771f681, 0x6d9d6122, 0xfde5380c,
    0xa4beea44, 0x4bdecfa9, 0xf6bb4b60, 0xbebfbc70,
    0x289b7ec6, 0xeaa127fa, 0xd4ef3085, 0x04881d05,
    0xd9d4d039, 0xe6db99e5, 0x1fa27cf8, 0xc4ac5665,
    0xf4292244, 0x432aff97, 0xab9423a7, 0xfc93a039,
    0x655b59c3, 0x8f0ccc92, 0xffeff47d, 0x85845dd1,
    0x6fa87e4f, 0xfe2ce6e0, 0xa3014314, 0x4e0811a1,
    0xf7537e82, 0xbd3af235, 0x2ad7d2bb, 0xeb86d391};

```

* FF, GG, HH, and II transformations for rounds 1, 2, 3, and 4.Rotation is separate from addition to prevent recomputation.
```
#define FF(a, b, c, d, x, s, ac)                 \
  {                                              \
    (a) += F((b), (c), (d)) + (x) + (ac); \
    (a) = ROTATE_LEFT((a), (s));                 \
    (a) += (b);                                  \
  }
#define GG(a, b, c, d, x, s, ac)                 \
  {                                              \
    (a) += G((b), (c), (d)) + (x) + ac; \
    (a) = ROTATE_LEFT((a), (s));                 \
    (a) += (b);                                  \
  }
#define HH(a, b, c, d, x, s, ac)                 \
  {                                              \
    (a) += H((b), (c), (d)) + (x) + ac; \
    (a) = ROTATE_LEFT((a), (s));                 \
    (a) += (b);                                  \
  }
#define II(a, b, c, d, x, s, ac)                 \
  {                                              \
    (a) += I((b), (c), (d)) + (x) + ac; \
    (a) = ROTATE_LEFT((a), (s));                 \
    (a) += (b);                                  \
  }
```

* A circular shift shifts the numbers to left by an x amount, appending the extra ones back at the end.
```
#define ROTATE_LEFT(x, n) (((x) << (n)) | ((x) >> (32 - (n))))
```
![https://i.stack.imgur.com/34Ijq.png](https://i.stack.imgur.com/34Ijq.png)

* The hash function it self takes in two parameters a "union block and uint32_t" 
```
union block *M, uint32_t *Hash
```
* Inside the hash function we create four uint32_t variables and equal them to the hash values passed in
```
uint32_t a, b, c, d;
  a = Hash[0];
  b = Hash[1];
  c = Hash[2];
  d = Hash[3];

```

* And at the end of the functions these variables get added on
```
  Hash[0] += a;
  Hash[1] += b;
  Hash[2] += c;
  Hash[3] += d;

```
* Main part of the MD5 function is the four rounds using the FF GG HH II functions 
* entering the variables provided for the rounds
* The code below is round 1 where its the FF function used 
  * M is the parameter passed in through the function
  * threetwo is a uint32_t from the union block defined above
  * s[11]-s[14](only for round 1) are Constants for MD5Transform routine defined above
  * k[0]-k[15] are Pre defined constants all 64 are used through the four rounds 

```
  /* Round 1 */
  FF(a, b, c, d, M->threetwo[0], S11, k[0]);  /* 1 */
  FF(d, a, b, c, M->threetwo[1], S12, k[1]);  /* 2 */
  FF(c, d, a, b, M->threetwo[2], S13, k[2]);  /* 3 */
  FF(b, c, d, a, M->threetwo[3], S14, k[3]);  /* 4 */
  FF(a, b, c, d, M->threetwo[4], S11, k[4]);  /* 5 */
  FF(d, a, b, c, M->threetwo[5], S12, k[5]);  /* 6 */
  FF(c, d, a, b, M->threetwo[6], S13, k[6]);  /* 7 */
  FF(b, c, d, a, M->threetwo[7], S14, k[7]);  /* 8 */
  FF(a, b, c, d, M->threetwo[8], S11, k[8]);  /* 9 */
  FF(d, a, b, c, M->threetwo[9], S12, k[9]);  /* 10 */
  FF(c, d, a, b, M->threetwo[10], S13,k[10]); /* 11 */
  FF(b, c, d, a, M->threetwo[11], S14,k[11]); /* 12 */
  FF(a, b, c, d, M->threetwo[12], S11,k[12]); /* 13 */
  FF(d, a, b, c, M->threetwo[13], S12,k[13]); /* 14 */
  FF(c, d, a, b, M->threetwo[14], S13,k[14]); /* 15 */
  FF(b, c, d, a, M->threetwo[15], S14,k[15]); /* 16 */
```



### ## References
* [https://stackoverflow.com/questions/32933254/which-type-of-leftrotation-is-used-by-the-md5-hash-algorithm](https://stackoverflow.com/questions/32933254/which-type-of-leftrotation-is-used-by-the-md5-hash-algorithm)
* [https://en.wikipedia.org/wiki/MD5](https://en.wikipedia.org/wiki/MD5)(https://en.wikipedia.org/wiki/MD5](https://en.wikipedia.org/wiki/MD5)
* [https://searchsecurity.techtarget.com/definition/MD5](https://searchsecurity.techtarget.com/definition/MD5)
* [https://tools.ietf.org/html/rfc1321](https://tools.ietf.org/html/rfc1321)
* [https://github.com/ianmcloughlin/project-thalg-2020/raw/master/project.pdf](https://github.com/ianmcloughlin/project-thalg-2020/raw/master/project.pdf)
* [https://www.youtube.com/watch?v=53O9J2J5i14&t=226s#](https://www.youtube.com/watch?v=53O9J2J5i14&t=226s#)
* [https://stackoverflow.com/questions/2643932/md5-purpose-or-uses](https://stackoverflow.com/questions/2643932/md5-purpose-or-uses)
* [https://www.iusmentis.com/technology/hashfunctions/md5/](https://www.iusmentis.com/technology/hashfunctions/md5/)
* [https://security.stackexchange.com/questions/118296/md5-algorithm-a-basic-explanation-of-the-process](https://security.stackexchange.com/questions/118296/md5-algorithm-a-basic-explanation-of-the-process)

