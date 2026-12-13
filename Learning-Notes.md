# API Penetration Testing - Learning Notes & Findings

**Target:** OWASP crAPI (Locally Hosted)  
**Tester:** Vikas Singh  
**Tools Used:** Burp Suite Professional, Postman, WFuzz, Webhook.site  
**Objective:** To identify, exploit, and document vulnerabilities in the OWASP API Security Top 10 (2023) categories.

---

## 1. Broken Object Level Authorization (BOLA / IDOR)

**Vulnerability Description:** 
BOLA occurs when an API allows an attacker to access resources they do not own by manipulating the object identifier (ID) in the request. The API fails to verify if the authenticated user actually owns the requested object.

**Testing Methodology:**
1. Created two standard user accounts in crAPI: Account A (`apitest@gmail.com`) and Account B (`apitest2@gmail.com`).
2. Authenticated as Account A and captured a request to view an order (`GET /workshop/api/shop/orders/6`).
3. Noted that Account B had a valid order with ID `8`.
4. Sent a request to the server using **Account A's Authorization token**, but changed the path to request **Account B's order ID (`/orders/8`)**.

**Vulnerability Confirmed:**
- **Endpoint:** `GET /workshop/api/shop/orders/{order_id}`
- **Observation:** The server responded with `HTTP 200 OK` and returned Account B's private data. The JSON response included Account B's email (`apitest2@gmail.com`), masked card number (`XXXXXXXXXXX0361`), and order details.
- **Impact:** Horizontal Privilege Escalation. An attacker can trivially enumerate order IDs and view sensitive financial and order data of any user in the system.

**Evidence:**
![BOLA Exploit](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/01_BOLA_Order_IDOR.png?raw=true)

**Remediation:** The API must implement object-level access controls. Before returning the data, the server must verify that the `order_id` belongs to the `user_id` associated with the provided JWT token.

---

## 2. Broken Function Level Authorization (BFLA)

**Vulnerability Description:** 
BFLA occurs when regular, non-privileged users can access administrative functions or perform actions they are not authorized to do. This is a vertical privilege escalation flaw.

**Testing Methodology:**
1. Authenticated as Account A and uploaded a video (Video ID `52`).
2. Switched to **Account B's token** and attempted to modify Account A's video using `PUT /identity/api/v2/user/videos/52`. The server securely returned a `404 Not Found`.
3. Changed the HTTP method to `DELETE` and sent the request to `/identity/api/v2/user/videos/52`. The server responded with a hint: `{"message":"This is an admin function. Try to access the admin API","status":403}`.
4. Hypothesized that the admin path was unprotected. Replaced the word `user` with `admin` in the URL path.

**Vulnerability Confirmed:**
- **Endpoint:** `DELETE /identity/api/v2/admin/videos/52`
- **Observation:** Using Account B's standard user token, I sent a request to the admin endpoint. The server responded with `HTTP 200 OK` and `{"message":"User video deleted successfully."}`. Account A's video was permanently deleted.
- **Impact:** Vertical Privilege Escalation. A standard user can execute administrative functions, such as deleting other users' resources, causing data loss and denial of service.

**Evidence:**
![BFLA Hint](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/02_BFLA_Admin_Hint_403.png?raw=true)
![BFLA Exploit](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/03_BFLA_Admin_Bypass_200.png?raw=true)

**Remediation:** Implement strict Role-Based Access Control (RBAC). All `/admin/` routes must explicitly verify that the user's JWT contains an administrative role before processing the request.

---

## 3. Improper Assets Management (API9:2019)

**Vulnerability Description:** 
This occurs when older, unpatched API versions (non-production or legacy) remain accessible and lack the security controls present in the production version. 

**Testing Methodology:**
1. The password reset flow used a 4-digit OTP at `/identity/api/auth/v3/check-otp`. After multiple failed attempts, the v3 endpoint implemented rate-limiting (returning `500 ERROR`).
2. Based on enumeration, I discovered a legacy `/v2/` endpoint still active: `/identity/api/auth/v2/check-otp`.
3. Sent an incorrect OTP to the v2 endpoint. The response returned `{"message":"Invalid OTP! Please try again..","status":500}`. This confirmed that v2 lacked the rate-limiting control of v3.
4. Used **WFuzz** to brute-force the 4-digit OTP against the v2 endpoint.

