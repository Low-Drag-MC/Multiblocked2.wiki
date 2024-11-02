# Events
All events can be found here:
* [`MBDStartupEvents`](https://github.com/Low-Drag-MC/Multiblocked2/blob/1.20.1/src/main/java/com/lowdragmc/mbd2/integration/kubejs/events/MBDStartupEvents.java)
* [`MBDServerEvents`](https://github.com/Low-Drag-MC/Multiblocked2/blob/1.20.1/src/main/java/com/lowdragmc/mbd2/integration/kubejs/events/MBDServerEvents.java)
* [`MBDClientEvents`](https://github.com/Low-Drag-MC/Multiblocked2/blob/1.20.1/src/main/java/com/lowdragmc/mbd2/integration/kubejs/events/MBDClientEvents.java)

# Registry Events
**W.I.P**

# Machine Events
check [`MBDServerEvents`](https://github.com/Low-Drag-MC/Multiblocked2/blob/1.20.1/src/main/java/com/lowdragmc/mbd2/integration/kubejs/events/MBDServerEvents.java)
and [`MBDClientEvents`](https://github.com/Low-Drag-MC/Multiblocked2/blob/1.20.1/src/main/java/com/lowdragmc/mbd2/integration/kubejs/events/MBDClientEvents.java) for details.
This is an example of using it.
```javascript
MBDMachineEvents.onOpenUI("mbd2:machine_id", e => {
    let event = e.event; // NOTE! you have to use it to get the actually event instance.
    let machine = event.machine;
    let machienID = machine.getDefinition().id();
    console.log("Open UI!! id: " + machienID)
})
```