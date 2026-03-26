# Privacy Policy for MEMER Creator Token Extension

**Last Updated: March 10, 2026**

**Effective Date: December 25, 2025**

## Introduction

MEMER Creator Token Extension ("we," "our," or "the Extension") is a browser extension that enables users to launch Solana-based tokens linked to Twitter/X accounts. Token creation is facilitated through the audited, third-party Meteora Dynamic Bonding Curve (DBC) protocol. This Privacy Policy explains how we collect, use, store, and protect your information when you use our Extension.

**By installing and using the MEMER Creator Token Extension, you agree to the collection and use of information in accordance with this policy.**

---

## 1. Information We Collect

### 1.1 Twitter/X Profile Information

**What We Collect:**

- Twitter/X usernames (extracted from profile page URLs)
- Twitter/X user IDs (numeric identifiers extracted from profile pages)
- Publicly visible profile information (display names, profile image URLs) — retrieved from our registry service when you initiate a token launch

**How We Collect It:**

- The Extension reads the current Twitter/X page URL to detect which profile you are viewing
- We extract user IDs from publicly available structured data (JSON-LD) embedded in the Twitter/X page
- Display names and profile images are fetched from our registry API using the Twitter user ID — we do not scrape this data from the Twitter DOM

**Purpose:**

- To identify which Twitter/X profile you are viewing
- To display relevant token information on the correct profiles
- To enable token creation linked to specific Twitter/X accounts

**Retention:**

- Twitter usernames and user IDs are cached in browser memory for up to 24 hours (in-memory only; cleared on page reload or browser close)
- Profile display names and images are held in component memory for the duration of the launch modal session, then discarded
- No profile data is written to disk or persistent storage

---

### 1.2 Wallet Information

**What We Collect:**

- Solana wallet public addresses (only when you explicitly connect your wallet)
- Transaction signatures for token launch transactions you initiate

**How We Collect It:**

- You explicitly connect your Phantom wallet through the Extension's launch interface
- Transaction signatures are returned by the Solana network after you approve and broadcast a transaction

**Purpose:**

- To associate your wallet as the payer for the token launch transaction
- To confirm that your transaction was successfully processed on-chain

**Important Security Notes:**

- **We NEVER access, store, or transmit your wallet private keys**
- **We NEVER access, store, or transmit your wallet seed phrases**
- All private key operations are handled exclusively by Phantom wallet
- The Extension only receives your public wallet address after you approve the connection in Phantom

**Retention:**

- Wallet public addresses are stored in browser memory for the duration of your session
- Connection state is cleared when you disconnect your wallet or close your browser
- No wallet data is written to disk or persistent storage

---

### 1.3 Token and Transaction Data

**What We Collect:**

- Token metadata (names, symbols, mint addresses, metadata URIs) — used to display token information and to construct launch transactions
- Public token pricing and market data — fetched from our registry to display on profile pages

**How We Collect It:**

- The Extension fetches token metadata from our registry API using the Twitter user ID
- Market data (prices, leaderboards) is fetched from our registry API without transmitting any personal user data

**Purpose:**

- To display token information on Twitter/X profiles
- To show which profiles already have associated tokens
- To provide the metadata needed to launch a new token on-chain

**Retention:**

- Token lookup data is cached in browser memory for 30 seconds
- Recent and trending token lists are cached for 60 seconds
- Leaderboard data is cached for 5 minutes
- All cached data is in-memory only and cleared on page reload

---

### 1.4 Web Browsing Activity

**What We Access:**

- Twitter/X page URLs (specifically profile pages), monitored in real-time to detect profile navigation

**How We Access It:**

- The Extension observes URL changes on Twitter/X to detect when you navigate to a new profile
- This is necessary because Twitter/X is a single-page application (navigation does not reload the page)

**Purpose:**

- To detect when you navigate to a different Twitter/X profile
- To inject the appropriate token panel on the correct profile page
- To remove and re-inject UI when you switch between profiles

**Limitations:**

- We ONLY observe Twitter/X URLs (*.twitter.com, *.x.com)
- We do NOT track your browsing on any other websites
- We do NOT record, log, or transmit your browsing history
- URLs are not stored — only used ephemerally to trigger profile detection

