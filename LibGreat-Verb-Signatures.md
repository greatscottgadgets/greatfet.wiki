# LibGreat Verb Signatures

`libgreat` verbs are designed to be self-describing: each *verb* provided by a libgreat device includes a small body of metadata that can be queried by the host:

```c
{    
    // The name of the verb. These are typically named like C function names.
    .name = "sum_and_difference", 
    
    // The handler function for the given verb. This is the verb definition we
    // provided above.
    .handler = example_verb_sum_and_difference,

    // A short piece of documentation for the verb.
    .doc = "Computes the sum and difference of two ints.",

    // The signature for the verb's arguments. This roughly matches python's
    // struct.pack format; see the wiki documentation for more information.
    .in_signature = "<II",

    // The signature for the verb's return values. This roughly matches python's
    // struct.pack format; see the wiki documentation for more information.
    .out_signature = "<II",

    // The names of the arguments to the verb.
    .in_param_names = "a, b",

    // The names of the return values for the verb.
    .out_param_names = "sum, difference"
},
```

This meta-data can include machine-parseable descriptions of each verb's *signatures* in the form of a short, machine-readable string. These strings include a description of the *arguments to the function* (the *in-signature*) and of the function's multiple *return values* (the *out-signature*); and effectively describe the data formats sent to and from the device during execution of a verb. 

Providing descriptions of these signatures is optional, but it's highly recommended that you do so whenever possible: the `libgreat` host library can use these signatures to generate code for you -- making device communications transparent to your code!

## Describing Verb Signatures

Verb signatures are provided in a format that's heavily inspired by [Python's struct module](https://docs.python.org/2/library/struct.html) -- in fact, the formats are mostly identical. To provide some additional flexibility, we support a few additional format characters. The standard and added format characters are described below:

Format | Bytes | C-Type | Python Type | libgreat parse function | libgreat response function | notes 
------- | ----- | ------ | ----------- | ----------------- | ------ | -------
 x | 1 | none | none | `comms_argument_read_buffer(trans, 1, NULL)` |  `comms_argument_read_buffer(trans, 1, NULL)` | (1)
 c | 1 | char | string of length 1 | `comms_argument_parse_uint8_t` | `comms_response_add_uin8t_t` |  
 b | 1 | `int8_t` | integer | `comms_argument_parse_int8_t` | `comms_response_add_int8_t` |  
 B | 1 | `uint8_t` | integer | `comms_argument_parse_uint8_t` | `comms_response_add_uint8_t` |  
 ? | 1 | `bool` / `_Bool` | integer | `comms_argument_parse_bool` | `comms_response_add_bool` |  
 h | 2 | `int16_t` | integer | `comms_argument_parse_int16_t` | `comms_response_add_int16_t` |  
 H | 2 | `uint16_t` | integer | `comms_argument_parse_uint16_t` | `comms_response_add_uint16_t` |  
 i | 4 | `int32_t` | integer | `comms_argument_parse_int32_t` | `comms_response_add_int32_t` |  
 I | 4 | `uint32_t` | integer | `comms_argument_parse_uint32_t` | `comms_response_add_uint32_t` |  
 l | 4 | `int32_t` | integer | `comms_argument_parse_int32_t` | `comms_response_add_int32_t` |  
 L | 4 | `uint32_t` | integer | `comms_argument_parse_uint32_t` | `comms_response_add_uint32_t` |  
 q | 8 | `int64_t` | integer | `comms_argument_parse_int64_t` | `comms_response_add_int64_t` |  
 Q | 8 | `uint64_t` | integer | `comms_argument_parse_uint64_t` | `comms_response_add_uint64_t` |  
 f | 4 | `float` | float | `comms_argument_parse_float` | `comms_response_add_float` |  
 d | 8 | `double` | float | `comms_argument_parse_double` | `comms_response_add_double` |  
 s |   | `char[]` | string | `comms_argument_read_buffer` | `comms_response_add_raw` | (2)(3)(6)
 p |   | `char[]` | string | `comms_argument_parse_uint8_t` / `comms_argument_read_buffer` | `comms_response_add_uint8_t` / `comms_response_add_raw` | (2)(6)
 S |   | `char[]` | string | `comms_argument_read_string` | `comms_response_add_string` | (4)
 X |   | `uint8_t` | bytes of length 1 | `comms_argument_read_string` | `comms_response_add_string` | (3)(5)(6)

note number | description 
--- | ---
 (1) | null padding byte; rarely used
 (2) | see python docs
 (3) | typically used with a numeric prefix
 (4) | encodes a null-terminated string
 (5) | encodes raw bytes; repeated elements are merged into a single entry
 (6) | numeric prefixes behave differently; see below

`libgreat` data is always of standard size, and *always* little-endian. **Accordingly, every non-empty method signature must begin with a '<'.** Exceptions are made for methods that expect no arguments or return no values, which can provide an empty string.

### Repeat Specifiers

Most types can be modified with a numeric *repeat specifier*; this acts the same as if the element were repeated multiple times. For example:

```
4I
```

is exactly equivalent to:

```
IIII
````

This matches the behavior of Python's pack and unpack. Unless denoted with note `(6)` in the table above, each type supports a repeat specifier.

`libgreat` adds one additional repeat specifier: a repeat specifier of `*` specifies that all a remaining data or arguments should be interpereted as instances of the provided type. Accordingly, a verb with an in-signature of `<*I` accepts any number of `uint32_t` arguments (including zero); a verb with an out-signature of `<II*B` would always return two 32-bit integers, followed by any number of single bytes.

### Length Specifiers

A handful of format specifiers interpret numeric prefixes as *element lengths*, rather than repeat counts. These types interpret these specifiers as documented below:

type | interpretation
---- | ------
s | the specified element represents a string of `N` characters, where `N` is the length specifier
p | the specified element represents a pascal string of *maximum length* `N`, where `N` is the length specifier
X | the specified element represents a string of `N` bytes, where `N` is the length specifier

For the `s` and `X` specifiers, a length specifier of `*` indicates that the relevant string can be expected to take up all of the remaining data.  Note that the format `S` does accepts a *repeat specifier* and **not** a *length specifier*, so the string `32S` denotes 32 null-terminated strings.

### Element Groups

`libgreat`'s format strings add one additional feature: *format groups*. Format groups use parenthesis to create *groups of elements*, which are handled slightly differently:

- On the python side, each format group accepts a single *tuple* (or *list*) that should contain each of the parenthesized types. So, the group `<(IIB)` would expect a single *tuple* contianing three integers, which would be packed as two consecutive `uint32_t`s followed by a `uint8_t`.
- Each format group can accept a *repeat specifier*; so the string `<8(IB)` would denote eight pairs of one `uint32_t` and one `uint8_t`. A repeat specifier of `*` is also acceptable, which implies that the entire remainder of the arguments accepted or data parsed will consist of pairs of `uint32_t` and `uint8_t`.
