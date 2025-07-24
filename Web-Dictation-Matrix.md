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
| Character.AI | ✅ | 🔄 | | 1.9.1 |
| Perplexity | ❌ | 🔄 | Speech transcribed, but text not visible | |
| Gemini | ✅ | 🔄 | | 1.9.0 |
| Venice | ✅ | 🔄 | | 1.9.1 |
| Mistral | ✅ | 🔄 | | 1.9.0 |

## Social Media

| Website | Chrome/Edge | Firefox | Notes |
|---------|-------------|---------|-------|
| Twitter/X | ✅ | ❌ | Chrome: Works with offscreen document. Firefox: Limitations |
| LinkedIn | 🔄 | 🔄 | |
| Facebook | 🔄 | 🔄 | |
| Instagram | 🔄 | 🔄 | |
| Reddit | 🔄 | 🔄 | |

## Email & Communication

| Website | Chrome/Edge | Firefox | Notes |
|---------|-------------|---------|-------|
| Gmail | 🔄 | 🔄 | Complex rich text editor |
| Outlook | 🔄 | 🔄 | |
| Discord | 🔄 | 🔄 | |
| Slack | 🔄 | 🔄 | |
| WhatsApp Web | 🔄 | 🔄 | |

## Productivity

| Website | Chrome/Edge | Firefox | Notes |
|---------|-------------|---------|-------|
| Google Docs | 🔄 | 🔄 | Complex rich text editor |
| Notion | 🔄 | 🔄 | |
| Airtable | 🔄 | 🔄 | |
| Trello | 🔄 | 🔄 | |
| Asana | 🔄 | 🔄 | |

## Development

| Website | Chrome/Edge | Firefox | Notes |
|---------|-------------|---------|-------|
| GitHub | 🔄 | 🔄 | Issue creation, PR descriptions |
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
