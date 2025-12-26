# Privacy Policy for MEMER Creator Token Extension

**Last Updated: December 25, 2025**

**Effective Date: December 25, 2025**

## Introduction

MEMER Creator Token Extension ("we," "our," or "the Extension") is a browser extension that enables users to create and trade Solana-based tokens linked to Twitter/X accounts. This Privacy Policy explains how we collect, use, store, and protect your information when you use our Extension.

**By installing and using the MEMER Creator Token Extension, you agree to the collection and use of information in accordance with this policy.**

---

## 1. Information We Collect

### 1.1 Twitter/X Profile Information

**What We Collect:**

- Twitter/X usernames (extracted from profile page URLs)
- Twitter/X user IDs (numeric identifiers extracted from profile pages)
- Publicly visible profile information (display names, profile metadata)
- Twitter/X page URLs you visit while using the Extension

**How We Collect It:**

- The Extension analyzes the current Twitter/X page URL to detect which profile you are viewing
- We extract user IDs from publicly available profile images and metadata embedded in the Twitter/X page
- This information is extracted from the public Twitter/X webpage DOM (Document Object Model)

**Purpose:**

- To identify which Twitter/X profile you are viewing
- To display relevant token information on the correct profiles
- To enable token creation linked to specific Twitter/X accounts

**Retention:**

- Twitter usernames and user IDs are cached locally in your browser for 24 hours
- Profile detection results are cached for 2 minutes
- You can clear this data at any time by uninstalling the Extension

### 1.2 Wallet Information

**What We Collect:**

- Solana wallet public addresses (only when you connect your wallet)
- Token balance information for your connected wallet
- Transaction signatures for transactions you initiate

**How We Collect It:**

- You explicitly connect your Phantom wallet through the Extension interface
- The Extension queries the Solana blockchain to retrieve your token balances
- Transaction data is created when you initiate buy/sell operations

**Purpose:**

- To display your cryptocurrency balances
- To enable you to buy and sell tokens
- To show your transaction history

**Important Security Notes:**

- **We NEVER access, store, or transmit your wallet private keys**
- **We NEVER access, store, or transmit your wallet seed phrases**
- All private key operations are handled exclusively by Phantom wallet
- The Extension only receives your public wallet address after you approve the connection in Phantom

**Retention:**

- Wallet public addresses are stored temporarily during your session
- Token balance data is cached for 60 seconds for performance
- Connection state is cleared when you disconnect your wallet or close your browser

### 1.3 Token and Transaction Data

**What We Collect:**

- Token metadata (names, symbols, mint addresses)
- Token pricing and trading information
- Your transaction history (buys, sells, token launches)

**How We Collect It:**

- The Extension fetches token data from our registry API
- Transaction data is retrieved from the public Solana blockchain
- Token balances are queried directly from the Solana network

**Purpose:**

- To display token information on Twitter/X profiles
- To show current prices and trading volumes
- To enable you to make informed trading decisions
- To display your transaction history

**Retention:**

- Token data is cached for 60 seconds
- Registry data is cached according to our API cache policy
- Blockchain transaction data is permanently public on the Solana blockchain

### 1.4 Web Browsing Activity

**What We Collect:**

- Twitter/X page URLs (specifically profile pages and tweet pages)
- Navigation patterns on Twitter/X (when you switch between profiles)

**How We Collect It:**

