===

#### JRTRequestType

```objc
typedef NS_ENUM(NSInteger, JRTRequestType) {
    JRTRequestTypeGet,
    JRTRequestTypeGetJson,
    JRTRequestTypePost,
    JRTRequestTypePostJson,
    JRTRequestTypePut,
    JRTRequestTypePutJson,
    JRTRequestTypeDelete,
    JRTRequestTypeDeleteJson
};
```
JRTRequestType lists the different types of available request.

- **JRTRequestTypeGet** specifies the type of request GET.
- **JRTRequestTypeGetJson** specifies the type of GET request that returns a JSON.
- **JRTRequestTypePost** specifies the type of request POST
- **JRTRequestTypePostJson** specifies the type of POST request that returns a JSON.
- **JRTRequestTypePut** specifies the type of request PUT
- **JRTRequestTypePutJson** specifies the type of PUT request that returns a JSON.
- **JRTRequestTypeDelete** specifies the type of request DELETE
- **JRTRequestTypeDeleteJson** specifies the type of DELETE request that returns a JSON.

===

#### - (void)executeRequestType:withPath:params:success:failure:
```objc
- (void)executeRequestType:(JRTRequestType)requestType
                  withPath:(NSString *)path
                    params:(NSDictionary *)params
                   success:(JRTObjectBlok)success
                   failure:(JRTErrorBlock)failure;
```
This method is made to execute any request methods. defined JRTRequestType.
 
- **requestType** requestType is a JRTRequestType, specifies the type of request.
- **path** is the string to be concatenated to the url API base to form the full URL where it will be made on request.
- **params** it is a dictionary containing the parameters that are attached request.
- **success** is the block that is executed when the request is made successfully. Receives as a parameter the object returned by the request.
- **failure** is the block that is executed when the request has failed. Receives as a parameter the error returned by the request.