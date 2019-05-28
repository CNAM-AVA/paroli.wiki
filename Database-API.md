# Subs API
This is the api to feed the firestore database.

## firestoreCreateSub(parameters)
Create a sub in firestore based on the parameters object. Return a promise.

### Parameters
* UID (required), User id that will be used as the creator of the sub and alos first moderator.
* name (required), Name of the sub.
* pageTitle (required), Description of the sub.

### Return object
The function will return a promise passing a status object in the callback parameter.

**Success :**
<br/>
Return an object containing the following object:
`
{created: true, error: ''}
`

**Error :**
<br/>
Return an object containing the following object:
`
{created: false, error: error}
`
where error contains the error message.


***


* ### firestoreAddModToSub(userID, subID)
