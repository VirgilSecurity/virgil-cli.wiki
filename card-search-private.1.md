NAME
====

**card-search-private** -- search for the Private Virgil Card\[s\] from
the Virgil Keys Service

SYNOPSIS
========

        virgil card-search-private  [-o <arg>] -d <arg> -t <arg> [-u] [-V] [--]
                            [--version] [-h]

DESCRIPTION
===========

Search for a Private Virgil Card from the Virgil Keys Service

OPTIONS
=======

        -o <arg>,  --out <arg>
         Folder where Virgil Cards will be saved

        -d <arg>,  --identity <arg>
         (required)  Identity value or obfuscated identity value (see 'virgil hash')

        -t <arg>,  --identity-type <arg>
         (required)  Identity type or obfuscated identity type (see 'virgil hash')

        -u,  --unconfirmed
         Search the Cards including the Cards with an unconfirmed identity

        -V,  --VERBOSE
         Show detailed information

        --,  --ignore_rest
         Ignores the rest of the labeled arguments following this flag.

        --version
         Displays version information and exits.

        -h,  --help
         Displays usage information and exits.

EXAMPLES
========

1.  Search for the Private Virgil Card[s] with a confirmed Identity:

        virgil card-search-private -d alice@gmail.com -t email -o alice/

1.  Search for the Cards with a confirmed Identity and an unconfirmed Identity:

        virgil card-search-private -d alice@gmail.com -t email -o alice-with-unconfirmed-identity/ -u

1. Search for Private Virgil Cards with a confirmed Identity:

        virgil card-search-private -d <obfuscated_value> -t <obfuscated_type> -o alice/

1. Search for Private Virgil Cards with a confirmed Identity and an uncorfirmaed Identity:

        virgil card-search-private -d <obfuscated_value> -t <obfuscated_type> -o alice/ -u

SEE ALSO
========

virgil(1)  
card-create-private(1)  
card-get(1)