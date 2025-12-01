# n8n Workflow Automation Collection

A collection of production-ready n8n workflows demonstrating automation solutions for common business processes using AI-powered integrations.

## Overview

This repository contains four comprehensive n8n workflow templates that showcase the power of workflow automation combined with modern AI capabilities. Each workflow is designed to solve real-world business challenges and can be easily imported into your n8n instance.

## Workflows

### 1. Customer Support Automation

![Customer Support Workflow](Customer%20Support.png)

Automates customer support email handling using AI classification and intelligent response generation.

**Key Features:**
- Monitors Gmail for incoming customer support emails
- Automatically classifies emails into categories (customer support vs. other)
- Uses AI agent with knowledge base access to generate contextual responses
- Replies directly to customer emails with AI-generated responses
- Applies labels to processed emails for organization

**Technologies Used:**
- Gmail Trigger and Gmail API
- Text Classifier for email categorization
- OpenAI Chat Model for intelligent responses
- Pinecone Vector Store for knowledge base
- OpenRouter Chat Model as fallback

---

### 2. Invoice Processing Automation

![Invoice Processing Workflow](Invoice%20Processing.png)

Automatically extracts invoice information from PDF files and organizes data in Google Sheets.

**Workflow Design Process:**

![Invoice Processing Ideation](Invoice%20Processing%20Ideation.png)

*Initial workflow ideation diagram showing the planning phase - identifying input types (Word docs, PDFs, scanned documents), required data extraction fields, database structure, and automation goals before implementation.*

**Key Features:**
- Monitors Google Drive folder for new invoice PDFs
- Extracts text content from PDF files
- Uses AI to extract structured invoice data (invoice number, client details, amounts, dates)
- Stores extracted data in Google Sheets for tracking
- Sends notification emails to accounts team with invoice details

**Technologies Used:**
- Google Drive Trigger
- PDF Text Extraction
- Google Gemini Chat Model for information extraction
- Google Sheets API
- Gmail API for notifications

---

### 3. LinkedIn Content Creation Workflow

![LinkedIn Content Creation Workflow](Content%20Creation.png)

Generates LinkedIn content ideas using web research and AI-powered content creation.

**Key Features:**
- Can be triggered manually or on a schedule
- Retrieves content ideas from Google Sheets
- Performs web research using Tavily API
- Uses AI to analyze research and generate LinkedIn posts
- Updates Google Sheets with generated content

**Technologies Used:**
- Schedule Trigger for automated execution
- Google Sheets for content management
- Tavily API for web search
- OpenRouter Chat Model (Llama 3.3 70B) for content generation

---

### 4. RAG Knowledge Base Chatbot

![RAG Chatbot Workflow](RAG%20ChatBot.png)

Implements a Retrieval-Augmented Generation (RAG) chatbot with automatic knowledge base updates.

**Key Features:**
- Monitors Google Drive for new documents to add to knowledge base
- Automatically processes and embeds documents into vector store
- Provides chat interface for querying the knowledge base
- Uses RAG approach to provide accurate, context-aware responses
- Supports real-time document ingestion and chat queries

**Technologies Used:**
- Google Drive Trigger for document monitoring
- Pinecone Vector Store for document embeddings
- OpenAI Embeddings (text-embedding-ada-002)
- Recursive Character Text Splitter for document chunking
- OpenRouter Chat Model for chat responses
- Chat Trigger for user interactions

---

## Getting Started

### Prerequisites

Before importing these workflows, ensure you have:

1. An active n8n instance (cloud or self-hosted)
2. Required API credentials:
   - Google OAuth2 (for Gmail, Google Drive, Google Sheets)
   - OpenAI API key
   - OpenRouter API key
   - Pinecone API key (for vector store workflows)
   - Google Gemini API key (for invoice processing)
   - Tavily API key (for content creation)

### Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/n8n-workflows.git
   ```

2. Navigate to the workflows directory:
   ```bash
   cd n8n-workflows/workflows/Workflows\ (Github\ Version)/
   ```

3. In your n8n instance:
   - Go to Workflows
   - Click on "Import from File"
   - Select the desired workflow JSON file
   - Configure your credentials for each node

### Configuration

Each workflow requires specific credentials to be configured:

**All Workflows:**
- Replace `YOUR_CREDENTIAL_ID` placeholders with your actual credential IDs
- Replace `CREDENTIAL_ID` node IDs with unique identifiers

**Customer Support Workflow:**
- Gmail OAuth2 credentials
- OpenAI API credentials
- Pinecone API credentials
- OpenRouter API credentials

**Invoice Processing Workflow:**
- Google Drive OAuth2 credentials
- Google Sheets OAuth2 credentials
- Google Gemini API credentials
- Gmail OAuth2 credentials

**LinkedIn Content Creation Workflow:**
- Google Sheets OAuth2 credentials
- Tavily API credentials
- OpenRouter API credentials

**RAG Chatbot Workflow:**
- Google Drive OAuth2 credentials
- Pinecone API credentials
- OpenAI API credentials
- OpenRouter API credentials

## Workflow Details

### Customer Support Automation

**Workflow File:** `CustomerSuppWf_sanitized.json`

**Process Flow:**
1. Gmail Trigger monitors for new emails
2. Text Classifier categorizes the email
3. If customer support related:
   - AI Agent processes the email
   - Retrieves relevant information from Pinecone knowledge base
   - Generates appropriate response
   - Adds label to message
   - Sends reply via Gmail
4. If not support related, no operation is performed

### Invoice Processing Automation

**Workflow File:** `Invoice Processing_sanitized.json`

**Process Flow:**
1. Google Drive Trigger monitors specified folder
2. Downloads newly uploaded PDF files
3. Extracts text content from PDF
4. Information Extractor (powered by Google Gemini) extracts:
   - Invoice Number
   - Client Name
   - Client Email
   - Client Address
   - Client Phone
   - Total Amount
   - Invoice Date
   - Due Date
5. Appends extracted data to Google Sheets
6. Generates professional email notification
7. Sends email to accounts team

### LinkedIn Content Creation

**Workflow File:** `LinkedIn Creator Workflow_sanitized.json`

**Process Flow:**
1. Trigger executes (manual or scheduled)
2. Retrieves content idea from Google Sheets
3. Tavily API searches for recent articles on the topic
4. AI Agent analyzes top 3 articles
5. Generates LinkedIn post based on research
6. Updates Google Sheets with generated content

### RAG Knowledge Base Chatbot

**Workflow File:** `RAG-wf1_sanitized.json`

**Process Flow:**

**Document Ingestion Branch:**
1. Google Drive Trigger monitors FAQ folder
2. Downloads new files
3. Default Data Loader processes documents
4. Recursive Character Text Splitter chunks content
5. Embeddings OpenAI creates vector embeddings
6. Pinecone Vector Store stores embedded chunks

**Chat Interface Branch:**
1. Chat Trigger receives user messages
2. AI Agent processes queries
3. Retrieves relevant context from Pinecone knowledge base
4. OpenRouter Chat Model generates responses
5. Returns contextual answers to users

## Customization

### Modifying AI Models

Each workflow uses specific AI models that can be replaced based on your needs:

- **OpenAI GPT-4o-mini:** Used for advanced language understanding
- **OpenAI GPT-3.5-turbo:** Used for general chat applications
- **Google Gemini 2.0 Flash:** Used for information extraction
- **OpenRouter Models:** Various models available (Llama 3.3 70B, GPT-OSS-20B)

### Adjusting Triggers

**Polling Frequency:**
- Gmail and Google Drive triggers are set to poll every minute
- Can be adjusted in the trigger node parameters

**Schedule Triggers:**
- LinkedIn workflow uses schedule trigger for automation
- Modify the schedule rule to fit your content calendar

### Vector Store Configuration

**Pinecone Settings:**
- Namespace organization for different document types
- Embedding dimensions: 1536 (OpenAI ada-002)
- Customize top-k results for retrieval

## Best Practices

1. **Credential Management:**
   - Use n8n's credential system to securely store API keys
   - Never commit credentials to version control
   - Rotate API keys regularly

2. **Error Handling:**
   - Monitor workflow execution logs
   - Set up error notifications for critical workflows
   - Implement retry logic for API calls

3. **Cost Optimization:**
   - Use appropriate AI models for each task
   - Implement caching where possible
   - Monitor API usage and set limits

4. **Testing:**
   - Test workflows with sample data before production use
   - Use manual triggers during development
   - Validate extracted data accuracy

5. **Performance:**
   - Optimize polling intervals based on actual needs
   - Use webhooks instead of polling when available
   - Implement proper text chunking for large documents

## Troubleshooting

### Common Issues

**Workflow Not Triggering:**
- Verify credentials are properly configured
- Check trigger node settings
- Ensure polling intervals are appropriate

**API Rate Limits:**
- Implement exponential backoff
- Reduce polling frequency
- Consider upgrading API plans

**Vector Store Issues:**
- Verify Pinecone index exists and is accessible
- Check embedding dimensions match
- Ensure proper namespace configuration

**Email Not Sending:**
- Verify Gmail OAuth2 credentials
- Check email address formats
- Review Gmail API quotas

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for:

- Bug fixes
- New workflow examples
- Documentation improvements
- Feature enhancements

## License

This project is provided as-is for educational and commercial use. Please ensure compliance with all third-party service terms of use.

## Acknowledgments

- Built with n8n workflow automation platform
- Powered by OpenAI, Google Gemini, and other AI services
- Utilizes Pinecone for vector storage and retrieval

## Support

For questions or issues:
- Open an issue in this repository
- Refer to the n8n documentation: https://docs.n8n.io
- Join the n8n community forum

## Version History

- v1.0 - Initial release with four workflow templates
  - Customer Support Automation
  - Invoice Processing Automation
  - LinkedIn Content Creation
  - RAG Knowledge Base Chatbot
