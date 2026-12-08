
# AI-Powered Client Enquiry Automation – YUGA

An AI-powered customer enquiry automation system built using n8n, Groq Cloud (GPT-OSS-20B), Google Forms, Google Sheets, Gmail, and JavaScript.

The system automatically processes customer enquiries, generates personalised email replies, classifies leads, and records enquiry information with email delivery status.

## 1. Project Overview

This project automates the customer enquiry handling process for YUGA. It collects customer information through Google Forms, processes enquiries using an n8n workflow, generates personalised AI email responses, and classifies leads based on their requirements.

The workflow also maintains enquiry records and tracks successful and failed email attempts in Google Sheets.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Google Forms | Collects customer information and requirements |
| Google Sheets | Stores customer enquiries and automation logs |
| n8n | Connects and automates workflow steps |
| Groq Cloud (GPT-OSS-20B) | Generates personalised AI email replies |
| Gmail | Sends automated email responses |
| JavaScript | Processes customer information and classifies leads |

## 3. How It Works

1. Customer submits an enquiry through Google Forms.
2. Google Sheets stores the submitted information.
3. n8n detects a new response.
4. Groq AI generates a personalised email reply under 80 words.
5. JavaScript classifies the enquiry into one of three categories:
   - **Hot Lead:** High-intent or urgent enquiry.
   - **Warm Lead:** Enquiry showing potential interest.
   - **Cold Lead:** Enquiry with missing or insufficient requirements.
6. Gmail sends the AI-generated email to the customer.
7. Google Sheets records customer details, AI reply, lead category, and email status.
8. Failed email attempts are also recorded with a `Failed` status.

## 4. Key Features

- Automated customer enquiry processing.
- AI-generated personalised email responses.
- Automatic Hot, Warm, and Cold lead classification.
- Gmail integration for email delivery.
- Google Sheets integration for enquiry tracking.
- Success and failure status logging.
- Automated workflow orchestration using n8n.

## 5. Testing Results

The following test scenarios were performed:

| Test Case | Result |
|---|---|
| Warm lead classification | Passed |
| Hot lead classification | Passed |
| Cold lead classification | Passed |
| Failed email logging | Passed |
| Groq AI reply generation | Passed |
| Gmail test | Passed |

**Live workflow activation:** Pending final verification.

## 6. Monthly Cost

The estimated cost depends on enquiry volume, API usage, and the selected service plans.

| Service | Cost Consideration |
|---|---|
| Google Forms | No additional charge within available account limits |
| Google Sheets | No additional charge within available account limits |
| Gmail | No additional charge within applicable account limits |
| Groq Cloud | Depends on model usage and applicable API pricing |
| n8n Cloud | Depends on the selected subscription plan |

Actual monthly costs may vary depending on usage and subscription choices.

## 7. Switching from Groq to Claude

The current system uses Groq's OpenAI-compatible Chat Completions API.

To integrate Claude, the following changes would be required:

1. Replace the Groq API endpoint with Anthropic's Messages API endpoint.
2. Update authentication headers and request body format.
3. Configure Claude API credentials.
4. Test generated email responses and verify output quality.

The existing Google Forms, Google Sheets, and Gmail workflow can remain unchanged.

**Note:** Claude integration is a planned improvement, not part of the current implementation.

## 8. Future Improvements

- WhatsApp Cloud API integration.
- Improved lead scoring based on customer intent and urgency.
- Automatic customer follow-up reminders.
- Management dashboard and enquiry analytics.
- Human review for important or uncertain enquiries.
- Improved workflow monitoring and error notifications.

## 9. Project Status

**Current Status:** Core automation and test scenarios working.

- [x] Enquiry processing workflow
- [x] AI-generated email replies
- [x] Hot, Warm, and Cold lead classification
- [x] Gmail test
- [x] Success and failure logging tests
- [ ] Live workflow activation
- [ ] Final end-to-end verification

## 10. Author

**Rahil Mirchiwala**

AI/ML Intern | Python Developer | Generative AI
---

*This project was developed to automate customer enquiry handling using AI and workflow automation.*
