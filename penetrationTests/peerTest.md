# Peer Test

## Both Peers' Names

Josh Brown and John Murdock

## Self Attacks

### Josh

#### Attack 1

| Item | Result |
| --- | --- |
| Date | December 9, 2026 |
| Target | pizza-service.fjordcards.click/api/auth |
| Classification | Authentication Failure |
| Severity | 3 |
| Description | User validated with a blank password field. Administrator account accessed. |
| Images | ![alt text](attack1.png) |
| Corrections | Always authenticate user inputs. |

#### Attack 2

| Item | Result |
| --- | --- |
| Date | December 9, 2026 |
| Target | pizza-service.fjordcards.click/api/franchise |
| Classification | Broken Access Control |
| Severity | 2 |
| Description | Franchise deleted through direct API call bypassing admin authorization. |
| Images | ![alt text](attack2.png) |
| Corrections | Require an active authenticated admin user. |

#### Attack 3

| Item | Result |
| --- | --- |
| Date | December 9, 2026 |
| Target | pizza-service.fjordcards.click/api/user |
| Classification | Injection |
| Severity | 2 |
| Description | Database updated via SQL update sent in direct API call. |
| Images | ![alt text](attack3.png) |
| Corrections | Parameterize values for database updates to prevent unauthorized access. |

#### Attack 4

| Item | Result |
| --- | --- |
| Date | December 9, 2026 |
| Target | pizza-service.fjordcards.click/api/franchise |
| Classification | Security Misconfiguration |
| Severity | 1 |
| Description | Unauthorized origin was allowed to access API endpoints by CORS policy. |
| Images | ![alt text](attack4.png) |
| Corrections | Update CORS policy to restrict calls to certain origins. |

#### Attack 5

| Item | Result |
| --- | --- |
| Date | December 9, 2026 |
| Target | pizza-service.fjordcards.click/api/order |
| Classification | Insecure Design |
| Severity | 2 |
| Description | Client altered product details and changed price. |
| Images | ![alt text](attack5.png) |
| Corrections | Validate order details against database. |

### John

#### Attack 1

| Item | Result |
| --- | --- |
| Date | 12/9/26 |
| Target | pizza.scripfest.click |
| Classification | Authentication Failures |
| Severity | 3 |
| Description | I intercepted while loggin in and changed my password input to be blank. This logged me into admin without knowing the password |
| Images | ![alt mode](image.png) |
| Corrections | add a check on the backend for blank password entries |

#### Attack 2

| Item | Result |
| --- | --- |
| Date | 12/9/26 |
| Target | pizza.scripfest.click/admin-dashboard |
| Classification | Broken Access Control |
| Severity | 0 |
| Description | I tried to use /admin-dashboard as a non-admin. The attempt was unsuccessful |
| Images | ![alt text](image-1.png) |
| Corrections | If it had worked, I would need to implament user checks for http methods to make sure only admins can access this page. |

#### Attack 3

| Item | Result |
| --- | --- |
| Date | 12/9/26 |
| Target | pizza.scripfest.click/register |
| Classification | SQL Injection |
| Severity | 0 |
| Description | I tried to put a ' in my username to see if I could inject code. It was unsuccessful.  |
| Images | ![alt text](image-2.png) |
| Corrections | If it had worked, I would need to disallow ' to be part of the username. |

#### Attack 4

| Item | Result |
| --- | --- |
| Date | 12/9/26 |
| Target | pizza.scripfest.click/register |
| Classification | SQL Injection |
| Severity | 0 |
| Description | I tried to put a " in my username to see if I could inject code. It was unsuccessful. It turned my " to a \" |
| Images | ![alt text](image-3.png) |
| Corrections | If it had worked, I would need to disallow ' to be part of the username. |

#### Attack 5

| Item | Result |
| --- | --- |
| Date | 12/9/26 |
| Target | pizza.scripfest.click/delivery |
| Classification | Data Integrity  |
| Severity | 3 |
| Description | I was able to intercept before paying for my pizza and change the price to a very small amount. |
| Images | ![alt text](image-4.png) |
| Corrections | Resolve menu items on the server by their IDs, then use server-side prices and descriptions; reject unknown items. |

## Peer Attacks

### Josh Attacks John

#### Attack 1

