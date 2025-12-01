# Contributing to n8n Workflow Collection

Thank you for your interest in contributing to this n8n workflow collection! This document provides guidelines for contributing to the project.

## How to Contribute

### Reporting Issues

If you encounter any issues with the workflows:

1. Check if the issue already exists in the Issues section
2. If not, create a new issue with:
   - A clear, descriptive title
   - Detailed description of the problem
   - Steps to reproduce the issue
   - Expected behavior vs actual behavior
   - n8n version and environment details
   - Any relevant error messages or logs

### Suggesting Enhancements

We welcome suggestions for improvements:

1. Open an issue with the "enhancement" label
2. Clearly describe the enhancement and its benefits
3. Explain how it would work
4. Include any relevant examples or mockups

### Submitting Workflows

To contribute a new workflow:

1. Fork the repository
2. Create a new branch for your workflow
3. Add your workflow following the structure below
4. Ensure credentials are sanitized
5. Include workflow image/screenshot
6. Add documentation
7. Submit a pull request

## Workflow Submission Guidelines

### File Structure

When adding a new workflow:

```
workflows/Workflows (Github Version)/
├── your-workflow-name_sanitized.json
├── Your Workflow Name.png
└── (update README.md with your workflow description)
```

### Sanitization Requirements

Before submitting, ensure your workflow is sanitized:

1. Replace all credential IDs with `YOUR_CREDENTIAL_ID`
2. Remove any personal email addresses (use placeholders)
3. Remove folder IDs, spreadsheet IDs, or other personal identifiers
4. Replace with generic placeholders that users can customize
5. Remove any proprietary business logic if applicable

### Documentation Requirements

Each workflow submission should include:

1. Workflow name and brief description
2. Clear explanation of what problem it solves
3. List of required credentials and services
4. Step-by-step process flow
5. Configuration instructions
6. Example use cases
7. Known limitations
8. Screenshot or workflow visualization

### Code Quality

1. Use meaningful node names
2. Add sticky notes for complex sections
3. Organize nodes logically on the canvas
4. Test thoroughly before submitting
5. Handle errors appropriately
6. Follow n8n best practices

## Pull Request Process

1. Update the README.md with details of your workflow
2. Update the SETUP.md if your workflow requires new services
3. Ensure your workflow follows the sanitization guidelines
4. Include a clear description in your pull request
5. Reference any related issues
6. Wait for review and address any feedback

## Code Review Process

All submissions will be reviewed for:

1. Functionality and usefulness
2. Code quality and organization
3. Proper sanitization of sensitive data
4. Documentation completeness
5. Adherence to contribution guidelines

## Workflow Categories

When submitting, categorize your workflow:

- **AI/ML**: Workflows using artificial intelligence or machine learning
- **Automation**: General business process automation
- **Data Processing**: ETL, data transformation, etc.
- **Communication**: Email, messaging, notifications
- **Content Creation**: Generating or managing content
- **Integration**: Connecting multiple services
- **Monitoring**: System or application monitoring

## Best Practices for Contributions

### Naming Conventions

- Use descriptive, clear names for workflows
- Use PascalCase for workflow names
- Use meaningful node names within workflows
- Sanitized files should end with `_sanitized.json`

### Image Guidelines

- PNG format preferred
- Minimum width: 1200px
- Show the complete workflow canvas
- Use dark theme for consistency
- Ensure text is readable

### Documentation Style

- Use clear, concise language
- Write for beginners and experts alike
- Include practical examples
- Explain the "why" not just the "what"
- Use proper markdown formatting

### Testing

Before submitting:

1. Test with fresh credentials
2. Verify all nodes execute successfully
3. Check error handling
4. Validate output data
5. Test edge cases
6. Document any known issues

## Community Guidelines

### Be Respectful

- Treat all contributors with respect
- Welcome newcomers and help them learn
- Provide constructive feedback
- Acknowledge different perspectives and experiences

### Be Collaborative

- Share knowledge and help others
- Credit original authors
- Build on existing work when appropriate
- Communicate openly and transparently

### Be Professional

- Keep discussions focused and on-topic
- Avoid spam or self-promotion
- Respect project maintainers' decisions
- Follow the code of conduct

## Questions?

If you have questions about contributing:

1. Check existing documentation
2. Search closed issues for similar questions
3. Open a new issue with the "question" label
4. Join the n8n community forum

## Recognition

Contributors will be:

- Listed in the repository contributors
- Credited in workflow documentation
- Acknowledged in release notes

## License

By contributing, you agree that your contributions will be licensed under the same license as the project.

## Getting Help

Need help with your contribution?

- Review the n8n documentation: https://docs.n8n.io
- Ask in the n8n community: https://community.n8n.io
- Check existing workflows for examples
- Open a discussion in this repository

Thank you for contributing to making workflow automation more accessible to everyone!