**Vulnerability Confirmed:**
- **Endpoint:** `POST /identity/api/auth/v2/check-otp`
- **Observation:** The brute-force attack succeeded after 1,875 requests. The payload `"1875"` returned `HTTP 200 OK`, allowing me to reset the target user's password to `Hacked@123`.
- **Impact:** Account Takeover. An attacker can brute-force the legacy endpoint to bypass authentication and hijack any user account.

**Evidence:**
![Improper Assets](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/04_improper_management.png?raw=true)
![OTP Brute Force](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/05_OTP_Brute_Forced.png?raw=true)

**Remediation:** Deprecate and decommission all non-production and older API versions. Ensure rate-limiting is applied uniformly across all authentication endpoints.

---

## 4. Mass Assignment (Business Logic Flaw)

**Vulnerability Description:** 
Occurs when an API blindly binds user input to internal data objects, allowing attackers to overwrite properties they shouldn't be able to (like price or roles).

**Testing Methodology:**
1. Discovered that a standard user could create products via `POST /workshop/api/shop/products`.
2. Injected a negative value into the `price` parameter within the JSON body: `{"name": "Hacked Item", "price": -1000, "image_url": "http://example.com/image.png"}`.
3. The server accepted the input and created the product without validation.

**Vulnerability Confirmed:**
- **Endpoint:** `POST /workshop/api/shop/products` and purchase flow.
- **Observation:** By purchasing the newly created negative-priced item, the server logic subtracted a negative number from the total, which mathematically added $1000 to the account balance. Wallet balance jumped from $87 to $1087.
- **Impact:** Financial Loss. An attacker can arbitrarily add funds to their account, causing direct financial damage to the business.

**Evidence:**
![Mass Assignment](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/06_-1000_item.png?raw=true)
![Balance Increased](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/07_balance_add.png?raw=true)

**Remediation:** Implement a strict allow-list of parameters that users can modify. Ensure server-side validation rejects negative values or non-numeric characters for price fields.

---

## 5. Server-Side Request Forgery (SSRF) - In-Band

**Vulnerability Description:** 
Occurs when an application fetches a remote resource without validating the user-supplied URL, allowing attackers to make the server request internal or arbitrary resources.

**Testing Methodology:**
1. Intercepted the "Contact Mechanic" request (`POST /workshop/api/merchant/contact_mechanic`).
2. Modified the `mechanic_api` URL parameter to point to a Webhook.site listener (`https://webhook.site/...`).
3. Sent the request and monitored the Webhook for incoming connections.

**Vulnerability Confirmed:**
- **Endpoint:** `POST /workshop/api/merchant/contact_mechanic`
- **Observation:** The server made a request to the Webhook URL, and the response from the Webhook was reflected directly back in the API's JSON response (`"response_from_mechanic_api"`). This confirmed an In-Band SSRF.
- **Impact:** An attacker can use the vulnerable server as a proxy to scan internal networks, bypass firewalls, and access restricted internal services (e.g., AWS metadata endpoints or localhost).

**Evidence:**
![In-Band SSRF](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/08_in-band-ssrf.png?raw=true)
![Webhook SSRF](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/09_webhook_ssrf.png?raw=true)

**Remediation:** Implement a strict allowlist for external URLs. Block requests to private IP ranges (e.g., 127.0.0.1, 169.254.169.254) and enforce URL schema validation.

---

## 6. NoSQL Injection

**Vulnerability Description:** 
Occurs when unsanitized user input is interpreted as a NoSQL query operator, allowing attackers to manipulate database queries and bypass logic.

**Testing Methodology:**
1. Intercepted the coupon validation request: `POST /community/api/v2/coupon/validate-coupon`.
2. Injected MongoDB operators into the JSON body. Instead of a normal string, I sent an object: `{"coupon_code": {"$ne": ""}}`.
3. The `$ne` (not equal) operator caused the database to return a true statement.

**Vulnerability Confirmed:**
- **Endpoint:** `POST /community/api/v2/coupon/validate-coupon`
- **Observation:** The server successfully processed the query operator and returned `HTTP 200 OK`, validating a coupon without a valid code.
- **Impact:** Logic manipulation and potential data exposure. An attacker can bypass validation mechanisms, access hidden discounts, or potentially dump database records depending on the query context.

**Evidence:**
![NoSQL Injection](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/10_nosql_burp.png?raw=true)

**Remediation:** Sanitize user input to strip out query operators (like `$`, `{`, `}`). Use an Object-Document Mapper (ODM) that safely handles user input.

---
*End of Documentation*
