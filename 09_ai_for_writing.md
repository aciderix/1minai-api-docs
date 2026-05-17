# AI for Writing

> Documentation générée depuis https://docs.1min.ai

---

## Table des matières

1. [Content Expander](#content-expander)
2. [Advertisement Generator](#advertisement-generator)
3. [Blog Article Generator](#blog-article-generator)
4. [Brand Voice Generator](#brand-voice-generator)
5. [Social Media Comments Generator](#social-media-comments-generator)
6. [Email Generator](#email-generator)
7. [Social Media Posts Generator](#social-media-posts-generator)
8. [Content Generator](#content-generator)
9. [Content Paraphraser](#content-paraphraser)
10. [Content Shortener](#content-shortener)
11. [Content Summarizer](#content-summarizer)
12. [Content Translator](#content-translator)
13. [Grammar Checker](#grammar-checker)
14. [Keyword Research](#keyword-research)
15. [Rewriter](#rewriter)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/content-expander/content-expander-tag -->

Expand existing content to a specified word count using various AI models through the 1min.AI API. This endpoint takes your input text and expands it while maintaining the original context and meaning.

## Available Models​

Loading available models...

## Request Parameters​

All models share the same request structure:

| Field Name | Type | Supported Value | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | CONTENT_EXPANDER | Feature name | ✔️ |
| model | text | See available models | Model identifier | ✔️ |
| conversationId | text | CONTENT_EXPANDER | Conversation ID | ✔️ |
| promptObject.tone | string | informative | Tone of expanded content | ✔️ |
| promptObject.numberOfWord | number | 100 | Target word count | ✔️ |
| promptObject.prompt | string | Content to expand | Text to expand | ✔️ |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Code Example​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_EXPANDER","model": "gpt-4o","conversationId": "CONTENT_EXPANDER","promptObject": {  "tone": "informative",  "numberOfWord": 100,  "prompt": "AI is transforming industries."}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'CONTENT_EXPANDER',  model: 'gpt-4o',  conversationId: 'CONTENT_EXPANDER',  promptObject: {    tone: 'informative',    numberOfWord: 100,    prompt: 'AI is transforming industries.'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "CONTENT_EXPANDER","model": "gpt-4o","conversationId": "CONTENT_EXPANDER","promptObject": {  "tone": "informative",  "numberOfWord": 100,  "prompt": "AI is transforming industries."}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

Loading interactive playground...

## Response Format​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/content-generator/content-generator-advertisements -->

Generate compelling, conversion-focused ad copy for Google Ads and Facebook Ads. Each platform's generator is optimized for specific ad formats, audience targeting, and platform requirements to maximize engagement and ROI.

## Supported Platforms​

- **Google Ads** - Search and display ads with keyword optimization, compelling headlines, and strong calls-to-action
- **Facebook Ads** - Social media ads with visual storytelling, audience targeting, and engagement-focused copy

## Available Models​

Loading available models...

## Request Parameters​

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| type | text | Platform-specific type (see types below) | ✔️ |
| model | text | AI model identifier | ✔️ |
| conversationId | text | Same as type value | ✔️ |
| promptObject.tone | string | Ad tone (persuasive, urgent, friendly, professional, etc.) | ✔️ |
| promptObject.language | string | Content language | ✔️ |
| promptObject.prompt | string | Product/service description and target audience | ✔️ |

## Platform Types​

- `CONTENT_GENERATOR_GOOGLE_ADS`
- `CONTENT_GENERATOR_FACEBOOK_ADS`

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Code Examples​

- Google Ads
- Facebook Ads

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_GENERATOR_GOOGLE_ADS","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_GOOGLE_ADS","promptObject": {  "tone": "persuasive",  "language": "English",  "prompt": "Premium fitness tracker with 30-day battery life and advanced health monitoring. Target audience: health-conscious professionals aged 25-45 looking to optimize their wellness routine."}}'
```

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_GENERATOR_FACEBOOK_ADS","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_FACEBOOK_ADS","promptObject": {  "tone": "engaging",  "language": "English",  "prompt": "Eco-friendly meal delivery service using locally sourced organic ingredients. Target audience: busy families and professionals who care about sustainability and healthy eating."}}'
```

## JavaScript Example​

```
// Google Ads Exampleconst generateGoogleAd = async () => {const response = await fetch('https://api.1min.ai/api/features', {  method: 'POST',  headers: {    'Content-Type': 'application/json',    'API-KEY': 'YOUR_API_KEY'  },  body: JSON.stringify({    type: 'CONTENT_GENERATOR_GOOGLE_ADS',    model: 'gpt-4o',    conversationId: 'CONTENT_GENERATOR_GOOGLE_ADS',    promptObject: {      tone: 'persuasive',      language: 'English',      prompt: 'Premium fitness tracker with advanced health monitoring features'    }  })});const data = await response.json();return data;};// Facebook Ads Example  const generateFacebookAd = async () => {const response = await fetch('https://api.1min.ai/api/features', {  method: 'POST',  headers: {    'Content-Type': 'application/json',    'API-KEY': 'YOUR_API_KEY'  },  body: JSON.stringify({    type: 'CONTENT_GENERATOR_FACEBOOK_ADS',    model: 'gpt-4o',    conversationId: 'CONTENT_GENERATOR_FACEBOOK_ADS',    promptObject: {      tone: 'engaging',      language: 'English',      prompt: 'Eco-friendly meal delivery service for busy families'    }  })});const data = await response.json();return data;};
```

## Interactive Playground​

Loading interactive playground...

## Response Format​

Each platform returns ad copy optimized for its specific format requirements, character limits, and audience expectations, including headlines, descriptions, and call-to-action suggestions.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/content-generator/content-generator-blog-article -->

Generate comprehensive blog articles using AI models with customizable tone, word count, structure, keywords, and language parameters. Perfect for creating SEO-optimized content that engages your audience.

## Available Models​

Loading available models...

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | CONTENT_GENERATOR_BLOG_ARTICLE | Feature identifier | ✔️ |
| model | text | gpt-4o | AI model to use | ✔️ |
| conversationId | text | CONTENT_GENERATOR_BLOG_ARTICLE | Conversation context | ✔️ |
| promptObject.tone | string | informative | Content tone (informative, creative, professional, etc.) | ✔️ |
| promptObject.numberOfWord | number | 1000 | Target word count | ✔️ |
| promptObject.numberOfSection | number | 5 | Number of sections to structure the article | ✔️ |
| promptObject.keywords | string | AI healthcare, machine learning | SEO keywords (comma-separated) | ✔️ |
| promptObject.language | string | English | Content language | ✔️ |
| promptObject.prompt | string | How AI is transforming healthcare | Article topic/instruction | ✔️ |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Code Example​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_GENERATOR_BLOG_ARTICLE","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_BLOG_ARTICLE","promptObject": {  "tone": "informative",  "numberOfWord": 1000,  "numberOfSection": 5,  "keywords": "AI healthcare, machine learning medical, digital transformation",  "language": "English",  "prompt": "How artificial intelligence is transforming the healthcare industry"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'CONTENT_GENERATOR_BLOG_ARTICLE',  model: 'gpt-4o',  conversationId: 'CONTENT_GENERATOR_BLOG_ARTICLE',  promptObject: {    tone: 'informative',    numberOfWord: 1000,    numberOfSection: 5,    keywords: 'AI healthcare, machine learning medical, digital transformation',    language: 'English',    prompt: 'How artificial intelligence is transforming the healthcare industry'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "CONTENT_GENERATOR_BLOG_ARTICLE","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_BLOG_ARTICLE","promptObject": {  "tone": "informative",  "numberOfWord": 1000,  "numberOfSection": 5,  "keywords": "AI healthcare, machine learning medical, digital transformation",  "language": "English",  "prompt": "How artificial intelligence is transforming the healthcare industry"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Loading interactive playground...

## Response Format​

The API returns a generated blog article with the specified structure, tone, and SEO optimization.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/content-generator/content-generator-brand-voice -->

Generate content that consistently matches your specific brand voice, personality, and messaging guidelines. Perfect for maintaining consistent communication across all marketing channels, social media, and customer touchpoints.

## Available Models​

Loading available models...

## Request Parameters​

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| type | text | CONTENT_GENERATOR_BRAND_VOICE | ✔️ |
| model | text | AI model identifier | ✔️ |
| conversationId | text | CONTENT_GENERATOR_BRAND_VOICE | ✔️ |
| promptObject.tone | string | Brand tone characteristics | ✔️ |
| promptObject.language | string | Content language | ✔️ |
| promptObject.prompt | string | Content request with brand guidelines | ✔️ |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_GENERATOR_BRAND_VOICE","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_BRAND_VOICE","promptObject": {  "tone": "innovative yet approachable, confident but not arrogant, tech-savvy with human warmth",  "language": "English",  "prompt": "Create a product announcement for our new AI-powered project management tool. Our brand voice is innovative yet approachable - we speak like trusted advisors who understand both technology and human needs. We avoid jargon, use active voice, and always focus on how we solve real problems for real people. Include benefits for remote teams and emphasize ease of use."}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'CONTENT_GENERATOR_BRAND_VOICE',  model: 'gpt-4o',  conversationId: 'CONTENT_GENERATOR_BRAND_VOICE',  promptObject: {    tone: 'innovative yet approachable, confident but not arrogant',    language: 'English',    prompt: 'Write a customer success story highlighting our core values of innovation, reliability, and human-centered design'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "CONTENT_GENERATOR_BRAND_VOICE","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_BRAND_VOICE","promptObject": {  "tone": "friendly, expert, solution-focused",  "language": "English",  "prompt": "Create a blog post about cybersecurity best practices. Our brand voice is that of a trusted security expert who makes complex topics accessible without dumbing them down."}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Loading interactive playground...

## Use Cases​

### Marketing Content​

- **Product Announcements**: Launch communications that reflect brand personality
- **Campaign Messaging**: Consistent voice across multi-channel campaigns
- **Website Copy**: Brand-aligned content for landing pages and product descriptions
- **Sales Materials**: Proposals and presentations that reinforce brand identity

### Communication Channels​

- **Social Media**: Platform-specific content that maintains brand voice
- **Email Marketing**: Newsletters and campaigns with consistent messaging
- **Customer Support**: Help documentation and responses aligned with brand
- **Internal Communications**: Employee communications that reflect company culture

### Example Brand Voice Definitions​

```
Innovative Tech Startup:"Tone: innovative yet approachable, confident but not arrogant, tech-savvy with human warmth. We speak like trusted advisors who understand both technology and human needs. We avoid jargon, use active voice, and always focus on solving real problems for real people."Financial Services:"Tone: trustworthy, authoritative yet accessible, empowering without being condescending. We speak like knowledgeable financial advisors who respect our clients' intelligence while making complex topics understandable. We use clear language and always prioritize transparency."Creative Agency:"Tone: creative, bold, inspiring, slightly irreverent but always professional. We speak like passionate creative partners who challenge conventional thinking while delivering exceptional results. We use vivid language and aren't afraid to stand out."
```

## Response Format​

The Brand Voice Generator returns content that consistently matches your specified brand voice, personality, and messaging guidelines, ensuring all communications align with your brand identity and values.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/content-generator/content-generator-comments -->

Generate thoughtful, engaging comments for social media posts across LinkedIn, X/Twitter, and Facebook. Each platform's comment generator is optimized for appropriate tone, engagement style, and platform-specific conventions.

## Supported Platforms​

- **LinkedIn Comments** - Professional, insightful responses that add value to business discussions
- **X/Twitter Comments** - Concise, engaging replies that spark conversation and build community
- **Facebook Comments** - Social, friendly responses that encourage community interaction

## Available Models​

Loading available models...

## Request Parameters​

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| type | text | Platform-specific type (see types below) | ✔️ |
| model | text | AI model identifier | ✔️ |
| conversationId | text | Same as type value | ✔️ |
| promptObject.tone | string | Comment tone (professional, friendly, supportive, etc.) | ✔️ |
| promptObject.language | string | Content language | ✔️ |
| promptObject.prompt | string | Original post content or context to comment on | ✔️ |

## Platform Types​

- `CONTENT_GENERATOR_LINKEDIN_COMMENT`
- `CONTENT_GENERATOR_X_COMMENT`
- `CONTENT_GENERATOR_FACEBOOK_COMMENT`

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Code Examples​

- LinkedIn Comment
- X/Twitter Comment
- Facebook Comment

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_GENERATOR_LINKEDIN_COMMENT","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_LINKEDIN_COMMENT","promptObject": {  "tone": "professional",  "language": "English",  "prompt": "Original post: Just finished implementing a new AI-powered feature at our startup. The possibilities are endless! What are your thoughts on AI integration in small businesses?"}}'
```

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_GENERATOR_TWITTER_COMMENT","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_TWITTER_COMMENT","promptObject": {  "tone": "engaging",  "language": "English",  "prompt": "Original tweet: Climate change is the defining challenge of our generation. What small actions are you taking to make a difference? 🌱"}}'
```

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_GENERATOR_FACEBOOK_COMMENT","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_FACEBOOK_COMMENT","promptObject": {  "tone": "friendly",  "language": "English",  "prompt": "Original post: Just tried this amazing new recipe for chocolate chip cookies! The secret ingredient is a pinch of sea salt. Who wants the recipe?"}}'
```

## Interactive Playground​

Loading interactive playground...

## Response Format​

Each platform returns comments optimized for its specific engagement style, character limits, and community expectations.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/content-generator/content-generator-emails -->

Generate professional emails and email replies with appropriate tone, structure, and compelling subject lines. Perfect for business communication, customer service, marketing campaigns, and personal correspondence.

## Email Types​

- **Email Generator** - Create new emails from scratch for any purpose
- **Email Reply Generator** - Generate thoughtful replies to existing email conversations

## Available Models​

Loading available models...

## Request Parameters​

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| type | text | Email type (see types below) | ✔️ |
| model | text | AI model identifier | ✔️ |
| conversationId | text | Same as type value | ✔️ |
| promptObject.tone | string | Email tone (professional, friendly, formal, casual, etc.) | ✔️ |
| promptObject.language | string | Content language | ✔️ |
| promptObject.prompt | string | Email context, purpose, or original email to reply to | ✔️ |

## Email Types​

- `CONTENT_GENERATOR_EMAIL` - Generate new emails
- `CONTENT_GENERATOR_EMAIL_REPLY` - Generate email replies

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Code Examples​

- cURL
- JavaScript
- Python

### New Email

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_GENERATOR_EMAIL","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_EMAIL","promptObject": {  "tone": "professional",  "language": "English",  "prompt": "Write a follow-up email to a potential client after a successful product demo meeting. Express gratitude for their time, summarize key benefits discussed, and propose next steps for moving forward with the partnership."}}'
```

### Email Reply

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_GENERATOR_EMAIL_REPLY","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_EMAIL_REPLY","promptObject": {  "tone": "friendly",  "language": "English",  "prompt": "Original email: Hi Sarah, I hope this email finds you well. I wanted to reach out regarding the marketing campaign proposal we discussed last month. Our team has been working on some exciting new concepts that I think would be perfect for your brand. Would you have time for a call this week to discuss the details? Looking forward to hearing from you. Best regards, Mike"}}'
```

```
// Generate a new emailconst generateEmail = async () => {const response = await fetch('https://api.1min.ai/api/features', {  method: 'POST',  headers: {    'Content-Type': 'application/json',    'API-KEY': 'YOUR_API_KEY'  },  body: JSON.stringify({    type: 'CONTENT_GENERATOR_EMAIL',    model: 'gpt-4o',    conversationId: 'CONTENT_GENERATOR_EMAIL',    promptObject: {      tone: 'professional',      language: 'English',      prompt: 'Write a welcome email for new software trial users'    }  })});return await response.json();};// Generate an email replyconst generateEmailReply = async () => {const response = await fetch('https://api.1min.ai/api/features', {  method: 'POST',  headers: {    'Content-Type': 'application/json',    'API-KEY': 'YOUR_API_KEY'  },  body: JSON.stringify({    type: 'CONTENT_GENERATOR_EMAIL_REPLY',    model: 'gpt-4o',    conversationId: 'CONTENT_GENERATOR_EMAIL_REPLY',    promptObject: {      tone: 'helpful',      language: 'English',      prompt: 'Customer inquiry about product compatibility issues'    }  })});return await response.json();};
```

```
import requests# Generate a new emaildef generate_email():  url = "https://api.1min.ai/api/features"  headers = {      "Content-Type": "application/json",      "API-KEY": "YOUR_API_KEY"  }    data = {      "type": "CONTENT_GENERATOR_EMAIL",      "model": "gpt-4o",      "conversationId": "CONTENT_GENERATOR_EMAIL",      "promptObject": {          "tone": "professional",          "language": "English",          "prompt": "Write a project status update email for stakeholders"      }  }    response = requests.post(url, headers=headers, json=data)  return response.json()# Generate an email replydef generate_email_reply():  url = "https://api.1min.ai/api/features"  headers = {      "Content-Type": "application/json",      "API-KEY": "YOUR_API_KEY"  }    data = {      "type": "CONTENT_GENERATOR_EMAIL_REPLY",      "model": "gpt-4o",      "conversationId": "CONTENT_GENERATOR_EMAIL_REPLY",      "promptObject": {          "tone": "empathetic",          "language": "English",          "prompt": "Customer complaint about delayed delivery"      }  }    response = requests.post(url, headers=headers, json=data)  return response.json()
```

## Interactive Playground​

Loading interactive playground...

## Use Cases​

### New Email Generator​

- **Subject Line Creation**: Compelling subject lines that improve open rates
- **Professional Structure**: Proper greeting, body, and closing structure
- **Purpose-Driven Content**: Content tailored to specific business objectives
- **Call-to-Action Integration**: Clear next steps and desired actions
- **Brand Voice Consistency**: Maintains consistent tone and messaging

### Email Reply Generator​

- **Context Awareness**: Understands original email content and context
- **Appropriate Response**: Generates relevant and thoughtful replies
- **Tone Matching**: Matches or appropriately adjusts tone from original
- **Professional Courtesy**: Maintains professional email etiquette
- **Action-Oriented**: Includes clear responses to questions and requests

## Response Format​

Each email generator returns properly structured emails with subject lines, greetings, body content, and professional closings optimized for the specified purpose and tone.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/content-generator/content-generator-social-media-posts -->

Generate engaging, platform-optimized social media posts for Instagram, Facebook, LinkedIn, X/Twitter, and TikTok. Each platform type is tailored to its unique audience, format requirements, and engagement patterns.

## Supported Platforms​

- **Instagram Posts** - Visual-first content with hashtags and engaging captions
- **Facebook Posts** - Community-focused content with storytelling elements
- **LinkedIn Posts** - Professional networking content with industry insights
- **X/Twitter Posts** - Concise, trending-aware content with optimal character count
- **TikTok Descriptions** - Youth-focused, trendy content with viral potential

## Available Models​

Loading available models...

## Request Parameters​

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| type | text | Platform-specific type (see examples below) | ✔️ |
| model | text | AI model identifier | ✔️ |
| conversationId | text | Same as type value | ✔️ |
| promptObject.tone | string | Content tone (engaging, professional, creative, etc.) | ✔️ |
| promptObject.language | string | Content language | ✔️ |
| promptObject.prompt | string | Content topic/instruction | ✔️ |

## Platform Types​

- `CONTENT_GENERATOR_INSTAGRAM_POST`
- `CONTENT_GENERATOR_FACEBOOK_POST`
- `CONTENT_GENERATOR_LINKEDIN_POST`
- `CONTENT_GENERATOR_X_TWEET`
- `CONTENT_GENERATOR_TIKTOK_DESCRIPTION`

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Code Examples​

- Instagram Post
- LinkedIn Post
- X/Twitter Post
- TikTok Description

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_GENERATOR_INSTAGRAM_POST","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_INSTAGRAM_POST","promptObject": {  "tone": "engaging",  "language": "English",  "prompt": "Share a motivational post about achieving work-life balance in tech industry"}}'
```

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_GENERATOR_LINKEDIN_POST","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_LINKEDIN_POST","promptObject": {  "tone": "professional",  "language": "English",  "prompt": "Discuss the impact of AI on job market and career development"}}'
```

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_GENERATOR_X_TWEET","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_X_TWEET","promptObject": {  "tone": "witty",  "language": "English",  "prompt": "Create a tweet about the latest developments in sustainable technology"}}'
```

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_GENERATOR_TIKTOK_DESCRIPTION","model": "gpt-4o","conversationId": "CONTENT_GENERATOR_TIKTOK_DESCRIPTION","promptObject": {  "tone": "playful",  "language": "English",  "prompt": "Create a description for a TikTok video about productivity hacks for students"}}'
```

## Interactive Playground​

Loading interactive playground...

## Response Format​

Each platform returns content optimized for its specific format, audience, and engagement patterns.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/content-generator/content-generator-tag -->

Generate various types of content using AI models through the 1min.AI API. The Content Generator is a comprehensive family of AI-powered tools that support multiple content types across different platforms and use cases.

## Content Generator Types​

The Content Generator API includes specialized generators for different content types, each optimized for specific platforms, audiences, and purposes:

[📄️Blog ArticleGenerate comprehensive blog articles using AI models with customizable tone, structure, and SEO keywords](https://docs.1min.ai/docs/api/ai-for-writing/content-generator/content-generator-blog-article)
[📄️Social Media PostsGenerate engaging social media posts for Instagram, Facebook, LinkedIn, X/Twitter, and TikTok with platform-specific optimization](https://docs.1min.ai/docs/api/ai-for-writing/content-generator/content-generator-social-media-posts)
[📄️CommentsGenerate thoughtful, engaging comments for LinkedIn, X/Twitter,      getValue: (params) => params.model, options: [] // Will be populated dynamically from APIacebook posts with platform-appropriate tone and style](https://docs.1min.ai/docs/api/ai-for-writing/content-generator/content-generator-comments)
[📄️AdvertisementsGenerate compelling ad copy for Google Ads and Facebook Ads with platform-specific optimization and conversion-focused messaging](https://docs.1min.ai/docs/api/ai-for-writing/content-generator/content-generator-advertisements)
[📄️EmailsGenerate professional emails and email replies with appropriate tone, structure, and compelling subject lines](https://docs.1min.ai/docs/api/ai-for-writing/content-generator/content-generator-emails)
[📄️Brand VoiceGenerate content that matches your specific brand voice and messaging guidelines with consistent tone and personality](https://docs.1min.ai/docs/api/ai-for-writing/content-generator/content-generator-brand-voice)

## Key Features​

Each content generator is designed to produce high-quality, platform-appropriate content using advanced AI models. All generators support:

- **Multiple AI Models**: Choose from Anthropic Claude, OpenAI GPT, Google Gemini, Mistral, Meta LLaMA, and more
- **Tone Customization**: Adjust content tone to match your brand voice and audience
- **Multi-language Support**: Generate content in multiple languages
- **Platform Optimization**: Content tailored for specific platforms and their requirements
- **Flexible Parameters**: Customize length, structure, keywords, and other content parameters

## Available Models​

Loading available models...

## Common Request Structure​

All Content Generators share a similar request structure through the same endpoint:

POST
`https://api.1min.ai/api/features`

### Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

### Common Parameters​

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| type | text | Content generator type (varies by generator) | ✔️ |
| model | text | AI model identifier | ✔️ |
| conversationId | text | Conversation context (same as type) | ✔️ |
| promptObject.tone | string | Content tone | ✔️ |
| promptObject.language | string | Content language | ✔️ |
| promptObject.prompt | string | Content request/instruction | ✔️ |

*Note: Specific parameters may vary by generator type. See individual generator documentation for detailed parameter specifications.*

## Getting Started​

1. **Choose Your Content Type**: Browse the available generators above and select the one that matches your needs
2. **Review Parameters**: Each generator has specific parameters and options detailed in its documentation
3. **Test with Playground**: Use the interactive playground in each generator's documentation to test the API
4. **Integrate**: Use the provided code examples to integrate the API into your application

For detailed implementation examples, parameter specifications, and interactive testing, visit the individual generator documentation pages listed above.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/content-paraphraser/content-paraphraser-tag -->

Paraphrase text content into multiple sections using various AI models through the 1min.AI API. This endpoint supports multiple language models for paraphrasing content with specified tone, section count, and word count parameters.

## Available Models​

Loading available models...

## Request Parameters​

All models share the same request structure:

| Field Name | Type | Supported Value | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | PARAPHRASER | Feature name | ✔️ |
| model | text | See available models | Model identifier | ✔️ |
| conversationId | text | PARAPHRASER | Conversation ID | ✔️ |
| promptObject.tone | string | informative | Tone of paraphrase | ✔️ |
| promptObject.numberOfSection | number | 3 | Number of sections | ✔️ |
| promptObject.numberOfWord | number | 100 | Words per section | ✔️ |
| promptObject.prompt | string | AI content | Text to paraphrase | ✔️ |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Code Example​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "PARAPHRASER","model": "gpt-4o","conversationId": "PARAPHRASER","promptObject": {  "tone": "informative",  "numberOfSection": 3,  "numberOfWord": 100,  "prompt": "Artificial Intelligence (AI) is a rapidly evolving field that encompasses machine learning, natural language processing, computer vision, and robotics. AI systems are designed to perform tasks that typically require human intelligence, such as problem-solving, decision-making, and pattern recognition."}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'PARAPHRASER',  model: 'gpt-4o',  conversationId: 'PARAPHRASER',  promptObject: {    tone: 'informative',    numberOfSection: 3,    numberOfWord: 100,    prompt: 'Artificial Intelligence (AI) is a rapidly evolving field that encompasses machine learning, natural language processing, computer vision, and robotics. AI systems are designed to perform tasks that typically require human intelligence, such as problem-solving, decision-making, and pattern recognition.'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "PARAPHRASER","model": "gpt-4o","conversationId": "PARAPHRASER","promptObject": {  "tone": "informative",  "numberOfSection": 3,  "numberOfWord": 100,  "prompt": "Artificial Intelligence (AI) is a rapidly evolving field that encompasses machine learning, natural language processing, computer vision, and robotics. AI systems are designed to perform tasks that typically require human intelligence, such as problem-solving, decision-making, and pattern recognition."}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

Loading interactive playground...

## Response Format​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/content-shortener/content-shortener-tag -->

Shorten text content to reach target word count using various AI models through the 1min.AI API. This endpoint supports multiple language models for shortening content with specified tone and word count parameters.

## Available Models​

Loading available models...

## Request Parameters​

All models share the same request structure:

| Field Name | Type | Supported Value | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | CONTENT_SHORTENER | Feature name | ✔️ |
| model | text | See available models | Model identifier | ✔️ |
| conversationId | text | CONTENT_SHORTENER | Conversation ID | ✔️ |
| promptObject.tone | string | informative | Tone of shortened content | ✔️ |
| promptObject.numberOfWord | number | 20 | Target word count | ✔️ |
| promptObject.prompt | string | Artificial Intelligence (AI) is a rapidly evolving field... | Text to shorten | ✔️ |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Code Example​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_SHORTENER","model": "gpt-4o","conversationId": "CONTENT_SHORTENER","promptObject": {  "tone": "informative",  "numberOfWord": 20,  "prompt": "Artificial Intelligence (AI) is a rapidly evolving field that encompasses machine learning, natural language processing, computer vision, and robotics. AI systems are designed to perform tasks that typically require human intelligence, such as problem-solving, decision-making, and pattern recognition."}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'CONTENT_SHORTENER',  model: 'gpt-4o',  conversationId: 'CONTENT_SHORTENER',  promptObject: {    tone: 'informative',    numberOfWord: 20,    prompt: 'Artificial Intelligence (AI) is a rapidly evolving field that encompasses machine learning, natural language processing, computer vision, and robotics. AI systems are designed to perform tasks that typically require human intelligence, such as problem-solving, decision-making, and pattern recognition.'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "CONTENT_SHORTENER","model": "gpt-4o","conversationId": "CONTENT_SHORTENER","promptObject": {  "tone": "informative",  "numberOfWord": 20,  "prompt": "Artificial Intelligence (AI) is a rapidly evolving field that encompasses machine learning, natural language processing, computer vision, and robotics. AI systems are designed to perform tasks that typically require human intelligence, such as problem-solving, decision-making, and pattern recognition."}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

Loading interactive playground...

## Response Format​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/content-summarizer/content-summarizer-tag -->

Create bullet point summaries of any content using various AI models through the 1min.AI API. This endpoint supports multiple language models for summarizing content with customizable bullet points and word count.

## Available Models​

Loading available models...

## Request Parameters​

All models share the same request structure:

| Field Name | Type | Supported Value | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | SUMMARIZER | Feature name | ✔️ |
| model | text | See available models | Model identifier | ✔️ |
| conversationId | text | SUMMARIZER | Conversation ID | ✔️ |
| promptObject.tone | string | informative | Tone of summary | ✔️ |
| promptObject.numberOfBullet | number | 5 | Number of bullet points | ✔️ |
| promptObject.numberOfWord | number | 20 | Words per bullet point | ✔️ |
| promptObject.prompt | string | Content to summarize | Text to summarize | ✔️ |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Code Example​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "SUMMARIZER","model": "gpt-4o","conversationId": "SUMMARIZER","promptObject": {  "tone": "informative",  "numberOfBullet": 5,  "numberOfWord": 20,  "prompt": "Artificial Intelligence (AI) is a rapidly evolving field that encompasses machine learning, natural language processing, computer vision, and robotics. AI systems are designed to perform tasks that typically require human intelligence, such as problem-solving, decision-making, and pattern recognition. The technology has applications across various industries including healthcare, finance, transportation, and entertainment."}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SUMMARIZER',  model: 'gpt-4o',  conversationId: 'SUMMARIZER',  promptObject: {    tone: 'informative',    numberOfBullet: 5,    numberOfWord: 20,    prompt: 'Artificial Intelligence (AI) is a rapidly evolving field that encompasses machine learning, natural language processing, computer vision, and robotics. AI systems are designed to perform tasks that typically require human intelligence, such as problem-solving, decision-making, and pattern recognition. The technology has applications across various industries including healthcare, finance, transportation, and entertainment.'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "SUMMARIZER","model": "gpt-4o","conversationId": "SUMMARIZER","promptObject": {  "tone": "informative",  "numberOfBullet": 5,  "numberOfWord": 20,  "prompt": "Artificial Intelligence (AI) is a rapidly evolving field that encompasses machine learning, natural language processing, computer vision, and robotics. AI systems are designed to perform tasks that typically require human intelligence, such as problem-solving, decision-making, and pattern recognition. The technology has applications across various industries including healthcare, finance, transportation, and entertainment."}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

Loading interactive playground...

## Response Format​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/content-translator/content-translator-tag -->

Translate content between languages using various AI models through the 1min.AI API. This endpoint supports multiple language models for translating content with specified tone, domain, and writing style parameters.

## Available Models​

Loading available models...

## Request Parameters​

All models share the same request structure:

| Field Name | Type | Supported Value | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | CONTENT_TRANSLATOR | Feature name | ✔️ |
| model | text | See available models | Model identifier | ✔️ |
| conversationId | text | CONTENT_TRANSLATOR | Conversation ID | ✔️ |
| promptObject.originalLanguage | string | en | Source language ISO code | ✔️ |
| promptObject.targetLanguage | string | es | Target language ISO code | ✔️ |
| promptObject.tone | string | friendly | Translation tone | ✔️ |
| promptObject.domain | string | Technology & Computing | Content domain | ✔️ |
| promptObject.writingStyle | string | Conversational | Writing style | ✔️ |
| promptObject.prompt | string | Hello, how are you today? I hope you're having a wonderful day! | Content to translate | ✔️ |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Code Example​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CONTENT_TRANSLATOR","model": "gpt-4o","conversationId": "CONTENT_TRANSLATOR","promptObject": {  "originalLanguage": "en",  "targetLanguage": "es",  "tone": "friendly",  "domain": "Technology & Computing",  "writingStyle": "Conversational",  "prompt": "Hello, how are you today? I hope you'''re having a wonderful day!"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'CONTENT_TRANSLATOR',  model: 'gpt-4o',  conversationId: 'CONTENT_TRANSLATOR',  promptObject: {    originalLanguage: 'en',    targetLanguage: 'es',    tone: 'friendly',    domain: 'Technology & Computing',    writingStyle: 'Conversational',    prompt: 'Hello, how are you today? I hope you\'re having a wonderful day!'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "CONTENT_TRANSLATOR","model": "gpt-4o","conversationId": "CONTENT_TRANSLATOR","promptObject": {  "originalLanguage": "en",  "targetLanguage": "es",  "tone": "friendly",  "domain": "Technology & Computing",  "writingStyle": "Conversational",  "prompt": "Hello, how are you today? I hope you're having a wonderful day!"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

Loading interactive playground...

## Response Format​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/grammar-checker/grammar-checker-tag -->

Check and correct grammar in text content using various AI models through the 1min.AI API. This endpoint provides automated grammar checking and correction for improving text quality and readability.

## Available Models​

Loading available models...

## Request Parameters​

All models share the same request structure:

| Field Name | Type | Supported Value | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | GRAMMAR_CHECKER | Feature name | ✔️ |
| model | text | See available models | Model identifier | ✔️ |
| conversationId | text | GRAMMAR_CHECKER | Conversation ID | ✔️ |
| promptObject.prompt | string | This sentence have some grammar mistake that need to be fix by the AI model for better readability. | Text to check for grammar | ✔️ |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Code Example​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "GRAMMAR_CHECKER","model": "gpt-4o","conversationId": "GRAMMAR_CHECKER","promptObject": {  "prompt": "This sentence have some grammar mistake that need to be fix by the AI model for better readability."}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'GRAMMAR_CHECKER',  model: 'gpt-4o',  conversationId: 'GRAMMAR_CHECKER',  promptObject: {    prompt: 'This sentence have some grammar mistake that need to be fix by the AI model for better readability.'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "GRAMMAR_CHECKER","model": "gpt-4o","conversationId": "GRAMMAR_CHECKER","promptObject": {  "prompt": "This sentence have some grammar mistake that need to be fix by the AI model for better readability."}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

Loading interactive playground...

## Response Format​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/keyword-research/keyword-research-tag -->

The Keyword Research API helps you generate relevant keywords and their statistics for SEO and content optimization purposes. This feature supports multiple AI models to provide comprehensive keyword analysis and suggestions.

## Overview​

The Keyword Research API allows you to:

- Generate related keywords based on a seed keyword
- Get keyword statistics and metrics
- Support multiple AI models for diverse keyword suggestions
- Specify the number of keywords to generate

## Supported Models​

Loading available models...

## Common Parameters​

All Keyword Research requests share these common parameters:

| Parameter | Type | Description | Required |
| --- | --- | --- | --- |
| type | string | Must beKEYWORD_RESEARCH | ✔️ |
| model | string | Model name from supported list | ✔️ |
| conversationId | string | Must beKEYWORD_RESEARCH | ✔️ |
| promptObject.researchType | string | KEYWORD_STATISTICS,STATISTICS, orKEYWORD | ✔️ |
| promptObject.prompt | string | Seed keyword (for KEYWORD_STATISTICS and KEYWORD types) | ⚬ |
| promptObject.numberOfWord | number | Number of keywords to generate (for KEYWORD_STATISTICS and KEYWORD types) | ⚬ |
| promptObject.keywordList | string | Comma-separated keywords (for STATISTICS type only) | ⚬ |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Code Examples​

- Keyword + Statistics
- Statistics Only
- Generate Keywords
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "KEYWORD_RESEARCH","model": "gpt-4o","conversationId": "KEYWORD_RESEARCH","promptObject": {  "researchType": "KEYWORD_STATISTICS",  "prompt": "digital marketing",  "numberOfWord": 5}}'
```

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "KEYWORD_RESEARCH","model": "gpt-4o","conversationId": "KEYWORD_RESEARCH","promptObject": {  "researchType": "STATISTICS",  "keywordList": "digital marketing, SEO, content marketing"}}'
```

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "KEYWORD_RESEARCH","model": "gpt-4o","conversationId": "KEYWORD_RESEARCH","promptObject": {  "researchType": "KEYWORD",  "numberOfWord": 5,  "prompt": "digital marketing"}}'
```

```
// Generate keywords + get statisticsfetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'KEYWORD_RESEARCH',  model: 'gpt-4o',  conversationId: 'KEYWORD_RESEARCH',  promptObject: {    researchType: 'KEYWORD_STATISTICS',    prompt: 'digital marketing',    numberOfWord: 5  }})})// Get statistics onlyfetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'KEYWORD_RESEARCH',  model: 'gpt-4o',  conversationId: 'KEYWORD_RESEARCH',  promptObject: {    researchType: 'STATISTICS',    keywordList: 'digital marketing, SEO, content marketing'  }})})// Generate keywords onlyfetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'KEYWORD_RESEARCH',  model: 'gpt-4o',  conversationId: 'KEYWORD_RESEARCH',  promptObject: {    researchType: 'KEYWORD',    prompt: 'digital marketing',    numberOfWord: 5  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}# Generate keywords + get statisticskeyword_stats_data = {"type": "KEYWORD_RESEARCH", "model": "gpt-4o","conversationId": "KEYWORD_RESEARCH","promptObject": {  "researchType": "KEYWORD_STATISTICS",  "prompt": "digital marketing",  "numberOfWord": 5}}# Get statistics onlystats_only_data = {"type": "KEYWORD_RESEARCH","model": "gpt-4o", "conversationId": "KEYWORD_RESEARCH","promptObject": {  "researchType": "STATISTICS",  "keywordList": "digital marketing, SEO, content marketing"}}# Generate keywords onlykeyword_only_data = {"type": "KEYWORD_RESEARCH","model": "gpt-4o","conversationId": "KEYWORD_RESEARCH","promptObject": {  "researchType": "KEYWORD",  "prompt": "digital marketing",  "numberOfWord": 5}}response = requests.post(url, headers=headers, json=keyword_stats_data)
```

## Interactive Playground​

Try the API directly in your browser:

Loading interactive playground...

## Response Format​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-writing/rewriter/rewriter-tag -->

Rewrite text content using various AI models through the 1min.AI API. This endpoint supports multiple language models for rewriting content with specified tone and word count parameters.

## Available Models​

Loading available models...

## Request Parameters​

All models share the same request structure:

| Field Name | Type | Supported Value | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | REWRITER | Feature name | ✔️ |
| model | text | See available models | Model identifier | ✔️ |
| conversationId | text | REWRITER | Conversation ID | ✔️ |
| promptObject.tone | string | informative | Tone of rewrite | ✔️ |
| promptObject.numberOfWord | number | 10 | Number of words | ✔️ |
| promptObject.prompt | string | orange | Text to rewrite | ✔️ |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Code Example​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "REWRITER","model": "gpt-4o","conversationId": "REWRITER","promptObject": {  "tone": "informative",  "numberOfWord": 10,  "prompt": "The cat is orange"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'REWRITER',  model: 'gpt-4o',  conversationId: 'REWRITER',  promptObject: {    tone: 'informative',    numberOfWord: 10,    prompt: 'The cat is orange'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "REWRITER","model": "gpt-4o","conversationId": "REWRITER","promptObject": {  "tone": "informative",  "numberOfWord": 10,  "prompt": "The cat is orange"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

Loading interactive playground...

## Response Format​

```
{}
```

---

