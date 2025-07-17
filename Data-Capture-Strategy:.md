
1. Domain Check Only (domain_check_only)
When: User checks domain DNS records but doesn't provide email
Data Captured:

Domain name
DNS check results (SPF, DKIM, DMARC, MX status)
Number of issues found
Timestamp
Source: "Email Delivery Checker - Domain Check"

2. Calculator Usage Only (calculator_only)
When: User fills out calculator but doesn't provide email
Data Captured:

Domain name (if they checked it)
All calculator inputs (list size, AOV, rates, etc.)
Calculated revenue impact
DNS results (if available)
Timestamp
Source: "Email Delivery Checker - Calculator Usage"

3. Email Provided (calculator or guide)
When: User provides email for results or guide
Data Captured:

Everything from above PLUS
Email address and company name
Added to Klaviyo lists
Source: "Email Delivery Checker - Calculator" or "Guide Request"

🎯 Retargeting Opportunities:
High-Value Anonymous Users:

Domain + Calculator: Domain with revenue impact calculated
High Revenue Loss: Monthly loss > $5,000 but no email
Multiple Issues: Domains with 2+ DNS problems

Retargeting Methods:

Domain-based retargeting (using domain as identifier)
IP-based retargeting (browser fingerprinting)
Pixel retargeting (if you add tracking pixels)

📈 Google Sheets Tracking:
List Types Now Tracked:

domain_check_only - Just checked DNS
calculator_only - Used calculator without email
calculator - Provided email for results
guide - Requested fix-it guide

Analytics Possible:

Conversion funnel: Domain check → Calculator → Email
Drop-off points: Where users abandon
High-value prospects: Big revenue impact, no email
Retargeting lists: Domains to follow up on

🔍 Example Retargeting Scenarios:
Scenario 1: Domain check shows 3 issues, no email

Action: LinkedIn/Facebook ads targeting that company
Message: "We noticed email deliverability issues at [domain]"

Scenario 2: Calculator shows $10K/month loss, no email

Action: Direct outreach to domain contacts
Message: "You're losing $10K/month in email revenue"

Scenario 3: Domain + Calculator completed, no email

Action: Retargeting ads with specific revenue impact
Message: "Still losing $X/month? Get your fix-it guide"

Now you can identify and retarget high-value prospects even if they don't provide their email initially!