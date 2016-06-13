NAME
====

**card-revoke-global** -- revoke a global Virgil Card from the Keys Service.

SYNOPSIS
========

        virgil card-revoke-global  {-d <arg>|-f <file>} -a <arg> -k <file> [-p <arg>]
                           [-V] [--] [--version] [-h]

DESCRIPTION
===========
> *We're repeating the same description from above*

The utility allows you to revoke a global Virgil Card from the Keys Service.

OPTIONS
=======
> *Don't like how it is formatted - one big block*
> 
> *WAT (OR required)? Maybe - Either is required*

        -d <arg>,  --identity <arg>
         (OR required)  Identity: email:alice@domain.com
             -- OR --
        -f <file>,  --validated-identity <file>
<<<<<<< Updated upstream
         (OR required)  Validated identity (see 'virgil
         identity-confirm-global')

=======
         (OR required)  Validated identity. See 'virgil
         identity-confirm-global'
> *Do we still use those?*
>>>>>>> Stashed changes

        -a <arg>,  --card-id <arg>
         (required)  Virgil Card identifier.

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

1.  Revoke a global Virgil Card:

        virgil card-revoke-global -a <card_id> -f validated-identities.txt -k private.key

2.  Revoke a global Virgil Card with a confirming identity:
> *Do we still use those? Rephrase - a confirmed identity/identity confirmation?* 

        virgil card-revoke-global -a <card_id> -d alice@domain.com -k alice/private.key

SEE ALSO
========

virgil(1)  
card-create-global(1)  
public-key-revoke(1)
