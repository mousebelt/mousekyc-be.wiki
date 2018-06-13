Welcome to global api wiki!

>api prefix: /global

# Summary
[get countries](#getcountries)  
[get image data](#getimage)  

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

<a name="getimage"/>

- get image data by filename
```
/**
 * 
 * @method: GET /image/:filename
 * 
 * @return
 * { "status": 200, "msg": "success", data: base64_image }
*/
```