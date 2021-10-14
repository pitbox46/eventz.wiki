Main functions or trigger functions fire when the specified trigger is hit. These are the functions that actually determine the event. Each trigger sends a specific set of parameters to the function which can be found [here](https://docs.google.com/spreadsheets/d/1WOazCyE3IVrIw652zg5yj3R8fkxoBAdZVBbpTN-Vdcc/edit?usp=sharing). 

# previousValues
perviousValues contains the object returned from the previous invocation of the function for this contestant. This means if you
```javascript
return {
   "count": 5
}
```
then you can call previousValues.count and it should be 5 the next time the function is triggered. 

# globalData
perviousValues contains globalData which is shared among all contestants. globalData can be set by adding it as a member of the return object (which means it will also be a member of previousValues). This means if you
```javascript
return {
   "count": 5,
   "globalData": {
      "globalCount": 5
   }
}
```
then globalData["globalCount"] will = 5 in the next invocation from any contestant. Meanwhile, previousValues.count = 5 and previousValues.global_data.globalCount = 5. Keep in mind that the global data from previousValues may not be up to date as it only reflects the data from the previous invocation done by the specific contestant. Use the globalData parameter to retrieve shared data. Furthermore, data returned from the start object will be in `globalData["startData"]["0"]["tame_mob"]`. It follows this location `globalData["startData"][(string of event gate index)][(trigger name)]`

# metaData
Meta data contains information that the mod is meant to read and use. **This data is only for the current contestant and is not global**. This includes: 
* `"completed": (boolean)` Tells the mod if the contestant has passed the condition
* `"broadcastMessage": (String)` Tells the mod to broadcast a message. The mod will automatically delete this element after it is used to avoid the message repeating unexpectedly.
* `"contestantMessage": (String)` Tells mod to broadcast a message to current contestants (can be known via parameter `contestantName`). The mod will automatically delete this element after it is used to avoid the message repeating unexpectedly.
```javascript
return {
   "metaData": {
      "completed": false
   }
   "count": 5,
   "globalData": {
      "globalCount": 5
   }
}
```