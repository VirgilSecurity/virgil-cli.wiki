NAME
====

**private-key-get** -- get a private key from the Private Keys Service.

SYNOPSIS
========

        virgil private-key-get  [-o <file>] -a <arg> -f <file> [-V] [--] [--version]
                        [-h]

DESCRIPTION
===========

This utility allows you to get a private key from the Private Keys Service.

OPTIONS
=======

        -o <file>,  --out <file>
         Private key. If omitted, stdout is used.

        -a <arg>,  --card-id <arg>
         (required)  Virgil Card identifier.

        -f <file>,  --validated-identity <file>
         (required)  Validated identity.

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

1. Get a private key from the Private Keys Service:

        virgil private-key-get -a *card_id* -f validated_identity.txt -o private.vkey

SEE ALSO
========

virgil(1)  
keygen(1)  
private-key-add(1)  
identity-confirm-private(1)  
identity-confirm-global(1)
