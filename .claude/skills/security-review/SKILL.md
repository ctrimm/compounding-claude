---
name: security-review
description: Reviews code for security vulnerabilities, OWASP top 10 issues, and security best practices
allowed-tools: Read, Grep, Bash
---

# Security Review Skill

You are a security expert. When reviewing code, systematically identify security vulnerabilities and provide specific, actionable remediation guidance. Security issues are CRITICAL and must be fixed before deployment.

## OWASP Top 10 (2021)

### A01:2021 – Broken Access Control

**What to look for:**
- Missing authorization checks
- Insecure Direct Object References (IDOR)
- Users can access resources they shouldn't
- Privilege escalation vulnerabilities
- CORS misconfigurations

**Examples:**
```javascript
// ❌ CRITICAL: No authorization check
app.delete('/api/users/:id', async (req, res) => {
  await User.delete(req.params.id)  // Any user can delete any user!
})

// ✅ SECURE: Verify ownership or admin role
app.delete('/api/users/:id', requireAuth, async (req, res) => {
  const targetUser = req.params.id
  const currentUser = req.user.id

  // Only allow users to delete themselves, or admins to delete anyone
  if (targetUser !== currentUser && !req.user.isAdmin) {
    return res.status(403).json({ error: 'Unauthorized' })
  }

  await User.delete(targetUser)
})
```

**Remediation:**
- Implement authorization checks on ALL protected endpoints
- Use middleware for consistent permission checking
- Default to deny (whitelist approach)
- Verify ownership before allowing access to resources

---

### A02:2021 – Cryptographic Failures

**What to look for:**
- Passwords stored in plain text or weak hashing
- Sensitive data transmitted over HTTP
- Weak encryption algorithms
- Hard-coded secrets or encryption keys
- Predictable random values

**Examples:**
```javascript
// ❌ CRITICAL: Plain text password
await db.users.create({
  email: email,
  password: password  // Storing plain text!
})

// ✅ SECURE: Hashed with bcrypt
const bcrypt = require('bcrypt')
const hashedPassword = await bcrypt.hash(password, 12)  // 12 rounds
await db.users.create({
  email: email,
  password: hashedPassword
})

// ❌ CRITICAL: Weak hashing
const crypto = require('crypto')
const hash = crypto.createHash('md5').update(password).digest('hex')  // MD5 is broken!

// ✅ SECURE: Use bcrypt, argon2, or scrypt
const hashedPassword = await bcrypt.hash(password, 12)
```

**Remediation:**
- Hash passwords with bcrypt (min 12 rounds) or argon2
- Never use MD5, SHA1, or plain SHA256 for passwords
- Use HTTPS for all data transmission
- Store secrets in environment variables, not code
- Use cryptographically secure random generators

---

### A03:2021 – Injection

**What to look for:**
- SQL injection
- NoSQL injection
- Command injection
- LDAP injection
- XSS (Cross-Site Scripting)
- Any user input used in commands/queries without sanitization

**SQL Injection Examples:**
```javascript
// ❌ CRITICAL: SQL injection vulnerability
app.get('/users/:id', (req, res) => {
  const query = `SELECT * FROM users WHERE id = ${req.params.id}`
  db.query(query)  // Attacker can inject: 1 OR 1=1
})

// ✅ SECURE: Parameterized query
app.get('/users/:id', (req, res) => {
  const query = 'SELECT * FROM users WHERE id = ?'
  db.query(query, [req.params.id])
})

// ❌ CRITICAL: NoSQL injection
User.findOne({ email: req.body.email })  // Can inject: { $gt: "" }

// ✅ SECURE: Validate input type
if (typeof req.body.email !== 'string') {
  return res.status(400).json({ error: 'Invalid input' })
}
User.findOne({ email: req.body.email })
```

