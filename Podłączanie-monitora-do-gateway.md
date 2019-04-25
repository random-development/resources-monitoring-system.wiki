http://hibron.usermd.net:5000/monitor/manage

Check working at: http://hibron.usermd.net:5000/gateway/monitors

Connecting monitor to gateway

## POST `/monitor/manage`

Add monitor to gateway

values in JSON data:
name - name of monitor
url - url of monitor API

Example:

    {
        "name": "monitor_dsub",
        "url": "http://hibron.usermd.net:5000/mock/monitors/monitor_dsub/"
    }

## DELETE `/monitor/manage`

Delete monitor from gateway

values in JSON data:
name - name of monitor
url - url of monitor API

Example:

    {
        "name": "monitor_dsub",
        "url": "http://hibron.usermd.net:5000/mock/monitors/monitor_dsub/"
    }

## GET `/monitor/reset`

reset all data about monitors(remove all monitors from app) in case of failure or bug