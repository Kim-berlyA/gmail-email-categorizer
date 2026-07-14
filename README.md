# AI-Powered Gmail Email Classifier with n8n

Automatically organize your Gmail inbox using AI.

This n8n workflow retrieves emails from Gmail, uses an OpenAI-powered AI Agent to determine the most appropriate category for each email and applies the corresponding Gmail label automatically.

## Features

- Fetches emails directly from Gmail
- Uses an AI Agent to understand email content
- Automatically categorizes emails
- Applies Gmail labels based on the AI's classification
- Uses Structured Output Parser for reliable AI responses
- Easily extendable with additional categories or actions

## Workflow Overview

```
Gmail Trigger
      │
      ▼
Get Gmail Messages
 at the 14th hour
  every Monday
      │
      ▼
AI Agent (OpenAI)
      │
      ▼
Structured Output Parser
      │
      ▼
Code In JavaScript
      │
      ▼
Add Gmail Label
```

## How It Works

1. The workflow retrieves one or more emails from Gmail.
2. The AI Agent analyzes the sender, subject and email body.
3. The AI returns a structured response containing a single category.
4. The code in JavaScript returns the label id of the category returned by AI. 
5. The workflow uses that category to determine the correct Gmail label.
6. The label is automatically added to the email.

## AI Prompt

The AI is instructed to return **only one category** from the predefined list.

Example output:

```json

[
  {
    "output": 
     {
      "category": "Professional & Social",
     }
  }
]
```

## Technologies Used

- n8n
- OpenAI
- Structured Output Parser

## Requirements

Before importing this workflow, you'll need:
- An n8n instance (Cloud or Self-hosted)
- Gmail OAuth2 credentials
- OpenAI API credentials
- Existing Gmail labels matching your categories

## Gmail Labels

- Create the Gmail labels you would like to categorize your emails into
- After connecting your Gmail credentials, run the "Get many labels" node
- Edit the json in the "Code in JavaScript" node with the **exact** label names and their ids (you can use an AI tool to create the json but ensure you review it)

## Importing the Workflow

1. Download the workflow JSON.
2. Open your n8n instance.
3. Click **Import Workflow**.
4. Select the JSON file.
5. Configure your Gmail and OpenAI credentials.
6. Execute the workflow.

## Future Improvements

- Automatically create missing Gmail labels
- Notifications for important emails

## Example Use Cases

- Organize a cluttered inbox
- Separate newsletters from important emails
- Keep development platform notifications together
- Categorize onboarding emails
- Organize security alerts
- Improve inbox productivity

Feel free to make edits to the imported worflow as you would like.

## Author

**Kimberly Ajiboye**

I'm documenting my journey building automations

If you found this project useful, consider giving it a ⭐.