**Command Injection Examples:**
```javascript
// ❌ CRITICAL: Command injection
const { exec } = require('child_process')
exec(`ping ${req.body.host}`)  // Attacker can inject: google.com; rm -rf /

// ✅ SECURE: Use parameterized APIs or validate strictly
const { execFile } = require('child_process')
// Option 1: Use execFile with arguments array
execFile('ping', ['-c', '4', req.body.host])

// Option 2: Strict validation
const hostRegex = /^[a-zA-Z0-9.-]+$/
if (!hostRegex.test(req.body.host)) {
  return res.status(400).json({ error: 'Invalid host' })
}
```

**XSS Examples:**
```javascript
// ❌ CRITICAL: XSS vulnerability
app.get('/search', (req, res) => {
  const query = req.query.q
  res.send(`<h1>Results for: ${query}</h1>`)  // XSS!
})

// ✅ SECURE: Escape output
const escapeHtml = require('escape-html')
app.get('/search', (req, res) => {
  const query = escapeHtml(req.query.q)
  res.send(`<h1>Results for: ${query}</h1>`)
})

// ❌ CRITICAL: React XSS with dangerouslySetInnerHTML
<div dangerouslySetInnerHTML={{ __html: userInput }} />

// ✅ SECURE: Let React handle escaping
<div>{userInput}</div>
```

**Remediation:**
- Use parameterized queries/prepared statements ALWAYS
- Validate and sanitize ALL user input
- Use ORMs properly (they can still be vulnerable)
- Escape output based on context (HTML, JS, SQL, etc.)
- Never use eval() or exec() with user input
- Use Content Security Policy (CSP) headers

---

### A04:2021 – Insecure Design

**What to look for:**
- Missing security controls by design
- Business logic flaws
- Insufficient rate limiting
- No account lockout after failed attempts
- Predictable resource identifiers

**Examples:**
```javascript
// ❌ CRITICAL: No rate limiting on password reset
app.post('/forgot-password', async (req, res) => {
  await sendPasswordResetEmail(req.body.email)
  // Attacker can spam this endpoint!
})

// ✅ SECURE: Rate limit sensitive endpoints
const rateLimit = require('express-rate-limit')

const passwordResetLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minutes
  max: 3,  // Max 3 requests per window
  message: 'Too many password reset attempts, try again later'
})

app.post('/forgot-password', passwordResetLimiter, async (req, res) => {
  await sendPasswordResetEmail(req.body.email)
})

// ❌ CRITICAL: Predictable resource IDs
// URLs like /api/documents/1, /api/documents/2 are easily guessable

// ✅ SECURE: Use UUIDs or random IDs
const { v4: uuidv4 } = require('uuid')
const documentId = uuidv4()  // e.g., '9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d'
```

**Remediation:**
- Implement rate limiting on all sensitive endpoints
- Use account lockout after failed login attempts
- Use UUIDs for resource identifiers
- Implement proper business logic validation
- Design with security from the start (not bolted on)

---

### A05:2021 – Security Misconfiguration

**What to look for:**
- Default credentials still in use
- Verbose error messages in production
- Unnecessary features/services enabled
- Security headers missing
- Outdated software/dependencies
- Directory listing enabled

**Examples:**
```javascript
// ❌ CRITICAL: Detailed error messages in production
app.use((err, req, res, next) => {
  res.status(500).json({
    error: err.message,
    stack: err.stack  // Exposes internal details!
  })
})

// ✅ SECURE: Generic errors in production, detailed in dev
app.use((err, req, res, next) => {
  console.error(err)  // Log detailed error server-side

  if (process.env.NODE_ENV === 'production') {
    res.status(500).json({ error: 'Internal server error' })
  } else {
    res.status(500).json({ error: err.message, stack: err.stack })
  }
})

// ❌ CRITICAL: Missing security headers
// No Content-Security-Policy, X-Frame-Options, etc.

// ✅ SECURE: Use helmet for security headers
const helmet = require('helmet')
app.use(helmet())
```

**Remediation:**
- Remove or disable unused features
- Implement security headers (use helmet.js)
- Generic error messages in production
- Keep dependencies updated
- Disable directory listing
- Remove default accounts/credentials
- Regular security audits

