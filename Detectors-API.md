## Welcome to Cheat Detectors API
Each cheat detector has tamper detection events, as well as various basic methods, which you can find in the BaseDetector class. Each detector is inherited from it.

**List of Detectors:**
- [Speedhack Detector](https://github.com/TinyPlay/Pixel-Anticheat/wiki/_new#speed-hack-detector)
- [Wallhack Detector](https://github.com/TinyPlay/Pixel-Anticheat/wiki/_new#wall-hack-detector)
- [Teleport Detector](https://github.com/TinyPlay/Pixel-Anticheat/wiki/_new#teleport-detector)
- [Injection Detector](https://github.com/TinyPlay/Pixel-Anticheat/wiki/_new#injection-detector)
- [Memory Hack Detector](https://github.com/TinyPlay/Pixel-Anticheat/wiki/_new#memory-hack-detector)
- [Time Hack Detector](https://github.com/TinyPlay/Pixel-Anticheat/wiki/_new#time-hack-detector)
- [Base Detector](https://github.com/TinyPlay/Pixel-Anticheat/wiki/_new#base-detector)

## Detectors Basics
Each detector is inherited from the base class **BaseDetector**. To run the detector manually, you must use approximately the following code:
```csharp
AntiCheat.Instance().GetDetector<TimeHackDetector>().StartDetector();
```

However, if you use the **InitializeAllDetectors()** method in **AntiCheat.Instance()**, you don't need to re-initialize it.

The detector stops working after the **OnCheatingDetected** event is triggered. After that, you must use the **StartDetector()** method to reuse Detector:
```csharp
AntiCheat.Instance().GetDetector<TimeHackDetector>().StartDetector();
```

## Speed Hack Detector
Speed Hack Detector is designed to detect the presence of a hack that increases the player's speed. This is usually achieved by speeding up the game time. If successful, it triggers the **OnCheatingDetected** event.

To determine the hack - we always compare the intra-game time with the real one.

### Detector Params
| Param | Type | Usage |
| ---   | ---  | ---  |
| **interval** | float | Speedhack Detection Interval in seconds |
| **maxFalsePositives** | byte | Max Available False Positive Detections |
| **coolDown** | int | Speedhack Detection Cooldown |

### API Reference
| Method | Params | Return | Usage |
| --- | --- | --- | --- |
| **SetupDetector** (override) | **IDetectorConfig** - Configuration | - | Setup Detector Instance |
| **StartDetector** (override) | - | - | Start Detector Workflow |
| **StopDetector** (override) | - | - | Stop Detector Workflow |
| **PauseDetector** (override) | - | - | Pause Detector |
| **ResumeDetector** (override) | - | - | Resume Detector |
| **DisposeDetector** (override) | - | - | Dispoose Detector |
| **IsRunning** (override) | - | - | - | Is Detector Runned? |
| **OnCheatingDetected** (event) | - | **string** - Detector Message | Cheating Detection Event |


## Wall Hack Detector
Determines the presence of **Wallhack** for the player. Works with **RigidBody** or **Character Controller**. If successful, it triggers the **OnCheatingDetected** event.

### Detector Params
| Param | Type | Usage |
| ---   | ---  | ---  |
| **spawnPosition** | Vector3 | Wall Hack Detection spawn Position |

### API Reference
| Method | Params | Return | Usage |
| --- | --- | --- | --- |
| **SetupDetector** (override) | **IDetectorConfig** - Configuration | - | Setup Detector Instance |
| **StartDetector** (override) | - | - | Start Detector Workflow |
| **StopDetector** (override) | - | - | Stop Detector Workflow |
| **PauseDetector** (override) | - | - | Pause Detector |
| **ResumeDetector** (override) | - | - | Resume Detector |
| **DisposeDetector** (override) | - | - | Dispoose Detector |
| **IsRunning** (override) | - | - | - | Is Detector Runned? |
| **OnCheatingDetected** (event) | - | **string** - Detector Message | Cheating Detection Event |

## Teleport Detector
Determines if teleports are available for the player. To determine this, it uses the maximum allowed speed of the player's movement in space. If successful, it triggers the event **OnCheatingDetected**

### Detector Params
| Param | Type | Usage |
| ---   | ---  | ---  |
| **availableSpeedPerSecond** | Vector3 | Available Speed per Second for Detector Target |
| **detectorTarget** | Transform | Teleport Detector Target |

### API Reference
| Method | Params | Return | Usage |
| --- | --- | --- | --- |
| **SetupDetector** (override) | **IDetectorConfig** - Configuration | - | Setup Detector Instance |
| **StartDetector** (override) | - | - | Start Detector Workflow |
| **StopDetector** (override) | - | - | Stop Detector Workflow |
| **PauseDetector** (override) | - | - | Pause Detector |
| **ResumeDetector** (override) | - | - | Resume Detector |
| **DisposeDetector** (override) | - | - | Dispoose Detector |
| **IsRunning** (override) | - | - | - | Is Detector Runned? |
| **OnCheatingDetected** (event) | - | **string** - Detector Message | Cheating Detection Event |

## Injection Detector
Determines if dependencies are embedded while the application is running. If successful, it triggers the **OnCheatingDetected** event

**Important: You must enable the Injection Detector in the editor before using this function and add a dependency whitelist.**

### Detector Params
| Param | Type | Usage |
| ---   | ---  | ---  |

### API Reference
| Method | Params | Return | Usage |
| --- | --- | --- | --- |
| **SetupDetector** (override) | **IDetectorConfig** - Configuration | - | Setup Detector Instance |
| **StartDetector** (override) | - | - | Start Detector Workflow |
| **StopDetector** (override) | - | - | Stop Detector Workflow |
| **PauseDetector** (override) | - | - | Pause Detector |
| **ResumeDetector** (override) | - | - | Resume Detector |
| **DisposeDetector** (override) | - | - | Dispoose Detector |
| **IsRunning** (override) | - | - | - | Is Detector Runned? |
| **OnCheatingDetected** (event) | - | **string** - Detector Message | Cheating Detection Event |

## Memory Hack Detector
Detects an attempt to tamper with protected types in memory. If successful, it triggers the event **OnCheatingDetected**

**Important. To use this detector, you need to use the protected types presented in Pixel Anti-Cheat for important data.**

### Detector Params
| Param | Type | Usage |
| ---   | ---  | ---  |
| **floatEpsilon** | float | Tolerance Level for Secured Value Type (float) |
| **vector2Epsilon** | float | Tolerance Level for Secured Value Type (Vector2) |
| **vector3Epsilon** | float | Tolerance Level for Secured Value Type (Vector3) |
| **vector4Epsilon** | float | Tolerance Level for Secured Value Type (Vector4) |
| **quaternionEpsilon** | float | Tolerance Level for Secured Value Type (Quaternion) |

### API Reference
| Method | Params | Return | Usage |
| --- | --- | --- | --- |
| **SetupDetector** (override) | **IDetectorConfig** - Configuration | - | Setup Detector Instance |
| **StartDetector** (override) | - | - | Start Detector Workflow |
| **StopDetector** (override) | - | - | Stop Detector Workflow |
| **PauseDetector** (override) | - | - | Pause Detector |
| **ResumeDetector** (override) | - | - | Resume Detector |
| **DisposeDetector** (override) | - | - | Dispoose Detector |
| **IsRunning** (override) | - | - | - | Is Detector Runned? |
| **OnCheatingDetected** (event) | - | **string** - Detector Message | Cheating Detection Event |

## Time Hack Detector
Determines an attempt to hack the game by rewinding time. Can compare time within one session based on local time, or using time from the internet. If successful, it triggers event **OnCheatingDetected**.

### Detector Params
| Param | Type | Usage |
| ---   | ---  | ---  |
| **timeCheckInterval** | float | Detect Time Hack every X seconds |
| **availableTolerance** | int | Available tolerance for Time compare in seconds |
| **networkCompare** | bool | Use Network time to compare with Locale |

### API Reference
| Method | Params | Return | Usage |
| --- | --- | --- | --- |
| **SetupDetector** (override) | **IDetectorConfig** - Configuration | - | Setup Detector Instance |
| **StartDetector** (override) | - | - | Start Detector Workflow |
| **StopDetector** (override) | - | - | Stop Detector Workflow |
| **PauseDetector** (override) | - | - | Pause Detector |
| **ResumeDetector** (override) | - | - | Resume Detector |
| **DisposeDetector** (override) | - | - | Dispoose Detector |
| **IsRunning** (override) | - | - | - | Is Detector Runned? |
| **OnCheatingDetected** (event) | - | **string** - Detector Message | Cheating Detection Event |

## Base Detector
All other detectors are inherited from this class. Please do not change it if you are not sure if you need to.

### API Reference
| Method | Params | Return | Usage |
| --- | --- | --- | --- |
| **SetupDetector** (virtual) | **IDetectorConfig** - Configuration | - | Setup Detector Instance |
| **StartDetector** (virtual) | - | - | Start Detector Workflow |
| **StopDetector** (virtual) | - | - | Stop Detector Workflow |
| **PauseDetector** (virtual) | - | - | Pause Detector |
| **ResumeDetector** (virtual) | - | - | Resume Detector |
| **DisposeDetector** (virtual) | - | - | Dispoose Detector |
| **IsRunning** (virtual) | - | - | - | Is Detector Runned? |
| **OnCheatingDetected** (event) | - | **string** - Detector Message | Cheating Detection Event |