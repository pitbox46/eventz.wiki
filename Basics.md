Eventz allows server owners to define their own events using JavaScript and implement them using any of the predefined triggers found [here](https://docs.google.com/spreadsheets/d/1WOazCyE3IVrIw652zg5yj3R8fkxoBAdZVBbpTN-Vdcc/edit?usp=sharing). 

Once a world has been created, a folder named "eventz" will be created which contains both events.json and a "scripts" folder. The events.json contains the events that will be fired while the scripts folders will contain .js files that contain start and trigger functions.

Example of a events.json
```json
{
    "test_event": {
        "title": "Test Event!!!",
        "description": "Test description!",
        "start_method": "",
        "gates": [
            {
                "description": "First stage of the event",
                "operator": "AND",
                "global": false,
                "conditions": [
                    {
                        "trigger": "tame_mob",
                        "start_method": "StartEvents.js#startTameFiveWolves",
                        "trigger_method": "Events.js#tameFiveWolves"
                    }
                ]
            }
        ],
        "type": "INDIVIDUAL",
        "winners": 1,
        "duration": 1000,
        "moneta_reward": 1000000,
        "item_reward": ""
    }
}
```
Example of a script file 
```javascript
function tameFiveWolves(previousValues, globalData, contestantName, uuid, playerName, entityType) {
    if(entityType === "minecraft:wolf") {
        var count = !(previousValues === null) && !isNaN(previousValues.wolfCount) ? previousValues.wolfCount + 1 : 1;
        if(count == 2) {
            return {
                "meta_data": {
                    "completed":true
                }
            };
        }
        return {
            "meta_data": {
                "completed": false
            },
            "wolfCount": count
        };
    }
    return { 
        "meta_data": {
            "completed": false
        },
        "wolfCount": count
    };
}
```