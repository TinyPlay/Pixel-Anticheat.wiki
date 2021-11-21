## About Secured Prefs
This class is analogous to PlayerPrefs, but with protected (encrypted) values for protection against modification.

However, for higher security, we recommend that you use server storage and processing.

## Get Started
**Call this methods to use Secured Prefs:**

```csharp
SecuredPrefs.SetBool("myBool", true); // For Example
```

## API Reference (Short)
| Method | Params | Return | Usage |
| --- | --- | --- | --- |
| ForceLockToDeviceInit | - | - | Allows forcing device id obtaining on demand. Otherwise, it will be obtained automatically on first usage. |
| SetNewCryptoKey | string newKey | - | Allows changing default crypto key. |
| SetInt | string key<br/>int value | - | Set Int Value to Secured PlayerPrefs |
| GetInt | string key | - | Get Int Value from Secured PlayerPrefs |
| GetInt | string key<br/>int defaultValue | - | Get Int Value from Secured PlayerPrefs or return default value |
| SetBool | string key<br/>bool value | - | Set Bool Value to Secured PlayerPrefs |
| GetBool | string key | - | Get Bool Value from Secured PlayerPrefs |
| GetBool | string key<br/>bool defaultValue | - | Get Bool from Secured PlayerPrefs or return default value |
| SetUInt | string key<br/>uint value | - | Set UInt Value to Secured PlayerPrefs |
| GetUInt | string key | - | Get UInt Value from Secured PlayerPrefs |
| GetUInt | string key<br/>uint defaultValue | - | Get UInt value from Secured PlayerPrefs or return default value |
| SetString | string key<br/>string value | - | Set String Value to Secured PlayerPrefs |
| GetString | string key | - | Get String Value from Secured PlayerPrefs |
| GetString | string key<br/>string defaultValue | - | Get String value from Secured PlayerPrefs or return default value |
| SetFloat | string key<br/>float value | - | Set Float Value to Secured PlayerPrefs |
| GetFloat | string key | - | Get Float Value from Secured PlayerPrefs |
| GetFloat | string key<br/>float defaultValue | - | Get Float from Secured PlayerPrefs or return default value |
| HasKey | string key | bool result | Returns true if key exists in the SecuredPrefs or in regular PlayerPrefs. |
| DeleteKey | string key | - | Removes key and its corresponding value from the SecuredPrefs and regular PlayerPrefs. | 
| DeleteAll | - | - | Removes all keys and values from the preferences, including anything saved with regular PlayerPrefs. Use with caution! |
| Save | - | - | Writes all modified preferences to disk. |

**All Supported Types:**
- int, uint, string, float, double, long, bool, byte[];
- Vector2, Vector3, Vector4, Quaternion;
- Color, Rect;