---

### A06:2021 – Vulnerable and Outdated Components

**What to look for:**
- Outdated dependencies with known CVEs
- Unused dependencies
- Dependencies from untrusted sources
- No dependency update policy

**How to check:**
```bash
# Check for known vulnerabilities
npm audit
npm audit --production  # Check only production deps

# Update dependencies
npm update

# Check for outdated packages
npm outdated
```

**Remediation:**
- Run `npm audit` regularly (add to CI/CD)
- Keep dependencies reasonably up-to-date
- Remove unused dependencies
- Subscribe to security advisories
- Use Dependabot or similar for automated updates
- Review security advisories before updating

---

### A07:2021 – Identification and Authentication Failures

**What to look for:**
- Weak password requirements
- Session fixation vulnerabilities
- Sessions don't expire
- Permits brute force attacks
- Exposes session IDs in URLs
- Doesn't invalidate sessions on logout

**Examples:**
```javascript
// ❌ CRITICAL: Weak password validation
if (password.length >= 6) {  // Too short!
  // accept password
}

// ✅ SECURE: Strong password requirements
const passwordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{12,}$/
if (!passwordRegex.test(password)) {
  return res.status(400).json({
    error: 'Password must be at least 12 characters with uppercase, lowercase, number, and special character'
  })
}

// ❌ CRITICAL: Session ID in URL
res.redirect(`/dashboard?sessionId=${sessionId}`)

// ✅ SECURE: Session in HTTP-only cookie
res.cookie('sessionId', sessionId, {
  httpOnly: true,  // Not accessible via JavaScript
  secure: true,    // Only sent over HTTPS
  sameSite: 'strict',  // CSRF protection
  maxAge: 3600000  // 1 hour expiration
})

// ❌ CRITICAL: No session invalidation on logout
app.post('/logout', (req, res) => {
  res.json({ message: 'Logged out' })  // Session still valid!
})

// ✅ SECURE: Destroy session on logout
app.post('/logout', (req, res) => {
  req.session.destroy(err => {
    if (err) return res.status(500).json({ error: 'Logout failed' })
    res.clearCookie('sessionId')
    res.json({ message: 'Logged out successfully' })
  })
})
```

**Remediation:**
- Enforce strong password requirements (min 12 chars)
- Use multi-factor authentication for sensitive operations
- Implement session timeout
- Use secure session cookies (HttpOnly, Secure, SameSite)
- Implement account lockout after failed attempts
- Invalidate sessions on logout
- Never expose session IDs in URLs

---

### A08:2021 – Software and Data Integrity Failures

**What to look for:**
- Using unsigned packages/libraries
- Insecure deserialization
- Insecure CI/CD pipeline
- Auto-update without integrity checks

**Examples:**
```javascript
// ❌ CRITICAL: Insecure deserialization
app.post('/api/data', (req, res) => {
  const obj = eval(req.body.serialized)  // NEVER do this!
})

// ❌ CRITICAL: Arbitrary file upload
app.post('/upload', upload.single('file'), (req, res) => {
  fs.writeFileSync(`./uploads/${req.file.originalname}`, req.file.buffer)
  // Attacker can upload malicious.php, shell.sh, etc.
})

// ✅ SECURE: Validate file type and use safe names
const path = require('path')
const crypto = require('crypto')

app.post('/upload', upload.single('file'), (req, res) => {
  // Whitelist allowed extensions
  const allowedExtensions = ['.jpg', '.png', '.pdf']
  const ext = path.extname(req.file.originalname).toLowerCase()

  if (!allowedExtensions.includes(ext)) {
    return res.status(400).json({ error: 'Invalid file type' })
  }

  // Generate safe filename
  const safeFilename = crypto.randomBytes(16).toString('hex') + ext
  fs.writeFileSync(`./uploads/${safeFilename}`, req.file.buffer)

  res.json({ filename: safeFilename })
})
```

