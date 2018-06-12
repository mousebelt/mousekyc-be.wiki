Welcome to admin api wiki!

>api prefix: /admin

# Admin Backend APIS

# Summary
[admin signup](#signup)  
[admin login](#login)  
[admin approve user](#approve_user)  
[list submissions](#listsubmissions)  
[update user identity document](#updateuseridentity)  
[update user selfie](#updateuserselfie)  

***

## Description

<a name="signup"/>

- signup
```
/**
 * @function: Admin user signup
 * 
 * @method: POST /signup
 * 
 * @param {String|Required} email
 * @param {String|Required} password
 * 
 * @return
 * { "status": 200, "msg": "success" }
*/
```

<a name="login"/>

- login
```
/**
 * @function: Admin user login
 * 
 * @method: POST /login
 * 
 * @param {String|Required} email
 * @param {String|Required} password
 * 
 * @return
 * { "status": 200, "msg": "success", data: { token } }
*/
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

<a name="listsubmissions"/>

- List submissions
```
/**
 * @function: List submissions
 * 
 * @method: POST /submission_list
 * 
 * @param {String|Required} token
 * @param {Number} offset
 * @param {Number} count
 * 
 * @return
 * { "status": 200, "msg": "success", data: [submission] }
*/
```

<a name="updateuseridentity"/>

- Update user's identity document
```
/**
 * @function: Update user's identity document
 * 
 * @method: POST /update/identity
 * 
 * @param {String|Required} token
 * @param {String|Required} useremail
 * @param {String|Required} documentType
 * @param {String|Required} identityDocument
 * 
 * @returns { status: 200, msg: "success", data: userRow }
 */
```
<a name="updateuserselfie"/>

- Update user's selfie
```
/**
 * @function: Update user's identity selfie
 * 
 * @method: POST /update/selfie
 * 
 * @param {String|Required} token
 * @param {String|Required} useremail
 * @param {String|Required} selfie
 * 
 * @returns { status: 200, msg: "success", data: userRow }
 */
```
