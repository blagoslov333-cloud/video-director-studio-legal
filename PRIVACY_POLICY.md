# Privacy Policy — Video Director Studio

**Effective Date:** December 6, 2026  
**Operator:** blagoslov333-cloud ([blagoslov333@gmail.com](mailto:blagoslov333@gmail.com))

## 1. Local-First Data Architecture
Video Director Studio operates locally on your personal computer. We do not operate a central cloud database, we do not collect or sell your personal data, and we do not share your TikTok data with third-party data brokers or advertisers.

## 2. Information Accessed via TikTok APIs
When you explicitly authorize your TikTok account through TikTok OAuth2 (Login Kit), Video Director Studio requests only the permissions you approve (`user.info.basic`, `user.info.stats`, `video.list`, `video.upload`, and optional `video.manage`):
- **Profile & Video Statistics:** Used solely to display analytics, follower trends, and retention diagnostics inside your local workspace.
- **Video Draft Uploads:** Used solely to transfer videos you explicitly approve to your TikTok Inbox Drafts or profile.
- **OAuth Tokens:** Stored strictly on your own local machine outside source control (`~/.video-director-studio/tiktok/secrets.json`).

## 3. Data Retention & Deletion
All analytics snapshots, drafts, and OAuth tokens reside exclusively on your local storage. You can delete all stored data and revoke access at any time by deleting `~/.video-director-studio/tiktok/` and revoking app permissions inside TikTok's Settings -> Security -> Manage app permissions.

## 4. Third-Party Services
Video Director Studio interacts directly with official TikTok API endpoints (`open.tiktokapis.com` and `www.tiktok.com`) only when triggered by you. Your use of TikTok remains governed by TikTok's Privacy Policy.

## 5. Contact
For privacy questions or deletion requests, contact [blagoslov333@gmail.com](mailto:blagoslov333@gmail.com).
