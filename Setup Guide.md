# 🔧 Setup Guide – LinkedIn AI Content Automation (n8n)

This guide will help you set up the LinkedIn AI Content Agent step by step.
This automation uses **n8n, Tavily, Gemini AI, and Google Sheets** to generate high-quality LinkedIn posts.

---

## 🚀 Step 1: Install n8n

You can use either:

### Option 1: Cloud (Recommended for beginners)

Create an account on the official n8n cloud platform.

### Option 2: Local Installation

#### Install Node.js (v18+ required)

Download and install Node.js from the official website.

#### Install n8n globally

Run:

```
npm install -g n8n
```

Start n8n:

```
n8n
```

Open:

```
http://localhost:5678
```

---

## 📥 Step 2: Import Workflow

1. Open n8n dashboard.
2. Click **Import Workflow**.
3. Upload the JSON file provided in this repository.
4. Save the workflow.

---

## 🔑 Step 3: Add Required API Credentials

You must configure the following services.

---

### ✅ Tavily API Setup

1. Create an account on the Tavily website.
2. Generate an API key.
3. Open the HTTP Request node in n8n.
4. Replace:

```
YOUR_API_KEY
```

with your Tavily key.

---

### ✅ Gemini AI Setup

This workflow uses AI from Google.

1. Go to Google AI Studio.
2. Generate a Gemini API key.
3. In n8n:

   * Add a Gemini credential.
   * Paste your API key.
4. Select the model (recommended: latest Gemini Flash).

---

### ✅ Google Sheets Setup

1. Create a Google Cloud project.
2. Enable Google Sheets API.
3. Create OAuth credentials.
4. Add credentials inside n8n.
5. Connect your Google account.

---

## 📊 Step 4: Prepare Google Sheet

Create a sheet with the following structure:

| Topic           | Content | Status  |
| --------------- | ------- | ------- |
| AI in marketing |         | Pending |

The workflow will:

* Read topics.
* Generate posts.
* Update content automatically.

---

## ⏱ Step 5: Schedule Automation

1. Open the Schedule Trigger node.
2. Set frequency (example: every 2 hours).
3. Activate the workflow.

---

## ✨ Step 6: Test the Automation

1. Add a topic in your Google Sheet.
2. Run the workflow manually.
3. Check if:

   * Research is generated.
   * LinkedIn post is created.
   * Sheet is updated.

---

## 🔒 Security Best Practices

✔ Never upload real API keys to GitHub.
✔ Use environment variables.
✔ Rotate keys regularly.

---

## 🧠 Customization Ideas

You can expand this system by:

* Adding LinkedIn auto-posting
* Multi-language content
* Personal branding automation
* Trend-based topic discovery
* AI comment generation
* Viral hooks optimization

---

## 🌍 Use Cases

* Personal brand growth
* Marketing agencies
* Founders and startups
* Content creators
* Freelancers

---

## 🎯 Future Enhancements

This system can be scaled into a SaaS product similar to tools like Zapier.

---

## 📩 Support

If you need help, open an issue in this repository.

---

## ⭐ Contribute

Pull requests and improvements are welcome!
