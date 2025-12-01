# Quick Setup Guide

This guide will help you get started with these n8n workflows quickly.

## Step 1: Prerequisites

Ensure you have the following accounts and API keys ready:

### Required Services
- n8n instance (cloud.n8n.io or self-hosted)
- Gmail account with OAuth2 enabled
- Google Drive account
- Google Sheets access
- OpenAI API account
- Pinecone account (for vector storage)
- OpenRouter account (optional, for alternative AI models)
- Google Gemini API access (for invoice processing)
- Tavily API account (for content creation)

## Step 2: Setting Up Credentials in n8n

1. Open your n8n instance
2. Go to Settings > Credentials
3. Add the following credentials:

### Gmail OAuth2
- Click "Add Credential"
- Select "Gmail OAuth2 API"
- Follow the OAuth flow to authenticate

### Google Drive OAuth2
- Click "Add Credential"
- Select "Google Drive OAuth2 API"
- Authenticate with your Google account

### Google Sheets OAuth2
- Click "Add Credential"
- Select "Google Sheets OAuth2 API"
- Authenticate with your Google account

### OpenAI API
- Click "Add Credential"
- Select "OpenAI API"
- Enter your API key

### Pinecone API
- Click "Add Credential"
- Select "Pinecone API"
- Enter your API key and environment

### OpenRouter API
- Click "Add Credential"
- Select "OpenRouter API"
- Enter your API key

### Google Gemini API
- Click "Add Credential"
- Select "Google PaLM API"
- Enter your API key

### Tavily API
- Click "Add Credential"
- Select "HTTP Request" or add custom credentials
- Use API key authentication

## Step 3: Import Workflows

For each workflow you want to use:

1. Navigate to Workflows in n8n
2. Click "Add Workflow" > "Import from File"
3. Select the workflow JSON file from `workflows/Workflows (Github Version)/`
4. The workflow will be imported

## Step 4: Configure Each Workflow

### Customer Support Automation

1. Update Gmail Trigger node with your email credentials
2. Configure Pinecone Vector Store with your index name and namespace
3. Set up OpenAI credentials for embeddings
4. Update the system message in AI Agent if needed
5. Test with a sample email

### Invoice Processing Automation

1. Update Google Drive Trigger with your invoice folder ID
2. Configure Google Sheets with your tracking spreadsheet ID
3. Set up Google Gemini credentials
4. Update the email recipient in "Send a message" node
5. Test with a sample invoice PDF

### LinkedIn Content Creation

1. Set up Google Sheets with your content ideas spreadsheet
2. Configure Tavily API credentials
3. Update OpenRouter credentials
4. Adjust the schedule trigger timing if using automated execution
5. Test with a sample content idea

### RAG Knowledge Base Chatbot

1. Update Google Drive Trigger with your documents folder ID
2. Configure Pinecone index name and namespace
3. Set up OpenAI embeddings credentials
4. Configure OpenRouter for chat responses
5. Test document ingestion and chat interface

## Step 5: Testing

Before activating workflows:

1. Use manual execution to test each workflow
2. Check that all credentials are properly connected
3. Verify output data matches expectations
4. Review error handling behavior
5. Confirm integrations work correctly

## Step 6: Activation

Once testing is complete:

1. Toggle the "Active" switch in the workflow editor
2. Monitor execution logs for any issues
3. Set up error notifications if needed
4. Document any customizations made

## Troubleshooting

### Credentials Not Working
- Verify API keys are valid and have proper permissions
- Check OAuth tokens haven't expired
- Ensure correct scopes are enabled

### Workflow Not Triggering
- Confirm polling interval settings
- Check trigger node is properly configured
- Verify folder/email permissions

### AI Responses Inadequate
- Review system prompts and adjust
- Consider using different AI models
- Ensure knowledge base is properly populated

### Rate Limit Errors
- Reduce polling frequency
- Implement delays between operations
- Upgrade API plans if needed

## Best Practices

1. Start with one workflow and master it before adding more
2. Monitor costs associated with AI API calls
3. Keep credentials secure and never commit them
4. Regular backup of workflows
5. Document any customizations you make
6. Test thoroughly before production use

## Next Steps

After successful setup:

1. Customize workflows to match your specific needs
2. Integrate with additional services as required
3. Scale up polling frequencies once stable
4. Implement monitoring and alerting
5. Share your improvements with the community

## Support Resources

- n8n Documentation: https://docs.n8n.io
- n8n Community Forum: https://community.n8n.io
- OpenAI Documentation: https://platform.openai.com/docs
- Pinecone Documentation: https://docs.pinecone.io

## Getting Help

If you encounter issues:

1. Check the n8n execution logs
2. Review the troubleshooting section above
3. Search the n8n community forum
4. Open an issue in this repository with details
