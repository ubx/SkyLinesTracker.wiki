[[SkyLinesTracker]] - [[Testing]]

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
     * Example: "SLT Key=123456 INT=10"
   * Select server address resolution mode
     * DNS: the default, use domain name server address resolution
     * fix: use the fix server ip address 95.128.34.172. Use this for special cases where you don't want to use DNS

Usage
   * **Main Screen:** Live Tracking check book, switch tracking on/off. Display status (Waiting, GPS position ...) 
   * **Return** button: Returns to the previous screen, if the tracker is switched on, it runs in background
   * **Home** button: Returns to the main screen, if the tracker is switched on, it runs in background
   * **Menu** button: **Exit** -> Stops tracking, **About** -> displays info, **Settings** -> change settings

Restrictions
   * GPS should be switched on if _auto start tracking on phone boot complete_ is enabled
   * The phone must have an internet connection
   * **Tracking interval** and **Tracking key** changes will take effect when you restart the tracker (switch tracking off/on)
   

