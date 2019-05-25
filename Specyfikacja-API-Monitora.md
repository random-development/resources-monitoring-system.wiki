# General info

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

## Errors

If an HTTPs status indicating an error is returned (4xx, 5xx) the response will most likely contain the following JSON object (as long as the source of the error is the monitor itself and not anything else situated along the path of the request):

    {
        "message": "A human-readable error message."
    }

## GET `/resources`
Lists all resources.

Example response:

    [
        {
            "name": "resourceName"
        }
    ]

## GET `/resources/:resourceName`
Returns info about a single resource.

Example response:

    {
        "name": "resourceName",
        "metrics": [
            {
                name: "cpu",
                type: "normal"
            }
        ]
    }


## GET `/resources/:resourceName/metrics`
Lists resource metrics.

Example response:

    [
        {
            name: "cpu",
            type: "normal"
        }
    ]


## POST `/resources/:resourceName/metrics`
Creates or updates a complex metric.

Example request:

    {
        name: "complexMeasurement",
        type: "COMPLEX",
        userId: "userId",
        sourceMetric: "cpu",
        period: 3600,
        interval: 60
    }

Returns the created complex metric.

Parameters:

- `name`, not nullable, string, can be a name of an existing or of a new complex metric
- `type`, not nullable,  string, must be `"COMPLEX"`
- `userId`, nullable, string
- `sourceMetric`, not nullable, string, must be a name of a simple metric
- `period`, not nullable, int, at least 1, must be divisible by interval, unit seconds
- `interval`, not nullable, int, at least 1, unit seconds

## GET `/resources/:resourceName/metrics/:metricName`
Returns info about a single metric.

Example response:

    {
        name: "cpu",
        type: "normal"
    }

Example response:

    {
        name: "cpu",
        type: "complex",
        userId: "userId",
        sourceMetric: "cpu",
        period: 3600,
        interval: 60,
    }

## DELETE `/resources/:resourceName/metrics/:metricName`
Removes a complex metric, if this is not a complex metric returns 400 Bad Request.

Warning: This endpoint is not implemented and always returns `501 Not Implemented`.

## GET `/resources/:resourceName/metrics/:metricName/measurements`
Lists metric measurements. Sorted from newest to oldest.

Query params:
- from (int, unix timestamp)
- to (int, unix timestamp)
- limit (int)

Example response:

    [
        {
            time: 1234567890,
            value: 11.1
        }
    ]

## WEBSOCKET `/upload/:resourceName/metrics/:metricName`

Can be used to add measurements for a normal metric. The moment a connection is established a resource and a metric are created. If this is a complex metric then `400 Bad Request` is returned.
    
    {
        time: 1234567890,
        value: 11.1
    }