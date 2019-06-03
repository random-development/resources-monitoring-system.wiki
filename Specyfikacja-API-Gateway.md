# Mock online

Mock dostępny pod adresem: http://www.amock.io/api/Hibron/
oraz
http://hibron.usermd.net:5000/mock/

http://hibron.usermd.net:5000/mock/monitors <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_hdmi <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_komplex <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_dsub <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_bez_kompa <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_hdmi/resources/komp_pod_biurkiem <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_hdmi/resources/komp_za_sciana <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_komplex/resources/przegrzewajacy_sie_komp <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_dsub/resources/komputer_w_stodole <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_hdmi/resources/komp_pod_biurkiem/metrics <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_hdmi/resources/komp_za_sciana/metrics <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_komplex/resources/przegrzewajacy_sie_komp/metrics <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_dsub/resources/komputer_w_stodole/metrics <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_hdmi/resources/komp_pod_biurkiem/metrics/cpu	 <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_hdmi/resources/komp_za_sciana/metrics/temp <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_komplex/resources/przegrzewajacy_sie_komp/metrics/temp <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_komplex/resources/przegrzewajacy_sie_komp/metrics/cpuk <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_dsub/resources/komputer_w_stodole/metrics/cpu <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_hdmi/resources/komp_pod_biurkiem/metrics/cpu/measurements <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_hdmi/resources/komp_za_sciana/metrics/temp/measurements <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_komplex/resources/przegrzewajacy_sie_komp/metrics/temp/measurements <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_komplex/resources/przegrzewajacy_sie_komp/metrics/cpuk/measurements <br>
http://hibron.usermd.net:5000/mock/monitors/monitor_dsub/resources/komputer_w_stodole/metrics/cpu/measurements <br>

# Mock config 
 https://github.com/random-development/resources-monitoring-system/blob/master/mock-gateway.json <br>
https://mockoon.com/ < ściągamy program, instalujemy, uruchamiamy, w menu 'Tools' wybieramy 'Import all environments from file' , wskazujemy powyższy json i uruchamiamy serwer mock

# General info

## Monitor
Represents a monitor in the system. Every machine is connected with single particular monitor as a resource.

Properties:
- name (string)

Resource has various metrics assigned to it.

## Resource 
Represents a single entity in the system for which various metrics are collected. For example: this can  be a single machine.

Properties:
- name (string)

Resource has various metrics assigned to it.

## Metric
Properties:
- name (string)
- type (string: "normal"/"complex")
- userId? (string, only for "complex")
- sourceMetric? (string, only for "complex")
- period? (float, only for "complex")
- interval? (float, only for "complex")

Metric has various measurements.

## Measurement

Properties:
- time (float, timestamp)
- value (float)

# Auth server
At this point we are not defining an API, this will be implementation based (OAuth 2.0).

# Monitor

## GET `/monitors`
Lists all monitors.

Example response:

    [
        {
            "name": "monitorName",
            "resources": 
            [
                {
                        "name": "resourceName",
                        "metrics": [
                            {
                                "name": "cpu",
                                "type": "normal"
                            },  
                            {
                                "name": "cpu",
                                "type": "complex",
                                "userId": "userId",
                                "sourceMetric": "cpu",
                                "period": 3600,
                                "interval": 60
                            }
                      ]
                }
            ]
        }
    ]

## GET `/monitors/:monitorName`
Lists all resources attached to provided monitor.

Example response:

    [
        {
            "name": "resourceName",
            "metrics": [
                {
                    "name": "cpu",
                    "type": "normal"
                }
            ]
        }
    ]

## GET `/monitors/:monitorName/resources/:resourceName`
Returns info about a single resource.

Example response:

    {
        "name": "resourceName",
        "metrics": [
            {
                "name": "cpu",
                "type": "normal"
            }
        ]
    }


## GET `monitors/:monitorName/resources/:resourceName/metrics`
Lists resource metrics.

Example response:

    [
        {
            "name": "cpu",
            "type": "normal"
        }
    ]


## POST `monitors/:monitorName/resources/:resourceName/metrics`
Creates a complex metric.

Body params:
- name - name of creating metric
- userId - id of user who is creating metric
- sourceMetric - type of metric, eg. cpu or temp
- period - period of measurement in seconds, eg. 3600
- interval - interval between single measurement in seconds, eg. 

Example request:

    {
        "name": "complexMeasurement",
        "userId": "userId",
        "sourceMetric": "cpu",
        "type": "COMPLEX",
        "period": 3600,
        "interval": 60
    }
    
In case of successful creation, status 200 is returned

## GET `monitors/:monitorName/resources/:resourceName/metrics/:metricName`
Returns info about a single metric.

Example response:

    {
        "name": "cpu",
        "type": "normal"
    }

Example response:

    {
        "name": "cpu",
        "type": "complex",
        "userId": "userId",
        "sourceMetric": "cpu",
        "period": 3600,
        "interval": 60
    }

## DELETE `monitors/:monitorName/resources/:resourceName/metrics/:metricName`
Removes a complex metric, if this is not a complex metric returns 400 Bad Request.

## GET `monitors/:monitorName/resources/:resourceName/metrics/:metricName/measurements`
Lists metric measurements. Sorted from newest to oldest.

Query params:
- from (timestamp)
- to (timestamp)
- limit (int)

Example response:<br>


    {
        "name": "hostName2",
        "type": "temp",
        "lastValue": 99,
        "time": 1554643619,
        "timeData": [1554643615, 1554643616, 1554643617, 1554643618, 1554643619],
        "valueData": [78, 88, 97, 98, 99]
    }


## GET `/metrics`

query parameters: 
resources - list of resources. Separator between monitors is comma, between resources is :. 

Jeśli ktoś chce pobrać wszystkie resource'y z danego monitora, to po przecinku podajemy monitor bez dwukropka from, to - timestampy resourceName - fragment nazwy type - typ measure

Example:
`/metrics?resources=monitor1:resource1,monitor1:resource2,monitor2,monitor3:resource1&from=12345678&to=12345890&resourceName=zeus&type=cpu`

Example response:<br>

    [
        {
            "name": "hostName",
            "resourceName": "komp_zepsuty",
            "type": "cpu",
            "lastValue": 50,
            "time": 1554663619,
            "timeData": [1554663615, 1554663616, 1554663617, 1554663618, 1554663619],
            "valueData": [213, 214, 215, 264, 214]
        },
        {
            "name": "hostName2",
            "resourceName": "komp_zepsuty",
            "type": "temp",
            "lastValue": 99,
            "time": 1554643619,
            "timeData": [1554643615, 1554643616, 1554643617, 1554643618, 1554643619],
            "valueData": [78, 88, 97, 98, 99]
            },
        {
            "name": "trzeci",
            "resourceName": "komp_zepsuty",
            "type": "temp",
            "lastValue": 125,
            "time": 1554643630,
            "timeData": [1554643615, 1554643616, 1554643617, 1554643618, 1554643619, 1554643620, 1554643625, 1554643630],
            "valueData": [78, 88, 97, 98, 99, 100, 120, 125]
        }
    ]