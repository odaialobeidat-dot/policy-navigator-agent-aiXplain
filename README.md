# Policy Navigator Agent

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![aiXplain SDK](https://img.shields.io/badge/aiXplain-0.2.33-orange.svg)](https://aixplain.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An enterprise-grade Telegram bot powered by AiXplain's language models for navigating and analyzing government policies, regulations, and executive orders.

## Overview

Policy Navigator Agent is a sophisticated AI-powered Telegram bot that helps organizations and individuals navigate complex policy documents. It leverages AiXplain's advanced language models to provide accurate, contextual responses with source citations.

### Core Capabilities

- **Document Analysis**: Process and index PDF policies and regulations
- **Intelligent Q\&A**: Context-aware responses with source citations
- **Executive Order Tracking**: Real-time status and analysis, By connecting directly to the federalregister website and using it as a data source
- **Multi-document Search**: Vector-based semantic search across aiXplain vector database, powered by Qdrant
- **Source Validation**: All responses include verifiable references

## Technical Architecture

### Components

- **Bot Interface**: Python-telegram-bot for user interactions
- **Document Processing**: This tool extracts text content and metadata from various document formats (PDF, DOCX, HTML, and text files) for indexing. It uses specialized libraries to handle each format, computes document checksums for change detection, and includes batch processing capabilities. Designed specifically for preparing documents for Agentice RAG applications and policy knowledge bases.

- **Document Indexing**: This tool manages document storage for Agentice RAG applications using aiXplain's vector index system. It automatically creates or accesses an index, checks for duplicate documents, splits text into context-aware chunks, and stores metadata for efficient retrieval. The utility enables AI systems to reference specific source materials when answering user queries about government policies and regulations.

- **LLM Integration**: The Policy Navigation System operates as a hierarchical architecture where a TeamAgent supervisor intelligently routes queries to specialized agents: first directing requests to the Policy Document Indexer for internal knowledge base searches before escalating to the Federal Register Search Agent for external API queries when necessary. Each agent employs a precisely configured RAG pipeline where executive order numbers flow through search nodes (using custom Python tools to query Federal Register API), extraction nodes (processing PDF content), and LLM nodes (transforming technical information into plain language), all interconnected through validated data flow. This structure ensures optimal resource utilization by prioritizing local knowledge base searches while maintaining strict adherence to regulatory response standards that emphasize clarity, brevity, source attribution, and business relevance, ultimately transforming complex government regulations into actionable business intelligence through a seamless cascade from high-level agent decisions to precise low-level document processing operations.

## Project Structure

```
policy-navigator-agent/
├── aixplain/
│   ├── executive_order_retrieval_agent/
│   ├── policy_navigator_agent/
│   └── team_agents/
├── bot/
│   ├── commands.py
│   ├── handlers.py
│   └── utils.py
├── config/
│   ├── secrets.py
│   └── settings.py
├── data/
│   └── default/
├── document/
│   ├── processor.py
│   ├── indexer.py
│   └── default_data.py
└── main.py
```

### System Requirements

- Python 3.8+
- 4GB RAM minimum
- Windows 10+ / Linux / macOS
- Internet connectivity for API access

## Quick Start Guide

1. **Environment Setup**

```powershell
# Create virtual environment
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

2. **Configuration**

```bash
# Copy example config
cp .env.example .env

# Add required credentials:
# - AIxPLAIN_API_KEY
# - TELEGRAM_BOT_TOKEN
# - DEFAULT_INDEX_ID (optional)
# - DEFAULT_AGENT_ID (optional)
```

3. **Launch Bot**

```powershell
python main.py
```

## Usage Examples

### Basic Commands

- `/start` - Initialize bot and get help
- `/ask <question>` - Query about policies
- `/upload` - Add new documents
- `/status` - Check system health

### Example Interactions

```
User: /ask What are the key points of Executive Order 13849?
Bot: Based on the document, Executive Order 13849 focuses on:
1. Foreign interference in elections
2. Assessment requirements
3. Sanctions framework
[Source: Executive-Order-13849-.pdf, Section 1]

User: /status
Bot: System Status:
✓ API Connection
✓ Document Index
✓ Model Access
Documents: 15 | Last Update: 2024-02-20
```

## Integration Guide

### AiXplain Setup

1. Create account at [aixplain.com](https://aixplain.com)
2. Generate API key
3. Add key to `.env`

### Telegram Bot Setup

1. Message [@BotFather](https://t.me/botfather)
2. Create new bot
3. Copy token to `.env`

## Dataset Sources

Default dataset includes:

- Executive Orders (source: Federal Register)
- Sample policies (for testing)
- Documentation templates

## Development

### Adding New Features

1. Create handler in `bot/handlers.py`
2. Register in command list
3. Update help documentation

### Document Processing

Extend `document/processor.py` for new file types:

```python
class NewFormatProcessor(BaseProcessor):
    def process(self, file_path):
        # Implementation
```

## Future Improvements

### Enhanced Capabilities

- **Advanced Agents**

  - Policy summarization agent
  - Audio questions agent

- **Analytics Features**

  - Policy trend analysis
  - Usage statistics dashboard
  - Search pattern analysis

- **UI/UX Enhancements**

  - Interactive policy graphs
  - Multi-language support

- **Infrastructure**
  - Response caching
  - Distributed document processing
  - Automated index optimization

### Integrations

- Federal Register API
- Legislative databases
- News aggregators
- Legal research platforms

### Performance Optimizations

- Smart caching layer
- Query optimization
- Memory management

## Troubleshooting

### Common Issues

1. **Connection Errors**

   - Check API keys
   - Verify network connection
   - Confirm service status

2. **Processing Failures**

   - Validate file formats
   - Check storage space
   - Review log files

3. **Response Issues**
   - Verify index status
   - Check model access
   - Review query format

## Security Considerations

- API keys stored in `.env`
- Regular token rotation
- Rate limiting enabled
- Access logging
- Input sanitization

## Contributing

1. Fork repository
2. Create feature branch
3. Submit pull request
4. Add tests
5. Update documentation

## License

MIT License - See [LICENSE](LICENSE)

## Support

- Create issue for bugs
- Feature requests welcome
- Documentation contributions appreciated

---

Built with using [aiXplain](https://aixplain.com/)

\_Developer: Odai Al-Obeidat