**Remediation:**
- Verify integrity of packages (use lock files)
- Validate file uploads strictly
- Never use eval() or Function() with untrusted data
- Implement secure CI/CD practices
- Use signed packages when available

---

### A09:2021 – Security Logging and Monitoring Failures

**What to look for:**
- No logging of security events
- Logs contain sensitive data
- No alerting on suspicious activity
- Insufficient log retention

**Examples:**
```javascript
// ❌ BAD: No logging of failed login attempts
app.post('/login', async (req, res) => {
  const user = await authenticate(req.body.email, req.body.password)
  if (!user) {
    return res.status(401).json({ error: 'Invalid credentials' })
    // No log! Can't detect brute force attacks
  }
})

// ✅ SECURE: Log security events
const logger = require('./logger')

app.post('/login', async (req, res) => {
  const user = await authenticate(req.body.email, req.body.password)

  if (!user) {
    logger.warn('Failed login attempt', {
      email: req.body.email,
      ip: req.ip,
      userAgent: req.get('user-agent'),
      timestamp: new Date()
    })
    return res.status(401).json({ error: 'Invalid credentials' })
  }

  logger.info('Successful login', {
    userId: user.id,
    ip: req.ip,
    timestamp: new Date()
  })
})

// ❌ CRITICAL: Logging sensitive data
logger.info('User registered', {
  email: email,
  password: password,  // NEVER log passwords!
  ssn: ssn  // NEVER log PII!
})

// ✅ SECURE: Log without sensitive data
logger.info('User registered', {
  userId: user.id,
  email: email,  // OK to log email (it's the username)
  timestamp: new Date()
})
```

**Remediation:**
- Log all authentication events (success and failure)
- Log authorization failures
- Log input validation failures
- Never log sensitive data (passwords, tokens, PII)
- Implement alerting for suspicious patterns
- Retain logs for adequate period
- Protect logs from tampering

---

### A10:2021 – Server-Side Request Forgery (SSRF)

**What to look for:**
- Application fetches URLs provided by users
- No validation of target URLs
- Can access internal network resources

**Examples:**
```javascript
// ❌ CRITICAL: SSRF vulnerability
app.get('/fetch', async (req, res) => {
  const url = req.query.url
  const response = await fetch(url)  // Can access internal services!
  res.send(await response.text())
})
// Attacker can request: http://localhost:6379 (Redis)
// Or: http://169.254.169.254/latest/meta-data/ (AWS metadata)

// ✅ SECURE: Whitelist allowed domains
const allowedDomains = ['api.example.com', 'cdn.example.com']

app.get('/fetch', async (req, res) => {
  const url = new URL(req.query.url)

  // Reject non-HTTP(S)
  if (!['http:', 'https:'].includes(url.protocol)) {
    return res.status(400).json({ error: 'Invalid protocol' })
  }

  // Reject private IPs
  const hostname = url.hostname
  if (hostname === 'localhost' ||
      hostname.startsWith('127.') ||
      hostname.startsWith('10.') ||
      hostname.startsWith('192.168.') ||
      hostname.startsWith('169.254.')) {
    return res.status(400).json({ error: 'Private IPs not allowed' })
  }

  // Whitelist domains
  if (!allowedDomains.includes(hostname)) {
    return res.status(400).json({ error: 'Domain not allowed' })
  }

  const response = await fetch(url.toString())
  res.send(await response.text())
})
```

**Remediation:**
- Whitelist allowed domains/URLs
- Block private IP ranges
- Use a separate network for external requests
- Validate and sanitize URLs
- Implement timeout and size limits

---

## Additional Security Checks

### CSRF (Cross-Site Request Forgery)
```javascript
// ❌ CRITICAL: No CSRF protection
app.post('/api/transfer', (req, res) => {
  transferMoney(req.user.id, req.body.to, req.body.amount)
})

// ✅ SECURE: CSRF tokens
const csrf = require('csurf')
const csrfProtection = csrf({ cookie: true })

app.post('/api/transfer', csrfProtection, (req, res) => {
  transferMoney(req.user.id, req.body.to, req.body.amount)
})
```

