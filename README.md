# Want to know more about an investment instrument of your interest?
Then you can use this tool.

## Fibras Newsletter
This is an utomation to built a bilingual financial automation that rotates through the Mexican FIBRA market and delivers a professional brief every day.

### Architecture
The workflow uses a parallel branch structure to maximize focus and speed:

Schedule Trigger: Runs every morning at 8:00 AM.
Rotation Logic: Uses n8n staticData to remember which of the 15 Fibras to feature next.\
Path A (Spotlight): Tavily searches specifically for the "Fibra del Día" → Gemini 2.5 Flash summarizes it.\
Path B (Market): Tavily searches for general market news → Gemini 2.5 Flash summarizes the top 5 events.\
**Note:** You can change the LLM model/provider in the nodes 4.5 and 6.5.\
Merge Node: Synchronizes both paths, waiting for both LLM responses to be ready.\
HTML Formatter: A specialty Code node that crafts the final professional email layout.\
Gmail Delivery: Sends the final result to multiple recipients via OAuth2.

Moving to Production
To put this live, follow these final "Production" steps:

Activate: Click the "Publish" button in the top-right corner of your n8n workflow. This is what enables the daily schedule.
Verify Static Data: Once activated, n8n will start saving the fibra_index. After the first real run tomorrow, you can check that it advanced to index 1.
Check Recipient Emails: Ensure Node 9 (Gmail) has all the correct email addresses in the "To" field, separated by commas.
Google Cloud Console: Ensure your OAuth App is "Published" in the Google Cloud Console (under "OAuth Consent Screen") so your connection doesn't expire every 7 days.

Maintenance & Future Work.
- Adding/deleting fibras: Simply add or delete a ticker to the array in Node 2 (Set Variables). The rotation logic will automatically adjust to the new length.
- Changing the Prompt: If you want the summaries to be more technical or shorter, edit the fullPrompt template in the Build Prompt code nodes (4.5 and 6.5).
- Email Styling: You can change the colors (like the header background #1a1a2e) directly in the HTML string inside Node 8.
