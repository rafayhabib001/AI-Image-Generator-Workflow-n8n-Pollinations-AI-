# AI-Image-Generator-Workflow-n8n-Pollinations-AI-
AI Image Generator Workflow (n8n + Pollinations AI)
A fully automated, zero-cost image generation workflow built with n8n and Pollinations AI.
How It Works
Step	Node	Description
1	Chat Trigger	Receives the text prompt from user
2	Set Node	Dynamically builds the Pollinations AI URL with URL-encoded prompt
3	HTTP Request	Calls Pollinations AI API and fetches image as binary response
4	Respond to Webhook	Returns the generated image directly in chat
Workflow Diagram
Chat Trigger --> Build Image URL --> Fetch Image --> Return Image
Features
•	Zero Cost: No API keys or subscriptions required
•	No File Write: Image returned directly, no disk permissions needed
•	Fully Automated: From prompt to image in one click
•	Customizable: Adjust width, height, seed, and other parameters
Requirements
•	n8n instance (self-hosted or cloud)
•	No additional credentials or API keys
Setup
1.	Download workflow.json from this repository
2.	Import the JSON into your n8n instance
3.	Open the Chat Trigger and test with a prompt (e.g., cat in water)
4.	Image generates and displays instantly
Parameters
Parameter	Default	Description
width	1024	Image width in pixels
height	1024	Image height in pixels
seed	42	Random seed for reproducibility
nologo	true	Removes watermark
License
MIT
