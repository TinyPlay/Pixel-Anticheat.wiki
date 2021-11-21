# About Network Time
You can get current network time using this class via (https://worldtimeapi.org/) or current local time.
All time presented by UTC timestamp (Unixtime)

## Time Hack Detector
You can use Time Hack Detector class to compare system and network time automatically.

**Read more here:**<br/>
https://github.com/TinyPlay/Pixel-Anticheat/wiki/Detectors-API#time-hack-detector

## API Reference
| Method | Params | Returns |  Usage |
| --- | --- | --- | --- |
| GetCurrentNetworkTime() | Action<int> onTimeRecieved<br/>Action onRequestError | - | Get Current Network timestamp (in UTC) from WorldTimeAPI) |
| GetCurrentLocalTime() | - | local timestamp (UTC) | Get Current Local timestamp (in UTC) | 
| SecondsElapsed() | int t1<br/>int t2 | Difference between two timestamps (Unix Time) in seconds) | Get Difference between two timestamps in seconds |