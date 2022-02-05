Tests on [Nissan endpoints](https://gitlab.com/tobiaswkjeldsen/dartnissanconnect/-/issues/1):

## POST

### actions/send-navigation


```
{
    "data": {
        "type": "SendNavigation",
        "attributes": {
"destinations" : ???,
"downloadTrafficInfo" : ???
        }
    }
}
```
---> SYNTAX ERROR


### /actions/srp-initiates , /actions/srp-sets

Unknown error

### actions/horn-lights

```
{
    "data": {
        "type": "HornLights",
        "attributes": {
            "action": "start",
            "duration": 2,
            "target": "horn"
        }
    }
}
```

Security error:

```
{
    "status": "403",
    "code": "security.access",
    "detail": "Access is denied for this resource"
}
```


### /actions/engine-start
```
{
    "data": {
        "type": "EngineStart",
        "attributes": {
            "action": "start"

        }
    }
}
```

Security error:

```
{
    "status": "403",
    "code": "security.access",
    "detail": "Access is denied for this resource"
}
```


-------------

## GET

### /pressure

Security error:

```
{
    "status": "502",
    "code": "gateway.processing",
    "title": "VNEXT",
    "detail": "an internal error occured while processing request : 403 FORBIDDEN"
}

```


### /pressure

Security error:
```
{
    "status": "502",
    "code": "gateway.processing",
    "title": "VNEXT",
    "detail": "an internal error occured while processing request : 403 FORBIDDEN"
}

```

### /health-status

Security error:
```
{
    "status": "502",
    "code": "gateway.processing",
    "title": "VNEXT",
    "detail": "an internal error occured while processing request : 403 FORBIDDEN"
}

```

### trip-history?start=202110&end=202111&type=month

Start/End:
YYYYMM if type=month
YYYYMMDD if type = day

---> SECURITY ERROR

```
{
    "status": "403",
    "code": "security.access",
    "detail": "Access is denied for this resource"
}
```

### /energy-unit-cost"

Security error:

```
{
    "status": "403",
    "code": "security.access",
    "detail": "Access is denied for this resource"
}
```




### hvac-sessions?start=20211011&end=20211111&type=month

```
{
    "status": "Not Implemented",
    "code": "501",
    "title": "Not supported Feature",
    "detail": "This feature is not technically supported by this gateway"
}
```

### hvac-history?start=202110&end=202111&type=month
```
{
    "status": "Not Implemented",
    "code": "501",
    "title": "Not supported Feature",
    "detail": "This feature is not technically supported by this gateway"
}
```