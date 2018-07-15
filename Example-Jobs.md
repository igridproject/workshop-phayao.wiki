Using BigStream Jobs Plugins
## Phayao Weather
* phayao station :: http://api.openweathermap.org/data/2.5/weather?lat=19.0279843&lon=99.8927019&appid=3b82bd346aa885379ae8136478ba91d8
* Job Config
```
{
  "job_id": "example.ex06.weather",
  "active": "true",
  "trigger": {
    "type": "cron",
    "cmd": "*/5 * * * *"
  },
  "data_in": {
    "type": "http-request",
    "param": {
      "url": "http://api.openweathermap.org/data/2.5/weather?lat=19.0279843&lon=99.8927019&appid=3b82bd346aa885379ae8136478ba91d8",
      "encoding": "json"
    }
  },
  "data_transform": {
    "type": "transform",
    "param": {
      "script": [
        "data={}",
        "data.temp=(src.data.main.temp-273.15).toFixed(2)",
        "data.hum=src.data.main.humidity",
        "data.pressure=src.data.main.pressure",
        "data.ts=src.data.dt"
      ]
    }
  },
  "data_out": {
    "type": "storage",
    "param": {
      "storage_name": "example.weather.phayao"
    }
  },
  "_vo": "$"
}
```

## Data In