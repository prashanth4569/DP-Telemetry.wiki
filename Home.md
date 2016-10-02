                                    # STP for CAF Telemetry API
## Registration API (/caftelemetry/api/v1/register/)

ATC #1: Verifying Registration Without passing loginName and password parameters (201)
Objective: Checking whether registration is successful without passing “loginName” and password parameters in body.
Description: By passing all possible parameters like “clientId”, “groupId”, “customerName”, “clientName” except “loginName” and “password” ,checking whether registration will be successful or not by verifying the response code. If registration is successful it should return the access and refresh tokens with response code 201.

ATC #2: Verifying Registration by passing loginName and password parameters (201)  
Objective: Checking whether registration is successful by passing “loginName” and password parameters in body.
Description: By passing all possible parameters like “clientId”, “groupId”, “customerName”, “clientName”  , “loginName” and “password” ,checking whether registration will be successful or not by verifying the response code. If registration is successful it should return the access and refresh tokens with response code 201.

PTC #3: Verifying 10 continuous registrations by having one minute gap in between (201)
Objective: Checking whether registration is successful for continuous registration requests.
Description: By passing all possible parameters like “clientId”, “groupId”, “customerName”, “clientName”  , “loginName” and “password” ,checking whether registration will be successful for continuous requests by verifying the response code. If registrations sre successful it should return the access and refresh tokens with response code 201

PTC #4: Verifying 10 simultaneous registrations (201)
Objective: Checking whether registration is successful for simultaneous registration requests.
Description: By passing all possible parameters like “clientId”, “groupId”, “customerName”, “clientName”  , “loginName” and “password” ,checking whether registration will be successful for simultaneous requests by verifying the response code. If registrations are successful it should return the access and refresh tokens with response code 201

PTC #5: Verifying Registration by passing different clientIDs, while other parameters remain constant (201)
Objective: Checking whether registration is successful by passing different clientIDs with same groupId and other parameters in body.
Description: By passing different  “clientIds”, with same “groupId”, “customerName”, “clientName” in two different API calls, ,checking whether registration will be successful or not by verifying the response code. If registration is successful it should return the access and refresh tokens with response code 201.

PTC #6: Verifying Registration by passing different clientIDs and groupIDs, while other parameters remain constant (201)
Objective: Checking whether registration is successful by passing different clientIDs and groupIDs and while other parameters remain constant in two different Requests.
Description: By passing different “clientIds, “groupId”, and same “customerName”, “clientName” in two different API calls, checking whether registration will be successful or not by verifying the response code. If registration is successful it should return the access and refresh tokens with response code 201. 
PTC #7: Verifying Registration by passing different clientIDs ,groupIDs and customerName, while other parameters remain constant (201)
Objective: Checking whether registration is successful by passing different clientIDs ,groupIDs and  customerNames ,while other parameters remain constant in two different Requests.
Description: By passing different “clientIds, “groupId”, “customerName”, and same “clientName” in two different API calls, checking whether registration will be successful or not by verifying the response code. If registration is successful it should return the access and refresh tokens with response code 201.

PTC #8: Verifying Registration by passing different clientIDs ,groupIDs,customerNames and clientNames (201)
Objective: Checking whether registration is successful by passing different clientIDs ,groupIDs, customerNames  and clientNames  in two different Requests.
Description: By passing different “clientIds, “groupIds”, “customerNames”, “clientNames” in two different API calls, checking whether registration will be successful or not by verifying the response code. If registration is successful it should return the access and refresh tokens with response code 201.

NTC #9: Verifying Registration by passing incorrect loginName and password parameters (401)
Objective: Checking whether registration fails by passing “loginName”and password parameters in body.
Description: By passing incorrect parameters like, “loginName” and “password” along with parameters “clientId”, “groupId”, “customerName”, “clientName”  ,checking whether registration fails by verifying the response code. If registration fails it should return the 401 response code.

NTC #10: Verifying Registration by passing incorrect body parameters (400) 
Objective: Checking whether registration fails by passing incorrect body parameters in body.
Description: By passing incorrect parameters like “clientId”, “groupId”, “customerName”, “clientName”  ,checking whether registration fails by verifying the response code. If registration fails it should return the 400 response code.

