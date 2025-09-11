# 404 Error Code: Not Found 
* The server has not found anything matching the Request-URI. No indication is given of whether the condition is temporary or permanent. The 410 (Gone) status code SHOULD be used if the server knows, through some internally configurable mechanism, that an old resource is permanently unavailable and has no forwarding address. This status code is commonly used when the server does not wish to reveal exactly why the request has been refused, or when no other response is applicable.
## How to trigger a 404 code: 
* To achieve this code, I tried to reach a location that does not exist. 
## Commands: 
> `curl http://10.0.17.19:8008/locations/dublin`

***
<img width="475" height="135" alt="{989E19DD-936D-4B5D-B19C-675A02EBBE74}" src="https://github.com/user-attachments/assets/490bba59-43c2-4e9e-9e57-6c75a67b43d2" />

***
# 400 Error Code: Bad Request
## What is a 400 code? 
* The request could not be understood by the server due to malformed syntax. The client SHOULD NOT repeat the request without modifications.
## How to trigger a 400 code: 
* ...
## Commands: 
* `nc 10.0.17.19 8008`
* `GET / HTTP/1.1`

***
<img width="521" height="238" alt="{004DAE71-E70E-4C4E-9961-54CC227EE313}" src="https://github.com/user-attachments/assets/fc2d0a44-bcb9-443a-9150-6f31cbec9f7f" />

***

# 401 Error Code: Unauthorized
## What is a 401 code? 
* The request requires user authentication. The response MUST include a WWW-Authenticate header field (section 14.47) containing a challenge applicable to the requested resource. The client MAY repeat the request with a suitable Authorization header field (section 14.8). If the request already included Authorization credentials, then the 401 response indicates that authorization has been refused for those credentials. If the 401 response contains the same challenge as the prior response, and the user agent has already attempted authentication at least once, then the user SHOULD be presented the entity that was given in the response, since that entity might include relevant diagnostic information. HTTP access authentication is explained in "HTTP Authentication: Basic and Digest Access Authentication"

## How to trigger a 401 code: 
* ...

## Commands: 
* `curl 192.168.4.242 8090`

***
<img width="344" height="196" alt="{D424A0FA-57BE-4A9A-A5CA-38C4F4D419C7}" src="https://github.com/user-attachments/assets/4ebdb6a1-9a48-4085-995e-0b3083d8adf3" />

***

# 403 Error Code: Forbidden
## What is a 403 code? 
* The server understood the request, but is refusing to fulfill it. Authorization will not help and the request SHOULD NOT be repeated. If the request method was not HEAD and the server wishes to make public why the request has not been fulfilled, it SHOULD describe the reason for the refusal in the entity. If the server does not wish to make this information available to the client, the status code 404 (Not Found) can be used instead.

## How to trigger a 403 code: 
* To trigger a 403 

## Commands:
* 

