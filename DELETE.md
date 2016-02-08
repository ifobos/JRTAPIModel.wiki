===
### -deletePath:params:success:failure:
```objc
- (void)deletePath:(NSString *)path
            params:(NSDictionary *)params
           success:(JRTObjectBlok)success
           failure:(JRTErrorBlock)failure;
```
This method performs a DELETE request to the API set.

- **path** is the string to be concatenated to the url API base to form the full URL where it will be made on request.
- **params** it is a dictionary containing the parameters that are attached request.
- **success** is the block that is executed when the request is made successfully. Receives as a parameter the object returned by the request.
- **failure** is the block that is executed when the request has failed. Receives as a parameter the error returned by the request.

===

#### -deleteJsonPath:params:success:failure:
```objc
- (void)deleteJsonPath:(NSString *)path
                params:(NSDictionary *)params
               success:(JRTObjectBlok)success
               failure:(JRTErrorBlock)failure;
```
This method performs a DELETE request to the API set, use this method when the response is a JSON.
 
- **path** is the string to be concatenated to the url API base to form the full URL where it will be made on request.
- **params** it is a dictionary containing the parameters that are attached request.
- **success** is the block that is executed when the request is made successfully. Receives as a parameter the object returned by the request.
- **failure** is the block that is executed when the request has failed. Receives as a parameter the error returned by the request.