NTC #11: Verifying Registration by passing already existing loginName to new Registration (409) 
Objective: Checking whether registration fails by passing “loginName” which already exists for new registration.
Description: By passing existing “loginName” along with parameters “clientId”, “groupId”, “customerName”, “clientName”, checking whether registration fails by verifying the response code. If registration fails it should return the 409 response code.

NTC #12: Verifying Registration by sending appropriate body parameters and without setting content-type (400)
Objective: Checking whether registration fails by sending appropriate body parameters and without setting content-type.
Description: By passing all required parameters “clientId”, “groupId”, “customerName”, “clientName”,and without setting content type checking whether registration fails if we by verifying the response code. If registration fails it should return the 400 response code.

NTC #13: Verifying Registration by passing invalid email Id as loginName body parameters (400) 
Objective: Checking whether registration fails by passing incorrect loginName as body parameters.
Description: By passing incorrect “loginName”, checking whether registration fails by verifying the response code. If registration fails it should return the 400 response code.

NTC #14: Verifying Registration API when IDM went down (404) 
Objective: Checking whether registration fails by sending request when IDM went down.
Description: By sending request when IDM went down, checking whether registration fails by verifying the response code. If registration fails it should return the 404 response code.


GET Token API (/caftelemetry/api/v1/oauth2/token)

ATC #1: Getting access token by passing refresh token (200)
Objective: Verify that when Get Token API is called with refresh token as body parameter, it successfully return a access token along with other fields like token type, refresh token and identifier.
Description: Getting the new access token by using the refresh token received along with valid access token, received during last request. It should also return other parameters like token_type, expires_in,access_token,refresh_token with response code 200.

PTC #2: Getting access token by passing refresh token before expiry of access_token. (200)
Objective: Verify that when Get Token API is called with refresh token as body parameter before expiry of access_token, it successfully return a access token along with other fields like token type, refresh token and identifier.
Description: Getting the new access token by using the refresh token received along with expired access token, received during last request. It should also return other parameters like token_type, expires_in,access_token,refresh_token with response code 200.

PTC #3: Getting access token by passing refresh token after expiry of access_token. (200)
Objective: Verify that when Get Token API is called with refresh token as body parameter after expiry of access_token, it successfully return a access token along with other fields like token type, refresh token and identifier.
Description: Getting the new access token by using the refresh token received along with expired access token, received during last request. It should also return other parameters like token_type, expires_in,access_token,refresh_token with response code 200. 

PTC #4: Verifying 10 continuous GET token API requests by having one minute gap in between (201)
Objective: Checking whether API requests are successful for continuous registration requests.
Description: By passing required parameter like refresh_token, checking whether API requests will be successful for continuous requests by verifying the response code. If requests are successful it should return the access and refresh tokens with response code 201.

PTC #5: Verifying 10 simultaneous API requests (201)
Objective: Checking whether API requests are successful for simultaneous registration requests.
Description: By passing required parameter like refresh_token, checking whether API requests will be successful for simultaneous requests by verifying the response code. If registrations are successful it should return the access and refresh tokens with response code 201

NTC #6: Getting access token by passing incorrect refresh token. (401)
Objective: Verify that when Get Token API is called with incorrect refresh token as parameter whether it successfully return a access token along with other fields like token type, refresh token and identifier.
Description: Trying to get the new access token by using the incorrect refresh token. It should not return any token with response code 401.

NTC #7: Getting access token by passing incorrect parameter type. (400)
Objective: Verify that when Get Token API is called with incorrect parameter type whether it successfully return a access token along with other fields like token type, refresh token and identifier.
Description: Trying to get the new access token by passing incorrect parameter type. It should not return any token with response code 400.

NTC #8: Getting access token by sending appropriate body parameters and without setting content-type (400)
Objective: Try to get access token by sending appropriate body parameters and without setting content-type.
Description: By passing valid refresh token, and without setting content type checking whether it returns an access token or not. It should return the 400 response code.

NTC #9: Getting access token by passing refresh token after expiry of refresh_token. (200)
Objective: When Get Token API is called with refresh token as body parameter after its expiry. It should not return the access_token.
Description Trying to get the new access token by passing expired refresh token. It should not return any token with response code 400.

NTC #10: Verifying Get Token API when IDM went down (404) 
Objective: Checking whether getting access token fails by sending request when IDM went down.
Description: By sending request when IDM went down, checking whether getting token api call fails by verifying the response code. If registration fails it should return the 404 response code.
