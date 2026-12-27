# Slim SHA

The slim SHA program, `slimsha`, is a front end program to several Secure Hash Algorithms. The design aims for simplicity in design and use.
The software architecture is to be modular. This means that new algorithms should be added without the architecture requiring refit and
redesign.

# Program Flow

## Input

The program shall take input from 2 sources:

 - Standard input (default)
 - Files

The reading of this data will be done in binary.

## Output

The output of the program shall be contextually driven. When writing to stdout, the output shall be a stream of hex characters; when writing
to a file, the output shall be binary.

# Supported Algorithms

The supported programs shall be those identified in the NIST 180-4, but shall not include SHA1:

 - SHA 224/256
 - SHA 384 (**This is the first algorithm to be developed**)
 - SHA 512, 512/224, 512/256

# Command Line Agruments

The program shall support the following command line arguments:

 * -h|--help: Some type of help
 * -i|--input: Take input from the named file rather than stdin
 * -o|--output: Write output to the named file rather than stdout
 * -a|--algorithm: Use the named _algorithm_ rather than the default of SHA384

## Help Option

The help shall provide a concise description of the program's operation and expectations. A few, limited, examples shall be provided also.

## Input Option

The input option shall take an argument construed to be a pathway to a file. The presence of this option is to be taken as an indication
that input shall not be from _stdin_. The absence of this option is to be construed as input is from stdin.

## Output Option

The presence of this option instructs that output is to be written to the named file pathway. When writing output to such a file, it shall
be done in binary form, and equal in length to the bytewise length of the chosen algorithm's output. For example, the default algorithm of
SHA 384 would produce 48 bytes. The absence of this option signals the default output of _stdout_. When writing to standard output, the
output shall be a string of hex characters equal to $2x$ the bytewise output of the hashing algorithm chosen. For example, the default
algorithm is for SHA384. This algorithm produces output of 48 bytes, thus $2 \cdot 48 = 96$. The valid hex characters of `A-F` shall be
written as upper case.

## Algorithm Option

The algorithm option shall accept any Secure Hash Algorithm supported by the program. The initial release is to support SHA384. The
remaining algorithms supported in FIPS 180-4 shall produce a statement that it is not yet supported, but planned for future release. The
allowable arguments shall accept either an enumerated value, an integer beginning in `0`, and extending to the limit of the algorithms
supported in FIPS 180-4. They are

 * 0: SHA1 (this algorithm is not supported by slimsha and selection of this value shall report this and exit with non-zero status)
 * 1: SHA224
 * 2: SHA256
 * 3: SHA384
 * 4: SHA512
 * 5: SHA512/224
 * 6: SHA512/256

The option should also accept a textual representation, that is not case sensitive, that shall be mapped to the appropriate enumeration.
