# Howto push metrics to mrtc
## Counter
```python
import requests
import json

metric = {
    "date": 1234567891,
    "description": "Your first counter metric",
    "labels": {
        "label1": "232",
        "label2": "dsds"
    },
    "name": "supermetric",
    "type": "counter",
    "value": 283.5
}

requests.post('mrtcapp/handler/counter/', data=json.dumps(metric))
```
