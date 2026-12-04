### 1. Authentication
proving you are who you say you are  

##### 2. There are three classic ways to prove identity:  

a. Something you know |	A secret in the head	| Password, PIN, security question  

b. Something you have	| A physical thing	| the phone, a security key/token  

c. Something you are	| the body or behavior	| Fingerprint, face, typing pattern  


Most websites use the first one (passwords). "Two-factor" (2FA) means they ask for a second type too — like the password plus a code from the phone.  

### 3. Authentication vs. authorization  

. Authentication = Who are you? (logging in)
. Authorization = What are you allowed to do? (permissions)

Ex: authentication is the bouncer checking the ID. Authorization is whether the ticket lets you into the VIP area.

#### 4. Why authentication bugs are a big deal

If someone can get past authentication, they become that user — and get everything that user can see and do. If they get into an admin account, they can own the whole site. Even a low-level account can leak private data and open the door to more attacks.

** That's why these bugs are usually rated critical.

 #### 5. How authentication holes happen (two big causes)

1. Weak protection against guessing — nothing stops someone from trying thousands of passwords.
2. Logic/coding mistakes — the code has a flaw that lets someone skip the check entirely. (People call this "broken authentication.")

#### 6.  Password-based login weaknesses

 a) Brute force (guessing) Trying lots of combinations until one works.  
 
 b) Username enumeration Figuring out which usernames are real. ( the site behaves slightly differently for a real user vs. a fake one — different error message, different response time, different status code. Even a tiny difference leaks information. Once you know a valid username, guessing its password gets much easier. )  
 
 c. Weak brute-force protection Sites try to stop guessing, but do it badly  

       . Account locking — after too many wrong tries, the account locks. Flaw: an attacker can lock out real users (a denial-of-service), or the lock can be bypassed.  
       
    . Rate limiting — only allow so many tries per minute. Flaw: easy to get around, e.g. by spreading attempts out, changing where the request appears to come from, or resetting the counter.

#### 7. Multi-factor authentication (2FA) weaknesses  

  a. 2FA tokens — the code is only useful if it's checked properly and can't be reused or guessed.  
  
  b. Bypassing 2FA entirely — a very common flaw. After you enter the password, the site sends you to a "enter the code" page. But if the site only shows that page without actually enforcing it, you can just skip to the logged-in page directly.  

  c. Flawed verification logic — the code-check step has a logic bug, e.g. it trusts a value the user controls to decide "already verified."  
  
  d. Brute-forcing 2FA codes — if the site doesn't limit attempts, a short numeric code can be guessed by trying all combinations.  

#### 8. Other login-related mechanisms

  a) Staying logged in ("remember me" cookies) After login, the site gives the browser a cookie so you don't re-enter the password every time. If that cookie is predictable or poorly protected, an attacker can forge one and pretend to be you without any password.

b) Password reset The "forgot password" flow:  

    . Sending passwords by email — emailing the actual password is unsafe (email isn't secure, and it lingers in inboxes).  
    
    . Resetting via a URL — you get a special link containing a secret token. If the token is guessable, reusable, or not tied to the account, an attacker can reset someone else's password. A classic bug: the link is built from a value the attacker can control (like the site's hostname), so the reset link ends up pointing at the attacker's server — this is called #### password reset poisoning.  
    
c) Changing the password The "change password" page can have flaws too — e.g. it doesn't ask for the current password, or it lets you change another user's password by tampering with a hidden field.

#### 9. How to defend  

a. Make guessing expensive: strong rate limits, account lockouts done carefully, strong password rules.  

b. Don't leak whether a username exists — keep error messages and timing identical.  

c. Actually enforce every step — don't just show a 2FA page, verify it server-side.  

d. Make tokens/cookies random, single-use, expiring, and tied to the user.  

e. On reset/change flows, verify identity and never trust user-controlled values for building links.

