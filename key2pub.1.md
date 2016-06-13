NAME
====

**key2pub** -- get a public key from the Private Key Service.

SYNOPSIS
========

        virgil key2pub  [-i <file>] [-o <file>] [-p <arg>] [-V] [--] [--version] [-h]

DESCRIPTION
===========

<<<<<<< Updated upstream
Get Public Key from the given Private Key
=======
The utility allows you to extract a public key from the private key.
> *Once again - need more details. ... from associated private key/ get a public key ...*
>>>>>>> Stashed changes

OPTIONS
=======

        -i <file>,  --in <file>
         Private key. If omitted, stdin is used.

        -o <file>,  --out <file>
         Public key. If omitted, stdout is used.

        -p <arg>,  --private-key-password <arg>
         Password to be used for private key encryption.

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
> *Description for these examples?*

        virgil key2pub -i private.key -o public.key


        virgil key2pub -i private.key -o public.key -p STRONGPASS

SEE ALSO
========

virgil(1)  
keygen(1)
