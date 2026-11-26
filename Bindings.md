## Table of Contents
- [Namespace: NatLaRestTest.Bindings](#namespace-natlaresttestbindings)
  - [Class: HttpClientConcurrentRequestBindings](#class-httpclientconcurrentrequestbindings)
  - [Class: HttpClientConfigurationBindings](#class-httpclientconfigurationbindings)
  - [Class: HttpClientFormBindings](#class-httpclientformbindings)
  - [Class: HttpClientRequestBindings](#class-httpclientrequestbindings)
  - [Class: HttpClientRequestStreamBindings](#class-httpclientrequeststreambindings)
  - [Class: HttpResponseAssertionBindings](#class-httpresponseassertionbindings)
  - [Class: HttpResponseStreamBindings](#class-httpresponsestreambindings)
  - [Class: HttpResponseVariableBindings](#class-httpresponsevariablebindings)

<a id="namespace-natlaresttestbindings"></a>
# Namespace: NatLaRestTest.Bindings

<a id="class-natlaresttestbindingsactionshttpclientconcurrentrequestbindings"></a>
## Class: NatLaRestTest.Bindings.Actions.HttpClientConcurrentRequestBindings

Sends multiple HTTP requests concurrently and stores each response independently.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| SendRequestsConcurrently | When the following HTTP requests are sent concurrently: | Sends one request per table row. Required columns are HTTP method, Request URL, Body,<br>            Response code variable, and Response body variable. The optional Headers column accepts<br>            semicolon-separated key=value pairs; quote values containing semicolons. Row headers<br>            override configured default headers. Non-empty bodies default to application/json.<br>*requests*: A table containing the requests to send concurrently. |


<a id="class-natlaresttestbindingsactionshttpclientformbindings"></a>
## Class: NatLaRestTest.Bindings.Actions.HttpClientFormBindings

Step bindings for sending HTTP requests with form content specified as key-value pairs in a data table.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| SendFormRequest | When ^a '([^']\*)' request is made to '([^']\*)' with the following form content:\\$ | When step: Sends an HTTP request with form content specified as key-value pairs in a data table.<br>                Example:<br>                \\| Key   \\| Value   \\|<br>                \\| Name  \\| John    \\|<br>                \\| Age   \\| 30      \\|<br>*httpMethod*: The HTTP method (e.g., POST, PUT).<br>*url*: The absolute or relative URL to request.<br>*formContent*: The form content as key-value pairs. |
| SendFormRequest | When ^a request is made to '([^']\*)' with the following form content:\\$ | When step: Sends an HTTP POST request with form content specified as key-value pairs in a data table.<br>                Example:<br>                \\| Key   \\| Value   \\|<br>                \\| Name  \\| John    \\|<br>                \\| Age   \\| 30      \\|<br>*url*: The absolute or relative URL to request.<br>*formContent*: The form content as key-value pairs. |
| SendFormRequestWithContentType | When ^a '([^']\*)' request is made to '([^']\*)' with content type '(.\*)' and the following form content:\\$ | When step: Sends an HTTP request with form content specified as key-value pairs in a data table.<br>                Example:<br>                \\| Key   \\| Value   \\|<br>                \\| Name  \\| John    \\|<br>                \\| Age   \\| 30      \\|<br>*httpMethod*: The HTTP method (e.g., POST, PUT).<br>*url*: The absolute or relative URL to request.<br>*contentType*: The content type of the form data.<br>*formContent*: The form content as key-value pairs. |
| SendFormRequestWithContentType | When ^a request is made to '([^']\*)' with content type '(.\*)' and the following form content:\\$ | When step: Sends an HTTP POST request with form content specified as key-value pairs in a data table.<br>                Example:<br>                \\| Key   \\| Value   \\|<br>                \\| Name  \\| John    \\|<br>                \\| Age   \\| 30      \\|<br>*url*: The absolute or relative URL to request.<br>*contentType*: The content type of the form data.<br>*formContent*: The form content as key-value pairs. |


<a id="class-natlaresttestbindingsactionshttpclientrequestbindings"></a>
## Class: NatLaRestTest.Bindings.Actions.HttpClientRequestBindings

Step bindings for issuing HTTP requests with the shared HTTP client (GET and generic verbs, with/without body).

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| SendRequestWithBodyWithContentType | When a '(.\*)' request to '(.\*)' is made with content type '(.\*)' and the following request body: | When step: Sends an HTTP request with the specified method, content type, and request body to the relative path.<br>*httpMethod*: The HTTP method (e.g., POST or PUT).<br>*relativePath*: The relative path for the request.<br>*contentType*: The content type to set (e.g., "application/json").<br>*requestBody*: The raw request body payload. |
| SendRequestWithBodyWithoutContentType | When a '(.\*)' request to '(.\*)' is made with the following request body: | When step: Sends an HTTP request with the specified method and request body to the relative path. Uses the default<br>                content type "application/json".<br>*httpMethod*: The HTTP method (e.g., POST or PUT).<br>*relativePath*: The relative path for the request.<br>*requestBody*: The raw request body payload. |
| SendRequestWithoutBody | When a '(.\*)' request to '(.\*)' is made | When step: Sends an HTTP request with the specified method to the relative path without a request body.<br>*httpMethod*: The HTTP method (e.g., GET, POST, PUT, DELETE).<br>*relativePath*: The relative path for the request. |


<a id="class-natlaresttestbindingsactionshttpclientrequeststreambindings"></a>
## Class: NatLaRestTest.Bindings.Actions.HttpClientRequestStreamBindings

Step bindings for uploading files as stream content in HTTP requests.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| UploadFile | When ^a '([^']\*)' request is made to '([^']\*)' with the contents of file '([^']\*)' as stream content\\$ | When step: Sends an HTTP request and uploads the contents of a file as stream content.<br>*httpMethod*: The HTTP method (e.g., POST, PUT).<br>*url*: The absolute or relative URL to request.<br>*fileName*: The path to the file whose contents will be uploaded. |
| UploadFile | When ^a '([^']\*)' request is made to '([^']\*)' with the contents of file '([^']\*)' as stream content with content type '([^']\*)'\\$ | When step: Sends an HTTP request and uploads the contents of a file as stream content with an explicit content<br>                type.<br>*httpMethod*: The HTTP method (e.g., POST, PUT).<br>*url*: The absolute or relative URL to request.<br>*fileName*: The path to the file whose contents will be uploaded.<br>*contentType*: The content type for the stream part. |
| UploadFileWithFormFieldName | When ^a '([^']\*)' request is made to '([^']\*)' with the contents of file '([^']\*)' as stream content with content type '([^']\*)' and form field name '([^']\*)'\\$ | When step: Sends an HTTP request and uploads the contents of a file as stream content with an explicit content<br>                type and form field name.<br>*httpMethod*: The HTTP method (e.g., POST, PUT).<br>*url*: The absolute or relative URL to request.<br>*fileName*: The path to the file whose contents will be uploaded.<br>*contentType*: The content type for the stream part.<br>*formFieldName*: The form field name for the file part. |
| UploadStringContentAsMultipartFile | When ^a '([^']\*)' request is made to '([^']\*)' with string content '([^']\*)' as multipart file '([^']\*)' with content type '([^']\*)' and form field name '([^']\*)'\\$ | When step: Uploads string content as a multipart file part directly from memory.<br>                The string is encoded as UTF-8 and is not written to a temporary file.<br>*httpMethod*: The HTTP method (e.g., POST or PUT).<br>*url*: The absolute or relative URL to request.<br>*fileContent*: The text payload to upload.<br>*fileName*: The filename reported for the multipart file part.<br>*contentType*: The MIME type for the multipart file part.<br>*formFieldName*: The multipart form field name. |


<a id="class-natlaresttestbindingsactionshttpresponsestreambindings"></a>
## Class: NatLaRestTest.Bindings.Actions.HttpResponseStreamBindings

Step bindings for working with HTTP response streams, including saving to a file and storing the stream length.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| SaveResponseStreamToFile | When the response stream is saved to file '(.\*)' | When step: Saves the current response stream to a file.<br>*filePath*: The target file path. |
| StoreResponseStreamLengthInVariable | When the length of the response stream is stored in variable '(.\*)' | When step: Stores the length of the current response stream (in bytes) into a scenario variable.<br>*variableName*: The target variable name. |


<a id="class-natlaresttestbindingsactionshttpresponsevariablebindings"></a>
## Class: NatLaRestTest.Bindings.Actions.HttpResponseVariableBindings

Step bindings for storing parts of the HTTP response (e.g., body) into scenario variables.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| StoreResponseBody | When the response body is stored in variable '(.\*)' | When step: Stores the body of the current HTTP response as a string in the specified variable. Asserts that a<br>                response is available.<br>*variableName*: The name of the variable to store the response body. |
| StoreResponseContentHeaderValue | When the value of content header '(.\*)' is stored in variable '(.\*)' | When step: Stores the value of the specified content header into a scenario variable. Note that this accesses content headers like Content-Type, Expires, etc.<br>*headerName*: The content header to read.<br>*variableName*: The target variable name. |
| StoreResponseHeaderValue | When the value of header '(.\*)' is stored in variable '(.\*)' | When step: Stores the value of the specified response header into a scenario variable. Note that this does not access content headers like Content-Type, Expires, etc.<br>*headerName*: The response header to read.<br>*variableName*: The target variable name. |
| StoreResponseTime | When the response time is stored in variable '(.\*)' | When step: Stores the response time (in milliseconds) of the current HTTP response into a scenario variable.<br>*variableName*: |


<a id="class-natlaresttestbindingsassertionshttpresponseassertionbindings"></a>
## Class: NatLaRestTest.Bindings.Assertions.HttpResponseAssertionBindings

Step bindings providing assertions for the current HTTP response (status success, exact/not-equal status codes).

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| AssertResponseCode | Then the response code equals '(.\*)' | Then step: Asserts that the current HTTP response status code equals the expected value.<br>*codeAsString*: The expected HTTP status code (e.g., 200). |
| AssertResponseCodeIsNot | Then the response code does not equal '(.\*)' | Then step: Asserts that the current HTTP response status code does not equal the specified value.<br>*codeAsString*: The HTTP status code that must not match. |
| AssertResponseContentHeaderExists | Then the response has the content header '(.\*)' | Then step: Asserts that the current HTTP response contains the specified content header.<br>*headerName*: The name of the content header to check for (e.g., "Content-Type"). |
| AssertResponseContentHeaderNotExists | Then the response does not have the content header '(.\*)' | Then step: Asserts that the current HTTP response does not contain the specified content header.<br>*headerName*: The name of the content header that must not be present (e.g., "Content-Type"). |
| AssertResponseHeaderExists | Then the response has the header '(.\*)' | Then step: Asserts that the current HTTP response contains the specified response header.<br>*headerName*: The name of the response header to check for (e.g., "Authorization"). |
| AssertResponseHeaderNotExists | Then the response does not have the header '(.\*)' | Then step: Asserts that the current HTTP response does not contain the specified response header.<br>*headerName*: The name of the response header that must not be present (e.g., "Authorization"). |
| ResponseIsNotSuccess | Then the response does not indicate success | Then step: Asserts that the current HTTP response exists and does not indicate success. |
| ResponseIsSuccess | Then the response indicates success | Then step: Asserts that the current HTTP response exists and indicates success (2xx status). |


<a id="class-natlaresttestbindingssetuphttpclientconfigurationbindings"></a>
## Class: NatLaRestTest.Bindings.Setup.HttpClientConfigurationBindings

Step bindings to configure the shared HTTP client used across scenarios (base URL, timeout, headers).

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| DisableSslCertificateValidation | Given SSL certificate validation is disabled | Given step: Disables SSL certificate validation for outgoing requests. |
| EnableNtlmAuthentication | Given NTLM authentication is enabled | Given step: Enabled NTLM authentication for outgoing requests, using the executing user as credential. |
| EnableOAuth | Given OAuth is configured with the following parameters: | Given step: Sets up OAuth authentication for outgoing requests, using the provided parameters.<br>*oAuthSettings*: Formatted as a reqnroll data table with the following entries for fields:<br>            - TokenEndpoint<br>            - ClientId<br>            - ClientSecret<br>            - Scope (optional)<br>            - GrantType (optional, defaults to client_credentials)<br>            - Audience (optional)<br>            - ExtraParameter (optional; separated by ';' e.g., "key1=value1;key2=value2") |
| RemoveDefaultHeader | Given the default header '(.\*)' is removed | Given step: Removes a default request header from the shared HTTP client.<br>*headerName*: Name of the header to remove from following requests. |
| SetBaseUrl | Given the base URL '(.\*)' | Given step: Configures the base address used by the shared HTTP client.<br>*baseUrl*: The absolute base URL (e.g., https://api.example.com). |
| SetDefaultHeader | Given the default header '(.\*)' with value '(.\*)' | Given step: Adds a default request header to the shared HTTP client.<br>*headerName*: The name of the header to add.<br>*headerValue*: The value of the header. |
| SetDefaultTimeout | Given the default timeout of '(.\*)' seconds | Given step: Sets the default timeout for HTTP requests executed by the shared HTTP client.<br>*secondsAsString*: The timeout value in seconds. |

