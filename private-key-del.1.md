NAME
====

**private-key-del** -- delete a private key from the Private Keys
Service.

SYNOPSIS
========

        virgil private-key-del  -a <arg> -k <file> [-p <arg>] [-V] [--] [--version]
                        [-h]

DESCRIPTION
===========
> *Same words as above. Any warnings or conditions here?*

The utility allows you to delete a private key from the Private Keys Service.

OPTIONS
=======

<<<<<<< Updated upstream
        -a <arg>,  --card-id <arg>
         (required)  Global/Private Virgil Card identifier

        -k <file>,  --key <file>
         (required)  Private Key

        -p <arg>,  --private-key-password <arg>
         Password to be used for Private Key encryption.

        -V,  --VERBOSE
         Show detailed information
=======
    -a *arg*,  --card-id *arg*
     (required)  Virgil Card identifier.

    -k *file*,  --key *file*
     (required)  Private key.

    -p *arg*,  --private-key-password *arg*
     Password to be used for private key encryption.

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
> *Description*
> 
> 1. Delete a private key from the Private Keys Service:

        virgil private-key-del -k private.key -a <card_id>

SEE ALSO
========

virgil(1)  
keygen(1)  
identity-confirm-private(1)  
identity-confirm-global(1)
