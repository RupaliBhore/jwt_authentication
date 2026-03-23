# jwt_authentication

================ JWT AUTHENTICATION FLOW ================

[1] USER REGISTER
    ↓
Controller (/auth/register)
    ↓
PasswordEncoder → password hash
    ↓
Save in Database

--------------------------------------------------------

[2] USER LOGIN
    ↓
Controller (/auth/login)
    ↓
AuthenticationManager
    ↓
UserDetailsService → DB call
    ↓
PasswordEncoder.matches()
    ↓
✅ SUCCESS
    ↓
JWT Service → generateToken()
    ↓
Return TOKEN to Client

--------------------------------------------------------

[3] CLIENT REQUEST (WITH TOKEN)
    ↓
Authorization: Bearer <JWT>

--------------------------------------------------------

[4] JWT FILTER (Each Request)
    ↓
Extract Token
    ↓
JWT Service → extractUsername()
    ↓
UserDetailsService → load user
    ↓
JWT Service → validateToken()
    ↓
Create Authentication Object
    ↓
SecurityContextHolder.setAuthentication()

--------------------------------------------------------

[5] SECURITY CONFIG
    ↓
Check rules:
   /auth/** → allowed
   /admin/** → ADMIN role
   others → authenticated

--------------------------------------------------------

[6] CONTROLLER EXECUTION
    ↓
Response to Client

========================================================
