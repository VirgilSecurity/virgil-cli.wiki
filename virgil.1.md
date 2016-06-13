NAME
====

**Virgil** -- command line tool for using Virgil Security full stack
functionality.

SYNOPSIS
========

**virgil** *command* \[*command\_opts*\] \[*command\_args*\]

DESCRIPTION
===========

The **Virgil** program is a command line tool for using Virgil Security
stack functionality:

-   encrypt, decrypt, sign and verify data;
-   interact with Virgil Keys Service;
-   interact with Virgil Private Keys Service.

COMMON COMMANDS
===============

**keygen**  
Generate [a private key](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#private-key) with provided parameters.

**key2pub**  
Extract [a public key](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#public-key) from the private key.

**encrypt**  
Encrypt data for given recipients who can be defined by their Virgil Keys
and by passwords.

**decrypt**  
Decrypt data for a given recipient who can be defined by his public
key or by his password.

**sign**  
Sign data with the private key.

**verify**  
Verify data and signature with the public key.

**hash**  
Derives the obfuscated data from incoming parameters using
[PBKDF function](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#pbkdf-function).

IDENTITY SERVICE COMMANDS
=========================

**identity-confirm-global**  
Confirmation of the Identity. Returns the validation\_token which is
required for the operations with [Virgil Global Cards](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#global-virgil-card) and [the confirmed Identity](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#confirmed-identity):

1.  `card-create-global(1)`;
2.  `card-revoke-global(1)`;
3.  `public-key-revoke-global(1)`.

**identity-confirm-private**  
Confirmation of the Identity. Returns the validation\_token which is
required for the operations with [Virgil Private Cards](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#private-virgil-card) and the confirmed identity:

1.  `card-create-private(1)`;
2.  `card-revoke-private(1)`;
3.  `public-key-revoke-private(1)`.

**identity-verify**  
Verify an identity Returns [action id](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#action-id).

**identity-validate**  
Validates the passed token. Checks whether [time](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#time-to-live) and [usage](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#count-to-live) limits for [validation token](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#validation-token) are not exceeded.

KEYS SERVICE COMMANDS
=====================

**public-key-get**  
Get user's Virgil Public Key from the Virgil Keys service.

**public-key-revoke-global**  
Revoke a group of Global Virgil Cards from the Public Keys Service
connected by [public-key-id](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#public-key-id) + [card-id](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#card-id) of one of the Cards from the group.

**public-key-revoke-private**  
Revoke a group of Private Virgil Cards from the Public Keys Service
connected by [public-key-id](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#public-key-id) + [card-id](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#card-id) of one of the Cards from the group.

VIRGIL CARD SERVICE COMMANDS
============================

**card-create-global**  
Create a Global Virgil Card. Creates a Global Virgil Card. This means
identity-verify; identity-confirm-global.

**card-create-private**  
Create a Private Virgil Card. Creates a Private Virgil Card. This
means identity-confirm-private.

**card-search-global**  
Search Card by email or application name search

**card-search-private**  
Search the Card by the `type:value`. Search includes the Private Cards with an unconfirmed Identity;  

**card-get**  
Get user's [Virgil Card](https://github.com/VirgilSecurity/virgil/wiki/Virgil-Glossary#virgil-card) from the Virgil Keys service.

**card-revoke-private**  
Revoke a Private Virgil Card by the card-id.

**card-revoke-global**  
Revoke a Global Virgil Card by the card-id.

PRIVATE KEYS SERVICE COMMANDS
=============================

**private-key-add**  
Add existing Private Key to the Private Keys Service.

**private-key-get**  
Get Private Key from the Virgil Private Keys Service.

**private-key-del**  
Delete Private Key object from the Private Keys Service.

SEE ALSO
========

keygen(1)  
key2pub(1)  
encrypt(1)  
decrypt(1)  
sign(1)  
verify(1)  
hash(1)  
identity-verify(1)  
identity-confirm-global(1)  
identity-confirm-private(1)  
identity-valid(1)  
public-key-get(1)  
public-key-revoke-global(1)  
public-key-revoke-private(1)  
card-create-global(1)  
card-create-private(1)  
card-search-global(1)  
card-search-private(1)  
card-get(1)  
card-revoke-private(1)  
card-revoke-global(1)  
private-key-add(1)  
private-key-get(1)  
private-key-del(1)
