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
 s |   | `char[]` | string | `comms_argument_read_buffer` | `comms_response_add_raw` | (2)(3)
 p |   | `char[]` | string | `comms_argument_parse_uint8_t` / `comms_argument_read_buffer` | `comms_response_add_uint8_t` / `comms_response_add_raw` | (2)
 S |   | `char[]` | string | `comms_argument_read_string` | `comms_response_add_string` | (4)
 X |   | `uint8_t` | bytes of length 1 | `comms_argument_read_string` | `comms_response_add_string` | (3)(5)

note number | description 
--- | ---
 (1) | null padding byte; rarely used
 (2) | see python docs
 (3) | typically used with repeat specifier
 (4) | encodes a null-terminated string
 (5) | encodes raw bytes; repeated elements are merged into a single entry
