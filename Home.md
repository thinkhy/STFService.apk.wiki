Welcome to the STFService.apk wiki!

* how to detect if an Android device is rooted
   - https://stackoverflow.com/questions/1101380/determine-if-running-on-a-rooted-device

* where the code should be added?
   
   -  https://github.com/Malinskiy/STFService.apk/tree/5712bb63140a21d74357c5004df392cecca417db/app/src/main/java/jp/co/cyberagent/stf/query
   - add a new class GetRootStatusResponder.java 

   - service will be called by STF backend code: https://github.com/thinkhy/stf/blob/master/lib/units/device/plugins/service.js  