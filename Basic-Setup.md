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