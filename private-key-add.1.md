NAME
====

**private-key-add** -- add a private key to the Private Keys Service.

SYNOPSIS
========

        virgil private-key-add  -a <arg> -k <file> [-p <arg>] [-V] [--] [--version]
                        [-h]

DESCRIPTION
===========

The utility allows you to add a private key to the Private Keys Service. Pay attention to these statements:

1.  Make sure that you have registered and confirmed your account for
    the Keys Service.
2.  Make sure that you have a public/private key pair and you have
    already uploaded the public key to the Keys Service.
3.  Make sure that you have your private key on your machine saved locally.
4.  Make sure that you have registered an application at [Virgil
    Security, Inc](https://developer.virgilsecurity.com/account/signin).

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

1.  Add a private key to the Private Keys Service:

        virgil private-key-add -k private.key -a <card_id>

SEE ALSO
========

virgil(1)  
private-key-del(1)  
keygen(1)  
identity-confirm-private(1)  
identity-confirm-global(1)
