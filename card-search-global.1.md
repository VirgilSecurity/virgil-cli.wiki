NAME
====

<<<<<<< Updated upstream
**card-search-global** -- the global search for the applications Virgil
Card\[s\]
=======
**card-search-global** -- search for a global Virgil Card from the Virgil Keys Service.
> *From or in Keys Service?*

>>>>>>> Stashed changes

SYNOPSIS
========

        virgil card-search-global  {-e <arg>|-c <arg>} [-o <arg>] [-V] [--] [--version]
                           [-h]

DESCRIPTION
===========

The utility allows you to search for a global Virgil Card from the Virgil Keys Service by:
> *From or in Keys Service? We are repeating info from above*

<<<<<<< Updated upstream
1.  application\_name - search an application Virgil Global Card
2.  email - search a Virgil Global Card
=======
1. `application_name` - search an application global Virgil Card.
1. `email` - search a global Virgil Card.

> *Can't get the point and difference*
>>>>>>> Stashed changes

OPTIONS
=======
> *Don't like how it is formatted - one big block*
> 
> *WAT (OR required)? Maybe - Either is required*

        -e <arg>,  --email <arg>
         (OR required)  Email
             -- OR --
        -c <arg>,  --application-name <arg>
         (OR required)  Application name, name = 'com.virgilsecurity.*' - get
         all Cards

        -o <arg>,  --out <arg>
         Folder where Virgil Cards will be saved.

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

1.  Search for global Virgil Card by user's email:

        virgil card-search-global -e alice@mailinator.com -o alice/

<<<<<<< Updated upstream
2.  The global search for application Global Virgil Cards by application
    name:
=======
2.  Search for application global Virgil Card by application name:
> *Can't understand application global Virgil Card*
>>>>>>> Stashed changes

        virgil card-search-global -c <app_name> -o all_app_cards/

<<<<<<< Updated upstream
3.  Get all application cards:
=======
3. Get all application Cards:
> *Get card or applications? Not clear what is meant here*
>>>>>>> Stashed changes

        virgil card-search-global -c "com.virgilsecurity.*" -o all_app_cards/

SEE ALSO
========

virgil(1)  
card-create-global(1)  
card-get(1)
