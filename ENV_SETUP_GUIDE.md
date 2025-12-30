# ArthAstra Environment Variables Setup Guide

## 🔑 Required API Keys

### Google Gemini API Key (REQUIRED)

**All AI features require this key:**
- Global Chatbot
- Voice Assistant  
- Loan Recommendations
- Credit Recovery Plans
- Document Analysis
- Financial Council (Multi-agent debates)

**How to get your API key:**
1. Visit: https://aistudio.google.com/app/apikey
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the generated key

**Setup:**
1. Create a file named `.env.local` in the project root
2. Add this line:
   ```
   GOOGLE_GENERATIVE_AI_API_KEY=your_actual_api_key_here
   ```
3. Restart the dev server

### Twilio SMS (OPTIONAL)

Only needed for SMS notifications feature.

Get credentials from: https://www.twilio.com/console

Add to `.env.local`:
```
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
```

## 🚨 Current Status

**Without the API key configured, these features will NOT work:**
- ❌ AI Chatbot (bottom right floating button)
- ❌ Voice Assistant
- ❌ Loan eligibility AI analysis
- ❌ Credit recovery recommendations
- ❌ Document verification
- ❌ Multi-agent financial council

**Features that WILL work without API key:**
- ✅ UI/UX and navigation
- ✅ Onboarding forms
- ✅ Dashboard layout
- ✅ Timeline visualization
- ✅ Basic calculations (EMI, DTI)
