## Encryption Classes
These classes provide easy access to encryption and hash creation. You can use them to transmit data securely.

These classes are used to implement a secure data read/write class.

## Classes
Currently Available Encryption / Hash Classes:

| Class | Usage |
| --- | --- |
| AES | AES Encryption Class |
| RSA | RSA Encryption Class |
| Base64 | Base64 Encoding / Decoding Class |
| MD5 | MD5 Hashing Class |
| xxHash | xxHash Hashing Class |
| SHA | SHA1, SHA256, SHA512 Hashing Class |

## API Reference
### **For AES Class:**

| Method | Params | Returns | Usage |
| --- | --- | --- | --- |
| UpdateEncryptionKeySize | int bufferKeySize = 32<br/>int blockSize = 256<br/>int keySize = 256 | - | Update AES Key Size |
| Encrypt | string plane<br/>string password | string result | Encrypt plane text with AES |
| Encrypt | byte[] src<br/>string password | byte[] result | Encrypt byte array with AES | 
| Decrypt | string encrtpted<br/>string password | string result | Decrypt plane text with AES |
| Decrypt | byte[] src<br/>string password | byre[] result | Decrypt byte array with AES

### **For RSA Class:**

| Method | Params | Returns | Usage |
| --- | --- | --- | --- |
| GenrateKeyPair | int keySize | KeyValuePair<string, string> | Generate Public and Private Key |
| Encrypt | string plane<br/>string publicKey | string encryptedText | Encrypt plane text with RSA |
| Encrypt | byte[] src<br/>string publicKey | byte[] encryptedBinary | Encrypt bytes array with RSA |
| Decrypt | string encrtpted<br/>string privateKey | string decryptedText | Decrypt Plance text with RSA |
| Decrypt | byte[] src<br/>string privateKey | byte[] decryptedText | Decrypt bytes array with RSA |

### **For Base64 Class:**

| Method | Params | Returns | Usage |
| --- | --- | --- | --- |
| Encode | string decodedText | string encodedText | Encode string to base64 string | 
| EncodeBinary | byte[] decodedBytes | string encodedText | Encode byte array to base64 string |
| Decode | string encodedText | string decodedText | Decode base64 string to encoded string |
| DecodeBinary | string encodedText | byte[] decodedBytes | Decode base64 string to byte array |

### **For MD5 Class:**

| Method | Params | Returns | Usage |
| --- | --- | --- | --- |
| GetHash | string data | string hash | Get MD5 for string and return string hash |
| GetHash | byte[] data | string hash | Get MD5 for byte array and return string hash |
| GetBinaryHash | byte[] data | byte[] hash | Get MD5 for byte array and return hashed bytes |

### **For xxHash Class:**

| Method | Params | Returns | Usage |
| --- | --- | --- | --- |
| CalculateHash | byte[] buffer<br/>int length<br/>uint seed = 0 | uint h32 | Calculate xxHash |

### **For SHA Class:**

| Method | Params | Returns | Usage |
| --- | --- | --- | --- |
| GetSHA1Hash | string input | string hash | Get SHA1 Hash for String |
| GetSHA1ByteHash | byte[] input | byte[] hash | Get SHA1 Hash for Bytes Array |
| GetSHA256Hash | string input | string hash | Get SHA256 Hash for String |
| GetSHA256ByteHash | byte[] input | byte[] hash | Get SHA256 Hash for Bytes Array |
| GetSHA512Hash | string input | string hash | Get SHA512 Hash for String |
| GetSHA512ByteHash | byte[] input | byte[] hash | Get SHA512 Hash for Bytes Array |