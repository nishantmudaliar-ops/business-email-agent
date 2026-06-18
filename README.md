# 🤖 Business Email Agent

An AI-powered email analysis and categorization system for business operations. This application automatically analyzes customer emails, summarizes key points, categorizes them, and suggests next steps.

## ✨ Features

- **AI-Powered Email Analysis**: Uses OpenAI's GPT-4 to understand and analyze emails
- **Automatic Categorization**: Categorizes emails into 15+ categories:
  - Complaint / Urgent Complaint
  - Generic Inquiry
  - Information Required
  - Acknowledgement
  - Feedback & Reviews
  - Follow-up
  - Inquiry
  - Proposal
  - Technical Issue
  - Payment Related
  - Sales Opportunity
  - Support Request
  - Newsletter
  - Promotional

- **Smart Summarization**: Generates 3 concise bullet points per email
- **Emoji Indicators**: Visual category indicators with relevant emojis
- **Sentiment Analysis**: Determines if the email is positive, neutral, or negative
- **Priority Classification**: Assigns priority levels (low, medium, high, urgent)
- **Entity Extraction**: Identifies customer name, company, and product/service mentioned
- **Next Steps Recommendation**: Provides actionable recommendations for handling each email
- **Email History**: Tracks and displays analysis history
- **Export Functionality**: Export analysis results as JSON

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- OpenAI API Key ([Get one here](https://platform.openai.com/api-keys))

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/nishantmudaliar-ops/business-email-agent.git
   cd business-email-agent
   ```

2. **Install all dependencies**
   ```bash
   npm run install-all
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```

4. **Edit `.env` file with your OpenAI API key**
   ```
   OPENAI_API_KEY=your_actual_api_key_here
   OPENAI_MODEL=gpt-4-turbo-preview
   PORT=5000
   FRONTEND_URL=http://localhost:3000
   ```

### Running the Application

#### Development Mode (with hot reload)
```bash
npm run dev
```
- Backend runs on `http://localhost:5000`
- Frontend runs on `http://localhost:3000`

#### Production Mode
```bash
npm run build
npm start
```

## 📖 Usage

1. **Open the application** in your browser (http://localhost:3000)
2. **Paste an email** in the textarea:
   - Include the subject line for better context
   - The email should contain standard email content
3. **Click "🚀 Analyze Email"** button
4. **View the analysis** results:
   - Category with emoji
   - 3-point summary
   - Priority and sentiment
   - Customer details
   - Recommended next steps
5. **Copy or Export** the analysis for use in your system

### Sample Email
Click "📝 Load Sample Email" to see an example analysis with a pre-filled complaint email.

## 🏗️ Architecture

### Frontend
- **React 18** - UI library
- **Axios** - HTTP client
- **CSS3** - Styling with modern gradients and animations

### Backend
- **Express.js** - Web framework
- **OpenAI API** - AI analysis engine
- **Node.js** - Runtime environment

### API Endpoints

#### Analyze Email
```
POST /api/analyze-email
Content-Type: application/json

{
  "emailContent": "Subject: ...\n\nEmail body..."
}

Response:
{
  "success": true,
  "analysis": {
    "summary": ["point1", "point2", "point3"],
    "category": "complaint",
    "emoji": "😞",
    "sentiment": "negative",
    "priority": "high",
    "entities": {
      "customerName": "John Smith",
      "company": "Acme Corp",
      "product": "Premium Software Suite"
    },
    "nextSteps": "Contact customer immediately...",
    "aiTokens": 150
  }
}
```

#### Get Email History
```
GET /api/email-history

Response:
{
  "success": true,
  "history": [
    {
      "id": "1234567890",
      "timestamp": "2024-01-15T10:30:00Z",
      "emailContent": "...",
      "analysis": { ... }
    }
  ]
}
```

## 📊 Email Categories

| Category | Emoji | Priority | Action |
|----------|-------|----------|--------|
| Urgent Complaint | 🚨 | URGENT | Escalate immediately |
| Complaint | 😞 | HIGH | Contact customer ASAP |
| Technical Issue | 🔧 | HIGH | Assign to tech team |
| Payment | 💰 | MEDIUM | Process payment |
| Sales | 🛍️ | MEDIUM | Add to pipeline |
| Inquiry | 🤔 | MEDIUM | Research & respond |
| Proposal | 💼 | MEDIUM | Schedule meeting |
| Support | 🆘 | MEDIUM | Create ticket |
| Feedback | 💬 | LOW | Share with team |
| Follow-up | 🔄 | MEDIUM | Check status |
| Acknowledgement | ✅ | LOW | Send confirmation |
| Information Required | ❓ | MEDIUM | Gather info |
| Generic | 📧 | LOW | File for reference |
| Newsletter | 📰 | LOW | Archive |
| Promotional | 📢 | LOW | Review offer |

## 🔑 Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| OPENAI_API_KEY | ✅ | - | Your OpenAI API key |
| OPENAI_MODEL | ❌ | gpt-4-turbo-preview | Model to use for analysis |
| PORT | ❌ | 5000 | Server port |
| NODE_ENV | ❌ | development | Environment mode |
| FRONTEND_URL | ❌ | http://localhost:3000 | Frontend URL for CORS |
| MONGODB_URI | ��� | - | MongoDB connection (optional for persistence) |

## 📦 Project Structure

```
business-email-agent/
├── client/                      # React frontend
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── EmailAnalyzer.js
│   │   │   ├── AnalysisResult.js
│   │   │   └── EmailHistory.js
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
├── server/                      # Express backend
│   ├── controllers/
│   │   └── emailController.js
│   ├── services/
│   │   └── emailService.js
│   ├── routes/
│   │   └── emailRoutes.js
│   └── index.js
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## 🎨 UI Features

- **Modern Gradient Design**: Purple gradient theme with smooth animations
- **Responsive Layout**: Mobile-friendly interface
- **Real-time Analysis**: Shows loading state during processing
- **Visual Indicators**: Emojis and color-coded badges for quick scanning
- **History Management**: Track and review previous analyses
- **Export Options**: Copy to clipboard or download as JSON

## ⚡ Performance

- Fast email analysis (typically 2-5 seconds)
- Efficient token usage optimization
- In-memory history storage (last 50 emails)
- Optional MongoDB integration for persistence

## 🔒 Security Considerations

- Keep OpenAI API key secure (never commit .env file)
- Use environment variables for all sensitive data
- Consider adding authentication for production
- Implement rate limiting for production deployments
- Add email data encryption for sensitive information

## 🚀 Deployment

### Deploy to Heroku
1. Create Heroku account
2. Install Heroku CLI
3. Run:
   ```bash
   heroku create your-app-name
   heroku config:set OPENAI_API_KEY=your_key
   git push heroku main
   ```

### Deploy to Vercel (Frontend) + Railway (Backend)
- Follow their respective deployment guides

## 📝 Future Enhancements

- [ ] Database persistence with MongoDB
- [ ] User authentication and multi-user support
- [ ] Email attachment analysis
- [ ] Batch email processing
- [ ] Custom category creation
- [ ] Integration with email providers (Gmail, Outlook)
- [ ] Slack/Teams bot integration
- [ ] Analytics dashboard
- [ ] Custom AI model training
- [ ] Multi-language support

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

## 💬 Support

For issues, questions, or suggestions, please open an issue on GitHub.

## 👨‍💼 Author

Created by [nishantmudaliar-ops](https://github.com/nishantmudaliar-ops)

---

**Made with ❤️ for better email management**
