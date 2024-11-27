* Optimize `lit_is_utf8_string_pair_magic` by suffix-array
* Optimize `ecma_string_t` to support short-direct string(without the need of ref) (size <= 13)
```c
#include <stdint.h>

typedef uint32_t lit_string_hash_t;
typedef uint32_t ecma_value_t;
typedef unsigned char lit_utf8_byte_t;

typedef enum
{
  /**
   * For small string, all string content are resident in ecma_string_t
   * For smal integer string, it's contains all UINT32 values
   */
  ECMA_STRING_CONTAINER_SMALL_INTEGER_STRING, /* 1 <= size < 11, [0..9999999999].toString() */
  ECMA_STRING_CONTAINER_SMALL_STRING, /* 0 <= size < 11, UTF8 except [0..9999999999].toString() */

  ECMA_STRING_CONTAINER_SHORT_STRING, /** 11 <= size < 2^16, actual data is on the heap */

  ECMA_STRING_CONTAINER_LONG_STRING, /**< 2^16 <= size < 2^32, actual data is on the heap */

  ECMA_STRING_CONTAINER_EXTERNAL_STRING, /**< 0 <= size < 2^32, actual data is allocated by external */

  ECMA_STRING_CONTAINER_SYMBOL, /**< the ecma-string is a symbol */
} ecma_string_container_t;

typedef struct
{
  uint32_t on_stack : 1; /* the content of ecma_string_t is stack and should not be freed */
  uint32_t container : 5; /** ecma_string_container_t */
  /** Reference counter for the string */
  uint32_t refs : 26;

  /**
   * Actual data or identifier of it's place in container (depending on 'container' field)
   */
  union
  {
    struct
    {
      /* size == length means ascii string */
      uint8_t size : 4; /**< size of this utf-8 string in bytes */
      uint8_t length : 4; /**< length of this utf-8 string in characters */
      uint8_t digits[11];
    } small;

    /** <Short CESU8 string-value descriptor header */
    struct
    {
      lit_string_hash_t hash; /**< hash of the ASCII/UTF8 string */
      /* size == length means ascii string */
      uint16_t size; /**< size of this utf-8 string in bytes */
      uint16_t length; /**< length of this utf-8 string in characters */
      uint8_t heap[4];
    } s_header;

    /** <Long CESU8 string-value descriptor header */
    struct
    {
      lit_string_hash_t hash; /**< hash of the ASCII/UTF8 string */
      /* size == length means ASCII string */
      uint32_t size; /**< size of this utf-8 string in bytes */
      uint32_t length; /**< length of this utf-8 string in characters */
    } l_header;

    /** <Long CESU8 string-value descriptor header */
    struct
    {
      lit_string_hash_t hash; /**< hash of the ASCII/UTF8 string */
      /* size == length means ASCII string */
      uint32_t size; /**< size of this utf-8 string in bytes */
      uint32_t length; /**< length of this utf-8 string in characters */
    } external;

    struct
    {
      lit_string_hash_t hash; /**< hash of the symbol */

      ecma_value_t descriptor; /**< symbol descriptor string-value */
      ecma_value_t value; /**< original key value corresponds to the map key string */
    } symbol;
  } u;
} ecma_string_t;
static_assert (sizeof (ecma_string_t) == 16, "");

/**
 * External CESU8 string-value descriptor
 */
typedef struct
{
  ecma_string_t header; /**< string header */
  const lit_utf8_byte_t *string_p; /**< string data */
  void *user_p; /**< user pointer passed to the callback when the string is freed */
} ecma_external_string_t;

static_assert (sizeof (ecma_external_string_t) == 32, "");
```
* 8 ECMA_TYPE_INTEGER
  * directly encoded number value `31 bit signed integer`
* 2 ECMA_TYPE_FLOAT
  * `pointer` to a 64 bit floating point number (8 byte aligned)
* 2 ECMA_TYPE_POINTER
  * `pointer` to (`object`, `function`, `bigint`, `exception`, `extend point for future`) (8 byte aligned)
* 1 ECMA_TYPE_STRING
  * `pointer` to description of a `string` , that is `ecma_string_t`, the length > 3, (16 byte aligned)
* 1 ECMA_TYPE_SYMBOL
  * `pointer` to description of a `symbol`  that is `ecma_string_t`, the length > 3, (16 byte aligned)
* 1 ECMA_TYPE_DIRECT
  * `directly encoded string/symbol value(0 <= size<= 3)`, there is a bit to show if it a integer(size<= 3) string
  * `directly encoded magic symbol/string value(size> 3)`
  * `directly encoded simple value`
* 1 ECMA_TYPE_DIRECT_BIGINT
  * directly encoded bigint value `28 bit signed integer`

## ecma_value_direct_string_t
check if ecma_value_direct_string_t is ASCII string can be done with `v & 0x808080`
```c
struct
{
  uint8_t c1;
  uint8_t c2;
  uint8_t c3;
  uint8_t size:2; /* size of CESU8 string */
  /* UTF16 code point count can be calculated with size - ((popcount(v & 0x808080) + 1) >> 1) */
  uint8_t is_integer: 1;
  uint8_t is_symbol: 1;
  uint8_t type:4;
} ecma_value_direct_string_t;
```

```c
struct
{
  uint32_t id:26;
  uint32_t is_ascii: 1; /* When is_ascii==true && size < 0, means it's integer string */
  uint32_t is_symbol: 1;
  uint32_t type:4;
} ecma_value_magic_string_t;
```

code point count calculate
```
0yyyzzzz0yyyzzzz0yyyzzzz (0+1)>>1=0 3
0yyyzzzz110xxxyy10yyzzzz (2+1)>>1=1 2
110xxxyy10yyzzzz0yyyzzzz (2+1)>>1=1 2
1110wwww10xxxxyy10yyzzzz (3+1)>>1=2 1


0yyyzzzz0yyyzzzz00000000 (0+1)>>1=0 2
110xxxyy10yyzzzz00000000 (2+1)>>1=1 1
```