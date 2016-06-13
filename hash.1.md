NAME
====

**hash** -- derives the obfuscated data from incoming parameters using
PBKDF function.

SYNOPSIS
========

        virgil hash  [-i <file>] [-o <file>] -s <file> [-a <sha1|sha224|sha256|sha384
             |sha512>] [-c <int>] [-V] [--] [--version] [-h]

DESCRIPTION
===========
> *No need to show the same description twice*

Derives the obfuscated data from incoming parameters using PBKDF
function.

OPTIONS
=======
> *Don't like how it is formatted - one big block*

        -i <file>,  --in <file>
         The string value to be hashed. If omitted, stdout is used.

        -o <file>,  --out <file>
         Obfuscated data. If omitted, stdout is used.

        -s <string>,  --salt <file>
         (required)  The hash salt.
> *Is it really the term everyone gets? Salt.*

        -a <sha1|sha224|sha256|sha384|sha512>,  --algorithm <sha1|sha224|sha256
          |sha384|sha512>
<<<<<<< Updated upstream
         Generate hash with one of the following positions:
=======
<<<<<<< Updated upstream
         Generate hash with oneof the following positions:
=======
         Generates hash with one of the following options:
>>>>>>> Stashed changes
>>>>>>> Stashed changes

            * sha1 -   secure Hash Algorithm 1;

            * sha224 - hash algorithm;

            * sha256 - hash algorithm;

            * sha384 - hash algorithm(default);

            * sha512 - hash algorithm;


        -c <int>,  --iterations <int>
         The count of iterations. Default - 2048

        -V,  --VERBOSE
         Shows detailed information.

        --,  --ignore_rest
         Ignores the rest of the labeled arguments following this flag.

        --version
         Displays version information and exits.

        -h,  --help
         Displays usage information and exits.

EXAMPLES
========

1.  Generate hash (algorithm - sha384; number of iterations - 2048 default):

        virgil hash -i data.txt -o obfuscated_data.txt -s data_salt.txt

2.  Generate hash (algorithm - sha512; number of iterations - 4096):

        virgil hash -i data.txt -o obfuscated_data.txt -s data_salt.txt -a sha512 -c 4096

SEE ALSO
========

virgil(1)  
card-create-private(1)
