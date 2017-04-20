### TrackingUser
A user entity of Tracking system.
* userId

### ActivityRecord
A record of type of activity associated with a particular GPS sample.
* isMoving
* odometer
* activityType
* activityConfidence

### AltitudeRecord
A record of altitude related data associated with a particular GPS sample.
* altitudeAccuracy
* altitude

### BatteryRecord
A record of batery data associated with a particular GPS sample.
* batteryLevel
* batteryChargin

### DeviceRecord
Device from which GPS samples are sent.
* uuid
* manufacturer
* model
* version
* platform


### GPSRecord
A GPS record.
* timestamp
* speed
* longitude
* latitude
* heading 
* accuracy
* -> user
* -> altitude
* -> battery
* -> device


### 