---

## 2. How We Use Your Information

### 2.1 Primary Purposes

We use the collected information solely for the following purposes:

**Profile Integration:**

- Displaying token information on Twitter/X profile pages
- Identifying which profiles have associated tokens
- Enabling token launch functionality on profiles without existing tokens

**Token Launch Functionality:**

- Connecting your Phantom wallet to authorize the launch transaction
- Constructing and signing a token launch transaction via the audited Meteora DBC protocol
- Broadcasting the signed transaction to the Solana network
- Confirming successful transaction settlement on-chain

**Performance Optimization:**

- Caching frequently accessed data in memory to reduce API calls
- Improving load times for token information

### 2.2 What We DO NOT Do

**We explicitly DO NOT:**

- ❌ Facilitate or process token buying or selling transactions
- ❌ Query or display your wallet token balances
- ❌ Sell, rent, or share your personal information with third parties
- ❌ Use your data for advertising or marketing purposes
- ❌ Track your browsing activity outside of Twitter/X
- ❌ Access your wallet private keys or seed phrases
- ❌ Execute transactions without your explicit approval in Phantom
- ❌ Post, tweet, or send messages on your behalf
- ❌ Access your Twitter/X direct messages or private data
- ❌ Use custom or unaudited smart contracts
- ❌ Collect or display your transaction history
- ❌ Share your data with data brokers or analytics companies
- ❌ Use your data to determine credit-worthiness or for lending purposes
- ❌ Transfer your data for purposes unrelated to our single purpose

---

## 3. How We Share Your Information

### 3.1 Public Blockchain Disclosure

**Solana Blockchain:**

- All token launch transactions you initiate are publicly visible on the Solana blockchain
- This includes: transaction signatures, wallet addresses, token metadata, and timestamps
- Blockchain data is permanent and cannot be deleted
- This is an inherent characteristic of blockchain technology, not specific to our Extension

**What This Means:**

- Anyone can view your transaction history by searching your wallet address on Solana blockchain explorers
- This is standard for all blockchain-based applications

### 3.2 Our Registry API

**Data Shared:**

- Twitter user IDs (to look up associated tokens and fetch profile metadata for the launch modal)
- Token metadata requests

**Purpose:**

- To retrieve token information associated with Twitter profiles
- To fetch profile data (display name, image) needed for the token launch flow
- To fetch lists of recent, trending, and leaderboard tokens (no user data sent for these requests)

**API Details:**

- All communications use HTTPS encryption
- Our API does not create user accounts or profiles
- Our API does not store wallet private keys

### 3.3 Solana RPC Network

**Data Shared:**

- Serialized, signed transaction bytes (when you approve and initiate a token launch)
- Token mint addresses (to confirm transaction settlement)

**Purpose:**

- To broadcast token launch transactions you approve
- To confirm that your transaction was finalized on-chain

**Note:** The Extension does not send your wallet public key to the RPC independently — the wallet address appears only within signed transactions constructed on your device.

### 3.4 Meteora DBC Protocol

**Data Shared:**

- Transaction data constructed by the Meteora Dynamic Bonding Curve SDK (included in the signed transaction broadcast to Solana)

**Purpose:**

- To create a new liquidity pool on Solana for your token via the audited Meteora DBC smart contract

**Note:** Meteora DBC is an audited, third-party on-chain protocol. No user data is sent to Meteora servers; all interaction is on-chain via the Solana RPC.

### 3.5 No Third-Party Sharing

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
- All Solana RPC communications use HTTPS

**Wallet Security:**

- Private keys NEVER leave your Phantom wallet
- All transaction signing occurs within Phantom's secure environment
- The Extension communicates with Phantom through the standard browser wallet provider API (`window.phantom.solana`)
- You must explicitly approve every transaction in Phantom's interface before it is broadcast

### 4.2 Local Data Storage

**Browser Memory Only:**

- All data is cached in browser memory (JavaScript runtime — not persistent storage)
- Cache is automatically cleared when you navigate away or close your browser
- No data is written to disk or permanent storage

