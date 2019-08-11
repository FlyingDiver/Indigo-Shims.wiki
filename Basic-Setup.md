First, you need some IoT devices publishing messages, and an MQTT Broker. And the MQTT plugin. Get all of that working first. For this example, I'm going to use the following topic/payload. In this topic, the device-specific name is the "wemos1" part of the topic.

```
devices/wemos1/tele/SENSOR = 
{
    "Time":"2019-08-04T09:16:14",
    "BME280":{
        "Temperature":84.3,
        "Humidity":31.3,
        "Pressure":995.74
    },
    "TempUnit":"F"
}
```

We have one device with three useful data items in the payload. We'll create THREE indigo devices, each representing one payload value. As a bonus, all three devices will have all three values as states.

First, make sure that the MQTT plugin Broker devices is subscribed to the topic:

[[https://github.com/FlyingDiver/WikiDocs/blob/master/Shims-Basic-1.png]]

You could do a more specific subscription, but then you would need one for each device.

Next, we need a trigger for this topic to tell the MQTT plugin to do something with it when it's received. I considered automatically creating a trigger for each subscribed topic, but it's not possible with the current API.

[[https://github.com/FlyingDiver/WikiDocs/blob/master/Shims-Basic-2.png]]

This is a "Topic Component Match" trigger. You need to pick the Broker device, then build a list of topic component match items. Each item in the list (going down) matches a component of the topic string (delimited by the slashes, left to right). So this matches the topic string for "wemos1", with a wild-card in the second spot. Which means it'll match "wemos1" or anything with an otherwise identical topic string. Again, it could have been designed to exactly match this one payload, but it's not required. To change the topic list, just delete components and add them back in. Unfortunately, I couldn't figure out a way to allow re-ordering of the list items.

At the bottom of this panel is a shortcut that performs an operation which would normally be done within the action list associated with this Trigger. It's here because 99% of the time you're going to want it, and because by doing this during trigger processing we're avoiding a race condition which could potentially change the data in the Broker device before the action would get performed. The last item here is the "Message Type". This is another field where I'm not sure what the best name is. It's a string that is a unique identifier for the kind of payload message this is. It's used to filter the messages obtained by the recipient device/script. Payloads with similar structures can use the same identifier. The Shims plugin is flexible enough that it doesn't require a unique identifier for every device. Just similar devices.

That's it for setup in MQTT. Next is to configure the [[https://github.com/FlyingDiver/Indigo-Shims/releases]](Shims plugin)

The devices we want to create to represent the wemos1 IoT devices are all Sensor devices with values (not just on/off). So create a Shims->Value Sensor Device.
