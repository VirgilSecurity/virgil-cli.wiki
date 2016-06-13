NAME
====

**card-revoke-private** -- revoke a private Virgil Card from the Keys Service.

SYNOPSIS
========

        virgil card-revoke-private  -a <arg> [-f <file>] -k <file> [-p <arg>] [-V] [--]
                            [--version] [-h]

DESCRIPTION
===========
> *We're repeating the same description from above*

The utility allows you to revoke a Private Virgil Card from the Keys Service.

OPTIONS
=======
> *Don't like how it is formatted - one big block*

        -a <arg>,  --card-id <arg>
<<<<<<< Updated upstream
         (required)  Private Virgil Card identifier

        -f <file>,  --validated-identity <file>
         Private Validated identity. See 'virgil identity-confirm-private'
=======
         (required)  Virgil Card identifier.

        -f <file>,  --validated-identity <file>
         Validated identity. See 'virgil identity-confirm-private'
> *Do we still have those?*
>>>>>>> Stashed changes

        -k <file>,  --key <file>
         (required)  Private key.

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

1.  Revoke a private Virgil Card with a confirmed identity:
> *Do we still use confirmed?*

        virgil card-revoke -a <card_id> -f validated-identities.txt -k private.key

<<<<<<< Updated upstream
2.  Revoke Virgil Card with an unconfirmed identity:
=======
2.  Revoke Virgil Card with a confirmed identity:
> *Do we still use confirmed? Private? What is the difference between 1 and 2?*
>>>>>>> Stashed changes

        virgil card-revoke -a <card_id> -k private.key

SEE ALSO
========

virgil(1)  
card-create-private(1)  
public-key-revoke(1)