- The Extension monitors URL changes on Twitter/X to detect profile navigation
- This is necessary because Twitter/X is a single-page application (navigation doesn't reload the page)

**Purpose:**

- To detect when you navigate to a different Twitter/X profile
- To inject token information on the correct profile pages
- To update the Extension interface when you switch profiles

**Limitations:**

- We ONLY monitor Twitter/X URLs (_.twitter.com, _.x.com)
- We do NOT track your browsing on any other websites
- We do NOT record or transmit your browsing history

**Retention:**

- Current URL is stored temporarily during your session
- Navigation history is NOT stored or logged

---

## 2. How We Use Your Information

### 2.1 Primary Purposes

We use the collected information solely for the following purposes:

**Profile Integration:**

- Displaying token information on Twitter/X profile pages
- Showing which profiles have associated tokens
- Enabling token launch functionality on profiles

**Trading Functionality:**

- Facilitating buy and sell transactions for tokens
- Displaying your token balances and holdings
- Showing real-time price information
- Enabling transaction approvals through Phantom wallet

**Performance Optimization:**

- Caching frequently accessed data to reduce API calls
- Improving load times for token information
- Reducing network bandwidth usage

### 2.2 What We DO NOT Do

**We explicitly DO NOT:**

- ❌ Sell, rent, or share your personal information with third parties
- ❌ Use your data for advertising or marketing purposes
- ❌ Track your browsing activity outside of Twitter/X
- ❌ Access your wallet private keys or seed phrases
- ❌ Execute transactions without your explicit approval
- ❌ Post, tweet, or send messages on your behalf
- ❌ Access your Twitter/X direct messages or private data
- ❌ Share your data with data brokers or analytics companies
- ❌ Use your data to determine credit-worthiness or for lending purposes
- ❌ Transfer your data for purposes unrelated to our single purpose

---

## 3. How We Share Your Information

### 3.1 Public Blockchain Disclosure

**Solana Blockchain:**

- All cryptocurrency transactions you initiate are publicly visible on the Solana blockchain
- This includes: transaction signatures, wallet addresses, token amounts, and timestamps
- Blockchain data is permanent and cannot be deleted
- This is an inherent characteristic of blockchain technology, not specific to our Extension

**What This Means:**

- Anyone can view your transaction history by searching your wallet address on Solana blockchain explorers
- Token balances are publicly queryable on the blockchain
- This is standard for all blockchain-based applications

### 3.2 Our Registry API

**Data Shared:**

- Twitter user IDs (to look up associated tokens)
- Token metadata requests
- Health check requests

**Purpose:**

- To retrieve token information associated with Twitter profiles
- To fetch lists of recent and trending tokens
- To verify system health before operations

**API Details:**

- `https://api.everythingisameme.app/api`
- All communications use HTTPS encryption

**Data Storage:**

- Our API temporarily caches token data for performance
- We do NOT store wallet private keys on our servers
- We do NOT create user accounts or profiles on our servers

### 3.3 Solana RPC Network

**Data Shared:**

- Wallet public addresses (to query balances)
- Transaction data (when you initiate transactions)
- Token mint addresses (to fetch token information)

**Purpose:**

- To retrieve your token balances from the blockchain
- To broadcast transactions you approve
- To fetch token metadata and pricing information

**RPC Endpoints:**

- Production: `https://api.mainnet-beta.solana.com`

### 3.4 No Third-Party Sharing

**We DO NOT share your data with:**

- Advertising networks
- Analytics companies (we do not use Google Analytics or similar services)
- Data brokers
- Social media platforms (beyond reading public Twitter/X data)
- Marketing companies
- Any other third parties for purposes unrelated to the Extension's core functionality

---

## 4. Data Security

### 4.1 Encryption and Security Measures

**Communication Security:**

- All API communications use HTTPS encryption (TLS 1.2+)
- Wallet bridge communications use AES-GCM encryption
- Session keys are generated using cryptographically secure random number generation
- Message authentication prevents tampering and replay attacks

**Code Security:**

- Security context validation prevents execution in unauthorized contexts
- Code integrity checking detects tampering attempts
- Atomic operations prevent race conditions
- Input validation prevents injection attacks

**Wallet Security:**

- Private keys NEVER leave your Phantom wallet
- All transaction signing occurs within Phantom's secure environment
- The Extension uses a secure bridge pattern to communicate with Phantom
- Transaction data is encrypted during transmission to Phantom

### 4.2 Local Data Storage

**Browser Cache:**

- Data is cached locally in your browser's memory (not persistent storage)
- Cache is automatically cleared when you close your browser
- No data is written to disk or permanent storage
- Cache size is limited to 100 entries maximum

**No Persistent Storage:**

- The Extension does NOT use `chrome.storage` API
- The Extension does NOT use `localStorage` or `sessionStorage`
- All cached data is in-memory only
- Uninstalling the Extension removes all traces

### 4.3 Security Best Practices

**User Control:**

- You must explicitly approve every transaction in Phantom wallet
- You can disconnect your wallet at any time
- You can uninstall the Extension to remove all data
- No operations occur without your explicit consent

**Transparency:**

- This Extension's code is designed to be auditable
- All security measures are implemented in accordance with industry best practices
- We follow the principle of least privilege (minimal permissions)

---

## 5. Data Retention

### 5.1 Cache Retention Periods

| Data Type                    | Retention Period | Storage Location | Purpose                  |
| ---------------------------- | ---------------- | ---------------- | ------------------------ |
| Token data                   | 60 seconds       | Browser memory   | Performance optimization |
| Username to User ID mappings | 24 hours         | Browser memory   | Reduce API calls         |
| Profile detection results    | 2 minutes        | Browser memory   | Navigation smoothness    |
| DOM extraction results       | 5 minutes        | Browser memory   | Performance              |
| Recent/trending tokens       | 60 seconds       | Browser memory   | Fresh data               |

### 5.2 Permanent Data

**Blockchain Transactions:**

- All transactions you execute are permanently recorded on the Solana blockchain
- This includes: transaction signatures, amounts, timestamps, and wallet addresses
- Blockchain data cannot be deleted or modified
- This is a fundamental characteristic of blockchain technology

### 5.3 Data Deletion

**How to Delete Your Data:**

1. **Disconnect Wallet:**

   - Click the wallet icon in the Extension popup
   - Select "Disconnect"
   - This clears your wallet address from the Extension

2. **Clear Browser Cache:**

   - Close and reopen your browser
   - All cached data is cleared automatically

3. **Uninstall Extension:**
   - Go to Chrome Extensions (chrome://extensions/)
   - Click "Remove" on MEMER Creator Token Extension
   - All Extension data is permanently deleted

**Important Notes:**

- Blockchain transaction data cannot be deleted (it's permanent)
- Our API may retain anonymized usage statistics for system health monitoring
- We do NOT retain any personally identifiable information after you uninstall

---

## 6. Your Rights and Choices

### 6.1 User Rights

You have the following rights regarding your data:

**Right to Access:**

- You can view all token data the Extension displays
- You can inspect the Extension's code (it uses standard JavaScript)
- You can view your transaction history on Solana blockchain explorers

**Right to Disconnect:**

- You can disconnect your wallet at any time
- You can uninstall the Extension at any time
- No data persists after uninstallation

**Right to Data Portability:**

- Your blockchain transactions are publicly accessible
- You can export your transaction history from any Solana blockchain explorer
- Token data is available via our public API

**Right to Deletion:**

- Uninstalling the Extension deletes all locally cached data
- Note: Blockchain data is permanent and cannot be deleted

### 6.2 Cookie Policy

**We DO NOT use cookies.**

The Extension does not:

- Set browser cookies
- Use tracking pixels
- Employ session cookies
- Use persistent cookies

All data is stored in browser memory only.

### 6.3 Do Not Track

The Extension respects Do Not Track (DNT) signals by default, as we do not track users at all.

---

## 7. Third-Party Services

### 7.1 Phantom Wallet

**Service:** Solana wallet provider (third-party browser extension)

**What They Access:**

- Your wallet private keys (managed by Phantom, not by our Extension)
- Transaction approvals (you approve in Phantom's interface)
- Wallet connection status

**Our Relationship:**

- We integrate with Phantom's public API
- We NEVER access Phantom's internal data
- All wallet operations require your approval in Phantom
- Phantom has its own privacy policy: [Phantom Privacy Policy](https://phantom.app/privacy)

### 7.2 Solana Blockchain Network

**Service:** Public blockchain network

**What It Contains:**

- All transactions you execute (public and permanent)
- Token balances (publicly queryable)
- Wallet addresses (pseudonymous identifiers)

**Privacy Considerations:**

- Blockchain data is public by design
- Wallet addresses are pseudonymous (not directly linked to your identity)
- Anyone can view transactions and balances via blockchain explorers
- This is standard for all blockchain applications

### 7.3 Twitter/X

**Service:** Social media platform

**What We Access:**

- Publicly visible profile pages (usernames, user IDs, profile metadata)
- URLs of pages you visit on Twitter/X
- Public profile images (to extract user IDs)

**What We DO NOT Access:**

- Private/protected tweets
- Direct messages
- Account credentials
- Private account information
- Follower/following lists (unless publicly visible)

**Our Relationship:**

- We read public data from Twitter/X pages via DOM extraction
- We do NOT use Twitter's API
- We do NOT authenticate with Twitter
- We do NOT post or interact on your behalf

---

## 8. Children's Privacy

The MEMER Creator Token Extension is **not intended for use by individuals under 18 years of age**.

**We do not knowingly collect information from children:**

- We do not verify age during installation
- Cryptocurrency trading involves financial risk unsuitable for minors
- Parents/guardians should monitor Extension usage

**If we learn we have collected data from a child under 18:**

- We will delete such information immediately
- Please contact us at support@everythingisameme.app if you believe a child has used the Extension

**Recommendation:**

- Parents should use browser parental controls
- Guardians should monitor cryptocurrency activity
- The Extension requires a Phantom wallet, which has its own age restrictions

---

## 9. International Users and Data Transfers

### 9.1 Data Processing Locations

**Where Your Data May Be Processed:**

- **Browser:** Locally on your device (primary processing location)
- **Solana Blockchain:** Distributed globally across Solana validator nodes
- **Our API Servers**

### 9.2 Cross-Border Data Transfers

**Blockchain Data:**

- Solana blockchain is a global, distributed network
- Transaction data is replicated across validators worldwide
- This is inherent to blockchain technology

**API Communications:**

- Your browser sends API requests to our servers
- Requests may cross international borders depending on your location
- All communications are encrypted via HTTPS

### 9.3 Compliance

We comply with applicable data protection laws, including:

- General Data Protection Regulation (GDPR) for EU users
- California Consumer Privacy Act (CCPA) for California users
- Other applicable regional privacy regulations

---

## 10. Changes to This Privacy Policy

### 10.1 Policy Updates

**How We Update:**

- We may update this Privacy Policy from time to time
- Updates will be posted to this page with a new "Last Updated" date
- Material changes will be highlighted in the Extension (if applicable)

**What Constitutes a Material Change:**

- Changes to what data we collect
- Changes to how we use or share data
- Changes to data retention periods
- Reductions in user rights or protections

**Your Continued Use:**

- Continued use of the Extension after changes constitutes acceptance
- If you do not agree to changes, please uninstall the Extension

### 10.2 Notification of Changes

**How We Notify You:**

- Update the "Last Updated" date at the top of this policy
- For material changes, we may display a notice in the Extension popup
- We recommend reviewing this policy periodically

**Where to Find Updates:**

- This policy is hosted at: https://0xdrifted.github.io/memer/privacy
- Updates will always be posted to this URL
- Previous versions may be available in our GitHub repository

---

## 11. Chrome Web Store Limited Use Disclosure

### 11.1 Limited Use Compliance

The MEMER Creator Token Extension's use and transfer of information received from Chrome APIs and Chrome Web Store policies adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/), including the Limited Use requirements.

**Specifically:**

**Single Purpose:**

- The Extension has a single purpose: enabling cryptocurrency token creation and trading directly from Twitter/X profiles
- All data collection is necessary for this single purpose
- We do not use collected data for purposes unrelated to our stated functionality

**Minimal Permissions:**

- We only request the minimum permissions necessary for our functionality
- `activeTab`: Required to detect which Twitter/X profile you are viewing
- `host_permissions` for Twitter/X: Required to inject token information on profile pages

**Prohibited Uses:**

- We do NOT use collected data for advertising or marketing
- We do NOT sell user data to third parties
- We do NOT transfer user data for purposes unrelated to our single purpose
- We do NOT use user data to determine credit-worthiness or for lending purposes

### 11.2 Transparency Commitment

**We commit to:**

- Transparent data handling practices (as outlined in this policy)
- Clear disclosure of all data collection and usage
- Respect for user privacy and control
- Adherence to all Chrome Web Store policies and guidelines

---

## 12. Security Incident Response

### 12.1 Our Commitment

In the unlikely event of a security incident affecting user data:

**We will:**

- Investigate the incident promptly
- Assess the scope and impact
- Take immediate corrective action
- Notify affected users as required by law
- Update our security measures to prevent recurrence

### 12.2 User Reporting

**If you discover a security vulnerability:**

- Please report it to: support@everythingisameme.app
- Do not publicly disclose until we have addressed it
- We appreciate responsible disclosure and will credit researchers (with permission)

**What to report:**

- Security bugs or vulnerabilities
- Unexpected data access or exposure
- Suspicious Extension behavior
- Privacy concerns

---

## 13. Contact Information

### 13.1 Questions and Concerns

If you have questions, concerns, or requests regarding this Privacy Policy or our data practices:

**Email:** info@everythingisameme.app

**Support:** support@everythingisameme.app

### 13.2 Response Time

We aim to respond to all privacy inquiries within:

- **Security issues:** 24 hours
- **Data deletion requests:** 48 hours
- **General questions:** 7 business days

### 13.3 Regulatory Contacts

**For GDPR-related requests (EU users):**
You have the right to lodge a complaint with your local data protection authority.

**For CCPA-related requests (California users):**
You may contact the California Attorney General's office.

---

## 14. Legal Basis for Processing (GDPR)

For users in the European Economic Area (EEA), United Kingdom, or Switzerland:

### 14.1 Lawful Basis

We process your data under the following legal bases:

**Consent (Article 6(1)(a) GDPR):**

- By installing and using the Extension, you consent to data processing as described
- You can withdraw consent at any time by uninstalling the Extension

**Legitimate Interests (Article 6(1)(f) GDPR):**

- Providing and improving the Extension's functionality
- Ensuring security and preventing fraud
- System optimization and performance

**Contractual Necessity (Article 6(1)(b) GDPR):**

- Processing necessary to provide the service you requested
- Executing transactions you initiate

### 14.2 Your GDPR Rights

As an EEA/UK/Swiss user, you have additional rights:

**Right to Access:** Request a copy of your data
**Right to Rectification:** Correct inaccurate data
**Right to Erasure:** Request deletion of your data
**Right to Restrict Processing:** Limit how we use your data
**Right to Data Portability:** Receive your data in a portable format
**Right to Object:** Object to certain processing activities
**Right to Withdraw Consent:** Withdraw consent at any time

**To exercise these rights:** Contact us at support@everythingisameme.app

---

## 15. California Privacy Rights (CCPA)

For California residents:

### 15.1 Your CCPA Rights

**Right to Know:**

- What personal information we collect
- Categories of sources from which data is collected
- Business purposes for collecting data
- Categories of third parties with whom we share data

**Right to Delete:**

- Request deletion of your personal information
- Exceptions apply for blockchain data (permanent by design)

**Right to Opt-Out:**

- We do NOT sell personal information
- No opt-out mechanism is necessary

**Right to Non-Discrimination:**

- We will not discriminate against you for exercising your rights

### 15.2 Information We Collect (CCPA Categories)

| Category                 | Examples                            | Collected? |
| ------------------------ | ----------------------------------- | ---------- |
| Identifiers              | Twitter user IDs, wallet addresses  | ✅ Yes     |
| Financial Information    | Token balances, transaction history | ✅ Yes     |
| Internet Activity        | Twitter URLs visited                | ✅ Yes     |
| Geolocation Data         | -                                   | ❌ No      |
| Biometric Information    | -                                   | ❌ No      |
| Professional Information | -                                   | ❌ No      |

**To exercise your CCPA rights:** Contact us at [your-email@example.com]

---

## 16. Disclaimer and Limitation of Liability

### 16.1 Cryptocurrency Risks

**Important Disclaimer:**

Cryptocurrency trading involves substantial risk of loss and is not suitable for all users. By using this Extension:

- You acknowledge the inherent risks of cryptocurrency trading
- You understand that token values can be volatile
- You accept full responsibility for your trading decisions
- We do not provide financial advice or recommendations

### 16.2 Third-Party Services

We are not responsible for:

- Phantom wallet's privacy practices or security
- Solana blockchain network performance or security
- Twitter/X's privacy practices or changes to their platform
- Third-party services integrated with the Extension

### 16.3 Data Security

While we implement reasonable security measures:

- No system is 100% secure
- We cannot guarantee absolute security
- You are responsible for securing your Phantom wallet
- You should use strong passwords and enable two-factor authentication

---

## 17. Entire Agreement

This Privacy Policy, together with our Terms of Service (if applicable), constitutes the entire agreement between you and MEMER Creator Token Extension regarding your use of the Extension and our handling of your information.

---

## 18. Severability

If any provision of this Privacy Policy is found to be unenforceable or invalid, that provision will be limited or eliminated to the minimum extent necessary, and the remaining provisions will remain in full force and effect.

---

## 19. Acknowledgment

**By installing and using the MEMER Creator Token Extension, you acknowledge that you have read, understood, and agree to be bound by this Privacy Policy.**

If you do not agree with this policy, please do not install or use the Extension.

---

**Last Updated:** December 25, 2025

**Version:** 1.0

**Contact:** info@everythingisameme.app

---

## Appendix A: Glossary

**AES-GCM:** Advanced Encryption Standard in Galois/Counter Mode (encryption algorithm)

**API:** Application Programming Interface (how software components communicate)

**Blockchain:** Distributed ledger technology (public transaction record)

**Cache:** Temporary storage for frequently accessed data

**Chrome Extension:** Software that extends Google Chrome browser functionality

**DOM:** Document Object Model (structure of web page content)

**GDPR:** General Data Protection Regulation (EU privacy law)

**HTTPS:** Hypertext Transfer Protocol Secure (encrypted web communication)

**Mint Address:** Unique identifier for a token on Solana blockchain

**Phantom Wallet:** Third-party Solana wallet browser extension

**Public Key:** Wallet address (publicly visible, not secret)

**Private Key:** Secret key for wallet (never shared or transmitted)

**RPC:** Remote Procedure Call (blockchain network communication)

**Solana:** High-performance blockchain network

**Token:** Digital asset on blockchain (cryptocurrency)

**Transaction Signature:** Unique identifier for blockchain transaction

**Twitter/X User ID:** Numeric identifier for Twitter/X accounts

**Wallet:** Software for storing and managing cryptocurrency

---

_This privacy policy is designed to comply with GDPR, CCPA, and Chrome Web Store requirements as of December 2025. Please consult with legal counsel to ensure compliance with all applicable laws in your jurisdiction._
