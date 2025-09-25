# 🚀 n8n Cloud Trial - Simplified Setup

## ✅ **For n8n Cloud Trial Users:**

Since environment variables aren't available on trial, here's how to set up your workflow:

### **Step 1: Edit the Enterprise Configuration Node**

1. **Open your workflow in n8n**
2. **Click on "Enterprise Configuration" node**
3. **Click "Edit" and add these values:**

```json
{
  "values": {
    "string": [
      {
        "name": "github_username",
        "value": "YOUR_GITHUB_USERNAME"
      },
      {
        "name": "github_token",
        "value": "YOUR_GITHUB_TOKEN"
      },
      {
        "name": "linkedin_access_token", 
        "value": "YOUR_LINKEDIN_TOKEN"
      },
      {
        "name": "gemini_api_key",
        "value": "YOUR_GEMINI_API_KEY"
      },
      {
        "name": "notification_email",
        "value": "YOUR_EMAIL@gmail.com"
      },
      {
        "name": "organization_id",
        "value": "YOUR_GITHUB_USERNAME"
      }
    ]
  }
}
```

### **Step 2: Edit Individual Nodes**

**GitHub Activity Fetcher:**
- Replace `{{ $env.GITHUB_REPO_NAME }}` with your repository name
- Example: `https://api.github.com/repos/yourusername/your-repo/commits`

**LinkedIn Publisher:**
- Replace `{{ $env.LINKEDIN_PERSON_URN }}` with your LinkedIn URN
- Example: `urn:li:person:1234567890`

**Email Nodes:**
- Replace `{{ $env.COMPANY_DOMAIN }}` with `gmail.com`
- Example: `noreply@gmail.com`

### **Step 3: Set Up Credentials**

1. **Go to Credentials → Add Credential**
2. **Add these credentials:**

**GitHub Header Auth:**
- Name: `GitHub Header Auth`
- Header Name: `Authorization`
- Header Value: `Bearer YOUR_GITHUB_TOKEN`

**LinkedIn Header Auth:**
- Name: `LinkedIn Header Auth`  
- Header Name: `Authorization`
- Header Value: `Bearer YOUR_LINKEDIN_TOKEN`

**SMTP:**
- Name: `SMTP account`
- Host: `smtp.gmail.com`
- Port: `587`
- Username: `your_email@gmail.com`
- Password: `your_gmail_app_password`

## ✅ **Ready to Test!**

After making these changes:
1. **Save your workflow**
2. **Click "Execute Workflow"** to test
3. **Check the execution log** for any errors

## 🎯 **Pro Tip:**

If you upgrade to a paid n8n plan, you can use environment variables for better security!
