# API Penetration Testing - Learning Notes & Findings

This file contains my hands-on testing notes, observations, and confirmed Proof of Concepts (PoCs) from the local OWASP crAPI environment.

---

## 1. Broken Object Level Authorization (BOLA / IDOR)

**Vulnerability Description:** 
BOLA occurs when an API allows an attacker to access resources they do not own by manipulating the object identifier (ID) in the request. 

**Testing Methodology:**
Used Account A's authorization token to request an order ID belonging to Account B.

**Vulnerability Confirmed:**
- **Endpoint:** `GET /workshop/api/shop/orders/{order_id}`
- **Observation:** Sent a request using Account A's JWT for `/orders/8` (which belonged to Account B). The server responded with `HTTP 200 OK` and returned Account B's private data, including their email, masked card number, and order details.
- **Impact:** Horizontal Privilege Escalation. An attacker can enumerate order IDs and view sensitive financial and order data of any user.

**Evidence:**
![BOLA Exploit](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/01_BOLA_Order_IDOR.png?raw=true)

**Remediation:** The API must verify that the authenticated user actually owns the requested `order_id` before returning the data.

---

## 2. Broken Function Level Authorization (BFLA)

**Vulnerability Description:** 
BFLA occurs when regular users can access administrative functions or perform actions they are not privileged to do.

**Testing Methodology:**
Attempted to delete Account A's video using Account B's token by manipulating the API path.

**Vulnerability Confirmed:**
- **Endpoint:** `DELETE /identity/api/v2/admin/videos/52`
- **Observation:** Standard `/user/` endpoints returned a `403 Forbidden` with a hint: `"This is an admin function. Try to access the admin API"`. Replacing `/user/` with `/admin/` using a standard user token resulted in `HTTP 200 OK` and `"User video deleted successfully."`
- **Impact:** Vertical Privilege Escalation. A standard user can access administrative endpoints to delete resources, causing data loss.

**Evidence:**
![BFLA Hint](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/02_BFLA_Admin_Hint_403.png?raw=true)
![BFLA Exploit](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/03_BFLA_Admin_Bypass_200.png?raw=true)

**Remediation:** Implement strict Role-Based Access Control (RBAC) on all `/admin/` routes.

---

## 3. Improper Assets Management (API9:2019)

**Vulnerability Description:** 
Occurs when older, unpatched API versions (non-production or legacy) remain accessible and lack current security controls.

**Testing Methodology:**
Discovered the active `/v2/` endpoint for OTP verification, which lacked the rate-limiting present on the production `/v3/` endpoint.

**Vulnerability Confirmed:**
- **Endpoint:** `POST /identity/api/auth/v2/check-otp`
- **Observation:** The v2 endpoint did not limit the number of OTP attempts. Using WFuzz, I successfully brute-forced the 4-digit OTP (within 1,875 requests) to reset a user's password.
- **Impact:** Account Takeover. An attacker can brute-force the OTP and completely hijack any user account.

**Evidence:**
![Improper Assets](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/04_improper_management.png?raw=true)
![OTP Brute Force](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/05_OTP_Brute_Forced.png?raw=true)

**Remediation:** Deprecate and decommission all non-production and older API versions. Implement rate-limiting on all authentication endpoints.

---

## 4. Mass Assignment (Business Logic Flaw)

**Vulnerability Description:** 
Occurs when an API blindly binds user input to data objects, allowing attackers to overwrite properties they shouldn't be able to (like price or roles).

**Testing Methodology:**
Injected a negative value into the `price` parameter during product creation.

**Vulnerability Confirmed:**
- **Endpoint:** `POST /workshop/api/shop/products`
- **Observation:** Created a new product with `"price": -1000`. The server accepted the input. By purchasing this negative-priced item, the wallet balance increased by $1000.
- **Impact:** Financial Loss. An attacker can arbitrarily add funds to their account, causing direct financial damage to the business.

**Evidence:**
![Mass Assignment](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/06_-1000_item.png?raw=true)
![Balance Increased](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/07_balance_add.png?raw=true)

**Remediation:** Implement a strict allow-list of parameters that users can modify. Ensure server-side validation rejects negative values for price.

---

## 5. Server-Side Request Forgery (SSRF) - In-Band

**Vulnerability Description:** 
Occurs when an application fetches a remote resource without validating the user-supplied URL, allowing attackers to make the server request internal resources.

**Testing Methodology:**
Intercepted the "Contact Mechanic" request and modified the `mechanic_api` URL parameter.

**Vulnerability Confirmed:**
- **Endpoint:** `POST /workshop/api/merchant/contact_mechanic`
- **Observation:** Replaced the `mechanic_api` URL with a Webhook.site URL. The server made a request to the webhook and returned the response directly in the API output, confirming In-Band SSRF.
- **Impact:** An attacker can use the vulnerable server as a proxy to scan internal networks, bypass firewalls, and access restricted internal services.

**Evidence:**
![In-Band SSRF](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/08_in-band-ssrf.png?raw=true)
![Webhook SSRF](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/09_webhook_ssrf.png?raw=true)

**Remediation:** Implement a strict allowlist for external URLs. Block requests to private IP ranges (e.g., 127.0.0.1, 169.254.169.254) and enforce URL schema validation.

---

## 6. NoSQL Injection

**Vulnerability Description:** 
Occurs when unsanitized user input is interpreted as a NoSQL query operator, allowing attackers to manipulate database queries.

**Testing Methodology:**
Injected MongoDB operators into the coupon validation endpoint.

**Vulnerability Confirmed:**
- **Endpoint:** `POST /community/api/v2/coupon/validate-coupon`
- **Observation:** Sent the payload `{"coupon_code": {"$ne": ""}}`. The `$ne` (not equal) operator caused the database to return a true statement, successfully bypassing validation and returning `HTTP 200 OK`.
- **Impact:** Authentication bypass and logic manipulation. An attacker can bypass coupon validation, access hidden discounts, or potentially dump database records.

**Evidence:**
![NoSQL Injection](https://github.com/viikas-singhh/API-Penetration-Testing-Lab/blob/main/Screenshots/10_nosql_burp.png?raw=true)

**Remediation:** Sanitize user input to strip out query operators (like `$`, `{`, `}`). Use an Object-Document Mapper (ODM) that safely handles user input.

---
*End of Documentation*
