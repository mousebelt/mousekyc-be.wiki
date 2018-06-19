Welcome to admin api wiki!

# Admin Backend APIS

>api prefix: /admin

# Summary

[Admin signup](#admin-signup)  
[Admin login](#admin-login)  
[Set approval status of the user](#set-approval-status-of-the-user)  
[Get submission list by params](#get-submission-list-by-params)  
[Update user identity document](#update-user-identity-document)  
[Update user selfie](#update-user-selfie)  
[Get user documents](#get-user-documents)  
[Search submission by email](#search-submission-by-email)  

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
 POST /signin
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


## Get submission list by params
```
 GET /submission_list
```
### QUERY PARAMS

Name | Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
token | String | Yes | undefined | admin user token
offset | Number | No | 0 | offset from the latest
count | Number | No | 16 | submission count
approvalStatus | String | No | undefined | approval status filter, { 'NO_SUBMISSION_YET' | 'PENDING' | 'APPROVED' | 'ACTION_REQUESTED' | 'BLOCKED' }
useremail | String | No | undefined | user email filter

### RETURN

* for successed case

```javascript
{ status: 200, msg: 'sccuess', data: { total, result: [submission] } }

submission = {
                "documentType": "PASSPORT",
                "approvalStatus": "NO_SUBMISSION_YET",
                "_id": "5b25814065da8b5b209a2892",
                "email": "testuser@mail.com",
                "password": "$2a$10$OLqgkzBhbJvNfTNMmfG31.gYMGEsF6XpDOtbSAbW2BJQ4yIcYthwC",
                "default_password": "b6d4122",
                "createdAt": "2018-06-16T21:29:36.999Z",
                "updatedAt": "2018-06-16T21:29:37.000Z",
                "__v": 0,
                "time_diff": 641609
            }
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


## Search submission by email
```
 GET /submission/:useremail
```
### QUERY PARAMS

Name | Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
token | String | Yes | undefined | admin user token
useremail | String | Yes | undefined | user email

### RETURN

* for successed case

```javascript
{ status: 200, msg: 'sccuess', data: userinfo }
```

* for failed case

```javascript
{ status: 400, msg: err_msg, data: err }
```
