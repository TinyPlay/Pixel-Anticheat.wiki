## Secured Files Class
This class provides secure (encrypted access) to read and write data. It can be useful for saving game data or for writing/reading entire objects using popular encryption methods.

**Currently available encryption and hashing methods are:**<br/>
AES, RSA, Base64, MD5, SHA, xxHash

## API Reference
**For SecuredFile.cs:**

| Method | Params | Returns | Usage |
| --- | --- | --- | --- |
| UpdateEncryptionKey | string key | - | Update Current Encryption Key for SecuredFile Class |
| GetEnryptionKey | - | string key | Return Current Encryption Key |
| ReadFile | string path<br/>Encoding encoding = null | string result | Read text file with Encoding |
| ReadEncryptedFile | string path<br/>FileEncryptionType encryptionType = FileEncryptionType.Base64<br/>Encoding encoding = null | string result | Read and Decrypt text file |
| ReadBinary | string path | byte[] result | Read Binary File |
| ReadEncryptedBinary | string path<br/>FileEncryptionType encryptionType = FileEncryptionType.AES | byte[] result | Read and Decrypt bynary File |
| ReadFileFromResources | string resource | string result | Read text file from resources |
| ReadEncryptedFileFromResources | string resource<br/>FileEncryptionType encryptionType = FileEncryptionType.Base64 | string result | Read and Decrypt Text File from Resources |
| ReadBinaryFromResources | string resource | byte[] result | Read Binary File from Resources |
| ReadEncryptedBinaryFromResources | string resource<br/>FileEncryptionType encryptionType = FileEncryptionType.AES | byte[] result | Read and Decrypt Binary File From Resources |
| SaveFile | string path<br/>string content<br/>Encoding encoding = null | - | Save text file with Encoding |
| SaveEncryptedFile | string path<br/>string content<br/>FileEncryptionType encryptionType = FileEncryptionType.Base64<br/>Encoding encoding = null | - | Encrypt and Save text file with encoding to path |
| SaveBinary | string path<br/>byte[] content | - | Save bytes array to binary file |
| SaveEncryptedBinary | string path<br/>byte[] content<br/>FileEncryptionType encryptionType = FileEncryptionType.AES | - | Encode bytes array and save to binary data |
| CopyFile | string originalFilePath<br/>string destinationFilePath<br/>bool overwrite = false | - | Copy File to Destination |
| RemoveFile | string path | - | Remove File from path |