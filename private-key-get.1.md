NAME
====

**private-key-get** -- get a private key from the Private Keys Service.

SYNOPSIS
========

        virgil private-key-get  [-o <file>] -a <arg> -f <file> [-V] [--] [--version]
                        [-h]

DESCRIPTION
===========
> *Same words as above. Any warnings or conditions here?*

This utility allows you to get a private key from the Private Keys Service.

OPTIONS
=======

        -o <file>,  --out <file>
<<<<<<< Updated upstream
        Private Key. If omitted, stdout is used.

        -a <arg>,  --card-id <arg>
        (required)  Global/Private Virgil Card identifier

        -f <file>,  --validated-identity <file>
        (required)  Validated Identity for Private Virgil Card - see 'virgil
        identity-confirm-private', for Global Virgil Card - see 'virgil
        identity-confirm-global'

        -V,  --VERBOSE
        Show detailed information
=======
         Private key. If omitted, stdout is used.

        -a <arg>,  --card-id <arg>
         (required)  Virgil Card identifier.

        -f <file>,  --validated-identity <file>
         (required)  Validated identity.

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

<<<<<<< Updated upstream
        virgil private-key-get -a <card_id> -f validated_identity.txt -o private.vkey
=======
1. Get a private key from the Private Keys Service:

        virgil private-key-get -a *card_id* -f validated_identity.txt -o private.vkey
>>>>>>> Stashed changes

SEE ALSO
========

virgil(1)  
keygen(1)  
private-key-add(1)  
identity-confirm-private(1)  
identity-confirm-global(1)
