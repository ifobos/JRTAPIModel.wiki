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

* [Configuration](#configuration)
* [GET](#get)
* [POST](#post)
* [PUT](#put)
* [DELETE](#delete)
* [Generic Request](#generic-request)
* [Reachability](#reachability)