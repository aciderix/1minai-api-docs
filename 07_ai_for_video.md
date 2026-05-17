# AI for Video

> Documentation générée depuis https://docs.1min.ai

---

## Table des matières

1. [Caption Generator](#caption-generator)
2. [Chat with YouTube Video Migration](#chat-with-youtube-video-migration)
3. [Hailuo AI - Image to Video](#hailuo-ai---image-to-video)
4. [Hunyuan AI - Image to Video](#hunyuan-ai---image-to-video)
5. [Image to Video](#image-to-video)
6. [Kling AI - Image to Video](#kling-ai---image-to-video)
7. [Leonardo Motion - Image to Video](#leonardo-motion---image-to-video)
8. [Luma AI - Image to Video](#luma-ai---image-to-video)
9. [Pika AI - Image to Video](#pika-ai---image-to-video)
10. [Skyreels - Image to Video](#skyreels---image-to-video)
11. [Stable Video Diffusion - Image to Video](#stable-video-diffusion---image-to-video)
12. [Veo3 Video - Image to Video](#veo3-video---image-to-video)
13. [Wanx AI - Image to Video](#wanx-ai---image-to-video)
14. [AnimateDiff - Text to Video](#animatediff---text-to-video)
15. [Hailuo AI - Text to Video](#hailuo-ai---text-to-video)
16. [Hunyuan AI - Text to Video](#hunyuan-ai---text-to-video)
17. [Kling AI - Text to Video](#kling-ai---text-to-video)
18. [Luma AI - Text to Video](#luma-ai---text-to-video)
19. [Pika AI - Text to Video](#pika-ai---text-to-video)
20. [OpenAI Sora - Text to Video](#openai-sora---text-to-video)
21. [Text to Video](#text-to-video)
22. [Tongyi - Text to Video](#tongyi---text-to-video)
23. [Veo3 Video - Text to Video](#veo3-video---text-to-video)
24. [Wanx AI - Text to Video](#wanx-ai---text-to-video)
25. [Video Face Swap](#video-face-swap)
26. [YouTube Summarizer](#youtube-summarizer)
27. [YouTube Transcriber](#youtube-transcriber)
28. [YouTube Translator](#youtube-translator)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/caption-generator/caption-generator-tag -->

Generate accurate captions, subtitles, and transcripts for video content using advanced speech recognition and AI models through the 1min.AI API. This feature converts spoken audio in videos to text with high accuracy across multiple languages and formats.

## Available Models​

Loading available models...

## Request Parameters​

All models share the same request structure:

| Field Name | Type | Supported Value | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | CAPTIONS_GENERATOR | Feature name | ✔️ |
| model | text | See available models | Model identifier | ✔️ |
| conversationId | text | CAPTIONS_GENERATOR | Conversation ID | ✔️ |
| promptObject.videoUrl | string | Asset key | Asset key | ✔️ |
| promptObject.response_format | string | Format type | Response format | ❌ |
| promptObject.timestamp_granularities | array | Granularity levels | Timestamp precision | ❌ |
| promptObject.language | string | Language code | Language for transcription | ❌ |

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
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "CAPTIONS_GENERATOR","model": "whisper-1","conversationId": "CAPTIONS_GENERATOR","promptObject": {  "videoUrl": "your-video-asset-key",  "language": "en",  "response_format": "verbose_json",  "timestamp_granularities": ["word", "segment"]}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'CAPTIONS_GENERATOR',  model: 'whisper-1',  conversationId: 'CAPTIONS_GENERATOR',  promptObject: {    videoUrl: 'your-video-asset-key',    language: 'en',    response_format: 'verbose_json',    timestamp_granularities: ['word', 'segment']  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "CAPTIONS_GENERATOR","model": "whisper-1","conversationId": "CAPTIONS_GENERATOR","promptObject": {  "videoUrl": "your-video-asset-key",  "language": "en",  "response_format": "verbose_json",  "timestamp_granularities": ["word", "segment"]}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

Loading interactive playground...

## Response Format​

```
{}
```

## Output Formats​

### SRT Format​

```
100:00:00,000 --> 00:00:03,240Welcome to this video tutorial on AI technology.200:00:03,240 --> 00:00:07,080Today we'll explore the latest developments in machine learning.
```

### WebVTT Format​

```
WEBVTT00:00:00.000 --> 00:00:03.240Welcome to this video tutorial on AI technology.00:00:03.240 --> 00:00:07.080Today we'll explore the latest developments in machine learning.
```

### Verbose JSON Format (Default)​

```
{  "task": "transcribe",  "language": "english",  "duration": 7.08,  "text": "Welcome to this video tutorial on AI technology. Today we'll explore the latest developments in machine learning.",  "segments": [    {      "id": 0,      "start": 0.0,      "end": 3.24,      "text": "Welcome to this video tutorial on AI technology.",      "words": [        {          "word": "Welcome",          "start": 0.0,          "end": 0.4        }      ]    }  ]}
```

## Supported Languages​

The Caption Generator supports 99+ languages including:

**Major Languages:**

- English, Spanish, French, German, Italian, Portuguese
- Russian, Chinese (Simplified/Traditional), Japanese, Korean
- Arabic, Hindi, Dutch, Polish, Turkish, Swedish
- Norwegian, Danish, Finnish, Hebrew, Thai, Vietnamese

**Regional Variants:**

- Portuguese (Brazil), Spanish (Latin America)
- Chinese (Simplified/Traditional)
- English (US/UK/AU variants)

## Use Cases​

- **Content Creation**: Add captions to YouTube videos, social media content
- **Accessibility**: Make video content accessible to deaf and hard-of-hearing audiences
- **Language Learning**: Generate transcripts for educational content
- **Documentation**: Convert meeting recordings to text transcripts
- **SEO Optimization**: Create searchable text content from video
- **Compliance**: Meet accessibility requirements for corporate content

## Best Practices​

1. **Audio Quality**: Ensure clear audio with minimal background noise
2. **Language Selection**: Specify the language for better accuracy when known
3. **File Formats**: Use common video formats (MP4, MOV, AVI) for best results
4. **File Size**: Keep video files under 25MB for optimal processing speed
5. **Speaker Clarity**: For multi-speaker detection, ensure speakers are distinct

## Technical Requirements​

- **Supported Video Formats**: MP4, MOV, AVI, MKV, WebM
- **Supported Audio Formats**: MP3, WAV, M4A, FLAC
- **Maximum File Size**: 25MB per file
- **Maximum Duration**: 30 minutes per video
- **Audio Quality**: Minimum 16kHz sample rate recommended

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/chat-with-youtube-video/chat-with-youtube-video-tag -->

`CHAT_WITH_YOUTUBE_VIDEO` is deprecated for new API requests. Use the [Chat with AI API](https://docs.1min.ai/docs/api/chat-with-ai-api) with `type: "UNIFY_CHAT_WITH_AI"` and include the YouTube URL directly in `promptObject.prompt`.

## Migration Map​

| Legacy | Unified Chat |
| --- | --- |
| POST /api/features | POST /api/chat-with-ai |
| type: "CHAT_WITH_YOUTUBE_VIDEO" | type: "UNIFY_CHAT_WITH_AI" |
| youtubeUrlon conversation creation | YouTube URL insidepromptObject.prompt |
| Legacy conversation typeCHAT_WITH_YOUTUBE_VIDEO | Conversation typeUNIFY_CHAT_WITH_AI |

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/image-to-video/hailuo-image-to-video -->

Transform static images into dynamic videos using Hailuo AI's advanced video generation models. Supports both v1 and v2 models with customizable duration, resolution, director mode for camera control, and live mode for real-time animation.

**Note**: Image files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before processing. The `imageUrl` parameter should contain the path returned from the Asset API upload.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | IMAGE_TO_VIDEO | Feature identifier | ✔️ |
| model | string | hailuo | AI model to use | ✔️ |
| conversationId | string | IMAGE_TO_VIDEO | Conversation context | ✔️ |
| promptObject.imageUrl | string | images/example.jpg | Source image path from Asset API upload | ✔️ |
| promptObject.taskType | string | i2v-02 | Model variant to use (see available models below) | ✔️ |
| promptObject.prompt | string | gentle waves moving | Text description of desired motion/scene | ❌ |
| promptObject.duration | number | 6 | Video duration in seconds (required for v2 models: 6 or 10) | ⚠️ |
| promptObject.resolution | number | 768 | Video resolution (required for v2 models: 768 or 1080) | ⚠️ |
| promptObject.expand_prompt | boolean | false | Automatically expand the prompt for better results | ❌ |

### Available Model Variants​

**V2 Models (Recommended - Default):**

- `i2v-02` - Image to Video v2 (default, supports duration and resolution customization)

**V1 Models:**

- `i2v-01` - Image to Video v1 (standard quality)
- `i2v-01-director` - Image to Video v1 with director mode (camera control)
- `i2v-01-live` - Image to Video v1 live mode (real-time animation)

**Note:** The combination of `1080p + 10s` is not supported. Use `1080p + 6s` or `768p + 10s` instead.

### Image Requirements​

**File formats:**

- JPG, PNG only

**Size limit:**

- Maximum: 10MB

**Dimensions:**

- Minimum: 300px (width or height)
- Maximum: 4096px (width or height)
- Aspect ratio: Must be between 2:5 and 5:2

### Text Prompt Requirements​

**Maximum length:**

- 2000 characters

**Required for:**

- `s2v-01` - Subject Reference Video
- `i2v-01-director` - Director Mode

**Optional for:**

- `i2v-01` - Standard Image to Video
- `i2v-01-live` - Live Mode
- `i2v-02` - Image to Video v2

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_VIDEO","model": "hailuo","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "imageUrl": "images/2025_12_08_08_29_30_730_cat.png",  "taskType": "i2v-02",  "prompt": "gentle waves moving",  "duration": 6,  "resolution": 768,  "expand_prompt": false}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_TO_VIDEO',  model: 'hailuo',  conversationId: 'IMAGE_TO_VIDEO',  promptObject: {    imageUrl: 'images/2025_12_08_08_29_30_730_cat.png',    taskType: 'i2v-02',    prompt: 'gentle waves moving',    duration: 6,    resolution: 768,    expand_prompt: false  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_TO_VIDEO","model": "hailuo","conversationId": "IMAGE_TO_VIDEO","promptObject": {"imageUrl": "images/2025_12_08_08_29_30_730_cat.png","taskType": "i2v-02","prompt": "gentle waves moving","duration": 6,"resolution": 768,"expand_prompt": False}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image file uploaded via Asset API. Must be JPG/PNG, 300px-4096px, aspect ratio 2:5 to 5:2, max 10MB
Describe the motion and animation you want to see in the video. Required for s2v-01 and i2v-01-director. Max 2000 characters.
Optional for v2 models (i2v-02). Default: 6
Optional for v2 models (i2v-02). Default: 768. Note: 1080p + 10s is not supported
Automatically expand the prompt for better results

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_TO_VIDEO",  "model": "hailuo",  "conversationId": "IMAGE_TO_VIDEO",  "promptObject": {    "imageUrl": "images/2025_12_08_08_29_30_730_cat.png",    "taskType": "i2v-02",    "prompt": "gentle waves moving",    "duration": 6,    "resolution": 768,    "expand_prompt": false  }}'
```

## Response​

```
{"aiRecord": {  "uuid": "73ae328e-9fa2-492a-be60-7b9b98909471",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 25491660,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-22T08:31:13.089Z",    "updatedBy": "SYSTEM"  },  "model": "hailuo",  "type": "IMAGE_TO_VIDEO",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-12-08T11:17:44.499Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "images/2025_12_08_08_29_30_730_cat.png",      "taskType": "i2v-02",      "prompt": "gentle waves moving",      "duration": 6,      "resolution": 768,      "expand_prompt": false    },    "resultObject": [      "development/videos/2025_12_08_19_17_44_499_123456.mp4"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/videos/2025_12_08_19_17_44_499_123456.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=..."}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/image-to-video/hunyuan-ai -->

Transform static images into dynamic videos using Hunyuan AI's sophisticated image-to-video generation technology with specialized modes for different creative needs.

**Note**: Image files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before processing. The `imageUrl` parameter should contain the path returned from the Asset API upload.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | IMAGE_TO_VIDEO | Feature identifier | ✔️ |
| model | string | Qubico/hunyuan | AI model to use | ✔️ |
| conversationId | string | IMAGE_TO_VIDEO | Conversation context | ✔️ |
| promptObject.imageUrl | string | images/example.jpg | Source image path from Asset API upload | ✔️ |
| promptObject.prompt | string | gentle waves moving | Text description of desired motion/scene | ✔️ |
| promptObject.taskType | string | img2video-concat | Generation mode (concat or replace) | ✔️ |
| promptObject.aspectRatio | string | 16:9 | Video aspect ratio | ✔️ |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_VIDEO","model": "Qubico/hunyuan","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",  "prompt": "A person walking through a peaceful garden with gentle movement",  "taskType": "img2video-concat",  "aspectRatio": "16:9"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_TO_VIDEO',  model: 'Qubico/hunyuan',  conversationId: 'IMAGE_TO_VIDEO',  promptObject: {    imageUrl: 'images/2025_10_22_07_10_43_846_elon-musk.jpg',    prompt: 'A person walking through a peaceful garden with gentle movement',    taskType: 'img2video-concat',    aspectRatio: '16:9'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_TO_VIDEO","model": "Qubico/hunyuan","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",  "prompt": "A person walking through a peaceful garden with gentle movement",  "taskType": "img2video-concat",  "aspectRatio": "16:9"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image file uploaded via Asset API
Describe the motion and animation you want to see in the video
Choose generation mode - Concatenation for better movement, Replacement for image adherence
Choose the aspect ratio for your video output

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_TO_VIDEO",  "model": "Qubico/hunyuan",  "conversationId": "IMAGE_TO_VIDEO",  "promptObject": {    "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",    "prompt": "A person walking through a peaceful garden with gentle movement",    "taskType": "img2video-concat",    "aspectRatio": "16:9"  }}'
```

## Response​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/image-to-video/image-to-video-tag -->

Generate videos from static images using various AI models through the 1min.AI API. This endpoint supports multiple video generation models that can animate images with different capabilities and parameters.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Authentication​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Available Models​

The Image to Video API supports the following AI models:

- **Luma AI**: High-quality video generation from images with prompt enhancement and optional second image
- **Kling**: Advanced video generation with camera controls, aspect ratio options, and negative prompts
- **Hailuo AI**: Advanced video generation with v1/v2 models, director mode, live mode, and customizable duration/resolution
- **Pika AI**: Advanced video generation with multiple task types including standard I2V, multi-image scenes (Pikascenes), keyframe interpolation (Pikaframes), and special effects (Pikaffects)

## Common Parameters​

All models share the same base request structure:

- `type`: Always `IMAGE_TO_VIDEO`
- `model`: The specific AI model to use
- `promptObject`: Contains the video generation parameters (varies by model)

## Response​

All models return an empty JSON object:

```
{}
```

## Model-Specific Documentation​

Choose a model below to see detailed documentation and examples:

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/image-to-video/kling-ai -->

Transform static images into dynamic videos using Kling AI's sophisticated image-to-video generation technology with extensive customization options including multiple aspect ratios, quality modes, and advanced generation controls.

**Note**: Image files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before processing. The `imageUrl` parameter should contain the path returned from the Asset API upload.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | IMAGE_TO_VIDEO | Feature identifier | ✔️ |
| model | string | kling | AI model to use | ✔️ |
| conversationId | string | IMAGE_TO_VIDEO | Conversation context | ❌ |
| promptObject.imageUrl | string | images/example.jpg | Source image path from Asset API upload | ✔️ |
| promptObject.prompt | string | gentle waves moving | Text description of desired motion/scene | ❌ |
| promptObject.duration | number | 5 | Duration of video in seconds (5 or 10) | ✔️ |
| promptObject.aspect_ratio | string | 16:9 | Video aspect ratio (16:9, 9:16, 1:1) | ✔️ |
| promptObject.mode | string | std | Quality mode (std or pro). Note: Version 2.0 and 2.5 only support pro mode | ✔️ |
| promptObject.version | string | 2.0 | Model version (1.0, 1.5, 1.6, 2.0, 2.1, 2.1-master, 2.5) | ✔️ |
| promptObject.cfg_scale | number | 0.5 | CFG scale for generation control (0-1) | ❌ |
| promptObject.negative_prompt | string | people, buildings | What not to include in the video | ❌ |
| promptObject.camera_control_type | string | default | Camera movement type (not available for version 1.5) | ❌ |
| promptObject.camera_control_value | number | 0 | Camera control intensity (-10 to 10, requires camera_control_type other than 'default') | ❌ |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_VIDEO","model": "kling","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",  "prompt": "gentle waves rolling on a peaceful beach with soft sunlight",  "duration": 5,  "aspect_ratio": "16:9",  "mode": "pro",  "version": "2.0",  "cfg_scale": 0.5,  "negative_prompt": "people, buildings"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_TO_VIDEO',  model: 'kling',  conversationId: 'IMAGE_TO_VIDEO',  promptObject: {    imageUrl: 'images/2025_10_22_07_10_43_846_elon-musk.jpg',    prompt: 'gentle waves rolling on a peaceful beach with soft sunlight',    duration: 5,    aspect_ratio: '16:9',    mode: 'pro',    version: '2.0',    cfg_scale: 0.5,    negative_prompt: 'people, buildings'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_TO_VIDEO","model": "kling","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",  "prompt": "gentle waves rolling on a peaceful beach with soft sunlight",  "duration": 5,  "aspect_ratio": "16:9",  "mode": "pro",  "version": "2.0",  "cfg_scale": 0.5,  "negative_prompt": "people, buildings"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image file uploaded via Asset API
Choose the duration for your generated video
Choose the aspect ratio for your video output
Select quality mode - Professional offers more control options
Select the Kling AI model version for video generation
Controls how closely the generation follows the prompt (0-1, higher values = stricter adherence)
Describe elements you want to avoid in the generated video
Camera movement intensity

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_TO_VIDEO",  "model": "kling",  "conversationId": "IMAGE_TO_VIDEO",  "promptObject": {    "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",    "prompt": "gentle waves rolling on a peaceful beach with soft sunlight",    "duration": 5,    "aspect_ratio": "16:9",    "mode": "pro",    "version": "2.0",    "cfg_scale": 0.5,    "negative_prompt": "people, buildings"  }}'
```

## Response​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/image-to-video/leonardo-motion -->

Bring static images to life using Leonardo AI's Motion technology, designed to add realistic movement and animation to your images with simple yet powerful motion control.

**Note**: Image files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before processing. The `imageUrl` parameter should contain the path returned from the Asset API upload.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | IMAGE_TO_VIDEO | Feature identifier | ✔️ |
| model | string | leonardo-motion | AI model to use | ✔️ |
| conversationId | string | IMAGE_TO_VIDEO | Conversation context | ✔️ |
| promptObject.imageUrl | string | images/example.jpg | Source image path from Asset API upload | ✔️ |
| promptObject.motion_strength | number | 7 | Motion intensity level (1-10) | ✔️ |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_VIDEO","model": "leonardo-motion","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",  "motion_strength": 7}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_TO_VIDEO',  model: 'leonardo-motion',  conversationId: 'IMAGE_TO_VIDEO',  promptObject: {    imageUrl: 'images/2025_10_22_07_10_43_846_elon-musk.jpg',    motion_strength: 7  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_TO_VIDEO","model": "leonardo-motion","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",  "motion_strength": 7}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image file uploaded via Asset API
Controls the amount of movement added to the image (1-10, higher values = more motion)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_TO_VIDEO",  "model": "leonardo-motion",  "conversationId": "IMAGE_TO_VIDEO",  "promptObject": {    "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",    "motion_strength": 7  }}'
```

## Response​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/image-to-video/luma-ai -->

Generate high-quality videos from images using Luma AI's Dream Machine model. Transform static images into dynamic videos with customizable motion and prompt enhancement capabilities.

**Note**: Image files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before processing. The `imageUrl` parameter should contain the path returned from the Asset API upload.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | IMAGE_TO_VIDEO | Feature identifier | ✔️ |
| model | string | luma | AI provider (must be "luma") | ✔️ |
| promptObject.imageUrl | string | images/example.jpg | Source image path from Asset API upload | ✔️ |
| promptObject.prompt | string | gentle waves moving | Text description of desired motion/scene | ✔️ |
| promptObject.modelName | string | ray-v2 | AI model to use (ray-v2) | ✔️ |
| promptObject.duration | string | 5s | Length of video (5s or 10s) | ✔️ |
| promptObject.aspectRatio | string | 16:9 | Video aspect ratio (1:1, 16:9, 9:16, 4:3, 3:4, 21:9, 9:21) | ❌ |
| promptObject.resolution | string | 720p | Video resolution (720p or 1080p) | ❌ |
| promptObject.loop | boolean | false | Enable video looping | ❌ |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_VIDEO","model": "luma","promptObject": {  "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",  "prompt": "gentle waves moving across a serene lake with soft sunlight",  "modelName": "ray-v2",  "duration": "5s",  "aspectRatio": "16:9",  "resolution": "720p",  "loop": false}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_TO_VIDEO',  model: 'luma',  promptObject: {    imageUrl: 'images/2025_10_22_07_10_43_846_elon-musk.jpg',    prompt: 'gentle waves moving across a serene lake with soft sunlight',    modelName: 'ray-v2',    duration: '5s',    aspectRatio: '16:9',    resolution: '720p',    loop: false  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_TO_VIDEO","model": "luma","promptObject": {  "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",  "prompt": "gentle waves moving across a serene lake with soft sunlight",  "modelName": "ray-v2",  "duration": "5s",  "aspectRatio": "16:9",  "resolution": "720p",  "loop": False}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image file uploaded via Asset API
Describe the motion and animation you want to see in the video
Choose the duration for your generated video
Choose the aspect ratio for your video
Choose the resolution for your video
Enable seamless video looping

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_TO_VIDEO",  "model": "luma",  "promptObject": {    "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",    "prompt": "gentle waves moving across a serene lake with soft sunlight",    "modelName": "ray-v2",    "duration": "5s",    "aspectRatio": "16:9",    "resolution": "720p",    "loop": false  }}'
```

## Response​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/image-to-video/pika-ai-image-to-video -->

Transform static images into dynamic videos using Pika AI's advanced video generation technology. Supports multiple task types including standard image-to-video conversion, multi-image scene building, keyframe interpolation, and special effects.

**Note**: Image files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before processing. The `imageUrl` or `imageUrls` parameter should contain the path(s) returned from the Asset API upload.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | IMAGE_TO_VIDEO | Feature identifier | ✔️ |
| model | string | pika | AI model to use | ✔️ |
| conversationId | string | IMAGE_TO_VIDEO | Conversation context | ✔️ |
| promptObject.task_type | string | pika-v2.2 | Task type variant (see available task types below) | ✔️ |
| promptObject.imageUrl | string | images/example.jpg | Source image path (for standard I2V and Pikaffects) | ⚠️ |
| promptObject.imageUrls | array | ["img1.jpg", "img2.jpg"] | Source image paths array (for Pikascenes and Pikaframes) | ⚠️ |
| promptObject.prompt | string | gentle waves moving | Text description of desired motion/scene | ⚠️ |
| promptObject.negative_prompt | string | blurry, low quality | What not to include in the video | ❌ |
| promptObject.resolution | string | 720p | Video resolution (720p or 1080p) | ❌ |
| promptObject.duration | number | 5 | Video duration in seconds (5 or 10) | ❌ |
| promptObject.aspect_ratio | string | 16:9 | Video aspect ratio (for Pikascenes only) | ❌ |
| promptObject.seed | number | 12345 | Random seed for reproducible results | ❌ |
| promptObject.pikaffect | string | fire | Effect type for Pikaffects (see available effects below) | ⚠️ |
| promptObject.transitions | array | [{duration: 5, prompt: ""}] | Transition configs for Pikaframes (array length = imageUrls.length - 1) | ❌ |
| promptObject.ingredients_mode | string | precise | Mode for Pikascenes (precise or creative) | ❌ |

### Available Task Types​

**Standard Image-to-Video:**

- `pika-v2.2` - Premium quality with dynamic pricing based on duration and resolution

**Multi-Image Features:**

- `pika-v2.2-pikascenes` - Combine multiple images (1-5) into cohesive video scenes
- `pika-v2.2-pikaframes` - Keyframe interpolation between multiple images (2-5) with customizable transitions

**Special Effects:**

- `pika-v1.5-pikaffects` - Apply special effects to single images

### Task Type Requirements​

**Standard I2V (pika-v2.2):**

- `imageUrl` (required) - Single source image
- `prompt` (required) - Motion description
- `resolution` (optional) - 720p or 1080p (default: 720p)
- `duration` (optional) - 5 or 10 seconds (default: 5)
- `negative_prompt` (optional)
- `seed` (optional)

**Pikascenes (pika-v2.2-pikascenes):**

- `imageUrls` (required) - Array of 1-5 image paths
- `prompt` (required) - Scene description
- `resolution` (optional) - 720p or 1080p
- `duration` (optional) - 5 or 10 seconds
- `aspect_ratio` (optional) - 16:9, 9:16, 1:1, 4:5, 5:4, 3:2, 2:3
- `ingredients_mode` (optional) - "precise" or "creative"
- `negative_prompt` (optional)
- `seed` (optional)

**Pikaframes (pika-v2.2-pikaframes):**

- `imageUrls` (required) - Array of 2-5 image paths
- `prompt` (optional) - Overall animation description
- `transitions` (optional) - Array of transition configs (length = imageUrls.length - 1) 
Each transition:{duration?: number (1-25), prompt?: string}
- `resolution` (optional) - 720p or 1080p
- `negative_prompt` (optional)
- `seed` (optional)

**Pikaffects (pika-v1.5-pikaffects):**

- `imageUrl` (required) - Single source image
- `pikaffect` (required) - Effect type (see available effects below)
- `prompt` (optional) - Additional description
- `negative_prompt` (optional)
- `seed` (optional)

### Available Pikaffect Types​

- `Cake-ify` - Transform into cake
- `Crumble` - Crumble effect
- `Crush` - Crush effect
- `Decapitate` - Decapitation effect
- `Deflate` - Deflation effect
- `Dissolve` - Dissolution effect
- `Explode` - Explosion effect
- `Eye-pop` - Eye popping effect
- `Inflate` - Inflation effect
- `Levitate` - Levitation effect
- `Melt` - Melting effect
- `Peel` - Peeling effect
- `Poke` - Poking effect
- `Squish` - Squishing effect
- `Ta-da` - Ta-da reveal effect
- `Tear` - Tearing effect

### Supported Resolutions​

- `720p` - Standard definition (default)
- `1080p` - High definition

### Supported Durations​

- `5` - 5 seconds (default)
- `10` - 10 seconds

**Note**: For `pika-v2.2` and `pika-v2.2-pikascenes`, pricing varies based on duration and resolution combination.

## Code Examples​

- Standard I2V (cURL)
- Pikascenes (cURL)
- Pikaframes (cURL)
- Pikaffects (cURL)
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_VIDEO","model": "pika","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "task_type": "pika-v2.2",  "imageUrl": "images/2025_12_22_09_25_47_856_example.jpg",  "prompt": "gentle waves moving",  "resolution": "720p",  "duration": 5,  "negative_prompt": "blurry, low quality"}}'
```

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_VIDEO","model": "pika","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "task_type": "pika-v2.2-pikascenes",  "imageUrls": [    "images/image1.jpg",    "images/image2.jpg",    "images/image3.jpg"  ],  "prompt": "A cinematic scene transitioning through different moments",  "resolution": "1080p",  "duration": 10,  "aspect_ratio": "16:9",  "ingredients_mode": "precise"}}'
```

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_VIDEO","model": "pika","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "task_type": "pika-v2.2-pikaframes",  "imageUrls": [    "images/frame1.jpg",    "images/frame2.jpg",    "images/frame3.jpg"  ],  "transitions": [    {"duration": 5, "prompt": "smooth fade"},    {"duration": 8, "prompt": "quick transition"}  ],  "resolution": "720p",  "prompt": "Smooth transitions between keyframes"}}'
```

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_VIDEO","model": "pika","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "task_type": "pika-v1.5-pikaffects",  "imageUrl": "images/example.jpg",  "pikaffect": "Explode",  "prompt": "Intense explosion surrounding the subject"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_TO_VIDEO',  model: 'pika',  conversationId: 'IMAGE_TO_VIDEO',  promptObject: {    task_type: 'pika-v2.2',    imageUrl: 'images/2025_12_22_09_25_47_856_example.jpg',    prompt: 'gentle waves moving',    resolution: '720p',    duration: 5,    negative_prompt: 'blurry, low quality'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_TO_VIDEO","model": "pika","conversationId": "IMAGE_TO_VIDEO","promptObject": {"task_type": "pika-v2.2","imageUrl": "images/2025_12_22_09_25_47_856_example.jpg","prompt": "gentle waves moving","resolution": "720p","duration": 5,"negative_prompt": "blurry, low quality"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Choose the Pika task type variant
Path to the source image file uploaded via Asset API (for standard I2V and Pikaffects)
Describe the motion, scene, or animation you want to see in the video
Video output resolution
Video duration in seconds
Describe elements you want to avoid in the generated video

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_TO_VIDEO",  "model": "pika",  "conversationId": "IMAGE_TO_VIDEO",  "promptObject": {    "task_type": "pika-v2.2",    "imageUrl": "images/2025_12_22_09_25_47_856_example.jpg",    "prompt": "gentle waves moving",    "resolution": "720p",    "duration": 5,    "negative_prompt": "blurry, low quality"  }}'
```

## Response​

```
{"aiRecord": {  "uuid": "73ae328e-9fa2-492a-be60-7b9b98909471",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "model": "pika",  "type": "IMAGE_TO_VIDEO",  "status": "SUCCESS",  "createdAt": "2025-12-22T11:17:44.499Z",  "aiRecordDetail": {    "promptObject": {      "task_type": "pika-v2.2",      "imageUrl": "images/2025_12_22_09_25_47_856_example.jpg",      "prompt": "gentle waves moving",      "resolution": "720p",      "duration": 5,      "negative_prompt": "blurry, low quality"    },    "resultObject": [      "development/videos/2025_12_22_19_17_44_499_123456.mp4"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/videos/2025_12_22_19_17_44_499_123456.mp4?X-Amz-Algorithm=..."}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/image-to-video/skyreels-image-to-video -->

Transform static images into high-quality videos using Skyreels AI. This model is specially trained for **human-centric video generation**, offering realistic output with customizable control.

**Note**: Image files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before processing. The `imageUrl` parameter should contain the path returned from the Asset API upload.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | IMAGE_TO_VIDEO | Feature identifier | ✔️ |
| model | string | Qubico/skyreels | AI model to use | ✔️ |
| conversationId | string | IMAGE_TO_VIDEO | Conversation context | ✔️ |
| promptObject.imageUrl | string | images/example.jpg | Source image path from Asset API upload | ✔️ |
| promptObject.prompt | string | gentle breeze | Text description of the video | ✔️ |
| promptObject.negative_prompt | string | distortion, blurry | Elements to avoid in the generated video | ❌ |
| promptObject.aspect_ratio | string | 16:9 | Aspect ratio of output video (16:9, 9:16, 1:1) | ⚠️ |
| promptObject.guidance_scale | number | 3.5 | Controls prompt adherence (0-10) | ❌ |

### Image Requirements​

**File formats:**

- JPG, PNG, WEBP

**Size limit:**

- Maximum: 10MB

### Aspect Ratio Options​

- `16:9` (Landscape - Default)
- `9:16` (Portrait)
- `1:1` (Square)

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_VIDEO","model": "Qubico/skyreels","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "imageUrl": "images/2026_01_07_11_03_42_748_girl.png",  "prompt": "FPS-24, a cinematic close-up of a young woman with long dark hair. She is sitting in a sunlit cafe, wearing a simple linen shirt. As she looks out the window, a soft breeze gently moves her hair and the sheer curtains in the background. She slowly turns her head towards the camera with a subtle, graceful smile. Ultra-realistic, high detail, shallow depth of field, warm morning light.",  "negative_prompt": "distortion, blurry, morphed, chaotic movement",  "aspect_ratio": "16:9",  "guidance_scale": 3.5}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_TO_VIDEO',  model: 'Qubico/skyreels',  conversationId: 'IMAGE_TO_VIDEO',  promptObject: {    imageUrl: 'images/2026_01_07_11_03_42_748_girl.png',    prompt: 'FPS-24, a cinematic close-up of a young woman with long dark hair. She is sitting in a sunlit cafe, wearing a simple linen shirt. As she looks out the window, a soft breeze gently moves her hair and the sheer curtains in the background. She slowly turns her head towards the camera with a subtle, graceful smile. Ultra-realistic, high detail, shallow depth of field, warm morning light.',    negative_prompt: 'distortion, blurry, morphed, chaotic movement',    aspect_ratio: '16:9',    guidance_scale: 3.5  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_TO_VIDEO","model": "Qubico/skyreels","conversationId": "IMAGE_TO_VIDEO","promptObject": {"imageUrl": "images/2026_01_07_11_03_42_748_girl.png","prompt": "FPS-24, a cinematic close-up of a young woman with long dark hair. She is sitting in a sunlit cafe, wearing a simple linen shirt. As she looks out the window, a soft breeze gently moves her hair and the sheer curtains in the background. She slowly turns her head towards the camera with a subtle, graceful smile. Ultra-realistic, high detail, shallow depth of field, warm morning light.","negative_prompt": "distortion, blurry, morphed, chaotic movement","aspect_ratio": "16:9","guidance_scale": 3.5}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image file uploaded via Asset API.
Text description of the video generation.
Things to avoid in the generated video.
Default: 16:9
Controls prompt adherence (0-10). Default: 3.5

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_TO_VIDEO",  "model": "Qubico/skyreels",  "conversationId": "IMAGE_TO_VIDEO",  "promptObject": {    "imageUrl": "images/2026_01_07_11_03_42_748_girl.png",    "prompt": "FPS-24, a cinematic close-up of a young woman with long dark hair. She is sitting in a sunlit cafe, wearing a simple linen shirt. As she looks out the window, a soft breeze gently moves her hair and the sheer curtains in the background. She slowly turns her head towards the camera with a subtle, graceful smile. Ultra-realistic, high detail, shallow depth of field, warm morning light.",    "negative_prompt": "distortion, blurry, morphed, chaotic movement",    "aspect_ratio": "16:9",    "guidance_scale": 3.5  }}'
```

## Response​

```
{"aiRecord": {  "uuid": "record-uuid",  "userId": "user-uuid",  "teamId": "team-uuid",  "model": "Qubico/skyreels",  "type": "IMAGE_TO_VIDEO",  "status": "SUCCESS",  "createdAt": "2026-01-02T12:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "images/2026_01_07_11_03_42_748_girl.png",      "prompt": "FPS-24, a cinematic close-up of a young woman with long dark hair. She is sitting in a sunlit cafe, wearing a simple linen shirt. As she looks out the window, a soft breeze gently moves her hair and the sheer curtains in the background. She slowly turns her head towards the camera with a subtle, graceful smile. Ultra-realistic, high detail, shallow depth of field, warm morning light.",      "aspect_ratio": "16:9"    },    "resultObject": [      "development/videos/generated_video.mp4"    ],    "responseObject": {}  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/..."}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/image-to-video/stable-video-diffusion -->

Generate high-quality videos from static images using StabilityAI's Stable Video Diffusion model with precise control over generation parameters and reproducible results.

**Note**: Image files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before processing. The `imageUrl` parameter should contain the path returned from the Asset API upload.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | IMAGE_TO_VIDEO | Feature identifier | ✔️ |
| model | string | stable-video-diffusion | AI model to use | ✔️ |
| conversationId | string | IMAGE_TO_VIDEO | Conversation context | ✔️ |
| promptObject.imageUrl | string | images/example.jpg | Source image path from Asset API upload | ✔️ |
| promptObject.seed | number | 12345 | Random seed for reproducible generation | ✔️ |
| promptObject.cfg_scale | number | 2.5 | Controls adherence to input image (0-10) | ✔️ |
| promptObject.motion_bucket_id | number | 127 | Controls amount of motion (1-255) | ✔️ |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_VIDEO","model": "stable-video-diffusion","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",  "seed": 42,  "cfg_scale": 2.5,  "motion_bucket_id": 127}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_TO_VIDEO',  model: 'stable-video-diffusion',  conversationId: 'IMAGE_TO_VIDEO',  promptObject: {    imageUrl: 'images/2025_10_22_07_10_43_846_elon-musk.jpg',    seed: 42,    cfg_scale: 2.5,    motion_bucket_id: 127  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_TO_VIDEO","model": "stable-video-diffusion","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",  "seed": 42,  "cfg_scale": 2.5,  "motion_bucket_id": 127}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image file uploaded via Asset API
Random seed for reproducible generation (0-4294967295)
Controls how closely the model follows the input image (0-10, higher values = stricter adherence)
Controls the amount of motion in the generated video (1-255, higher values = more motion)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_TO_VIDEO",  "model": "stable-video-diffusion",  "conversationId": "IMAGE_TO_VIDEO",  "promptObject": {    "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",    "seed": 42,    "cfg_scale": 2.5,    "motion_bucket_id": 127  }}'
```

## Response​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/image-to-video/veo3 -->

Transform static images into dynamic videos using Google's advanced Veo3 video generation model with comprehensive control over video quality, duration, and audio generation.

**Note**: Image files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before processing. The `imageUrl` parameter should contain the path returned from the Asset API upload.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | IMAGE_TO_VIDEO | Feature identifier | ✔️ |
| model | string | veo3 | AI model to use | ✔️ |
| conversationId | string | IMAGE_TO_VIDEO | Conversation context | ✔️ |
| promptObject.imageUrl | string | images/example.jpg | Source image path from Asset API upload | ✔️ |
| promptObject.prompt | string | gentle waves moving | Text description of desired motion/scene | ✔️ |
| promptObject.task_type | string | veo3-video | Model variant to use (see available task types below) | ❌ |
| promptObject.generate_audio | boolean | true | Generate audio for the video | ❌ |
| promptObject.aspect_ratio | string | 16:9 | Video aspect ratio | ❌ |
| promptObject.veo3_duration | string | 8s | Video duration | ❌ |
| promptObject.resolution | string | 1080p | Video resolution quality | ❌ |
| promptObject.tail_image_url | string | images/end.jpg | End frame image for keyframe control | ❌ |
| promptObject.reference_image_urls | string[] | ["images/ref1.jpg"] | Reference images for style (max 3, only with 8s & 16:9) | ❌ |

### Parameter Options​

**task_type** (Model Variants):

- `veo3-video` - Standard quality Veo3 (default)
- `veo3-video-fast` - Fast generation mode (lower quality, faster processing)
- `veo3.1-video` - Veo3.1 model for enhanced quality
- `veo3.1-video-fast` - Veo3.1 fast mode

**aspect_ratio**:

- `16:9` - Widescreen format (default)
- `9:16` - Vertical format
- `1:1` - Square format

**veo3_duration**:

- `8s` - 8 second video (default)

**resolution**:

- `720p` - HD quality (1280x720)
- `1080p` - Full HD quality (1920x1080, default)

**tail_image_url**:

- End frame image for keyframe control (image-to-video transition)
- Cannot be used together with `reference_image_urls`

**reference_image_urls**:

- Array of up to 3 image URLs for style/content reference
- Only supported when duration is `8s` and aspect_ratio is `16:9`
- Cannot be used together with `tail_image_url`
- Images must be uploaded via Asset API first
| promptObject.tail_image_url | string | images/end.jpg | End frame image for keyframe control | ❌ |
| promptObject.reference_image_urls | string[] | ["images/ref1.jpg"] | Reference images for style (max 3, only with 8s & 16:9) | ❌ |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_VIDEO","model": "veo3-video","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "imageUrl": "images/2025_10_22_08_29_30_730_cat.png",  "task_type": "veo3-video",  "generate_audio": true,  "aspect_ratio": "16:9",  "veo3_duration": "8s",  "resolution": "1080p",  "prompt": "hello"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_TO_VIDEO',  model: 'veo3-video',  conversationId: 'IMAGE_TO_VIDEO',  promptObject: {    imageUrl: 'images/2025_10_22_08_29_30_730_cat.png',    task_type: 'veo3-video',    generate_audio: true,    aspect_ratio: '16:9',    veo3_duration: '8s',    resolution: '1080p',    prompt: 'hello'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_TO_VIDEO","model": "veo3-video","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "imageUrl": "images/2025_10_22_08_29_30_730_cat.png",  "task_type": "veo3-video",  "generate_audio": True,  "aspect_ratio": "16:9",  "veo3_duration": "8s",  "resolution": "1080p",  "prompt": "hello"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image file uploaded via Asset API
Describe the motion and animation you want to see in the video
Choose model variant - Standard for quality, Fast for speed, 3.1 for latest features
Generate accompanying audio for the video
Choose the aspect ratio for your video output
Choose the duration for your generated video
Choose the video resolution quality
Path to end frame image for keyframe control (uploaded via Asset API)
Comma-separated image URLs for reference (max 3, only with 8s & 16:9)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_TO_VIDEO",  "model": "veo3-video",  "conversationId": "IMAGE_TO_VIDEO",  "promptObject": {    "imageUrl": "images/2025_10_22_08_29_30_730_cat.png",    "task_type": "veo3-video",    "generate_audio": true,    "aspect_ratio": "16:9",    "veo3_duration": "8s",    "resolution": "1080p",    "prompt": "hello"  }}'
```

## Response​

```
{"aiRecord": {  "uuid": "73ae328e-9fa2-492a-be60-7b9b98909471",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 25491660,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-22T08:31:13.089Z",    "updatedBy": "SYSTEM"  },  "model": "veo3-video",  "type": "IMAGE_TO_VIDEO",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-22T08:36:21.976Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "hello",      "imageUrl": "images/2025_10_22_08_29_30_730_cat.png",      "fast_mode": true,      "resolution": "1080p",      "aspect_ratio": "16:9",      "veo3_duration": "8s",      "generate_audio": true    },    "resultObject": [      "development/videos/2025_10_22_15_39_03_377_651521.mp4"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/videos/2025_10_22_15_39_03_377_651521.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251022%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251022T083909Z&X-Amz-Expires=604800&X-Amz-Signature=d35bc5d4b8fc4b383b1029b4a730315a69a86b18c077e8f1c459f91fa2584f21&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/image-to-video/wanx-ai -->

Transform static images into dynamic videos using Wanx AI's sophisticated image-to-video generation technology with multiple model variants and LoRA customization options.

**Note**: Image files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before processing. The `imageUrl` parameter should contain the path returned from the Asset API upload.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | IMAGE_TO_VIDEO | Feature identifier | ✔️ |
| model | string | Qubico/wanx | AI model to use | ✔️ |
| conversationId | string | IMAGE_TO_VIDEO | Conversation context | ✔️ |
| promptObject.taskType | string | img2video-14b | Model variant (14b, 14b-lora, 14b-keyframe, wan22) | ✔️ |
| promptObject.imageUrl | string | images/example.jpg | Source image path from Asset API upload | ✔️ |
| promptObject.prompt | string | gentle waves moving | Text description of desired motion/scene | ❌ |
| promptObject.aspectRatio | string | 16:9 | Video aspect ratio | ✔️ |
| promptObject.negativePrompt | string | blurry, low quality | What not to include in the video | ❌ |
| promptObject.imageTailUrl | string | images/end-frame.jpg | End frame image for keyframe mode (14b-keyframe only) | ❌ |
| promptObject.loraType | string | rotation-effect | LoRA effect type for LoRA models (14b-lora only) | ❌ |
| promptObject.loraStrength | number | 0.8 | LoRA effect strength (0.1-1.0) for LoRA models | ❌ |

### Available Model Variants​

- `img2video-14b` - Standard 14B model for general image-to-video generation
- `img2video-14b-lora` - 14B model with LoRA effects for stylized animations
- `img2video-14b-keyframe` - 14B model with keyframe control (requires start and end images)
- `wan22-img2video-14b` - Image to Video with Wan 2.2 model

### Supported Aspect Ratios​

- `16:9` - Widescreen format
- `9:16` - Vertical/mobile format
- `1:1` - Square format

### LoRA Effect Types (for img2video-14b-lora)​

- `rotation-effect` - Rotation animation effect
- `live-wallpaper` - Live wallpaper animation
- `squish-effect` - Squishing animation
- `cakeify-effect` - Cake transformation effect
- `pixel-art` - Pixel art style animation
- `super-saiyan-effect` - Super Saiyan transformation
- `inflate-effect` - Inflation effect
- `deflate-effect` - Deflation effect
- `crush-effect` - Crushing effect
- `particalize-effect` - Particle explosion effect
- `nsfw-general` - General NSFW effects
- `nsfw-bouncing-boobs` - NSFW bouncing effects
- `nsfw-undress` - NSFW undressing effects
- `nsfw-pov-blowjob` - NSFW POV effects
- `nsfw-pov-titfuck` - NSFW POV effects
- `nsfw-pov-missionary` - NSFW POV effects
- `nsfw-pov-doggy` - NSFW POV effects

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_VIDEO","model": "Qubico/wanx","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "taskType": "img2video-14b",  "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",  "prompt": "Gentle wind blowing through tall grass in a meadow at sunset",  "aspectRatio": "16:9",  "negativePrompt": "blurry, low quality, static"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_TO_VIDEO',  model: 'Qubico/wanx',  conversationId: 'IMAGE_TO_VIDEO',  promptObject: {    taskType: 'img2video-14b',    imageUrl: 'images/2025_10_22_07_10_43_846_elon-musk.jpg',    prompt: 'Gentle wind blowing through tall grass in a meadow at sunset',    aspectRatio: '16:9',    negativePrompt: 'blurry, low quality, static'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_TO_VIDEO","model": "Qubico/wanx","conversationId": "IMAGE_TO_VIDEO","promptObject": {  "taskType": "img2video-14b",  "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",  "prompt": "Gentle wind blowing through tall grass in a meadow at sunset",  "aspectRatio": "16:9",  "negativePrompt": "blurry, low quality, static"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Choose model variant - Standard for general use, LoRA for effects, Keyframe for control, Wan22 for latest model
Path to the source image file uploaded via Asset API
Describe the motion and animation you want to see in the video
Choose the aspect ratio for your video output
Describe elements you want to avoid in the generated video

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_TO_VIDEO",  "model": "Qubico/wanx",  "conversationId": "IMAGE_TO_VIDEO",  "promptObject": {    "taskType": "img2video-14b",    "imageUrl": "images/2025_10_22_07_10_43_846_elon-musk.jpg",    "prompt": "Gentle wind blowing through tall grass in a meadow at sunset",    "aspectRatio": "16:9",    "negativePrompt": "blurry, low quality, static"  }}'
```

## Response​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/text-to-video/animate-diff-text-to-video -->

Generate stylized animated videos from text descriptions using StabilityAI's AnimateDiff model. Features custom art styles, motion modules, and advanced diffusion controls for creative video generation.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | TEXT_TO_VIDEO | Feature identifier | ✔️ |
| model | string | lucataco/animate-diff:beecf59c4aee8d81bf04f0381033dfa10dc16e845b4ae00d281e2fa377e48a9f | AI model to use | ✔️ |
| conversationId | string | TEXT_TO_VIDEO | Conversation context | ✔️ |
| promptObject.prompt | string | mystical forest scene | Text description of the video | ✔️ |
| promptObject.path | string | toonyou_beta3.safetensors | Art style model | ✔️ |
| promptObject.n_prompt | string | blurry, low quality | Negative prompt (what to avoid) | ❌ |

### Advanced Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| promptObject.motion_module | string | mm_sd_v15_v2 | Motion module version | ❌ |
| promptObject.steps | number | 25 | Inference steps (1-100) | ❌ |
| promptObject.guidance_scale | number | 7.5 | CFG scale (1-10) | ❌ |
| promptObject.seed | number | 0 | Random seed (0-2147483647) | ❌ |

### Available Art Styles​

- `toonyou_beta3.safetensors` - Cartoon - ToonYou Beta 6
- `rcnzCartoon3d_v10.safetensors` - Cartoon - RCNZ Cartoon 3D v1.0
- `majicmixRealistic_v5Preview.safetensors` - Realistic - MajicMIX Realistic v5
- `realisticVisionV40_v20Novae.safetensors` - Realistic - Realistic Vision v2.0
- `lyriel_v16.safetensors` - Artistic - Lyriel v1.6

### Motion Module Versions​

- `mm_sd_v14` - Version 1.4
- `mm_sd_v15` - Version 1.5
- `mm_sd_v15_v2` - Version 1.5.2 (Recommended)

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "TEXT_TO_VIDEO","model": "lucataco/animate-diff:beecf59c4aee8d81bf04f0381033dfa10dc16e845b4ae00d281e2fa377e48a9f","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "mystical forest with glowing fireflies and ancient trees",  "path": "toonyou_beta3.safetensors",  "n_prompt": "blurry, low quality, distorted",  "guidance_scale": 7.5,  "motion_module": "mm_sd_v15_v2",  "seed": 0,  "steps": 25}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'TEXT_TO_VIDEO',  model: 'lucataco/animate-diff:beecf59c4aee8d81bf04f0381033dfa10dc16e845b4ae00d281e2fa377e48a9f',  conversationId: 'TEXT_TO_VIDEO',  promptObject: {    prompt: 'mystical forest with glowing fireflies and ancient trees',    path: 'toonyou_beta3.safetensors',    n_prompt: 'blurry, low quality, distorted',    guidance_scale: 7.5,    motion_module: 'mm_sd_v15_v2',    seed: 0,    steps: 25  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "TEXT_TO_VIDEO","model": "lucataco/animate-diff:beecf59c4aee8d81bf04f0381033dfa10dc16e845b4ae00d281e2fa377e48a9f","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "mystical forest with glowing fireflies and ancient trees",  "path": "toonyou_beta3.safetensors",  "n_prompt": "blurry, low quality, distorted",  "guidance_scale": 7.5,  "motion_module": "mm_sd_v15_v2",  "seed": 0,  "steps": 25}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Number of denoising steps
Controls adherence to prompt
Random seed for reproducible results

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_VIDEO",  "model": "lucataco/animate-diff:beecf59c4aee8d81bf04f0381033dfa10dc16e845b4ae00d281e2fa377e48a9f",  "conversationId": "TEXT_TO_VIDEO",  "promptObject": {    "prompt": "mystical forest with glowing fireflies and ancient trees",    "path": "toonyou_beta3.safetensors",    "n_prompt": "",    "motion_module": "mm_sd_v15_v2",    "steps": 25,    "guidance_scale": 7.5,    "seed": 0  }}'
```

## Response​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/text-to-video/hailuo-text-to-video -->

Generate high-quality videos from text descriptions using Hailuo AI's advanced video generation models. Supports both v1 and v2 models with customizable duration, resolution, and director mode for camera control.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | TEXT_TO_VIDEO | Feature identifier | ✔️ |
| model | string | hailuo | AI model to use | ✔️ |
| conversationId | string | TEXT_TO_VIDEO | Conversation context | ✔️ |
| promptObject.prompt | string | a peaceful garden scene | Text description of the video | ✔️ |
| promptObject.taskType | string | t2v-02 | Model variant to use (see available models below) | ✔️ |
| promptObject.duration | number | 6 | Video duration in seconds (required for v2 models: 6 or 10) | ⚠️ |
| promptObject.resolution | number | 768 | Video resolution (required for v2 models: 768 or 1080) | ⚠️ |
| promptObject.expand_prompt | boolean | false | Automatically expand the prompt for better results | ❌ |

### Available Model Variants​

**V2 Models (Recommended - Default):**

- `t2v-02` - Text to Video v2 (default, supports duration and resolution customization)

**V1 Models:**

- `t2v-01` - Text to Video v1 (standard quality)
- `t2v-01-director` - Text to Video v1 with director mode (camera control)

**Note:** The combination of `1080p + 10s` is not supported. Use `1080p + 6s` or `768p + 10s` instead.

### Model Requirements​

**Text-to-Video (t2v-01, t2v-01-director):**

- **Required fields**: `prompt`
- **Optional fields**: `expand_prompt`
- `imageUrl` should not be provided

**Text-to-Video (t2v-02):**

- **Required fields**: `prompt`
- **Optional fields**: `expand_prompt`, `duration`, `resolution`
- `imageUrl` should not be provided

### Text Prompt Requirements​

**Maximum length:**

- 2000 characters

**Required for:**

- `t2v-01` - Standard Text to Video
- `t2v-01-director` - Director Mode
- `t2v-02` - Text to Video v2

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "TEXT_TO_VIDEO","model": "hailuo","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "a peaceful garden scene with cherry blossoms falling",  "taskType": "t2v-02",  "duration": 6,  "resolution": 768,  "expand_prompt": false}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'TEXT_TO_VIDEO',  model: 'hailuo',  conversationId: 'TEXT_TO_VIDEO',  promptObject: {    prompt: 'a peaceful garden scene with cherry blossoms falling',    taskType: 't2v-02',    duration: 6,    resolution: 768,    expand_prompt: false  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "TEXT_TO_VIDEO","model": "hailuo","conversationId": "TEXT_TO_VIDEO","promptObject": {"prompt": "a peaceful garden scene with cherry blossoms falling","taskType": "t2v-02","duration": 6,"resolution": 768,"expand_prompt": False}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Text description of the video to generate. Max 2000 characters.
Optional for v2 models (t2v-02). Default: 6
Optional for v2 models (t2v-02). Default: 768. Note: 1080p + 10s is not supported
Automatically expand the prompt for better results

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_VIDEO",  "model": "hailuo",  "conversationId": "TEXT_TO_VIDEO",  "promptObject": {    "prompt": "a peaceful garden scene with cherry blossoms falling",    "taskType": "t2v-02",    "duration": 6,    "resolution": 768,    "expand_prompt": false  }}'
```

## Response​

```
{"aiRecord": {  "uuid": "b574969b-4992-4173-9e62-7ebd4782103e",  "userId": "2f57c2a4-1fff-48e7-972f-3c1d6c59bced",  "teamId": "eb48d89f-1bb7-4d82-9b25-481971a0e97a",  "teamUser": {    "teamId": "eb48d89f-1bb7-4d82-9b25-481971a0e97a",    "userId": "2f57c2a4-1fff-48e7-972f-3c1d6c59bced",    "userName": "John",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 17872338,    "createdAt": "2025-11-25T11:04:08.620Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-11-26T09:20:02.221Z",    "updatedBy": "SYSTEM"  },  "model": "hailuo",  "type": "TEXT_TO_VIDEO",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-12-08T11:17:44.499Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "a peaceful garden scene with cherry blossoms falling",      "taskType": "t2v-02",      "duration": 6,      "resolution": 768,      "expand_prompt": false    },    "resultObject": [      "development/videos/2025_12_08_19_17_44_499_123456.mp4"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/videos/2025_12_08_19_17_44_499_123456.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=..."}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/text-to-video/hunyuan-text-to-video -->

Generate high-quality videos from text descriptions using Tencent's Hunyuan AI model. Offers both standard and fast generation modes with multiple aspect ratio options.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | TEXT_TO_VIDEO | Feature identifier | ✔️ |
| model | string | Qubico/hunyuan | AI model to use | ✔️ |
| conversationId | string | TEXT_TO_VIDEO | Conversation context | ✔️ |
| promptObject.prompt | string | a peaceful garden | Video description | ✔️ |
| promptObject.aspectRatio | string | 16:9 | Video aspect ratio (16:9, 9:16, 1:1) | ✔️ |
| promptObject.taskType | string | txt2video | Generation mode (txt2video, fast-txt2video, or txt2video-lora) | ✔️ |
| promptObject.loraType | string | anime | LoRA type (required when taskType is txt2video-lora) | ❌ |

### Generation Modes​

- `txt2video` - Standard quality generation
- `fast-txt2video` - Faster generation with optimized processing
- `txt2video-lora` - LoRA-enhanced generation (currently supports anime style)

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "TEXT_TO_VIDEO","model": "Qubico/hunyuan","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "a peaceful zen garden with falling cherry blossoms",  "aspectRatio": "16:9",  "taskType": "txt2video",}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'TEXT_TO_VIDEO',  model: 'Qubico/hunyuan',  conversationId: 'TEXT_TO_VIDEO',  promptObject: {    prompt: 'a peaceful zen garden with falling cherry blossoms',    aspectRatio: '16:9',    taskType: 'txt2video',  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "TEXT_TO_VIDEO","model": "Qubico/hunyuan","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "a peaceful zen garden with falling cherry blossoms",  "aspectRatio": "16:9",  "taskType": "txt2video",}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_VIDEO",  "model": "Qubico/hunyuan",  "conversationId": "TEXT_TO_VIDEO",  "promptObject": {    "prompt": "a peaceful zen garden with falling cherry blossoms",    "aspectRatio": "16:9",    "taskType": "txt2video"  }}'
```

## Response​

```
{"aiRecord": {  "uuid": "55113799-3b16-4951-b5ee-186a6ce238cf",  "userId": "2f57c2a4-1fff-48e7-972f-3c1d6c59bced",  "teamId": "eb48d89f-1bb7-4d82-9b25-481971a0e97a",  "teamUser": {    "teamId": "eb48d89f-1bb7-4d82-9b25-481971a0e97a",    "userId": "2f57c2a4-1fff-48e7-972f-3c1d6c59bced",    "userName": "John",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 16762338,    "createdAt": "2025-11-25T11:04:08.620Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-11-26T08:57:54.836Z",    "updatedBy": "SYSTEM"  },  "model": "Qubico/hunyuan",  "type": "TEXT_TO_VIDEO",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-11-26T09:02:06.650Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "a peaceful zen garden with falling cherry blossoms",      "taskType": "txt2video",      "aspectRatio": "16:9"    },    "resultObject": [      "development/videos/2025_11_26_16_06_36_293_586348.mp4"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/videos/2025_11_26_16_06_36_293_586348.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251126%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251126T090643Z&X-Amz-Expires=604800&X-Amz-Signature=8faaaac1a5c7c082d8c9cc4e0ed4b7a37ae26f1222ec73402f5250117e937b77&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/text-to-video/kling-text-to-video -->

Generate professional-quality videos from text descriptions using Kling AI's advanced video generation model. Features customizable duration, aspect ratios, camera controls, and professional rendering modes.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | TEXT_TO_VIDEO | Feature identifier | ✔️ |
| model | string | kling | AI model to use | ✔️ |
| conversationId | string | TEXT_TO_VIDEO | Conversation context | ❌ |
| promptObject.prompt | string | a futuristic city | Video description | ✔️ |
| promptObject.duration | number | 5 | Video duration (5 or 10 seconds) | ✔️ |
| promptObject.mode | string | std | Rendering mode (std or pro), Version 2.0 and 2.5 only accept mode pro | ✔️ |
| promptObject.negative_prompt | string | blurry, low quality | What not to include in the video | ❌ |

### Advanced Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| promptObject.version | string | 1.0 | Model version (1.0, 1.6, 2.0, 2.1-master, 2.5). Note: Version 2.1 is not supported for text-to-video | ✔️ |
| promptObject.aspect_ratio | string | 16:9 | Video aspect ratio (16:9, 9:16, 1:1) | ❌ |
| promptObject.cfg_scale | number | 0.5 | CFG scale (0 to 1) | ❌ |
| promptObject.camera_control_type | string | default | Camera movement type | ❌ |
| promptObject.camera_control_value | number | 0 | Camera control intensity (-10 to 10) | ❌ |

### Camera Control Types​

**Note:** Camera controls are not available for version 1.5

- `default` - AI auto-selects based on prompt
- `horizontal` - Horizontal camera movement
- `vertical` - Vertical camera movement
- `zoom` - Zoom in/out effect
- `pan` - Panning movement
- `tilt` - Tilting movement
- `roll` - Rolling movement

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "TEXT_TO_VIDEO","model": "kling","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "a futuristic city with flying cars at sunset",  "duration": 5,  "negative_prompt": "blurry, low quality",  "aspect_ratio": "16:9",  "mode": "std",  "version": "1.0",}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'TEXT_TO_VIDEO',  model: 'kling',  conversationId: 'TEXT_TO_VIDEO',  promptObject: {    prompt: 'a futuristic city with flying cars at sunset',    duration: 5,    negative_prompt: 'blurry, low quality',    aspect_ratio: '16:9',    mode: 'std',    version: '1.0',  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "TEXT_TO_VIDEO","model": "kling","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "a futuristic city with flying cars at sunset",  "duration": 5,  "negative_prompt": "blurry, low quality",  "aspect_ratio": "16:9",  "mode": "std",  "version": "1.0",  "cfg_scale": 0.5,}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Controls adherence to prompt (0-1)
Camera movement intensity

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_VIDEO",  "model": "kling",  "conversationId": "TEXT_TO_VIDEO",  "promptObject": {    "prompt": "a futuristic city with flying cars at sunset",    "duration": 5,    "negative_prompt": "",    "aspect_ratio": "16:9",    "mode": "std",    "version": "1.0"  }}'
```

## Response​

```
{"aiRecord": {  "uuid": "e2c6c3ba-c057-420b-96f2-100aee48b964",  "userId": "2f57c2a4-1fff-48e7-972f-3c1d6c59bced",  "teamId": "eb48d89f-1bb7-4d82-9b25-481971a0e97a",  "teamUser": {    "teamId": "eb48d89f-1bb7-4d82-9b25-481971a0e97a",    "userId": "2f57c2a4-1fff-48e7-972f-3c1d6c59bced",    "userName": "John",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 14992338,    "createdAt": "2025-11-25T11:04:08.620Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-11-26T08:53:01.895Z",    "updatedBy": "SYSTEM"  },  "model": "kling",  "type": "TEXT_TO_VIDEO",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-11-26T08:52:48.935Z",  "aiRecordDetail": {    "promptObject": {      "mode": "std",      "prompt": "a futuristic city with flying cars at sunset",      "version": "1.0",      "duration": 5,      "aspect_ratio": "16:9",      "negative_prompt": ""    },    "resultObject": [      "development/videos/2025_11_26_15_56_28_338_540753.mp4"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/videos/2025_11_26_15_56_28_338_540753.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251126%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251126T085634Z&X-Amz-Expires=604800&X-Amz-Signature=0fcf8a657980c57d04da4c5f0bb74166a17f9c2885b020205b2d47524d7adb43&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/text-to-video/luma-text-to-video -->

Generate high-quality videos from text descriptions using Luma AI's Dream Machine model. Create stunning, realistic videos with customizable length and prompt enhancement capabilities.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | TEXT_TO_VIDEO | Feature identifier | ✔️ |
| model | string | luma | AI provider (must be "luma") | ✔️ |
| promptObject.prompt | string | a fish is swimming | Text description of the video to generate | ✔️ |
| promptObject.modelName | string | ray-v2 | AI model to use (ray-v2) | ✔️ |
| promptObject.duration | string | 5s | Length of video (5s or 10s) | ✔️ |
| promptObject.aspectRatio | string | 16:9 | Video aspect ratio (1:1, 16:9, 9:16, 4:3, 3:4, 21:9, 9:21) | ❌ |
| promptObject.resolution | string | 720p | Video resolution (720p or 1080p) | ❌ |
| promptObject.loop | boolean | false | Enable video looping | ❌ |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "TEXT_TO_VIDEO","model": "luma","promptObject": {  "prompt": "a majestic lion walking through golden savanna at sunset",  "modelName": "ray-v2",  "duration": "5s",  "aspectRatio": "16:9",  "resolution": "720p",  "loop": false}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'TEXT_TO_VIDEO',  model: 'luma',  promptObject: {    prompt: 'a majestic lion walking through golden savanna at sunset',    modelName: 'ray-v2',    duration: '5s',    aspectRatio: '16:9',    resolution: '720p',    loop: false  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "TEXT_TO_VIDEO","model": "luma","promptObject": {  "prompt": "a majestic lion walking through golden savanna at sunset",  "modelName": "ray-v2",  "duration": "5s",  "aspectRatio": "16:9",  "resolution": "720p",  "loop": False}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Choose the duration for your generated video
Choose the aspect ratio for your video
Choose the resolution for your video
Enable seamless video looping

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_VIDEO",  "model": "luma",  "promptObject": {    "prompt": "a majestic lion walking through golden savanna at sunset",    "modelName": "ray-v2",    "duration": "5s",    "aspectRatio": "16:9",    "resolution": "720p",    "loop": false  }}'
```

## Response​

```
{"aiRecord": {  "uuid": "06e92293-ee32-47d7-85f2-fd4b59482b91",  "userId": "2f57c2a4-1fff-48e7-972f-3c1d6c59bced",  "teamId": "eb48d89f-1bb7-4d82-9b25-481971a0e97a",  "teamUser": {    "teamId": "eb48d89f-1bb7-4d82-9b25-481971a0e97a",    "userId": "2f57c2a4-1fff-48e7-972f-3c1d6c59bced",    "userName": "Jon",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 12472338,    "createdAt": "2025-11-25T11:04:08.620Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-11-26T08:26:25.461Z",    "updatedBy": "SYSTEM"  },  "model": "luma",  "type": "TEXT_TO_VIDEO",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-11-26T08:29:05.973Z",  "aiRecordDetail": {    "promptObject": {      "loop": false,      "prompt": "a majestic lion walking through golden savanna at sunset",      "duration": "5s",      "modelName": "ray-v2",      "resolution": "720p",      "aspectRatio": "16:9"    },    "resultObject": [      "development/videos/2025_11_26_15_36_08_840_865624.mp4"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/videos/2025_11_26_15_36_08_840_865624.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251126%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251126T083634Z&X-Amz-Expires=604800&X-Amz-Signature=0b2c9d3101848945f3718e616bb7bd016389b6939894671b62b6bd2327e5c444&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/text-to-video/pika-ai-text-to-video -->

Generate high-quality videos from text descriptions using Pika AI's advanced video generation technology. Supports multiple task types with customizable aspect ratios, resolutions, and durations for flexible video creation.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | TEXT_TO_VIDEO | Feature identifier | ✔️ |
| model | string | pika | AI model to use | ✔️ |
| conversationId | string | TEXT_TO_VIDEO | Conversation context | ✔️ |
| promptObject.task_type | string | pika-v2.2 | Task type variant (see available task types below) | ✔️ |
| promptObject.prompt | string | gentle waves moving | Text description of the video to generate | ✔️ |
| promptObject.negative_prompt | string | blurry, low quality | What not to include in the video | ❌ |
| promptObject.aspect_ratio | string | 16:9 | Video aspect ratio | ❌ |
| promptObject.resolution | string | 720p | Video resolution (720p or 1080p) | ❌ |
| promptObject.duration | number | 5 | Video duration in seconds (5 or 10) | ❌ |
| promptObject.seed | number | 12345 | Random seed for reproducible results | ❌ |

### Available Task Types​

**Standard Text-to-Video:**

- `pika-v2.2` - Premium quality with dynamic pricing based on duration and resolution

### Task Type Requirements​

**All Standard T2V (pika-v2.2):**

- `prompt` (required) - Video description
- `task_type` (required) - Task type variant
- `negative_prompt` (optional) - What to avoid
- `aspect_ratio` (optional) - Video aspect ratio
- `resolution` (optional) - 720p or 1080p (default: 720p)
- `duration` (optional) - 5 or 10 seconds (default: 5)
- `seed` (optional) - Random seed for reproducibility

### Supported Aspect Ratios​

- `16:9` - Widescreen format (default)
- `9:16` - Vertical/mobile format
- `1:1` - Square format
- `4:5` - Portrait format
- `5:4` - Landscape format
- `3:2` - Standard photo format
- `2:3` - Portrait photo format

### Supported Resolutions​

- `720p` - Standard definition (default)
- `1080p` - High definition

### Supported Durations​

- `5` - 5 seconds (default)
- `10` - 10 seconds

**Note**: For `pika-v2.2`, pricing varies based on duration and resolution combination.

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "TEXT_TO_VIDEO","model": "pika","conversationId": "TEXT_TO_VIDEO","promptObject": {  "task_type": "pika-v2.2",  "prompt": "gentle waves moving on a peaceful beach at sunset",  "negative_prompt": "blurry, low quality, people",  "aspect_ratio": "16:9",  "resolution": "720p",  "duration": 5}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'TEXT_TO_VIDEO',  model: 'pika',  conversationId: 'TEXT_TO_VIDEO',  promptObject: {    task_type: 'pika-v2.2',    prompt: 'gentle waves moving on a peaceful beach at sunset',    negative_prompt: 'blurry, low quality, people',    aspect_ratio: '16:9',    resolution: '720p',    duration: 5  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "TEXT_TO_VIDEO","model": "pika","conversationId": "TEXT_TO_VIDEO","promptObject": {"task_type": "pika-v2.2","prompt": "gentle waves moving on a peaceful beach at sunset","negative_prompt": "blurry, low quality, people","aspect_ratio": "16:9","resolution": "720p","duration": 5}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Choose the Pika task type variant
Text description of the video you want to generate
Video aspect ratio
Video output resolution
Video duration in seconds
Describe elements you want to avoid in the generated video
Random seed for reproducible results

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_VIDEO",  "model": "pika",  "conversationId": "TEXT_TO_VIDEO",  "promptObject": {    "task_type": "pika-v2.2",    "prompt": "gentle waves moving on a peaceful beach at sunset",    "negative_prompt": "blurry, low quality, people",    "aspect_ratio": "16:9",    "resolution": "720p",    "duration": 5  }}'
```

## Response​

```
{"aiRecord": {  "uuid": "73ae328e-9fa2-492a-be60-7b9b98909471",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "model": "pika",  "type": "TEXT_TO_VIDEO",  "status": "SUCCESS",  "createdAt": "2025-12-22T11:17:44.499Z",  "aiRecordDetail": {    "promptObject": {      "task_type": "pika-v2.2",      "prompt": "gentle waves moving on a peaceful beach at sunset",      "negative_prompt": "blurry, low quality, people",      "aspect_ratio": "16:9",      "resolution": "720p",      "duration": 5    },    "resultObject": [      "development/videos/2025_12_22_19_17_44_499_123456.mp4"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/videos/2025_12_22_19_17_44_499_123456.mp4?X-Amz-Algorithm=..."}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/text-to-video/sora-text-to-video -->

Generate richly detailed, dynamic video clips with audio from natural language descriptions or reference images using OpenAI's state-of-the-art Sora models. Built on years of research into multimodal diffusion, Sora brings deep understanding of 3D space, motion, and scene continuity to text-to-video generation.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | TEXT_TO_VIDEO | Feature identifier | ✔️ |
| model | string | sora-2 | AI model to use (sora-2 or sora-2-pro) | ✔️ |
| conversationId | string | TEXT_TO_VIDEO | Conversation context | ✔️ |
| promptObject.prompt | string | Wide shot of a child flying a red kite | Text description of the video to generate | ✔️ |
| promptObject.seconds | number | 4 | Video duration in seconds (4, 8, or 12) | ✔️ |
| promptObject.size | string | 720x1280 | Output resolution (widthxheight) | ✔️ |
| promptObject.reference_image_path | string | images/2024_example.png | S3 path to optional reference image | ❌ |
| promptObject.reference_image_name | string | reference.jpg | Filename for reference image | ❌ |
| promptObject.reference_image_type | string | image/jpeg | MIME type of reference image | ❌ |

## Available Models​

### Sora 2 (sora-2)​

- **Best for**: Speed and flexibility, rapid iteration, concepting
- **Use cases**: Social media content, prototypes, rough cuts, exploration phase
- **Quality**: Good quality results with fast generation
- **Supported resolutions**: 720x1280 (Portrait), 1280x720 (Landscape)

### Sora 2 Pro (sora-2-pro)​

- **Best for**: Production-quality output, high fidelity
- **Use cases**: High-resolution cinematic footage, marketing assets, professional content
- **Quality**: Higher quality, more polished and stable results
- **Supported resolutions**: 
720x1280 (Portrait)1280x720 (Landscape)1024x1792 (Portrait HD)1792x1024 (Landscape HD)

## Reference Image Guidelines​

- **Purpose**: Acts as the first frame of your video
- **Use cases**: Preserving brand assets, characters, or specific environments
- **Format**: JPEG, PNG, or WebP
- **Size limit**: 10 MB
- **Important**: Image dimensions must match target video resolution

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "TEXT_TO_VIDEO","model": "sora-2","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "Wide shot of a child flying a red kite in a grassy park, golden hour sunlight, camera slowly pans upward",  "seconds": 8,  "size": "1280x720"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'TEXT_TO_VIDEO',  model: 'sora-2',  conversationId: 'TEXT_TO_VIDEO',  promptObject: {    prompt: 'Wide shot of a child flying a red kite in a grassy park, golden hour sunlight, camera slowly pans upward',    seconds: 8,    size: '1280x720'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "TEXT_TO_VIDEO","model": "sora-2","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "Wide shot of a child flying a red kite in a grassy park, golden hour sunlight, camera slowly pans upward",  "seconds": 8,  "size": "1280x720"}}response = requests.post(url, headers=headers, json=data)
```

## Example with Reference Image​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "TEXT_TO_VIDEO","model": "sora-2-pro","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "Camera slowly zooms in on the landscape as birds fly across the sky",  "seconds": 12,  "size": "1792x1024",  "reference_image_path": "uploads/user123/landscape.jpg",  "reference_image_name": "landscape.jpg",  "reference_image_type": "image/jpeg"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'TEXT_TO_VIDEO',  model: 'sora-2-pro',  conversationId: 'TEXT_TO_VIDEO',  promptObject: {    prompt: 'Camera slowly zooms in on the landscape as birds fly across the sky',    seconds: 12,    size: '1792x1024',    reference_image_path: 'uploads/user123/landscape.jpg',    reference_image_name: 'landscape.jpg',    reference_image_type: 'image/jpeg'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "TEXT_TO_VIDEO","model": "sora-2-pro","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "Camera slowly zooms in on the landscape as birds fly across the sky",  "seconds": 12,  "size": "1792x1024",  "reference_image_path": "uploads/user123/landscape.jpg",  "reference_image_name": "landscape.jpg",  "reference_image_type": "image/jpeg"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
S3 path to reference image (acts as first frame)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_VIDEO",  "model": "sora-2",  "conversationId": "TEXT_TO_VIDEO",  "promptObject": {    "prompt": "Wide shot of a child flying a red kite in a grassy park, golden hour sunlight, camera slowly pans upward",    "seconds": 8,    "size": "1280x720"  }}'
```

## Response​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/text-to-video/text-to-video-tag -->

Generate videos from text descriptions using various AI models through the 1min.AI API. This endpoint supports multiple video generation models with different capabilities and parameters.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Authentication​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Available Models​

The Text to Video API supports the following AI models:

- **TongYi**: Frame-based video generation with customizable FPS (Alibaba Cloud AI - Beta)
- **Kling AI**: Advanced video generation with camera controls and aspect ratio options
- **Luma AI**: High-quality video generation with prompt enhancement
- **Veo3 Video**: Google's latest video generation model with advanced capabilities
- **Hunyuan AI**: Tencent's video generation model with high-quality output
- **Wanx AI**: Efficient video generation with custom parameters
- **Hailuo AI**: Advanced video generation with v1/v2 models, director mode, and customizable duration/resolution
- **Pika AI**: Advanced video generation with multiple task types (v2-turbo, v2.1, v2.2) supporting customizable aspect ratios, resolutions, and durations
- **Animate Diff**: Custom animation with motion modules and diffusion steps (StabilityAI)

## Common Parameters​

All models share the same base request structure:

- `type`: Always `TEXT_TO_VIDEO`
- `model`: The specific AI model to use
- `promptObject`: Contains the video generation parameters (varies by model)

## Response​

All models return an empty JSON object:

```
{}
```

## Model-Specific Documentation​

Choose a model below to see detailed documentation and examples:

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/text-to-video/tongyi-text-to-video -->

Generate videos from text descriptions using Alibaba Cloud AI's Tongyi model. Features frame-based video generation with customizable frame count, FPS, and inference steps for precise control over video output.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | TEXT_TO_VIDEO | Feature identifier | ✔️ |
| model | string | cjwbw/damo-text-to-video:1e205ea73084bd17a0a3b43396e49ba0d6bc2e754e9283b2df49fad2dcf95755 | AI model to use | ✔️ |
| conversationId | string | TEXT_TO_VIDEO | Conversation context | ✔️ |
| promptObject.prompt | string | serene waterfall in forest | Text description of the video | ✔️ |
| promptObject.num_frames | number | 50 | Number of frames (1-100) | ✔️ |
| promptObject.fps | number | 8 | Frames per second (1-10) | ✔️ |

### Advanced Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| promptObject.num_inference_steps | number | 50 | Inference steps (1-500) | ❌ |
| promptObject.seed | number | 0 | Random seed (0-2147483647) | ❌ |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "TEXT_TO_VIDEO","model": "cjwbw/damo-text-to-video:1e205ea73084bd17a0a3b43396e49ba0d6bc2e754e9283b2df49fad2dcf95755","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "serene waterfall cascading through a misty forest",  "num_frames": 50,  "fps": 8,  "num_inference_steps": 50}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'TEXT_TO_VIDEO',  model: 'cjwbw/damo-text-to-video:1e205ea73084bd17a0a3b43396e49ba0d6bc2e754e9283b2df49fad2dcf95755',  conversationId: 'TEXT_TO_VIDEO',  promptObject: {    prompt: 'serene waterfall cascading through a misty forest',    num_frames: 50,    fps: 8,    num_inference_steps: 50  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "TEXT_TO_VIDEO","model": "cjwbw/damo-text-to-video:1e205ea73084bd17a0a3b43396e49ba0d6bc2e754e9283b2df49fad2dcf95755","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "serene waterfall cascading through a misty forest",  "num_frames": 50,  "fps": 8,  "num_inference_steps": 50}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Total frames in the video
Video playback speed
Number of denoising steps for quality
Random seed for reproducible results

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_VIDEO",  "model": "cjwbw/damo-text-to-video:1e205ea73084bd17a0a3b43396e49ba0d6bc2e754e9283b2df49fad2dcf95755",  "conversationId": "TEXT_TO_VIDEO",  "promptObject": {    "prompt": "serene waterfall cascading through a misty forest",    "num_frames": 50,    "fps": 8,    "num_inference_steps": 50  }}'
```

## Response​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/text-to-video/veo3-text-to-video -->

Generate high-quality videos from text descriptions using Google's latest Veo3 Video model. Create stunning videos with advanced controls including aspect ratio, resolution, veo3_duration, and audio generation capabilities.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | TEXT_TO_VIDEO | Feature identifier | ✔️ |
| model | string | veo3 | AI model to use | ✔️ |
| conversationId | string | TEXT_TO_VIDEO | Conversation context | ✔️ |
| promptObject.prompt | string | a cat playing in the garden | Text description of the video to generate | ✔️ |
| promptObject.negativePrompt | string | wall, street | What not to include in the video | ❌ |
| promptObject.task_type | string | veo3-video | Model variant to use (see available task types below) | ❌ |
| promptObject.generate_audio | boolean | true | Generate audio for the video | ❌ |
| promptObject.aspect_ratio | string | 16:9 | Video aspect ratio (16:9, 9:16, 1:1) | ❌ |
| promptObject.veo3_duration | string | 8s | Video duration (8s) | ❌ |
| promptObject.resolution | string | 720p | Video resolution (720p, 1080p) | ❌ |
| promptObject.reference_image_urls | string[] | ["images/ref1.jpg"] | Reference images for style/content (max 3, only with 8s duration & 16:9 ratio) | ❌ |

### Parameter Options​

**task_type** (Model Variants):

- `veo3-video` - Standard quality Veo3 (default)
- `veo3-video-fast` - Fast generation mode (lower quality, faster processing)
- `veo3.1-video` - Veo3.1 model for enhanced quality
- `veo3.1-video-fast` - Veo3.1 fast mode

**aspect_ratio**:

- `16:9` - Widescreen format (default)
- `9:16` - Vertical format
- `1:1` - Square format

**veo3_duration**:

- `8s` - 8 second video

**resolution**:

- `720p` - HD quality (1280x720, default)
- `1080p` - Full HD quality (1920x1080)

**reference_image_urls**:

- Array of up to 3 image URLs for style/content reference
- Only supported when duration is `8s` and aspect_ratio is `16:9`
- Images must be uploaded via Asset API first

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "TEXT_TO_VIDEO","model": "veo3","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "a majestic eagle soaring through mountain peaks at golden hour",  "negativePrompt": "buildings, cars, people",  "task_type": "veo3-video",  "generate_audio": true,  "aspect_ratio": "16:9",  "veo3_duration": "8s",  "resolution": "1080p"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'TEXT_TO_VIDEO',  model: 'veo3-video',  conversationId: 'TEXT_TO_VIDEO',  promptObject: {    prompt: 'a majestic eagle soaring through mountain peaks at golden hour',    negativePrompt: 'buildings, cars, people',    task_type: 'veo3-video',    generate_audio: true,    aspect_ratio: '16:9',    veo3_duration: '8s',    resolution: '1080p'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "TEXT_TO_VIDEO","model": "veo3-video","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "a majestic eagle soaring through mountain peaks at golden hour",  "negativePrompt": "buildings, cars, people",  "task_type": "veo3-video",  "generate_audio": True,  "aspect_ratio": "16:9",  "veo3_duration": "8s",  "resolution": "1080p"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Choose model variant - Standard for quality, Fast for speed, 3.1 for latest features
Include audio generation for the video
Comma-separated image URLs for reference (max 3, only with 8s & 16:9)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_VIDEO",  "model": "veo3-video",  "conversationId": "TEXT_TO_VIDEO",  "promptObject": {    "prompt": "a majestic eagle soaring through mountain peaks at golden hour",    "negativePrompt": "buildings, cars, people",    "task_type": "veo3-video",    "generate_audio": true,    "aspect_ratio": "16:9",    "veo3_duration": "8s",    "resolution": "1080p"  }}'
```

## Response​

```
{"aiRecord": {  "uuid": "df4c388d-c755-40b6-a28c-bfac789c2c4d",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 9529078,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-22T04:13:59.504Z",    "updatedBy": "SYSTEM"  },  "model": "veo3-video",  "type": "TEXT_TO_VIDEO",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-22T04:11:59.197Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "a majestic eagle soaring through mountain peaks at golden hour",      "fast_mode": false,      "resolution": "1080p",      "aspect_ratio": "16:9",      "veo3_duration": "8 seconds",      "generate_audio": true,      "negativePrompt": "buildings, cars, people"    },    "resultObject": [      "development/videos/2025_10_22_11_13_52_939_591508.mp4"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/videos/2025_10_22_11_13_52_939_591508.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251022%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251022T041400Z&X-Amz-Expires=604800&X-Amz-Signature=766758f68983e7ba46db8859126dcf136fc0030aee91c0a0962977a141bf5f4c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/text-to-video/wanx-text-to-video -->

Generate high-quality videos from text descriptions using Wanx AI's advanced video generation models. Features multiple model variants including 14B and 1.3B parameter models with LoRA support and keyframe control.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | string | TEXT_TO_VIDEO | Feature identifier | ✔️ |
| model | string | Qubico/wanx | AI model to use | ✔️ |
| conversationId | string | TEXT_TO_VIDEO | Conversation context | ✔️ |
| promptObject.prompt | string | cyberpunk cityscape | Text description of the video | ✔️ |
| promptObject.taskType | string | txt2video-14b | Model variant to use | ✔️ |
| promptObject.negativePrompt | string | blurry, low quality | What to avoid in the video | ❌ |
| promptObject.aspectRatio | string | 16:9 | Video aspect ratio | ❌ |
| promptObject.loraType | string | ghibli | LoRA effect type for LoRA models | ❌ |
| promptObject.loraStrength | number | 0.8 | LoRA effect strength (0.1-1.0) | ❌ |

### Available Model Variants​

- `txt2video-14b` - 14B parameter model for high-quality text-to-video generation
- `txt2video-1.3b` - 1.3B parameter model for faster text-to-video generation
- `txt2video-14b-lora` - 14B model with LoRA effects for stylized text-to-video
- `wan22-txt2video-14b` - Text to Video with Wan 2.2 model

### Supported Aspect Ratios​

- `16:9` - Widescreen format
- `9:16` - Vertical/mobile format
- `1:1` - Square format

### LoRA Effect Types (for txt2video-14b-lora)​

- `ghibli` - Studio Ghibli animation style
- `flat-color` - Flat color illustration style
- `passionate-kissing` - Romantic scene effects
- `nsfw-general` - General NSFW effects
- `nsfw-undress` - NSFW undressing effects
- `nsfw-pov-blowjob` - NSFW POV effects
- `nsfw-pov-titfuck` - NSFW POV effects
- `nsfw-pov-missionary` - NSFW POV effects
- `nsfw-pov-cowgirl` - NSFW POV effects

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "TEXT_TO_VIDEO","model": "Qubico/wanx","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "cyberpunk cityscape with neon lights and flying vehicles",  "taskType": "txt2video-14b",  "negativePrompt": "blurry, low quality, distorted",  "aspectRatio": "16:9"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'TEXT_TO_VIDEO',  model: 'Qubico/wanx',  conversationId: 'TEXT_TO_VIDEO',  promptObject: {    prompt: 'cyberpunk cityscape with neon lights and flying vehicles',    taskType: 'txt2video-14b',    negativePrompt: 'blurry, low quality, distorted',    aspectRatio: '16:9'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "TEXT_TO_VIDEO","model": "Qubico/wanx","conversationId": "TEXT_TO_VIDEO","promptObject": {  "prompt": "cyberpunk cityscape with neon lights and flying vehicles",  "taskType": "txt2video-14b",  "negativePrompt": "blurry, low quality, distorted",  "aspectRatio": "16:9"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_VIDEO",  "model": "Qubico/wanx",  "conversationId": "TEXT_TO_VIDEO",  "promptObject": {    "prompt": "cyberpunk cityscape with neon lights and flying vehicles",    "taskType": "txt2video-14b",    "negativePrompt": "blurry, low quality, distorted",    "aspectRatio": "16:9"  }}'
```

## Response​

```
{"aiRecord": {  "uuid": "b574969b-4992-4173-9e62-7ebd4782103e",  "userId": "2f57c2a4-1fff-48e7-972f-3c1d6c59bced",  "teamId": "eb48d89f-1bb7-4d82-9b25-481971a0e97a",  "teamUser": {    "teamId": "eb48d89f-1bb7-4d82-9b25-481971a0e97a",    "userId": "2f57c2a4-1fff-48e7-972f-3c1d6c59bced",    "userName": "John",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 17872338,    "createdAt": "2025-11-25T11:04:08.620Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-11-26T09:20:02.221Z",    "updatedBy": "SYSTEM"  },  "model": "Qubico/wanx",  "type": "TEXT_TO_VIDEO",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-11-26T09:12:22.937Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "cyberpunk cityscape with neon lights and flying vehicles",      "taskType": "txt2video-14b",      "aspectRatio": "16:9",      "negativePrompt": "blurry, low quality, distorted"    },    "resultObject": [      "development/videos/2025_11_26_16_19_59_053_318950.mp4"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/videos/2025_11_26_16_19_59_053_318950.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251126%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251126T092006Z&X-Amz-Expires=604800&X-Amz-Signature=12553a9758c0a02a36a1f48f28801e7d981304f0bf7f6a418ec241bacf1e8592&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/video-face-swap/video-face-swap-tag -->

Perform advanced face swapping in videos using cutting-edge AI technology through the 1min.AI API. This feature allows you to seamlessly replace faces in video content while maintaining natural expressions, movements, and lighting conditions.

## Key Features​

- **Advanced Face Detection**: Precise face detection and tracking throughout video sequences
- **Natural Movement**: Maintains facial expressions and head movements realistically
- **High Quality**: Professional-grade results with smooth transitions
- **Lighting Preservation**: Adapts swapped faces to match original lighting conditions
- **Multiple Formats**: Support for various video input and output formats
- **Frame-by-Frame Processing**: Ensures consistency across all video frames

## Supported Models​

The Video Face Swap API uses specialized computer vision models:

**Qubico Models:**

- `Qubico/video-toolkit` - Qubico Video Faceswap (Primary model for video face swapping)

*Note: This feature uses specialized computer vision models optimized for video face manipulation rather than general-purpose language models.*

## API Reference​

POST
`https://api.1min.ai/api/features`

### Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

### Request Parameters​

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| type | string | Must be "VIDEO_FACE_SWAPPER" | ✔️ |
| model | string | Must be "Qubico/video-toolkit" | ✔️ |
| conversationId | string | Must be "VIDEO_FACE_SWAPPER" | ✔️ |
| promptObject.targetVideoUrl | string | Target video URL or asset key (video to modify) | ✔️ |
| promptObject.swapImageUrl | string | Source face image URL or asset key (face to insert) | ✔️ |
| promptObject.swapFacesIndex | array | Index of faces to swap from source image | ❌ |
| promptObject.targetFacesIndex | array | Index of faces to target in video | ❌ |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "VIDEO_FACE_SWAPPER","model": "Qubico/video-toolkit","conversationId": "VIDEO_FACE_SWAPPER","promptObject": {  "targetVideoUrl": "your-target-video-asset-key",  "swapImageUrl": "your-face-image-asset-key"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'VIDEO_FACE_SWAPPER',  model: 'Qubico/video-toolkit',  conversationId: 'VIDEO_FACE_SWAPPER',  promptObject: {    targetVideoUrl: 'your-target-video-asset-key',    swapImageUrl: 'your-face-image-asset-key'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "VIDEO_FACE_SWAPPER","model": "Qubico/video-toolkit","conversationId": "VIDEO_FACE_SWAPPER","promptObject": {  "targetVideoUrl": "your-target-video-asset-key",  "swapImageUrl": "your-face-image-asset-key"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "VIDEO_FACE_SWAPPER",  "model": "Qubico/video-toolkit",  "conversationId": "VIDEO_FACE_SWAPPER",  "promptObject": {    "targetVideoUrl": "your-target-video-asset-key",    "swapImageUrl": "your-face-image-asset-key"  }}'
```

### Response Format​

```
{}
```

## Technical Requirements​

### Input Specifications​

**Target Video Requirements:**

- **Formats**: MP4, MOV, AVI, MKV, WebM
- **Resolution**: 720p to 4K supported
- **Duration**: Maximum 60 seconds per video
- **File Size**: Maximum 50MB
- **Frame Rate**: 24-60 FPS supported

**Face Image Requirements:**

- **Formats**: JPG, PNG, WebP
- **Resolution**: Minimum 256x256 pixels
- **Quality**: High-resolution images produce better results
- **Face Visibility**: Clear, front-facing portraits work best
- **File Size**: Maximum 10MB

### Output Specifications​

- **Default Format**: MP4 with H.264 encoding
- **Quality Levels**: High (1080p), Medium (720p), Low (480p)
- **Audio**: Original audio preserved by default
- **Processing Time**: Varies by video length and quality settings

## Use Cases​

### Entertainment & Creative​

- **Content Creation**: Create entertaining social media content
- **Film Production**: Preview casting choices or create placeholder footage
- **Personal Projects**: Fun videos for friends and family
- **Parody Content**: Create comedic content with face swaps

### Professional Applications​

- **Marketing**: Create personalized advertising content
- **Training Videos**: Protect privacy while maintaining engagement
- **Demonstration**: Show products or services with different presenters
- **Accessibility**: Replace speakers while maintaining original content

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/youtube-summarizer/youtube-summarizer-tag -->

Summarize YouTube videos using various AI models through the 1min.AI API. This endpoint supports multiple language models for creating summaries of YouTube video content with customizable language settings.

## Available Models​

Loading available models...

## Request Parameters​

All models share the same request structure:

| Field Name | Type | Supported Value | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | YOUTUBE_SUMMARIZER | Feature name | ✔️ |
| model | text | See available models | Model identifier | ✔️ |
| conversationId | text | YOUTUBE_SUMMARIZER | Conversation ID | ✔️ |
| videoUrl | string | YouTube URL | Full YouTube video URL | ✔️ |
| promptObject.videoUrl | string | YouTube URL | Same YouTube video URL | ✔️ |
| promptObject.language | string | Language code | Summary language | ✔️ |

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
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "YOUTUBE_SUMMARIZER","model": "claude-haiku-4-5-20251001","conversationId": "YOUTUBE_SUMMARIZER","videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ","promptObject": {  "videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",  "language": "English"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'YOUTUBE_SUMMARIZER',  model: 'claude-haiku-4-5-20251001',  conversationId: 'YOUTUBE_SUMMARIZER',  videoUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',  promptObject: {    videoUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',    language: 'English'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "YOUTUBE_SUMMARIZER","model": "claude-haiku-4-5-20251001","conversationId": "YOUTUBE_SUMMARIZER","videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ","promptObject": {  "videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",  "language": "English"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

Loading interactive playground...

## Response Format​

```
{"aiRecord": {  "uuid": "da2d4c6e-9608-4322-bfb0-b3308160d97c",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 15289078,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-22T04:14:00.459Z",    "updatedBy": "SYSTEM"  },  "model": "claude-haiku-4-5-20251001",  "type": "YOUTUBE_SUMMARIZER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-22T04:18:27.249Z",  "aiRecordDetail": {    "promptObject": {      "language": "English",      "videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"    },    "resultObject": [      "This is the lyrics to "Never Gonna Give You Up" by Rick Astley, a famous pop song from 1987 that later became an internet meme known as "Rickrolling". The song is an upbeat declaration of unwavering romantic commitment, with the singer promising to always be loyal, supportive, and truthful to his love interest. The chorus repeatedly emphasizes the singer's promises: "Never gonna give you up, never gonna let you down, never gonna run around and desert you, never gonna make you cry, never gonna say goodbye, never gonna tell a lie and hurt you." These lyrics convey a message of complete devotion and steadfast love.The verses suggest a deep emotional connection, with lines like "We've known each other for so long" and "Your heart's been aching but you're too shy to say it," implying a mutual understanding between the two people. The song's energetic, optimistic tone and memorable lyrics have made it an enduring pop culture phenomenon."    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": ""}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/youtube-transcriber/youtube-transcriber-tag -->

Transcribe YouTube videos into text using various AI models through the 1min.AI API. Convert video content into searchable, readable text format with high accuracy and fast processing times.

## Available Models​

Loading available models...

## Request Parameters​

All models share the same request structure:

| Field Name | Type | Supported Value | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | YOUTUBE_TRANSCRIBER | Feature name | ✔️ |
| model | text | See available models | Model identifier | ✔️ |
| conversationId | text | YOUTUBE_TRANSCRIBER | Conversation ID | ✔️ |
| promptObject.videoUrl | string | YouTube URL | YouTube video URL to transcribe | ✔️ |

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
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "YOUTUBE_TRANSCRIBER","model": "gpt-4o","conversationId": "YOUTUBE_TRANSCRIBER","promptObject": {  "videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'YOUTUBE_TRANSCRIBER',  model: 'gpt-4o',  conversationId: 'YOUTUBE_TRANSCRIBER',  promptObject: {    videoUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "YOUTUBE_TRANSCRIBER","model": "gpt-4o","conversationId": "YOUTUBE_TRANSCRIBER","promptObject": {  "videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

Loading interactive playground...

## Response Format​

```
{"aiRecord": {  "uuid": "ec3858e7-810c-4aa2-8464-3393f788a242",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 15299195,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-22T04:23:44.188Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-4o",  "type": "YOUTUBE_TRANSCRIBER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-22T04:24:28.810Z",  "aiRecordDetail": {    "promptObject": {      "videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"    },    "resultObject": [      "We're no strangers to love. You know the rules and so do I. A full commitment's what I'm thinking of. You wouldn't get this from any other guy. I just wanna tell you how I'm feeling. Gotta make you understand.Never gonna give you up, never"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": ""}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-video/youtube-translator/youtube-translator-tag -->

Translate YouTube video content to different languages using various AI models through the 1min.AI API. This endpoint extracts video content and provides accurate translations to your target language.

## Available Models​

Loading available models...

## Request Parameters​

All models share the same request structure:

| Field Name | Type | Supported Value | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | YOUTUBE_TRANSLATOR | Feature name | ✔️ |
| model | text | See available models | Model identifier | ✔️ |
| conversationId | text | YOUTUBE_TRANSLATOR | Conversation ID | ✔️ |
| videoUrl | string | https://www.youtube.com/watch?v=dQw4w9WgXcQ | YouTube video URL | ✔️ |
| promptObject.videoUrl | string | https://www.youtube.com/watch?v=dQw4w9WgXcQ | YouTube video URL | ✔️ |
| promptObject.targetLanguage | string | Spanish | Target language for translation | ✔️ |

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
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "YOUTUBE_TRANSLATOR","model": "gpt-4o","conversationId": "YOUTUBE_TRANSLATOR","videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ","promptObject": {  "videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",  "targetLanguage": "Spanish"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'YOUTUBE_TRANSLATOR',  model: 'gpt-4o',  conversationId: 'YOUTUBE_TRANSLATOR',  videoUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',  promptObject: {    videoUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',    targetLanguage: 'Spanish'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "YOUTUBE_TRANSLATOR","model": "gpt-4o", "conversationId": "YOUTUBE_TRANSLATOR","videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ","promptObject": {  "videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",  "targetLanguage": "Spanish"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

Loading interactive playground...

## Response Format​

```
{"aiRecord": {  "uuid": "d1fe8475-d6d9-4c23-8186-65ac40244c3e",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 15304029,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-22T04:24:35.462Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-4o",  "type": "YOUTUBE_TRANSLATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-22T04:29:42.680Z",  "aiRecordDetail": {    "promptObject": {      "videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",      "targetLanguage": "Spanish"    },    "resultObject": [      "Claro, aquí tienes la transcripción de la canción en formato legible y traducida al español:---[♪♪♪]♪ No somos desconocidos al amor ♪  ♪ Conoces las reglas y yo también ♪  ♪ Un compromiso total es lo que tengo en mente ♪  ♪ Esto no lo conseguirías de ningún otro chico ♪  ♪ Solo quiero decirte cómo me siento ♪  ♪ Debo hacerte entender ♪  ♪ Nunca te voy a abandonar ♪  ♪ Nunca te voy a decepcionar ♪  ♪ Nunca voy a correr y dejarte ♪  ♪ Nunca te haré llorar ♪  ♪ Nunca te diré adiós ♪  ♪ Nunca te mentiré y te haré daño ♪  ♪ Nos conocemos desde hace mucho tiempo ♪  ♪ Tu corazón ha estado sufriendo  pero eres demasiado tímido para decirlo ♪  ♪ Dentro, ambos sabemos lo que ha estado pasando ♪  ♪ Conocemos el juego y vamos a jugarlo ♪  ♪ Y si me preguntas cómo me siento ♪  ♪ No me digas que eres demasiado ciego para verlo ♪  ♪ Nunca te voy a abandonar ♪  ♪ Nunca te voy a decepcionar ♪  ♪ Nunca voy a correr y dejarte ♪  ♪ Nunca te haré llorar ♪  ♪ Nunca te diré adiós ♪  ♪ Nunca te mentiré y te haré daño ♪  ♪ (Ooh, dejarte ir) ♪  ♪ (Ooh, dejarte ir) ♪  ♪ Nunca vamos a dar, nunca vamos a dar ♪  ♪ (Dejarte ir) ♪  ♪ Nunca vamos a dar, nunca vamos a dar ♪  ♪ (Dejarte ir) ♪  ♪ Nos conocemos desde hace mucho tiempo ♪  ♪ Tu corazón ha estado sufriendo  pero eres demasiado tímido para decirlo ♪  ♪ Dentro, ambos sabemos lo que ha estado pasando ♪  ♪ Conocemos el juego y vamos a jugarlo ♪  ♪ Solo quiero decirte cómo me siento ♪  ♪ Debo hacerte entender ♪  ♪ Nunca te voy a abandonar ♪  ♪ Nunca te voy a decepcionar ♪  ♪ Nunca voy a correr y dejarte ♪  ♪ Nunca te haré llorar ♪  ♪ Nunca te diré adiós ♪  ♪ Nunca te mentiré y te haré daño ♪  ♪ Nunca te voy a abandonar ♪  ♪ Nunca te voy a decepcionar ♪  ♪ Nunca voy a correr y dejarte ♪  ♪ Nunca te haré llorar ♪  ♪ Nunca te diré adiós ♪  ♪ Nunca te mentiré y te haré daño ♪  ♪ Nunca te voy a abandonar ♪  ♪ Nunca te voy a decepcionar ♪  ♪ Nunca voy a correr y dejarte ♪  ♪ Nunca te haré llorar ♪  ♪ Nunca te diré adiós ♪  ♪ Nunca te mentiré y te haré daño ♪--- Espero que encuentres útil esta traducción."    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": ""}}
```

---

