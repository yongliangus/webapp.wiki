**`90% internet traffic are API traffic!`**

# API1:2019 Broken Object Level Authorization

APIs tend to expose endpoints that handle object identifiers, creating a wide attack surface Level Access Control issue. Object level authorization checks should be considered in every function that accesses a data source using an input from the user.

## T-Mobile API Breach 2017
Once authenticated, customer's phone number is being cached by its website. When the website interacts with its backend, the phone is automatically populated from cache and forwarded to its backend to retrieve's customer's private information by a API request. Its backend doesn't perform any authorization to see whether the customer actually owns the phone number (used as ID).

Steps:
*   Login T-Mobile with your own information and phone number, 333-222-1111.
*   Once authenticated, you change its API parameter [phone number] directly via Burp Suites to other known T-Mobile customer phone number, for example, 333-222-2222 to retrieve that customer's private information.
*   Call T-Mobile customer support by ordering a new sim card for the phone 333-222-2222 with its private information obtained.
*   Once activated the sim card, every call coming to 333-222-2222 will be coming to you.  Now, your hijacking is successful!
*   With the hijacked phone, your can get into the customer's other account with MFA enabled.

# API2:2019 Broken User Authentication

Authentication mechanisms are often implemented incorrectly, allowing attackers to compromise authentication tokens or to exploit implementation flaws to assume other user’s identities temporarily or permanently. Compromising a system’s ability to identify the client/user, compromises API security overall.

## [Balboa Hot Tubs 2018](https://apisecurity.io/issue-14-hacked-hot-tubs-airlines-trading-sites-json-encoding-best-practices/)

Balboa smart hot tubs’ APIs are extremely vulnerable:

* The APIs are “protected” with a shared hardcoded password.
* The mobile app controlling the hot tub is invoking the hot tub’s API over the internet.
* Each hot tub comes with an unprotected WiFi hotspot.
* The APIs use the WiFi hotspot ID as the device identifier.

# API3:2019 Excessive Data Exposure

Looking forward to generic implementations, developers tend to expose all object properties without considering their individual sensitivity, relying on clients to perform the data filtering before displaying it to the user.

## [Uber account takeover (2019)](https://www.forbes.com/sites/daveywinder/2019/09/12/uber-confirms-account-takeover-vulnerability-found-by-forbes-30-under-30-honoree/?sh=332d7bcf9b87)

Steps:
* Call API "addDriver" to add a Uber driver without permission and a valid user id is being returned, xxxx.
* Call API "getConsentScreenDetails" with the Uber driver id, xxxx and all the driver's private information will be returned (171 lines of info) including a token which can be used for its mobile app.  With the token, you can fully control the driver's account.  


# API4:2019 Lack of Resources & Rate Limiting

Quite often, APIs do not impose any restrictions on the size or number of resources that can be requested by the client/user. Not only can this impact the API server performance, leading to Denial of Service (DoS), but also leaves the door open to authentication flaws such as brute force.

## [Kubernetes API server DoS (2019)](https://stackoverflow.com/questions/58129150/security-yaml-bomb-user-can-restart-kube-api-by-sending-configmap)
`apiVersion: v1

data:

  a: &a ["web","web","web","web","web","web","web","web","web"]

  b: &b [*a,*a,*a,*a,*a,*a,*a,*a,*a]

  c: &c [*b,*b,*b,*b,*b,*b,*b,*b,*b]

  d: &d [*c,*c,*c,*c,*c,*c,*c,*c,*c]

  e: &e [*d,*d,*d,*d,*d,*d,*d,*d,*d]

  f: &f [*e,*e,*e,*e,*e,*e,*e,*e,*e]

  g: &g [*f,*f,*f,*f,*f,*f,*f,*f,*f]

  h: &h [*g,*g,*g,*g,*g,*g,*g,*g,*g]

  i: &i [*h,*h,*h,*h,*h,*h,*h,*h,*h]

kind: ConfigMap

metadata:

  name: yaml-bomb

  namespace: default`

# API5:2019 Broken Function Level Authorization

Complex access control policies with different hierarchies, groups, and roles, and an unclear separation between administrative and regular functions, tend to lead to authorization flaws. By exploiting these issues, attackers gain access to other users’ resources and/or administrative functions.

## [Gator kids smartwatches (2019)](https://dzone.com/articles/api-security-weekly-issue-18)

PenTestPartners found a serious API vulnerability in the Gator smartwatches. The API was using an undocumented parameter User[Grade] to identify the user level. The web UI had the parameter set to 1, but if attackers changed the value to 0, they got full admin access to the whole platform and all devices. Security by obscurity does not work.

# API6:2019 Mass Assignment

Binding client provided data (e.g., JSON) to data models, without proper properties filtering based on an allowlist, usually leads to Mass Assignment. Either guessing objects properties, exploring other API endpoints, reading the documentation, or providing additional object properties in request payloads, allows attackers to modify object properties they are not supposed to.

## [Harbor (2019)](https://unit42.paloaltonetworks.com/critical-vulnerability-in-harbor-enables-privilege-escalation-from-zero-to-admin-cve-2019-16097/)

Docker images

Overwrite user structure's HasAdminrole to "True".

# API7:2019 Security Misconfiguration

Security misconfiguration is commonly a result of unsecure default configurations, incomplete or ad-hoc configurations, open cloud storage, misconfigured HTTP headers, unnecessary HTTP methods, permissive Cross-Origin resource sharing (CORS), and verbose error messages containing sensitive information.

## [Equifax CVE-2017-5638 Apache Struts Jakarta Multipart Parser OGNL Injection, remote code execution, RCE](https://nvd.nist.gov/vuln/detail/CVE-2017-5638)

* Unpatched Apache Struts
* Lack of control of Content-Type HTTP header content
* Hackers penetrated by sending a crafted header with injection

[Apache-0-day-exploited](https://blog.talosintelligence.com/2017/03/apache-0-day-exploited.html)

# API8:2019 Injection

Injection flaws, such as SQL, NoSQL, Command Injection, etc., occur when untrusted data is sent to an interpreter as part of a command or query. The attacker’s malicious data can trick the interpreter into executing unintended commands or accessing data without proper authorization.

## [Samsung SmartThings Hub (2018)](https://blog.talosintelligence.com/2018/07/samsung-smartthings-vulns.html)

# API9:2019 Improper Assets Management

APIs tend to expose more endpoints than traditional web applications, making proper and updated documentation highly important. Proper hosts and deployed API versions inventory also play an important role to mitigate issues such as deprecated API versions and exposed debug endpoints.

## JustDial (2019)
Old API v1 that has no authentication but has access to production database.

# API10:2019 Insufficient Logging & Monitoring

Insufficient logging and monitoring, coupled with missing or ineffective integration with incident response, allows attackers to further attack systems, maintain persistence, pivot to more systems to tamper with, extract, or destroy data. Most breach studies demonstrate the time to detect a breach is over 200 days, typically detected by external parties rather than internal processes or monitoring.

## 7-Elven Japan:7Pay

* Payment app
* Password reset allowed email change if personal details were supplied
* Attackers used API to try combinations of info for various Japanese citizens
* 10 was stolen from 900 customers

