Welcome to admin api wiki!

# Admin Backend APIS

>api prefix: /admin

# Summary

[Admin signup](#admin-signup)  
[Admin login](#admin-login)  
[Set approval status of the user](#set-approval-status-of-the-user)  
[Get submission list](#get-submission-list)  
[Update user identity document](#update-user-identity-document)  
[Update user selfie](#update-user-selfie)  
[Get user documents](#get-user-documents)  

***

# Description


## Admin signup
```
 POST /signup
```
### QUERY PARAMS

Name | Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
email | String | Yes | undefined | admin user email
password | String | Yes | undefined | admin password

### RETURN

* for successed case

```javascript
{ status: 200, msg: 'sccuess' }
```

* for failed case

```javascript
{ status: 400, msg: err_msg, data: err }
```

## Admin login
```
 POST /login
```
### QUERY PARAMS

Name | Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
email | String | Yes | undefined | admin user email
password | String | Yes | undefined | admin password

### RETURN

* for successed case

```javascript
{ status: 200, msg: 'sccuess', data: { token } }
```

* for failed case

```javascript
{ status: 400, msg: err_msg, data: err }
```

<a name="approve_user"/>

- approve_user
```
/**
 * @function: Set approval status, approval description of user
 * 
 * @method: POST /approve_user
 * 
 * @param {String|Required} token
 * @param {String|Required} useremail
 * @param {String|Required} approvalStatus
 * @param {String} approvalDescription
 * 
 * @return
 * { "status": 200, "msg": "success", data: userInfo }
*/
```

## Set approval status of the user
```
 POST /approve_user
```
### QUERY PARAMS

Name | Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
token | String | Yes | undefined | admin user token
useremail | String | Yes | undefined | user email
approvalStatus | String | Yes | undefined | approval status filter, { 'NO_SUBMISSION_YET' | 'PENDING' | 'APPROVED' | 'ACTION_REQUESTED' | 'BLOCKED' }
approvalDescription | String | No | undefined | description only for ACTION_REQUESTED status

### RETURN

* for successed case

```javascript
{ status: 200, msg: 'sccuess', data: userinfo }
```

* for failed case

```javascript
{ status: 400, msg: err_msg, data: err }
```


## Get submission list
```
 POST /submission_list
```
### QUERY PARAMS

Name | Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
token | String | Yes | undefined | admin user token
offset | Number | No | 0 | offset from the latest
count | Number | No | 16 | submission count
approvalStatus | String | No | undefined | approval status filter, { 'NO_SUBMISSION_YET' | 'PENDING' | 'APPROVED' | 'ACTION_REQUESTED' | 'BLOCKED' }

### RETURN

* for successed case

```javascript
{ status: 200, msg: 'sccuess', data: [submission] }
```

* for failed case

```javascript
{ status: 400, msg: err_msg, data: err }
```


## Update user identity document
```
 POST /update/identity
```
### QUERY PARAMS

Name | Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
token | String | Yes | undefined | admin user token
useremail | String | Yes | undefined | user email
documentType | String | Yes | undefined | document type, {'PASSPORT'|'IDCARD'}
identityDocument | base64_image | Yes | undefined | base64 image raw data

### RETURN

* for successed case

```javascript
{ status: 200, msg: 'sccuess', data: user_info }
```

* for failed case

```javascript
{ status: 400, msg: err_msg, data: err }
```


## Update user selfie
```
 POST /update/selfie
```
### QUERY PARAMS

Name | Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
token | String | Yes | undefined | admin user token
useremail | String | Yes | undefined | user email
selfie | base64_image | Yes | undefined | base64 image raw data

### RETURN

* for successed case

```javascript
{ status: 200, msg: 'sccuess', data: user_info }
```

* for failed case

```javascript
{ status: 400, msg: err_msg, data: err }
```


## Get user documents
```
 GET /userdocuments
```
### QUERY PARAMS

Name | Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
token | String | Yes | undefined | admin user token
useremail | String | Yes | undefined | user email
type | String | No | all | document type, { selfie | identityDocument | all }

### RETURN

* for successed case

```javascript
{ status: 200, msg: 'sccuess', data: [{type: base64_image}] }
```

* for failed case

```javascript
{ status: 400, msg: err_msg, data: err }
```