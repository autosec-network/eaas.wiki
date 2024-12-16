- Generative operations
    - encryption
    - signing
    - hmac
    - randomness
- Retreival operations
    - decryption
    - rewraps\*
    - verify
    - hash

> \* counted as a generative operation for key usage reasons (key auto-rotate, in-use datakeys, etc) but as a retreival operation for billing purposes (always free)

Keyring
: What you refer to when doing do an operation; can be referred to as a "project" or "subproject". This contains the settings about what kind of key, but is not the key itself. A keyring always has at least 1 datakey under it. This can be an asymmetric key pair or a symmetric key (based on keyring setting). Every datakey under a keyring is the same type of key, the only way to change it is to make a new keyring
: It is recommended to use keyrings liberally to reduce attack surface area. Example: Create a keyring for every single of your clients/tenants, or create a keyring for each product you have.

Datakey
: The actual key that does the work; can be referred to as key version. When you (or auto) rotate a key, you are making a new datakey. Data can only be decrypted by the matching datakey. You can upgrade your stored data to a newer datakey without changing the actual data by rewrapping. By default, the next encryption will also upgrade to the newest datakey.
: For data storage cost reasons, number of in-use datakeys stored are limited. In-use means the datakey has been used for at least 1 generative operation (prevents accidental datakey pruning from erroneous rotations).
: It is recommended that you updated data at rest to the new datakey after a rotation. Webhooks are (free) included to help automate this process and they include a regex search to help find what data at rest is encrypted with the old versions.