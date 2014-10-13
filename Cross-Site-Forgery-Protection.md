Agent automatically protects from [Cross Site Request Forgery](https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF)) by inserting an anti-forgery token into each POST, PUT, or DELETE operation via the HTTP header or the form. 

![csrf_http_header](http://cl.ly/image/3U2W0n3K3E1k/Image%202014-10-13%20at%201.03.44%20PM.png)

The anti-forgery token sent with each operation needs to match the encrypted HTTP only cookie.

![csrf_cookie](http://cl.ly/image/182t0G1V2W23/Image%202014-10-13%20at%201.07.57%20PM.png)

Server side these two pieces of information are matched to ensure that the request is not coming from a rogue script or man in the middle.

## Disabling Forgery Protection

When testing new or existing endpoints it is very helpful to be able to disable CSRF protection. This is easy to do with a simple application setting.

```xml
<appSettings>
  <add key="WebSecuritySettings.DisableAntiForgery" value="true"/>
  <!-- snip -->
```