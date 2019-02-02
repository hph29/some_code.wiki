# Google Cloud CMS

1. Cloud Key Management Service stores cryptographic keys in a hierarchical structure designed for useful and elegant access control management. Access to resources in this structure is governed by Cloud IAM.
    - The levels in this hierarchy, from top to bottom, are:
      - Project
      - Location
      - Key ring
      - Key
      - Key version

2. Cloud KMS resources belong to a **project**, just like all other Google Cloud Platform resources. This means that accounts with primitive IAM (Identity and Access Management) roles on any project with Cloud KMS resources have corresponding permissions on those resources.

3. Within a project, Cloud KMS resources can be created in one of many **locations**. These _represent the geographical regions_ where requests to Cloud KMS regarding a given resource are handled, and where the corresponding cryptographic keys are stored. You should consider the network performance implications of the Location you choose to host Cloud KMS resources.

4. A **key ring** is a grouping of keys for organizational purposes. A key ring belongs to a GCP Project and resides in a specific location. Keys inherit permissions from the key ring that contains them. Grouping keys with related permissions together in a key ring allows you to grant, revoke, or modify permissions to those keys at the key ring level, without needing to act on each one individually.

5. A **key** is a named object representing a cryptographic key used for a specific purpose. The key material, the actual bits used for encryption, can change over time as new key versions are created.

6. A key is used to protect some corpus of data. You could encrypt a collection of files with the same key, and people with decrypt permissions on that key would be able to decrypt those files.

7. A **key version** represents the key material associated with a key at some point in time. Each key can have arbitrarily many versions, but must have at least one. Versions are numbered sequentially, starting with 1.

8. Returning to the example of a set of encrypted files, files encrypted with the same key may be encrypted with different key versions. Some of the files may be encrypted with version 1 and others with version 2. When you ask Cloud KMS to decrypt any one of these files, you specify the name of the key (not a specific version) which encrypted it. Cloud KMS automatically identifies which version was used for encryption, and uses it to decrypt the file if the version is still enabled.

9. Key versions have _states_, which include _enabled_, _disabled_, _scheduled_ for _destruction_ or _destroyed_. Any version of a key can be used for decryption, until that version is explicitly moved to a disabled, destroyed, or scheduled for destruction state.

10. Sample api call  `projects/[PROJECT_ID]/locations/[LOCATION]/keyRings/[KEY_RING]/cryptoKeys/[KEY]/cryptoKeyVersions/[VERSION]`

11. Each Cloud KMS key has a **purpose**, which defines the cryptographic capabilities of the key. The purpose also determines which algorithms are supported for the key's versions. Each algorithm defines what parameters must be used for each cryptographic operation. Each key also has a protection level that indicates whether cryptographic operations are performed in software or in a Hardware Security Module (HSM).
    |Scenario	|Key purpose|	Supported methods|
    |--|--|--|
    |Symmetric encryption|ENCRYPT_DECRYPT|cryptoKeys.encrypt, cryptoKeys.decrypt|

12. When you create a key, you define the purpose and the algorithm of that key. You can change the algorithm when you create new key versions, subject to the scope of its purpose. The purpose cannot be changed.

13. Two keys with the same purpose may use different underlying algorithms, but they must support the same set of cryptographic operations.

14. Symmetric encryption algorithms: The `ENCRYPT_DECRYPT` key purpose enables symmetric encryption. All keys with key purpose `ENCRYPT_DECRYPT` use the `GOOGLE_SYMMETRIC_ENCRYPTION` algorithm. No parameters are used with this algorithm. This algorithm uses 256-bit Advanced Encryption Standard (AES-256) keys in Galois Counter Mode (GCM), padded with Cloud KMS-internal metadata.

15. In Cloud KMS, a **key rotation** is represented by generating a new key version of a key, and marking that version as the primary version.

16. Creating a new key version generates the new cryptographic key material, and marking that key version as primary causes it to be used to encrypt any new data. Each key has a designated primary version at any point in time, which Cloud KMS uses to encrypt data.

17. After rotating a key, its previous key versions (which no longer are primary) are neither disabled or destroyed, and remain available for decrypting data.

18. Encryption keys may be rotated in two ways:
    - Regular rotation: Regularly rotate the encryption key used, limiting the amount of data protected by a single key. Regular rotation may be required for internal business compliance.
    - Irregular rotation: Ad-hoc rotation after a suspected incident, as an additional stopgap. Data encrypted with the previous version of the key may also need to be re-encrypted.

19. The key used to encrypt data itself is called a **data encryption key (DEK)**.

20. The DEK is encrypted (also known as wrapped) by a **key encryption key (KEK)**. The process of encrypting a key with another key is known as envelope encryption.

21. How to encrypt data using envelope encryption? : The process of encrypting data is to generate a DEK locally, encrypt data with the DEK, use a KEK to wrap the DEK, and then store the encrypted data and the wrapped DEK.

!()[https://cloud.google.com/kms/images/envelope_encryption_store.svg]

22. How to decrypt data using envelope encryption: The process of decrypting data is to retrieve the encrypted data and the wrapped DEK, retrieve the KEK that wrapped the DEK, use the KEK to unwrap the DEK, and then use the unwrapped DEK to decrypt the data

!()[https://cloud.google.com/kms/images/envelope_encryption_retrieve.svg]
