NAME
====

**public-key-get** -- get Global/Private Virgil Public Key from the
Public Key Service.

SYNOPSIS
========

        virgil public-key-get  [-o <file>] -e <arg> [-V] [--] [--version] [-h]

DESCRIPTION
===========

This utility allows you to get a public key by its `public-key-id`.

OPTIONS
=======

        -o <file>,  --out <file>
         Virgil public key. If omitted, stdout is used.

        -e <arg>,  --public-key-id <arg>
         (required)  Public key identifier.


        -V,  --VERBOSE
         Shows detailed information.

        --,  --ignore_rest
        Ignores the rest of the labeled arguments following this flag.

        --version
        Displays version information and exits.

        -h,  --help
        Displays usage information and exits.

EXAMPLE
========
1. Get a public key by its [`public-key-id`](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#public-key-id):

        virgil public-key-get -o public.vkey -e <public_key_id>

SEE ALSO
========

virgil(1)  
card-get(1)  
card-search-global(1)  
card-search-private(1)  
card-create-global(1)  
card-create-private(1)
