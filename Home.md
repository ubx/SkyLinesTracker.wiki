Features

   * SkyLines Live Tracking
   * Configure Tracking key
   * Configure Tracking interval
   * Run as background service
   * Enable auto start tracking on phone boot complete
   * Enable configuration through receiving SMS
     * SMS syntax (case-insensitive): SLT *key*=*value* *key*=*value* ...
     * Keys:
       * KEY: Live Tracking key, value: hex string 
       * INT: Live Tracking interval, value: seconds
       * AUTO: Enable auto start tracking on phone boot complete, value: ON|OFF
       * SMS: Enable configuration through receiving SMS, value: ON|OFF
       * LIVE: Start or stop live tracking, value: ON|OFF  
     * Examlpe: "SLT Key=123456 INT=10"


Usage
   * Live Tracking checkbook: switch tracking on/off. Display status (Waiting, GPS position ...) 
   * **Exit** button: Stop tracking
   * **Home** button: Returns to the main screen, if the tracker is on it still runs.
   * **Menu** button: Exit -> stops tracking, About -> displays info, Settings-> for changing settings
   

