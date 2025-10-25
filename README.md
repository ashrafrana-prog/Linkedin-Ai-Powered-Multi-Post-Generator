 LinkedIn-AI Multi-Post Generator
An automated n8n workflow that generates AI-powered LinkedIn posts, sends them for human approval via email, and publishes approved posts automatically while tracking their status in Google Sheets.
Overview
This workflow streamlines and automate your LinkedIn content creation process by:
•	Generating multiple LinkedIn posts based on submitted topics using AI
•	Creating structured text outputs with optional images
•	Sending posts for human review and approval via email
•	Automatically posting approved content to LinkedIn
•	Tracking post status in Google Sheets
Visualization
 <img width="1361" height="574" alt="Linkedin Ai Powered Multipost Auto Generator" src="https://github.com/user-attachments/assets/870a9377-4631-4086-b221-28fe3ade7205" />

Features
•	AI-Powered Content Generation: Uses AI models to create engaging LinkedIn posts
•	Dual Post Generation: Generates two variations per topic for flexibility
•	Human-in-the-Loop Approval: Email-based approval system before publishing
•	Automated Publishing: Approved posts automatically published to LinkedIn
•	Status Tracking: Real-time status updates in Google Sheets
•	Structured Output: Organized post generation with optional image support
•	Multiple Memory Options: Simple memory and brain-based idea generation
🏗️ Workflow Architecture
Content Topic Submission
    ↓
AI Idea Generation (Brain + Simple Memory)
    ↓
LinkedIn Post Generator (with images)
    ↓
Split Posts (Post1 & Post2)
    ↓
Separate & Store in Google Sheets
    ↓
Email Approval Requests (Gmail)
    ↓
Conditional Check (If Approved)
    ↓
Edit Fields & Map Data
    ↓
LinkedIn Post Creation
    ↓
Update Google Sheets Status

🛠️ Prerequisites
Required Accounts
•	n8n (self-hosted or cloud)
•	Google Account (for Sheets and Gmail)
•	LinkedIn Account (with API access)
•	AI Model Access (for content generation)
Required n8n Nodes
•	Content Topic Submission (Webhook/Manual Trigger) 
•	AI Agent / LLM nodes
•	Google Sheets
•	Gmail
•	LinkedIn
•	If (Conditional)
•	Split Out
•	Edit Fields
•	Code/Set nodes

📦 Installation
1. Clone the Workflow
# Import the workflow JSON into your n8n instance
# File > Import from File/URL
2. Configure Credentials
Set up the following credentials in n8n:
Google Sheets API
•	Create a Google Cloud Project
•	Enable Google Sheets API
•	Create OAuth 2.0 credentials
•	Add credentials to n8n
Gmail API
•	Enable Gmail API in Google Cloud Console
•	Use same OAuth credentials as Sheets
•	Add to n8n
LinkedIn API
•	Create a LinkedIn App at LinkedIn Developers
•	Request w_member_social permission
•	Add OAuth credentials to n8n
AI Model API
•	Configure your preferred AI model (OpenAI, Anthropic, etc.)
•	Add API key to n8n
3. Google Sheet Setup
Create a Google Sheet with the following columns:
Column A	Column B	Column C	Column D
Topic Name	Post1	Status	urn

⚙️ Configuration
1. Content Topic Submission Node
•	Configure webhook URL or manual trigger
•	Set input parameters for topic submission
2. AI Generation Nodes
•	Configure AI model selection
•	Set prompts for LinkedIn post generation
•	Adjust creativity parameters
3. Google Sheets Nodes
•	Spreadsheet: Select your LinkedIn Post Generator sheet
•	Sheet Name: Sheet1
•	Append Nodes: Map columns correctly
•	Update Node: Match on "Post1" column
4. Gmail Nodes
•	To: Enter approver email addresses
•	Subject: "LinkedIn Post Approval Required"
•	Body: Include post content with approval link
•	Add approval/decline buttons or links
6. Edit Fields Node
Map the following fields:
•	approved: {{ $json.data.approved }}
•	Post1: {{ $json.data.Post1 }}
7. LinkedIn Create Post Node
•	Post As: Person
•	Person Name or ID: Your LinkedIn profile
•	Text: {{ $json.Post1 }}
•	Visibility: Public
8. Update Row in Sheet Node
•	Column to match on: Post1
•	Value to Match: {{ $('Pass only Approved Post').item.json.Post1 }}
•	Values to Update: 
o	Status: posted
o	urn: {{ $('Create a post').item.json.urn }}

🚦 Usage
Basic Workflow
1.	Submit Topic: Enter your content topic through the trigger
2.	AI Generation: System generates two post variations
3.	Review Email: Check your email for approval requests
4.	Approve/Decline: Click approval button or link in email
5.	Auto-Post: Approved posts automatically publish to LinkedIn
6.	Track Status: Check Google Sheet for "posted" status
7.	
🔧 Troubleshooting
Posts Not Publishing
•	Check LinkedIn API credentials
•	Verify w_member_social permission is granted
•	Ensure LinkedIn token hasn't expired
Email Not Sending
•	Verify Gmail API credentials
•	Check OAuth token validity
•	Confirm email addresses are correct
Google Sheets Not Updating
•	Ensure "Post1" column contains post content
•	Verify column matching is set to "Post1" (not "Status")
•	Check Google Sheets API permissions
Approval Not Working
•	Check email link/button configuration
•	Verify conditional logic in "If" node
•	Test approval response format

🎨 Customization
Modify Post Templates : Edit AI prompts in the generation nodes to match your brand voice and style.
Add More Variations : Duplicate the post generation branch to create 3+ variations per topic.
Custom Approval Workflow :Replace email approval with Slack, Discord, or other notification systems.
Scheduling : Add a Schedule Trigger to automatically generate posts at specific times.
📄 Creator Contact : imashraf787@gmail.com
📧 Support
For issues or questions:
•	Open an issue on GitHub
•	Check n8n community forums
•	Review n8n documentation
🙏 Acknowledgments
•	Built with n8n
•	Powered by AI content generation
•	Inspired by content automation needs
________________________________________
Made with ❤️ for LinkedIn content creators
Star ⭐ this repo if you find it useful!

