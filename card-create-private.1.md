NAME
====

<<<<<<< Updated upstream
**card-create-private** -- create a Private Virgil Card
=======
**card-create** -- create a private Virgil Card.
>>>>>>> Stashed changes

SYNOPSIS
========

        virgil card-create-private  {--public-key <file>|-e <arg>} {-d <arg>|-f <file>}
                            [-o <file>] -k <file> [-p <arg>] [-V] [--]
                            [--version] [-h]

DESCRIPTION
===========

There are two types of Cards:

1.  with a confirmed identity. *validated\_identity* is required, it can
    be obtained in 'identity-confirm-private(1)'
2.  with an unconfirmed identity.

A Private Virgil Card with a confirmed Identity guarantees that a user
has been checked.

A Private Virgil Card with an unconfirmed Identity lets uses Public Keys
Service infrastructure while staying anonymous. There is *no way* to
turn a Card with an unconfirmed Identity into a Card with a confirmed
Identity!

> *Not sure about all of the above - no more confirmed/unconfirmed Identities*
> 
> A Virgil Card is the main entity of the Public Keys Service, it includes the information about the user and his public key. The Virgil Card identifies the user by one of his available types, such as an email, a phone number, etc.
>
>The Virgil Card might be *global* and *private*. The difference is whether Virgil Services take part in the Identity verification. 
>
> *Private Cards* are created when a developer is using his own service for verification instead of Virgil Identity Service or avoids verification at all. In this case validation token is generated using app's Private Key created in our [Developer portal](https://developer.virgilsecurity.com/dashboard/).  

Connections between Cards can be created. Model many-to-many is
<<<<<<< Updated upstream
implemented in PKI. It means that we can have Cards with:

1.  one Public Key and *different* Identities;
2.  one Public Key and *one* identity;
3.  different Public Keys and *different* Identities;
4.  different Public Keys and *one* Identity;
5.  one Public Key and *one* Identity connected with public-key-id;
6.  one Public Key and *different* identities connected
    with public-key-id.
=======
implemented in PKI. It means that we can have Cards with: 
> *First 2 sentences are unclear*


1.  one public key and *multiple* Identities;
2.  one public key and *one* Identity;
3.  multiple public keys and *multiple* Identities;
4.  multiple public keys and *one* Identity;
5.  one public key and *one* Identity connected with `public-key-id`;
6.  one public key and *multiple* Identities connected
    with `public-key-id`.

> *5-6 Interconnected pub key and identity? Or Identity is connected with public-key-id?*
> 
> *2 and 5; 1 and 6 - how is it different?*
>>>>>>> Stashed changes

OPTIONS
=======
> *Don't like how it is formatted - one big block*
> 
> *WAT (OR required)? Maybe - Either is required*


        --public-key <file>
         (OR required)  Public key
             -- OR --
        -e <arg>,  --public-key-id <arg>
         (OR required)  Public key identifier


        -d <arg>,  --identity <arg>
         (OR required)  Identity: type:value
             -- OR --
        -f <file>,  --validated-identity <file>
         (OR required)  Validated identity. See 'identity-confirm-private'
> *Do we still have those?*

        -o <file>,  --out <file>
         Private Virgil Card. If omitted, stdout is used.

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

<<<<<<< Updated upstream
1.  Create a Private Virgil Card with a confirmed Identity:
=======
1.  Create a private Virgil Card with a confirmed Identity.
> *Do we still have those?*
>>>>>>> Stashed changes

        virgil card-create-private -f alice/validated_identity.txt --public-key public.key -k alice/private.key -o alice/my_card.vcard

<<<<<<< Updated upstream
2.  Create a connection with an already existing a Private Virgil Card
    with a confirmed Identity by public-key-id:
=======
2.  Create a connection with an already existing private Virgil Card
    with a confirmed Identity by `public-key-id`.
> *Do we still have those?*
>>>>>>> Stashed changes

        virgil card-create-private -f alice/validated_identity.txt -e <pub_key_id> -k alice/private.key -o alice/my_card.vcard

<<<<<<< Updated upstream
3.  Create a Private Virgil Card with an unconfirmed Identity:
=======
3.  Create a private Virgil Card with an unconfirmed Identity.
>>>>>>> Stashed changes

        virgil card-create-private -d <identity_type>:<identity_value> --public_key alice/public.key -k alice/private.key -o alice/anonim_card1.vcard

<<<<<<< Updated upstream
4.  Create a connection with an already existing a Private Virgil Card
    with an unconfirmed Identity by public-key-id:
=======
4.  Create a connection with an already existing private Virgil Card
    with an unconfirmed Identity by `public-key-id`.
> *Do we still have those?*
>>>>>>> Stashed changes

        virgil card-create-private -d <identity_type>:<identity_value> -e <pub_key_id> -k alice/private.key -o alice/anonim_card2.vcard

SEE ALSO
========

virgil(1)  
keygen(1)  
identity-confirm-private(1)
