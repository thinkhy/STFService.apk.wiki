Welcome to the STFService.apk wiki!

* how to detect if an Android device is rooted
   - https://stackoverflow.com/questions/1101380/determine-if-running-on-a-rooted-device

* where the code should be added?
   
   -  https://github.com/Malinskiy/STFService.apk/tree/5712bb63140a21d74357c5004df392cecca417db/app/src/main/java/jp/co/cyberagent/stf/query
   - add a new class GetRootStatusResponder.java 

   - service will be called by STF backend code: https://github.com/thinkhy/stf/blob/master/lib/units/device/plugins/service.js  
 
* the process of Rebooting device
   1. access Restful API **periodically** via `curl -X GET http://39.104.159.114:18000/action/{deviceSerial}` 
   2. parse the response(JSON) and get the action name and action ID
   3. if action name == "rebootDevice" then 
   ```
        write log info "{timestamp} {action ID} {action Name} starting" into the file '/sdcard/device_operations.log'    
        try to issue shell command to reboot the Android device
        After rebooting, the STFService.apk would be restarted too, read the log file /sdcard/device_operations.log, get all the action ID when last field of line is "starting"
        Iterate the ID list and reply the server by accessing the Restful API `curl -X DELETE -v http://39.104.159.114:18000/action?ID={ID}`
        Remove the log file '/sdcard/device_operations.log'               
   ```        
