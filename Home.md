# Welcome to the JRTAPIModel wiki!
 
JRTAPIModel possessing the most common implementation of AFNetworking within a subclass of JSONModel, this so to you make a sub-class JRTAPIModel only necessary to specify the setting methods for connecting to the API. one you see done, all subclasses inherit the configuration and therefore only for lack JSONModel you implement each of your models, and consume the methods for different request.
 
```objc
 // Most basic implementation
 
 #pragma mark - Configuration

 - (NSString *)API_URL {
    return @"https://myapi.com/v1";
 }
 
 - (void)headerWithSuccess:(void (^)(NSArray *headers))successHeader
                   failure:(void (^)(NSError *error))failure {
    successHeader(nil);
 }
 
 - (void)catchFailureOperation:(NSURLSessionTask *)operation
                         error:(NSError *)error
                   requestType:(JRTRequestType)requestType
                          path:(NSString *)path
                        params:(NSDictionary *)params
                       success:(JRTObjectBlok)success
                       failure:(JRTErrorBlock)failure {
     failure(error);
 }
```

## Table of Contents

* [Configuration](#Configuration)
   * [-API_URL](#-API_URL)
   * [-headerWithSuccess:failure:](#-headerWithSuccess:failure:)
   * [-catchFailureOperation:error:requestType:path:params:success:failure:](#-catchFailureOperation:error:requestType:path:params:success:failure:)
* [Generic Request](#generic-request)
* [GET](#GET)
* [POST](#POST)
* [PUT](#PUT)
* [DELETE](#DELETE)
* [Reachability](#Reachability)

## Configuration
### -API_URL
```objc
 - (NSString *)API_URL;
```
This is a configuration method that must be implemented in a subclass. This method should return a string that contains the base address of the API.

**Example:** 

```objc
 - (NSString *)API_URL {
    return @"https://myapi.com/v1";
 }
```

### -headerWithSuccess:failure:
```objc
- (void)headerWithSuccess:(void (^)(NSArray *headers))successHeader
                  failure:(void (^)(NSError *error))failure;
```
This is a configuration method that must be implemented in a subclass. This method can define the header of each request to make, this is useful for example when a token authentication is implemented.

**Parameters:**
-  **successHeader** block receives an array of dictionaries making the key-value of each element be added to the header, this block can receive nil.
       
- **failure** this block must be executed in the event of an error, one receives as pararametro NSError execute this block will stop the request.

**Example**
```objc
 - (void)headerWithSuccess:(void (^)(NSArray *headers))successHeader failure:(void (^)(NSError *error))failure {
        NSMutableArray *result      = [NSMutableArray new];
        ModelUser *currentUser      = [ModelUser currentUser];
        if (currentUser.userToken) {
            [result addObject:@{ @"key": @"Authorization", @"value": currentUser.userToken }];
        }
        successHeader(result);
 }
```

### -catchFailureOperation:error:requestType:path:params:success:failure:
```objc
- (void)catchFailureOperation:(NSURLSessionTask *)operation
                        error:(NSError *)error
                  requestType:(JRTRequestType)requestType
                         path:(NSString *)path
                       params:(NSDictionary *)params
                      success:(JRTObjectBlok)success
                      failure:(JRTErrorBlock)failure;
```
This method should be implemented in a subclass. This method is executed every you see a request returns an error. this is useful for example when a token authentication is expired

**Parameters:**
- **operation** is a NSURLSessionTask, is returned by the method AFNetworking.
- **error** is a NSError is returned by the method AFNetworking.
- **requestType** is a JRTRequestType, specifies the type of request.
- **path** parameter that was sent to make the request.
- **params** parameter that was sent to make the request.
- **success** parameter that was sent to make the request.
- **failure** parameter that was sent to make the request.
 
**Example:**
```objc
 - (void)catchFailureOperation:(NSURLSessionTask *)operation
                         error:(NSError *)error
                   requestType:(JRTRequestType)requestType
                          path:(NSString *)path
                        params:(NSDictionary *)params
                       success:(JRTObjectBlok)success
                       failure:(JRTErrorBlock)failure {
     if (error.code == 401) {
         //Refres Autorization Success
         [self executeRequestType:requestType
                         withPath:path
                           params:params
                          success:success
                          failure:failure];
     }
     else {
         failure(error);
     }
 }
```

## Generic Request
## GET
## POST
## PUT
## DELETE
## Reachability
