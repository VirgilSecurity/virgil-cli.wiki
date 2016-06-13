NAME
====

<<<<<<< Updated upstream
**public-key-get** -- get Global/Private Virgil Public Key from the
Public Key Service
=======
**public-key-get** -- return a public key.
>>>>>>> Stashed changes

SYNOPSIS
========

        virgil public-key-get  [-o <file>] -e <arg> [-V] [--] [--version] [-h]

DESCRIPTION
===========

<<<<<<< Updated upstream
Get Global/Private Virgil Public Key from the Public Key Service by
Public Key id
=======
This utility allows you to get a public key by its `public-key-id`.
>>>>>>> Stashed changes

OPTIONS
=======

        -o <file>,  --out <file>
<<<<<<< Updated upstream
        virgil Public Key. If omitted, stdout is used.

        -e <arg>,  --public-key-id <arg>
        (required)  Global/Private Public Key identifier


        -V,  --VERBOSE
        Show detailed information
=======
         Virgil public key. If omitted, stdout is used.

        -e <arg>,  --public-key-id <arg>
         (required)  Public key identifier.


        -V,  --VERBOSE
         Shows detailed information.
>>>>>>> Stashed changes

        --,  --ignore_rest
        Ignores the rest of the labeled arguments following this flag.

        --version
        Displays version information and exits.

        -h,  --help
        Displays usage information and exits.

EXAMPLE
========
1. Get a public key by its `public-key-id`:

        virgil public-key-get -o public.vkey -e <public_key_id>

SEE ALSO
========

virgil(1)  
card-get(1)  
card-search-global(1)  
card-search-private(1)  
card-create-global(1)  
card-create-private(1)
