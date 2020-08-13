# HOWTO push your metrics to MRTC

## Gauge
```python
import json
import requests
import time

mrtc_url = '127.0.0.1:8087'

metric = {
  'name': 'myfirstmetric',
  'description': 'My metric description',
  'labels': {
    'path': '/',
    'error': '400',
  },
  'value': 2, # example for API request time
  'date': int(time.time()),
}

r = requests.post(mrtc_url+'/handler/gauge', data=json.dumps(metric))
assert r.status_code == "200"
```