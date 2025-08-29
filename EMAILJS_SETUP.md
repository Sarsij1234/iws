# EmailJS Setup Instructions for Indus Web Solutions

## Setup Steps:

1. **Create EmailJS Account:**
   - Go to https://www.emailjs.com/
   - Sign up with your email
   - Verify your account

2. **Create Email Service:**
   - Go to Email Services tab
   - Click "Add New Service"
   - Choose your email provider (Gmail recommended)
   - Connect your Gmail account: dwivedi@induswebsolutions.in
   - Note down the SERVICE ID

3. **Create Email Template:**
   - Go to Email Templates tab
   - Click "Create New Template"
   - Use this template:

```
Subject: New Contact Form Submission - Indus Web Solutions

From: {{from_name}} ({{from_email}})
Organization: {{organization}}
Project Type: {{project_type}}

Message:
{{message}}

---
This email was sent from the Indus Web Solutions contact form.
```

   - Note down the TEMPLATE ID

4. **Get Public Key:**
   - Go to Integration tab
   - Copy your Public Key

5. **Update the JavaScript:**
   - Replace `YOUR_PUBLIC_KEY` with your public key
   - Replace `YOUR_SERVICE_ID` with your service ID  
   - Replace `YOUR_TEMPLATE_ID` with your template ID

## Current Email Configuration:
- **To Email**: dwivedi@induswebsolutions.in
- **From**: Contact form submissions
- **Features**: 
  - Form validation
  - Loading states
  - Success/error notifications
  - All form fields included in email

## Form Fields Sent:
- Name (First + Last)
- Email address
- Organization
- Project type
- Message details

The contact form will now send real emails to the company email address!