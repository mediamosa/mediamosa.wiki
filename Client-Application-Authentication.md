The Client Application must be authenticated before it can execute restcalls. There are two authentication methods: the DBUS protocol or with an api_key in the header.

## LOGIN via DBUS

After the first login request a cookie is returned by the backend (via the 'Set-Cookie' HTTP
header string). This cookie contains a session-id, every next request should be made combined with this
cookie (via the 'Cookie' HTTP header string). Identification works via the DBUS protocol. This protocol in fact is a
textprotocol, while the backend uses HTTP(S). To be able to use the DBUS protocol, the client has to
send messages as HTTP POST data (variable 'dbus') and the server sends replies as XML (tag 'dbus'). The
URL of the POST request is http://<rest endpoint>/login. A more in-depth description of the DBUS protocol can be found on the following webpage:

http://dbus.freedesktop.org/doc/dbus-specification.html

The challenge-response method DBUS_COOKIE_SHA1 as identification mechanism within
DBUS:

1. The client application sends “AUTH DBUS_COOKIE_SHA1 <username>” to the POST restcall: /login (http://mediamosa.org/api#!/login/post_login), after which the response is: “DATA vpx 0 <challenge>”
*   C: AUTH DBUS_COOKIE_SHA1 username  
*   S: DATA vpx 0 b8225c6d20a6bef3d8dccfb3b5a30062

2. The response contains besides the <challenge> also a cookie in the following form:

`"SESS421aa90e079fa326b6494f812ad13e79=e490f6b992e33a41b9bbb7f101dbd300; expires=Thu, 08 May 2008 16:03:38 GMT; path=/”.`

Every request to the VP-X should, from now on, send the session-id “SESS421aa90e079fa326b6494f812ad13e79=e490f6b992e33a41b9bbb7f101dbd300” in the HTTP Header, as a cookie.

3. The client application creates a randomized text string <random> and calculates the response
string:

`sha1(<challenge>:<random>:<password>) .`

The result must be sent to as follows: “DATA <random> <response>”. When the response is accepted, the backend will return “OK vpx” as reply, otherwise “REJECTED”.

* C: DATA 4b9d547c49c 58a345b427acde144b9d547c49cd1a2ec4a26190
* S: OK vpx

From now on the cookie is authenticated for 24 hours. For an example implementation in PHP see the mediamosa connector module (https://github.com/mediamosa/mediamosa-sdk/tree/master/mediamosa_connector)

## API key Authentication

No login procedure with cookies and shared credentials are needed in this case, the technical or functional administrator can create an api_key for the client application (/admin/mediamosa/config/app). This api_key must be provided with every REST CALL in the header of the request.

`api_key: <api_key>`
