# Settings

| Entry                      | Type    | Default      | Required | Explanation                                                                                                                                     |
| -------------------------- | ------- | ------------ | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Name                       | String  | Xfinity Home | true     | What Name To Display In The Logs                                                                                                                |
| Refresh Token              | String  | N/A          | false    | What Token To Use When Logging In, Will Use Token From Previous Boot If Possible                                                                |
| Pin                        | String  | N/A          | false    | Used For Arming And Disarming, Leave Blank To Disable This Feature                                                                              |
| Include Temperature Sensors | Boolean | false        | true     | Add A Temperature Sensor For Each Device That Supports It In HomeKit                                                                             |
| Log Level                  | Number  | 3            | false    | How Much To Display In The Homebridge Log: `0: None, 1: Arm/Disarm Events, 2: On/Off/Bypass Events, 3: Open/Close/Motion Events, 4: Everything` |
