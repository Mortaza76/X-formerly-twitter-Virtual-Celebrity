<img width="1440" height="900" alt="Screenshot 2025-10-01 at 5 06 28 PM" src="https://github.com/user-attachments/assets/54e72794-c644-47a7-a3a8-0551f5ffbf61" />
<img width="1440" height="900" alt="Screenshot 2025-10-01 at 5 06 43 PM" src="https://github.com/user-attachments/assets/85d4a549-3e03-4a53-baa4-ee2aae84f203" />
<img width="1440" height="900" alt="Screenshot 2025-10-01 at 5 06 58 PM" src="https://github.com/user-attachments/assets/7feb10c6-e3a8-4852-a640-789c0ba9a39d" />
<img width="1440" height="900" alt="Screenshot 2025-10-01 at 5 07 12 PM" src="https://github.com/user-attachments/assets/aa180633-ed05-4672-a590-1c87a0f28dc2" />
<img width="1440" height="900" alt="Screenshot 2025-10-01 at 5 07 15 PM" src="https://github.com/user-attachments/assets/0d73cffa-65cb-4828-b6cb-ff6d86b9e180" />
<img width="1440" height="900" alt="Screenshot 2025-10-01 at 5 07 23 PM" src="https://github.com/user-attachments/assets/c5a461f4-ef73-4261-a046-bfd4e700e6f0" />
<img width="1440" height="900" alt="Screenshot 2025-10-01 at 5 07 35 PM" src="https://github.com/user-attachments/assets/6a80759a-cb4a-44b0-84bf-384077b0a84e" />
<img width="1440" height="900" alt="Screenshot 2025-10-01 at 5 07 45 PM" src="https://github.com/user-attachments/assets/7a92bab0-f77e-4667-88c4-a1608b803e57" />
<img width="1440" height="900" alt="Screenshot 2025-10-01 at 5 08 24 PM" src="https://github.com/user-attachments/assets/1fcf7f3f-9a47-481f-8188-ee54610141c3" />

⚽ n8n Football Analysis Twitter Automation

This project is an n8n workflow that automates the generation and posting of tweets for a football analysis brand.
It leverages AI-powered content creation, custom niche/style/inspiration configuration, and flexible posting schedules to create a professional pundit-like presence on Twitter (X).


🚀 Features
	•	AI-Powered Tweet Generation
Uses a connected LLM (Google Gemini via LangChain agent) to generate professional, analytical tweets about football tactics, players, and matches.
	•	Custom Profile Configuration
Define your niche, style, and inspiration sources in one place. This ensures all tweets remain consistent with your brand identity.
	•	Tweet Validation
Automatically checks tweet length (≤ 280 characters). If invalid, it can be regenerated before posting.
	•	Scheduled Posting
Posts tweets every 6 hours, randomizing the exact minute to mimic human-like behavior.
	•	On-Demand Posting
Option to manually trigger the workflow to generate and post a tweet instantly.
	•	Memory Buffer
Keeps conversational context using LangChain’s memory buffer, improving tweet consistency and variety.


🛠 Workflow Overview

The workflow consists of the following key nodes:
	1.	Schedule Posting (6 hours) – Triggers automatic posting every 6 hours with randomized minutes.
	2.	Manual Trigger – Allows manual tweet generation for on-demand posting.
	3.	Configure Influencer Profile – Sets your football analysis niche, writing style, and inspiration.
	4.	AI Agent (LangChain + Google Gemini) – Generates tweets based on your profile.
	5.	Verify Tweet Constraints – Ensures tweets meet Twitter’s 280-character limit.
	6.	Post Tweet (Twitter API) – Publishes the generated tweet to your connected Twitter (X) account.

Additional sticky notes are included in the workflow to guide usage and configuration.


📂 Project Structure
	•	My workflow-2.json → Exported n8n workflow containing all nodes, logic, and configuration.
	•	README.md → Documentation (this file).

⚙️ Setup Instructions
	1.	Install n8n
	•	Install n8n locally, via Docker, or deploy on cloud.
	2.	Import the Workflow
	•	Open n8n → Workflows → Import from File → select My workflow-2.json.
	3.	Configure Credentials
	•	Twitter API
	•	Requires Twitter (X) Basic API plan ($100/month) or higher to enable posting.
	•	Create a Twitter developer app → enable Read & Write permissions → generate OAuth2 keys.
	•	Add credentials in n8n under Twitter OAuth2 API.
	•	Google Gemini API
	•	Sign up for Google AI Studio → generate API key.
	•	Add to n8n credentials as Google PaLM/Gemini API account.
	4.	Customize Your Profile
	•	Edit the Set Node (“Configure your influencer profile”) to update your:
	•	Niche (e.g., Football Analysis & Insight).
	•	Style (e.g., analytical, professional, pundit-style).
	•	Inspiration (managers, analysts, data sources).
	5.	Activate the Workflow
	•	Switch the workflow toggle to Active.
	•	Tweets will now post automatically every 6 hours, or manually when triggered.

📊 Example Workflow Flow

Schedule Trigger / Manual Trigger
        ↓
Configure Profile (Set Node)
        ↓
AI Agent (Google Gemini)
        ↓
Verify Tweet Constraints
        ↓
Post Tweet to X



🔮 Future Improvements
	•	Thread Generation – Expand to multi-tweet threads for deeper analysis.
	•	Engagement Tracking – Pull engagement metrics (likes, retweets, replies) back into n8n for performance evaluation.
	•	Multi-Platform Posting – Extend to LinkedIn, Mastodon, or Instagram.
	•	Data-Driven Insights – Integrate Opta/StatsBomb APIs for live match data to fuel AI tweet generation.


⚠️ Limitations
	•	Free Twitter API tier cannot post tweets — requires Basic or higher.
	•	AI-generated tweets should be reviewed periodically to ensure accuracy and brand consistency.
	•	Headless browser automation (Puppeteer/Playwright) could bypass API restrictions but comes with risks (TOS violations, account suspension).

📌 License

This project is for educational and personal brand development purposes.
Use responsibly, and ensure compliance with Twitter (X) API policies.
