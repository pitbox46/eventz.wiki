Starting functions have the purpose of providing information to the mod at the start of the condition. The returned values of start functions will also be sent as a part of global data. You would find it under globalData.start_data

Certain triggers have information that _must_ be passed into them. [This spreadsheet](https://docs.google.com/spreadsheets/d/1WOazCyE3IVrIw652zg5yj3R8fkxoBAdZVBbpTN-Vdcc/edit?usp=sharing) contains all information on what information certain triggers need. 

Along with the trigger specific values, start functions can also include the following properties
* `"timer": [number]` This is for timed events. The time should be in _milliseconds_ since January 1, 1970. Once a timed event is over, the main function (not the start function) will be triggered with the property "timeUp": true in the globalData parameter. 
* `"broadcastMessage": [String]` This will send a global message to everyone on the server
* `"visibleBoundary": [JSObject]` This will create a world border that is only visible and doesn't do damage. Useful for outlining areas

A few examples of start functions
```javascript
//Trigger: "random_smelt"
function startRandomSmeltTest() {
    return {
        "potential_ingredients": [
            "minecraft:dark_oak_log",
            "minecraft:sand",
            "minecraft:oak_planks"
        ]
    }
}

//Trigger: "interface_block"
function startInterfaceBlockTest() {
    return {
        "item_input": "minecraft:stone"
    }
}

//Trigger: "player_eat_food"
function startFoodExample() {
    return {
        "timer": Date.prototype.getTime() + 1000 * 60 //One minute timer
    }
}

//Visible boundary examples
function kingOfTheHill() {
    return {
        "broadcastMessage": "Boundary from (0,0) to (20, 20)",
        "visibleBoundary": {
            "xMin": 0,
            "xMax": 20,
            "zMin": 0,
            "zMax": 20
        },
        "timer": Date.prototype.getTime() + (1000 * 10)
    };
}
```