**No Persistent Storage:**

- The Extension does NOT use the `chrome.storage` API
- The Extension does NOT use `localStorage` or `sessionStorage`
- The Extension does NOT use cookies
- All cached data is in-memory only
- Uninstalling the Extension removes all traces

### 4.3 Security Best Practices

**User Control:**

- You must explicitly approve every transaction in Phantom wallet
- You can disconnect your wallet at any time
- You can uninstall the Extension to remove all locally cached data
- No operations occur without your explicit consent

**Transparency:**

- This Extension does not execute remote code
- All permissions requested are the minimum required for functionality
- We follow the principle of least privilege

---

## 5. Data Retention

### 5.1 Cache Retention Periods

| Data Type | Retention Period | Storage Location | Purpose |
|---|---|---|---|
| Twitter user ID mappings | 24 hours | Browser memory | Reduce API calls during session |
| Token lookup by Twitter user ID | 30 seconds | Browser memory | Performance |
| Recent/trending token lists | 60 seconds | Browser memory | Fresh data |
| Leaderboard data | 5 minutes | Browser memory | Performance |
| Profile display name + image | Component lifecycle | Browser memory | Launch modal display |
| Wallet public key | Session duration | Browser memory | Transaction signing |

All data above is cleared on page reload or browser close. Nothing is written to persistent storage.

### 5.2 Permanent Data

**Blockchain Transactions:**

- All token launch transactions you execute are permanently recorded on the Solana blockchain
- This includes: transaction signatures, timestamps, and wallet addresses
- Blockchain data cannot be deleted or modified
- This is a fundamental characteristic of blockchain technology

### 5.3 Data Deletion

**How to Delete Your Data:**

1. **Disconnect Wallet:** Use the wallet disconnect button in the Extension popup — this clears your wallet address from memory
2. **Clear Cached Data:** Close and reopen your browser — all cached data is cleared automatically
3. **Uninstall Extension:** Go to `chrome://extensions/`, click "Remove" — all Extension data is permanently deleted

**Important Notes:**