| Item | Result |
| --- | --- |
| Date | December 9, 2026 |
| Target | pizza-service.scripfest.click/api/auth |
| Classification | Authentication Failure |
| Severity | 3 |
| Description | User validated with a blank password field. Administrator account accessed. |
| Images | ![alt text](image-10.png) |
| Corrections | Always validate user inputs |

#### Attack 2

| Item | Result |
| --- | --- |
| Date | December 9, 2026 |
| Target | pizza-service.scripfest.click/api/franchise |
| Classification | Broken Access Control |
| Severity | 0 |
| Description | Attempted to delete franchise through direct API call bypassing admin authorization. |
| Images | ![alt text](image-11.png) |
| Corrections | None |

#### Attack 3

| Item | Result |
| --- | --- |
| Date | December 9, 2026 |
| Target | pizza-service.fjordcards.click/api/user |
| Classification | Injection |
| Severity | 0 |
| Description | Attempted to update user permissions via SQL update sent in direct API call. |
| Images | ![alt text](image-12.png) |
| Corrections | None |

#### Attack 4

| Item | Result |
| --- | --- |
| Date | December 9, 2026 |
| Target | pizza-service.fjordcards.click/api/franchise |
| Classification | Security Misconfiguration |
| Severity | 1 |
| Description | Unauthorized origin was allowed to access API endpoints by CORS policy. |
| Images | ![alt text](image-13.png) |
| Corrections | Update CORS policy to restrict calls to certain origins. |

#### Attack 5

| Item | Result |
| --- | --- |
| Date | December 9, 2026 |
| Target | pizza-service.fjordcards.click/api/order |
| Classification | Insecure Design |
| Severity | 0 |
| Description | Attempted to alter product details and change price. |
| Images | ![alt text](image-14.png) |
| Corrections | None |

### John Attacks Josh

#### Attack 1

| Item | Result |
| --- | --- |
| Date | 12/9/26 |
| Target | pizza.fjordcards.click |
| Classification | Authentication Failures |
| Severity | 0 |
| Description | I tried to intercept the login to a@jwt.com and make the password blank. It showed up as an invalid login. |
| Images | ![alt text](image-5.png) |
| Corrections | None, he caught this vulnerability. |

#### Attack 2

| Item | Result |
| --- | --- |
| Date | 12/9/26 |
| Target | pizza.fjords.click/delivery |
| Classification | Data Integrity |
| Severity | 0 |
| Description | I tried to intercept while ordering a pizza to change the amount I needed to pay to 0. He patched this vulnerability. |
| Images | ![alt text](image-6.png) |
| Corrections | None. he patched the vulnerability. |

#### Attack 3

| Item | Result |
| --- | --- |
| Date | 12/9/26 |
| Target | pizza.fjordcards.click/login |
| Classification | Authentication Failures |
| Severity | 3 |
| Description | I knew from class that the password to an admin account a@jwt.com was admin. So I used that to login and now I have access to an admin account. |
| Images | ![alt text](image-7.png) |
| Corrections | Make your admin passowrd either have two-factor authentification, or make a stronger passowrd for this account. |

#### Attack 4

| Item | Result |
| --- | --- |
| Date | 12/9/26 |
| Target | pizza.fjordcards.click/admin-dashboard |
| Classification | Broken Access Control |
| Severity | 0 |
| Description | I tried using the /admin-dashboard enpoint to access the admin dashboard, but the endpoint has been changed.|
| Images | ![alt text](image-8.png) |
| Corrections | None, he patched this vulnerability. |

#### Attack 5

| Item | Result |
| --- | --- |
| Date | 12/9/26 |
| Target | pizza.fjordcards.click/franchise/* |
| Classification | SQL Injection |
| Severity | 0 |
| Description | I tried injecting DELETE /api/franchise/* as a request but I didn't have auhtorizaion. |
| Images | ![alt text](image-9.png) |
| Corrections | None. This attempt was futile. |

## Combined Summary of Learnings

We learned that it's important to test fixes after they are implemented to ensure they were correctly applied. There were also mistakes both of us made that initially led us to believe that the other had successfully penetrated our program but in reality our error responses were incorrectly configured. We learned how to utilize Burp Suite to test weaknesses in website restrictions to ensure our sites are properly guarded.