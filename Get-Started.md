## Anti-Cheat Library Features
Pixel Anti-Cheat includes a large set of different features, most of which can work in automatic mode without any modification and are activated by a couple of lines of code.<br/><br/>

Keep in mind that trusting the client to work with data is always a risk, and no anti-cheat will save you from data spoofing, but it will make it much harder for the cheater to do so. If you want to make a safe application, only work with data on the server and only use the client to display the result.
<br/><br/>

**Pixel Anti-Cheat includes:**
- Example work and UI for cheaters;
- Several classes of cheater detectors;
- Classes for working safely with PlayerPrefs and the file system, using encryption;
- Classes for getting time from the Internet;
- Basic types with encryption to protect against spoofing in memory (for example via Cheat Engine or similar);

**Cheatin Detection Modules:**
- Speed Hack Detection;
- Teleport Hack Detection;
- Time Hack Detection (offline and online);
- Wall Hack Detection;
- Assembly Injection Detection;
- Memory Hack Detection (only for Secured base types);

**Secured Base Types:**
- Bool, Byte, Float, Double, Decimal, Int, String, Char, Long, Short;
- UInt, ULong, UShort, SByte;
- Quaternion, Vector2, Vector3, Vector4;

**Additional Modules:**
- Secured PlayerPrefs (Encrypted PlayerPrefs analog);
- Secured File IO (Save and Load Encrypted files);
- Network Timestamp request;

## Installation
1. Download [Pixel Anti-Cheat Latest Release here](https://github.com/TinyPlay/Pixel-Anticheat/releases).
2. Install **pixel-anticheat.unitypackage** from **Pixel-Anticheat/Packages/** folder.
3. Open **ExampleScene** and learn how it works.