- Blockchain transaction data cannot be deleted (it's permanent by design)
- We do NOT retain any personally identifiable information after you uninstall

---

## 6. Your Rights and Choices

### 6.1 User Rights

**Right to Access:**

- You can view all token data the Extension displays
- You can view your transaction history on any Solana blockchain explorer using your wallet address

**Right to Disconnect:**

- You can disconnect your wallet at any time
- You can uninstall the Extension at any time
- No data persists after uninstallation (except blockchain transactions, which are permanent by design)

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

The Extension respects Do Not Track (DNT) signals by default, as we do not track users.

---

## 7. Third-Party Services

### 7.1 Phantom Wallet

**Service:** Solana wallet provider (third-party browser extension)

**What They Handle:**

- Your wallet private keys (managed by Phantom, not by our Extension)
- Transaction signing approval (you approve in Phantom's interface)
- Wallet connection status

**Our Relationship:**

- We integrate with Phantom's public browser wallet API
- We NEVER access Phantom's internal data
- All wallet operations require your explicit approval in Phantom
- Phantom has its own privacy policy: [Phantom Privacy Policy](https://phantom.app/privacy)

### 7.2 Solana Blockchain Network

**Service:** Public blockchain network

**What It Contains:**

- All transactions you execute (public and permanent)
- Wallet addresses (pseudonymous identifiers)

**Privacy Considerations:**

- Blockchain data is public by design
- Wallet addresses are pseudonymous (not directly linked to your identity)
- Anyone can view transactions via blockchain explorers
- This is standard for all blockchain applications

### 7.3 Meteora Dynamic Bonding Curve Protocol

**Service:** Audited, third-party on-chain token launchpad protocol

**What It Does:**

- Receives on-chain transaction data to create a new liquidity pool for your token
- All interaction is on-chain via the Solana RPC — no separate server communication

**Our Relationship:**

- We use the Meteora DBC SDK to construct token launch transactions
- We do not control Meteora's on-chain contracts
- Meteora's smart contracts are audited and publicly verifiable on-chain

### 7.4 Twitter/X

**Service:** Social media platform

**What We Access:**

- Publicly visible profile pages (usernames, user IDs, publicly embedded structured data)
- URLs of pages you visit on Twitter/X (to detect profile navigation)

**What We DO NOT Access:**

- Private or protected tweets
- Direct messages
- Account credentials
- Private account information
- Follower/following lists

**Our Relationship:**

- We read public data from Twitter/X pages via DOM extraction
- We do NOT use Twitter's API
- We do NOT authenticate with Twitter
- We do NOT post or interact on your behalf

---

## 8. Children's Privacy

The MEMER Creator Token Extension is **not intended for use by individuals under 18 years of age**.

Cryptocurrency activities involve financial risk unsuitable for minors. If we learn we have collected data from a child under 18, we will delete such information promptly. Please contact us at support@everythingisameme.app if you believe a child has used the Extension.

---

## 9. International Users and Data Transfers

### 9.1 Data Processing Locations

- **Browser:** Locally on your device (primary processing location)
- **Solana Blockchain:** Distributed globally across Solana validator nodes
- **Our API Servers:** May be located in various jurisdictions

### 9.2 Cross-Border Data Transfers

- Solana blockchain is a global, distributed network; transaction data is replicated across validators worldwide
- API communications may cross international borders depending on your location; all communications are encrypted via HTTPS

### 9.3 Compliance

We comply with applicable data protection laws, including:

- General Data Protection Regulation (GDPR) for EU users
- California Consumer Privacy Act (CCPA) for California users
- Other applicable regional privacy regulations

---

## 10. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Updates will be posted to this page with a new "Last Updated" date. Material changes include: changes to what data we collect, how we use or share it, or reductions in user rights.

Continued use of the Extension after changes constitutes acceptance. If you do not agree to changes, please uninstall the Extension.

This policy is hosted at: https://0xdrifted.github.io/memer/privacy

---

## 11. Chrome Web Store Limited Use Disclosure

### 11.1 Limited Use Compliance

**Affirmative Statement:**

The use of information received from Chrome APIs will adhere to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/), including the Limited Use requirements.

**Single Purpose:**

The Extension has a single purpose: enabling Solana token launching directly from Twitter/X profile pages via the audited Meteora DBC protocol. All data collection is strictly necessary for this single purpose. We do not use collected data for any unrelated purpose.

**Permissions Justification:**

- `host_permissions` for `https://*.x.com/*` and `https://*.twitter.com/*`: Required to inject the token panel UI into Twitter/X profile pages and to read the page's structured data to identify the current profile

**No Remote Code Execution:**

The Extension does not execute remote code. All logic is bundled and shipped with the Extension package.

**Prohibited Uses:**

- We do NOT use collected data for advertising or marketing
- We do NOT sell user data to third parties
- We do NOT transfer user data for purposes unrelated to our single purpose
- We do NOT use user data to determine credit-worthiness or for lending purposes

### 11.2 Transparency Commitment

We commit to transparent data handling practices, clear disclosure of all data collection and usage, respect for user privacy and control, and adherence to all Chrome Web Store policies and guidelines.

---

## 12. Security Incident Response

In the unlikely event of a security incident:

- We will investigate promptly, assess scope and impact, take corrective action, and notify affected users as required by law

**To report a security vulnerability:** support@everythingisameme.app

Please do not publicly disclose vulnerabilities until we have addressed them.

---

## 13. Contact Information

**Email:** info@everythingisameme.app

**Support:** support@everythingisameme.app

**Response times:**
- Security issues: 24 hours
- Data deletion requests: 48 hours
- General questions: 7 business days

---

## 14. Legal Basis for Processing (GDPR)

For users in the European Economic Area (EEA), United Kingdom, or Switzerland:

**Consent (Article 6(1)(a) GDPR):** By installing and using the Extension, you consent to data processing as described. You can withdraw consent at any time by uninstalling the Extension.

**Legitimate Interests (Article 6(1)(f) GDPR):** Providing and improving Extension functionality, ensuring security and preventing fraud, system optimization.

**Contractual Necessity (Article 6(1)(b) GDPR):** Processing necessary to provide the service you requested and to execute transactions you initiate.

**Your GDPR Rights:**

- Right to Access, Rectification, Erasure, Restriction of Processing, Data Portability, Object to Processing, and Withdrawal of Consent
- To exercise these rights: support@everythingisameme.app
- You have the right to lodge a complaint with your local data protection authority

---

## 15. California Privacy Rights (CCPA)

For California residents:

**Your CCPA Rights:** Right to Know, Right to Delete, Right to Opt-Out (we do NOT sell personal information), Right to Non-Discrimination.

### 15.1 Information We Collect (CCPA Categories)

| Category | Examples | Collected? |
|---|---|---|
| Identifiers | Twitter user IDs, wallet public addresses | ✅ Yes |
| Financial Information | Token balances, transaction history | ❌ No |
| Internet Activity | Twitter/X page URLs (ephemerally, not stored) | ❌ Not stored |
| Geolocation Data | — | ❌ No |
| Biometric Information | — | ❌ No |
| Professional Information | — | ❌ No |

**To exercise your CCPA rights:** support@everythingisameme.app

---

## 16. Disclaimer and Limitation of Liability

### 16.1 Cryptocurrency Risks

Cryptocurrency activities involve substantial risk of loss and are not suitable for all users. By using this Extension:

- You acknowledge the inherent risks of on-chain token launches
- You understand that token values can be highly volatile
- You accept full responsibility for your decisions
- We do not provide financial advice or recommendations

### 16.2 Third-Party Services

We are not responsible for:

- Phantom wallet's privacy practices or security
- Solana blockchain network performance or security
- Meteora DBC protocol's on-chain behavior
- Twitter/X's privacy practices or platform changes

### 16.3 Data Security

While we implement reasonable security measures, no system is 100% secure. You are responsible for securing your Phantom wallet.

---

## 17. Entire Agreement

This Privacy Policy constitutes the entire agreement between you and MEMER Creator Token Extension regarding privacy and data handling. If any provision is found unenforceable, the remaining provisions remain in full force.

---

## 18. Acknowledgment

**By installing and using the MEMER Creator Token Extension, you acknowledge that you have read, understood, and agree to be bound by this Privacy Policy.**

If you do not agree with this policy, please do not install or use the Extension.

---

**Last Updated:** March 10, 2026

**Version:** 2.0

**Contact:** info@everythingisameme.app

---

## Appendix A: Glossary

**API:** Application Programming Interface (how software components communicate)

**Blockchain:** Distributed ledger technology (public, immutable transaction record)

**Cache:** Temporary in-memory storage for frequently accessed data

**Chrome Extension:** Software that extends Google Chrome browser functionality

**DBC (Dynamic Bonding Curve):** Meteora's audited on-chain protocol for automated token liquidity pools

**DOM:** Document Object Model (structure of web page content)

**GDPR:** General Data Protection Regulation (EU privacy law)

**HTTPS:** Hypertext Transfer Protocol Secure (encrypted web communication)

**JSON-LD:** JSON Linked Data — structured metadata embedded in web pages

**Meteora:** Third-party Solana DeFi protocol providing audited token launch infrastructure

**Mint Address:** Unique on-chain identifier for a token on the Solana blockchain

**Phantom Wallet:** Third-party Solana wallet browser extension

**Public Key:** Wallet address (publicly visible, not a secret)

**Private Key:** Secret cryptographic key for a wallet (never shared with or accessed by this Extension)

**RPC:** Remote Procedure Call (blockchain network communication protocol)

**Solana:** High-performance blockchain network

**Token:** Digital asset on a blockchain

**Transaction Signature:** Unique identifier for a finalized blockchain transaction

**Twitter/X User ID:** Numeric identifier for a Twitter/X account (distinct from username)

**Wallet:** Software for storing and managing cryptocurrency

---

_This privacy policy is designed to comply with GDPR, CCPA, and Chrome Web Store requirements. Please consult with legal counsel to ensure compliance with all applicable laws in your jurisdiction._
