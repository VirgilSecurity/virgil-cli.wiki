NAME
====

<<<<<<< Updated upstream
**decrypt** -- decrypt data with given password or given Private Key +
recipient-id
=======
**decrypt** -- decrypt data with a provided password or a provided private key.
> *What about + `recipient-id`?*
>>>>>>> Stashed changes

SYNOPSIS
========

        virgil decrypt  [-i <file>] [-o <file>] [-c <file>] [-k <file>] [-p <arg>] -r
                <arg> [-V] [--] [--version] [-h]

DESCRIPTION
===========

<<<<<<< Updated upstream
Decrypt data with given password or given Private Key + recipient-id.
recipient-id is an identifier which is connected with Public Key. If a
*sender* has a Card, his recipient-id is Card's id.
=======
The utility allows you to decrypt data with a provided password or a provided comination of private key + `recipient-id`.

`recipient-id` is an identifier which is associated with the public key. If a *sender* has a Virgil Card, his `recipient-id` is his Card's id. 
> *Where is private key stored? I guess, no need to mention public key here*
>>>>>>> Stashed changes

OPTIONS
=======
> *Don't like how it is formatted - one big block*

        -i <file>,  --in <file>
         Data to be decrypted. If omitted, stdin is used.

        -o <file>,  --out <file>
         Decrypted data. If omitted, stdout is used.

        -c <file>,  --content-info <file>
         Content info. Use this option if content info is not embedded in the
         encrypted data.

        -k <file>,  --key <file>
         Private Key.

        -p <arg>,  --private-key-password <arg>
         Password to be used for Private Key encryption.

        -r <arg>,  --recipient <arg>
         (required)  Recipient defined in format:

         [password|id|vcard|email|private]:<value>

         where:

            * if password, then <value> - recipient's password;

            * if id, then <value> - recipient's UUID associated with Virgil Card
         identifier;

            * if vcard, then <value> - recipient's Virgil Card/Cards file

              stored locally;

            * if email, then <value> - recipient's email;

            * if private, then set type:value for searching Private Virgil Card(s).

<<<<<<< Updated upstream
         For example: private:email:<obfuscator_email>. ( obfiscator - see
         'virgil hash')

=======
         For example: 
             1.private:<obfuscator_type><obfuscator_email> (obfuscator - see 'virgil hash')
             2.private:<identity_type><identity_value>; private:email:alice@domain.com
>>>>>>> Stashed changes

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

1.  Decrypt *plain.txt.enc* for a user identified by his password:

        virgil decrypt -i plain.txt.enc -o plain.txt -r password:strong_password

2.  Decrypt *plain.txt.enc* for Bob identified by his private key + `recipient-id`
    \[id|vcard|email|private\]:

        virgil decrypt -i plain.txt.enc -o plain.txt -k bob/private.key -r id:<recipient_id>

SEE ALSO
========

virgil(1)  
encrypt(1)
