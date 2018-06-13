Welcome to global api wiki!

>api prefix: /global

# Summary

[Get country list](#get-country-list)  
[Get image data](#get-image-data)  

***

## Description

<a name="getcountries"/>

- get countries
```
/**
 * 
 * @method: GET /countries
 * 
 * @return
 * { "status": 200, "msg": "success", data: [country] }
 * country = {
            "name": "Belize",
            "alpha3": "BLZ"
        }
*/
```

## Get country list
```
 GET /countries
```

### RETURN

* for successed case

```javascript
{ 
    status: 200, 
    msg: 'sccuess', 
    data: [
        {
            "name": "Belize",
            "alpha3": "BLZ"
        }
    ] 
}
```

* for failed case

```javascript
{ status: 400, msg: err_msg, data: err }
```


## Get image data
```
 GET /image/:filename
```
### QUERY PARAMS

Name | Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
filename | String | Yes | undefined | filename stored in gridFS on the server

### RETURN

* for successed case

```javascript
{ status: 200, msg: 'sccuess', data: base64_image }
```

* for failed case

```javascript
{ status: 400, msg: err_msg, data: err }
```
