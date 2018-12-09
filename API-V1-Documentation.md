# Table of Contents
1. [[General API Notes|API-V1-Documentation#general-api-notes]]
1. [[Associations|API-V1-Documentation#associations]]
1. [[Bridges|API-V1-Documentation#bridges]]
1. [[Highway Structures|API-V1-Documentation#highway-structures]]


# General API Notes
This is an extension to [[TransAM Core API|https://github.com/camsys/transam_core/wiki/API-V1-Documentation]]

# Associations

## 1. Index

### Description
Given association class name, return list of association data

### Url
    GET api/v1/associations

### Request
Request must contain the following parameters:

* class _str_ [REQUIRED]

Example:

/api/v1/associations?class=ChannelConditionType

### Response
If successful, will return a user data hash. For example:

```
{
    "status": "success",
    "data": {
        "associations": [{
            "id": 1,
            "name": "test condition type"
        }]
    }
}
```
# Bridges

# Highway Structures