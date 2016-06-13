NAME
====

**identity-verify** -- verify an Identity for a global Virgil Card.
> *Only for global?*

SYNOPSIS
========

        virgil identity-verify  -d <arg> [-o <file>] [-V] [--] [--version] [-h]

DESCRIPTION
===========
> *We're repeating the same description from above*

<<<<<<< Updated upstream
Verify an Identity for Global Virgil Card
=======
The utility allows you to verify an Identity for a global Virgil Card with such steps:

1. Send a `confirmation_code` to an email.
1. Get an `action_id` as a result.
>>>>>>> Stashed changes

1.  Send confirmation\_code on the email
2.  Return action\_id, need to for 'virgil identity-confirm-global'

OPTIONS
=======

        -d <arg>,  --identity <arg>
         (required)  Identity email.

        -o <file>,  --out <file>
         Action id. If omitted stdout is used.

        -V,  --VERBOSE
         Shows detailed information.

        --,  --ignore_rest
         Ignores the rest of the labeled arguments following this flag.

        --version
         Displays version information and exits.

        -h,  --help
         Displays usage information and exits.

RETURN VALUE
============

<<<<<<< Updated upstream
On success, *action\_id* is returned. On error, throw exeption.
=======
On success, *action_id* is returned. On error, exeption is thrown.
> *What is action_id? Are there different values for it?*
>>>>>>> Stashed changes

EXAMPLE
========
> *Any description here?*

        virgil identity-verify -d email:user@domain.com

SEE ALSO
========

virgil(1)  
identity-confirm-global(1)
