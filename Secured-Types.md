# About Secured Types
**Secured Types** - Encrypted in Memory basic types analogs. You can manage this types like a default types, but with storing ecnrypted values in memory / player prefs etc.

## Available Types
Currently available Secured types:

| Secured Type | Default Type Analog |
| --- | --- | 
| SecuredBool | bool |
| SecuredByte | byte |
| SecuredChar | char |
| SecuredColor | Color |
| SecuredColor32 | Color32 |
| SecuredDecimal | decimal |
| SecuredDouble | double |
| SecuredFloat | float |
| SecuredInt | int | 
| SecuredLong | long |
| SecuredQuaternion | Quaternion |
| SecuredSByte | sbyte |
| SecuredShort | short |
| SecuredString | string |
| SecuredUInt | uint |
| SecuredULong | ulong |
| SecuredUShort | ushort |
| SecuredVector2 | Vector2 |
| SecuredVector3 | Vector3 |
| SecuredVector4 | Vector4 | 

Some types has logical operators like "==" and "!=" and arithmetic operators like "+", "-", "/", "++" etc.

## Get Started
You can work with this types like as with basic types:
```csharp
SecuredFloat myFloat = 24f;
Debug.Log(myFloat.GetEncrypted());
```

## Change Security Keys
To setup custom security keys you can use **AntiCheat.Instance()**:
```csharp
AntiCheat.Instance().SetupSecuredTypesKeys(new SecuredTypesEncryptionKeys(){
    boolKey = 25,
    stringKey = "AS*dgbaSD"
    // etc.
});
```

## Memory Hack Detection
To use Memory Hack Detection with SecuredTypes - please, use **MemoryHackDetector** class:
https://github.com/TinyPlay/Pixel-Anticheat/wiki/Detectors-API#memory-hack-detector