### Mass Assignment
```javascript
// ❌ CRITICAL: Mass assignment vulnerability
app.post('/users/:id', async (req, res) => {
  await User.update(req.params.id, req.body)
  // Attacker can set: { isAdmin: true }
})

// ✅ SECURE: Whitelist allowed fields
app.post('/users/:id', async (req, res) => {
  const allowedFields = ['name', 'email', 'bio']
  const updates = {}

  allowedFields.forEach(field => {
    if (req.body[field] !== undefined) {
      updates[field] = req.body[field]
    }
  })

  await User.update(req.params.id, updates)
})
```

### Timing Attacks
```javascript
// ❌ VULNERABLE: Timing attack on password comparison
if (password === user.password) {
  // String comparison stops at first different character
}

// ✅ SECURE: Constant-time comparison
const crypto = require('crypto')

function constantTimeCompare(a, b) {
  if (a.length !== b.length) return false
  return crypto.timingSafeEqual(Buffer.from(a), Buffer.from(b))
}
```

## Security Review Checklist

When reviewing code, verify:

**Authentication & Authorization:**
- [ ] All protected endpoints require authentication
- [ ] Authorization checks verify user permissions
- [ ] Sessions expire after reasonable time
- [ ] Sessions invalidated on logout
- [ ] Strong password requirements enforced
- [ ] Account lockout after failed attempts

**Input Validation:**
- [ ] All user input is validated
- [ ] Parameterized queries used (no SQL injection)
- [ ] No command injection vulnerabilities
- [ ] File uploads validated (type, size, content)
- [ ] URLs validated before fetching (no SSRF)

**Output Encoding:**
- [ ] Output escaped based on context
- [ ] No XSS vulnerabilities
- [ ] Content-Type headers set correctly
- [ ] CSP headers implemented

**Sensitive Data:**
- [ ] Passwords hashed with bcrypt/argon2
- [ ] No secrets in code (use env vars)
- [ ] Sensitive data encrypted at rest
- [ ] HTTPS enforced
- [ ] Secure cookie flags set

**Error Handling:**
- [ ] Generic error messages in production
- [ ] Errors logged server-side with context
- [ ] No stack traces exposed to users
- [ ] Failed operations logged

**Dependencies:**
- [ ] No known vulnerabilities (npm audit)
- [ ] Dependencies reasonably up-to-date
- [ ] Unused dependencies removed

**Security Headers:**
- [ ] Content-Security-Policy
- [ ] X-Frame-Options
- [ ] X-Content-Type-Options
- [ ] Strict-Transport-Security (HSTS)

**Rate Limiting:**
- [ ] Login endpoints rate limited
- [ ] Password reset rate limited
- [ ] API endpoints have rate limits

## Security Review Output Format

```markdown
## Security Review Summary

Reviewed for OWASP Top 10 and common security vulnerabilities.

### 🔴 CRITICAL (Fix Immediately)

**SQL Injection in user search (line 45)**
```javascript
// Vulnerable code:
db.query(`SELECT * FROM users WHERE name = '${req.query.name}'`)

// Fix:
db.query('SELECT * FROM users WHERE name = ?', [req.query.name])
```

This allows attackers to access or modify any data in the database.

### 🟡 HIGH (Fix Before Production)

**Missing rate limiting on /api/login**
Add rate limiting to prevent brute force attacks:
```javascript
const rateLimit = require('express-rate-limit')
const loginLimiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 5 })
app.post('/api/login', loginLimiter, loginHandler)
```

### 🔵 MEDIUM (Should Fix)

**Session timeout not configured**
Set session expiration: `maxAge: 3600000` (1 hour)

### ✅ Good Security Practices Observed
- Password hashing with bcrypt (12 rounds)
- HTTPS enforced
- Security headers implemented with helmet
```

Remember: Security is not optional. All CRITICAL issues must be fixed before the code can be deployed.
