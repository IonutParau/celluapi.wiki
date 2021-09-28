# What is mod to mod communication?

Mod-to-Mod communication is where 2 or more mods talk to eachother. That means that they share data or inform others of certain things.

# When would it be useful?

Not all mods work with all mods. But mod-to-mod communication can allow mods to acknowledge eachother and try to work well together.

# How do 2 mods communicate?

Here are the methods:

### Global manipulation or usage

You can make a function global or a variable global and mods can use that function to communicate or use the variable to alert eachother.

### Mod signaling

CelLuAPI has a way for mod-to-mod communcation that is pretty simple. Mods, in their return table, can put a property called onModSignalRecieved which is a function that gets 2 parameters, the signal sender (aka where the signal claims it was from) and the signal itself (the data sent).

You can also send one using sendSignal(whereItCameFrom, whereItMustGo, theSignalData) or broadcastSignal(whereItCameFrom, theSignalData). boradcastSignal sends it to all mods btw.

But, maybe the built-in signaling is too difficult? Well, there is the Synapse mod that adds a new signaling API. It may become a part of CelLuAPI, tho that is not quite confirmed.

### The Synapse API

This documentation is based off of Synapse 0.1, so it may be a bit behind.

Synapse is not that similar to the built-in signaling API, but it is still pretty intuitive.

The global Synapse object is a table containing functions.

The functions are:
- addListener
- removeListener
- setListener
- createMessageBlock
- isListener
- connect

**Synapse.addListener**

It takes 2 arguments, the id and a callback function.

The callback function gets one parameter, the message sent. It can also return a response.

**Synapse.removeListener**

It takes id, and removes the listener.

**Synapse.setListener**

It takes id and new callback. Overrides callback based off of id.

**Synapse.createMessageBlock**

It takes 2 arguments, message and status code, and gives a table with 2 properties, msg (the message) and code (the status). The status code can be literally anything, so can the message.

**Synapse.isListener**

It takes 1 argument, the id, and returns if there is a listener with that id. Note: all listener IDs must be unique.

**Synapse.connect**

It takes 2 arguments, the listener connecting and the listener to connect to.

It returns a object, that object has 4 properties, connector (the id of the listener connecting to some other listener), connected (the id of the listener its connected to), signal (function that gets one property, the message, and sends it to the connected listener. The listener that is connecting is also gonna get the response, and this function also returns the response of the listener.), and then signalVanilla (uses vanilla sendSignal)