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