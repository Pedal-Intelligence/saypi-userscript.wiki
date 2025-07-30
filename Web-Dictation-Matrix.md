# Say, Pi Universal Dictation - Website Compatibility Matrix

## Legend
- ✅ **Full Support**: All features work as expected
- ⚠️ **Partial Support**: Basic functionality works, some limitations
- ❌ **No Support**: Major issues, not functional
- 🔄 **Testing Required**: Not yet tested

## AI Platforms

| Website | Chrome/Edge | Firefox | Notes | Since Version |
|---------|-------------|---------|-------|---------|
| Pi.ai | ✅ | ✅ | Native support, fully tested | 1.0 |
| Claude.ai | ✅ | ❌ | Native support, fully tested. Firefox: CORS restrictions, no offscreen support | 1.8 |
| ChatGPT | ✅ | ❌ | Firefox: CORS restrictions, no offscreen support | 1.9.0 |
| Character.AI | ✅ | ❌ | | 1.9.1 |
| Perplexity | ✅ | ❌ | Lexical RTE | 1.9.1 |
| Gemini | ✅ | ❌ | | 1.9.0 |
| Venice | ✅ | ❌ | | 1.9.1 |
| Mistral | ✅ | ✅ | | 1.9.0 |
| Midjourney | ✅ | 🔄 | | 1.9.1 |

## Social Media

| Website | Chrome/Edge | Firefox | Notes | Since Version |
|---------|-------------|---------|-------|---------------|
| Twitter/X | ✅ | ❌ | Chrome: Works with offscreen document. Firefox: Limitations | 1.9.0 |
| LinkedIn | ✅ | 🔄 | Quill | 1.9.2 |
| Facebook | ✅ | ❌ | | 1.9.1 |
| Instagram | ✅ | 🔄 | | 1.9.1 |
| WhatsApp Web | ✅ | 🔄 | | 1.9.1 |
| Threads | ✅ | 🔄 | | 1.9.1 |
| Reddit | 🔄 | 🔄 | | |

## Email & Communication

| Website | Chrome/Edge | Firefox | Notes | Since Version |
|---------|-------------|---------|-------|---------------|
| Gmail | ✅ | ✅ | Complex rich text editor | 1.9.0 |
| Outlook | 🔄 | 🔄 | | |
| Discord | ✅ | 🔄 | Slate.js | 1.9.2 |
| Slack | ✅ | 🔄 | | 1.9.0 |

## Productivity

| Website | Chrome/Edge | Firefox | Notes | Since Version |
|---------|-------------|---------|-------|---------------|
| Google Docs | 🔄 | 🔄 | Complex rich text editor | |
| Notion | 🔄 | 🔄 | | |
| Airtable | ✅ | 🔄 | Quill | 1.9.2 |
| Trello | 🔄 | 🔄 | | |
| Asana | 🔄 | 🔄 | | |
| Miro | ✅ | 🔄 | Quill | 1.9.2 |

## Development

| Website | Chrome/Edge | Firefox | Notes | Since Version |
|---------|-------------|---------|-------|---------------|
| GitHub | ✅ | 🔄 | Issue creation, PR descriptions | 1.9.0 |
| GitLab | 🔄 | 🔄 | |
| Stack Overflow | 🔄 | 🔄 | |
| CodePen | 🔄 | 🔄 | |

## General Categories

| Category | Chrome/Edge | Firefox | Common Issues |
|----------|-------------|---------|---------------|
| Basic HTML forms | ✅ | ✅ | Standard input/textarea elements |
| Rich text editors | ⚠️ | ⚠️ | ContentEditable complexity |
| Single Page Apps | ⚠️ | ❌ | Dynamic DOM, CORS policies |
| Shadow DOM | ⚠️ | ⚠️ | Element detection issues |

## Known Issues by Browser

### Chrome/Edge Specific
- Works well with offscreen document processing
- Better handling of strict CORS policies
- Full support for modern extension APIs

### Firefox Specific  
- No offscreen document API support
- Falls back to content script processing
- CORS restrictions affect AI platforms and social media
- Some dynamic content detection limitations

## Testing Notes
- Focus detection reliability varies by site
- Context menu availability depends on site CSP
- Real-time transcription performance consistent across browsers
- Icon positioning may need site-specific adjustments
