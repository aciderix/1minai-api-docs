# AI for Audio

> Documentation générée depuis https://docs.1min.ai

---

## Table des matières

1. [Audio Translator](#audio-translator)
2. [Qwen3 LiveTranslate Flash - Audio Translator](#qwen3-livetranslate-flash---audio-translator)
3. [Whisper-1 - Audio Translator](#whisper-1---audio-translator)
4. [Google Lyria Music Generator](#google-lyria-music-generator)
5. [Music Generator](#music-generator)
6. [MusicGen Music Generator](#musicgen-music-generator)
7. [Suno PiAPI Music Generator](#suno-piapi-music-generator)
8. [Suno Music Generator](#suno-music-generator)
9. [Udio Music Generator](#udio-music-generator)
10. [ElevenLabs Speech-to-Text](#elevenlabs-speech-to-text)
11. [Long Speech - Speech to Text](#long-speech---speech-to-text)
12. [Medical Conversation - Speech to Text](#medical-conversation---speech-to-text)
13. [Medical Dictation - Speech to Text](#medical-dictation---speech-to-text)
14. [Phone Call - Speech to Text](#phone-call---speech-to-text)
15. [Qwen3 ASR Flash - Speech-to-Text](#qwen3-asr-flash---speech-to-text)
16. [Short Speech - Speech to Text](#short-speech---speech-to-text)
17. [Speech to Text](#speech-to-text)
18. [Telephony Short - Speech to Text](#telephony-short---speech-to-text)
19. [Telephony - Speech to Text](#telephony---speech-to-text)
20. [Whisper-1 - Speech to Text](#whisper-1---speech-to-text)
21. [ElevenLabs Text-to-Sound](#elevenlabs-text-to-sound)
22. [Text to Sound](#text-to-sound)
23. [ElevenLabs Text-to-Speech](#elevenlabs-text-to-speech)
24. [Google Text-to-Speech](#google-text-to-speech)
25. [OpenAI Text-to-Speech](#openai-text-to-speech)
26. [Qwen3 TTS Flash - Text-to-Speech](#qwen3-tts-flash---text-to-speech)
27. [Voice Changer](#voice-changer)
28. [ElevenLabs Voice Cloning](#elevenlabs-voice-cloning)
29. [ElevenLabs Voice Design](#elevenlabs-voice-design)
30. [ElevenLabs Voice Isolator](#elevenlabs-voice-isolator)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/audio-translator/audio-translator-tag -->

Translate spoken audio from any language to your target language using advanced AI models. Choose from multiple models optimized for different use cases, from simple translation to context-aware multilingual conversion with enhanced accuracy.

## Available Models​

Select a model below to view detailed documentation, parameters, and code examples:

[📄️Whisper-1Translate audio content from any language to any target language using advanced AI models](https://docs.1min.ai/docs/api/ai-for-audio/audio-translator/whisper-1)
[📄️Qwen3 LiveTranslate FlashQwen3 LiveTranslate Flash - Multilingual audio translation with vision-enhanced accuracy and text output](https://docs.1min.ai/docs/api/ai-for-audio/audio-translator/qwen3-livetranslate-flash)

## Common Use Cases​

- **Multilingual Content Creation** - Translate podcasts and videos for global audiences
- **Meeting Documentation** - Convert recorded meetings into translated transcripts
- **Educational Content** - Translate lectures and presentations for international students
- **Media Localization** - Adapt audio content for different markets with appropriate tone
- **Accessibility** - Create translated transcripts for hearing-impaired users
- **Business Communication** - Translate customer support calls and conference presentations
- **Cross-Language Communication** - Enable voice message translation and multilingual voice communication

## Endpoint​

All audio translator models use the same endpoint:

POST
`https://api.1min.ai/api/features`

## Authentication​

| Field | Value |
| --- | --- |
| API-KEY | <your-api-key> |
| Content-Type | application/json |

## General Request Structure​

```
{  "type": "AUDIO_TRANSLATOR",  "model": "<model-id>",  "conversationId": "AUDIO_TRANSLATOR",  "promptObject": {    "audioUrl": "path/to/audio.mp3",    // Model-specific parameters...  }}
```

Each model has different parameters and capabilities. Select a model above to see its specific documentation.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/audio-translator/qwen3-livetranslate-flash -->

Advanced multilingual audio translation powered by Alibaba Cloud. Qwen3 LiveTranslate Flash combines speech recognition, translation, and vision-enhanced context understanding to deliver accurate translations from audio content in 18 languages with text output.

**Note**: Audio files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before translation. The `audioUrl` parameter should contain the path returned from the Asset API upload.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type identifier. Must beAUDIO_TRANSLATOR |
| model | string | Yes | AI model identifier. Must beqwen3-livetranslate-flash |
| promptObject | object | Yes | Configuration object containing all translation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| audioUrl | string | Yes | Path to audio file (uploaded via Asset API) | - |
| target_lang | string | Yes | Target language code for translation output (see Language Options below) | - |
| source_lang | string | No | Source language code of the input audio (leave empty for auto-detection). | - |

### Language Options​

Both `source_lang` and `target_lang` support the following language codes:

| Language Code | Language |
| --- | --- |
| en | English |
| zh | Chinese |
| ru | Russian |
| fr | French |
| de | German |
| pt | Portuguese |
| es | Spanish |
| it | Italian |
| id | Indonesian |
| ko | Korean |
| ja | Japanese |
| vi | Vietnamese |
| th | Thai |
| ar | Arabic |
| yue | Cantonese |
| hi | Hindi |
| el | Greek |
| tr | Turkish |

If you're uncertain about the source language or the audio contains multiple languages, leave the `source_lang` parameter empty (or omit it) for automatic detection. Specifying the source language can improve translation accuracy when the language is known.

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "AUDIO_TRANSLATOR",  "model": "qwen3-livetranslate-flash",  "conversationId": "AUDIO_TRANSLATOR",  "promptObject": {    "audioUrl": "development/audios/2025_01_15_10_30_00_business_call.mp3",    "source_lang": "zh",    "target_lang": "en"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'AUDIO_TRANSLATOR',  model: 'qwen3-livetranslate-flash',  conversationId: 'AUDIO_TRANSLATOR',  promptObject: {    audioUrl: 'development/audios/2025_01_15_10_30_00_business_call.mp3',    source_lang: 'zh',    target_lang: 'en'  }})}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "AUDIO_TRANSLATOR","model": "qwen3-livetranslate-flash","conversationId": "AUDIO_TRANSLATOR","promptObject": {"audioUrl": "development/audios/2025_01_15_10_30_00_business_call.mp3","source_lang": "zh","target_lang": "en"}}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the audio file (upload via Asset API first)
Input audio language - leave blank for auto-detection
Language to translate the audio into

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "AUDIO_TRANSLATOR",  "model": "qwen3-livetranslate-flash",  "conversationId": "AUDIO_TRANSLATOR",  "promptObject": {    "audioUrl": "development/audios/2025_01_15_10_30_00_business_call.mp3",    "source_lang": "zh",    "target_lang": "en"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "75b52f76-aec9-4776-94bc-33e743fbe8d8",  "userId": "f944dd01-da40-405c-b698-708269eb9664",  "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",  "model": "qwen3-livetranslate-flash",  "type": "AUDIO_TRANSLATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2026-01-12T09:50:12.998Z",  "aiRecordDetail": {    "promptObject": {      "audioUrl": "development/audios/2026_01_12_16_27_19_160_812932.wav",      "source_lang": "en",      "target_lang": "vi"    },    "resultObject": [      "Chào mừng bạn đến với Google TTS Flash, cung cấp tổng hợp giọng nói đa ngôn ngữ tự nhiên và biểu cảm."    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": ""}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/audio-translator/whisper-1 -->

Translate spoken audio from any language to your target language using advanced AI models. Choose from multiple models including OpenAI's Whisper for audio transcription and translation, or Google's Gemini models for advanced translation with tone and style controls.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Authentication​

| Field | Value |
| --- | --- |
| API-KEY | <your-api-key> |
| Content-Type | application/json |

## Supported Models​

Loading available models...

## Interactive API Explorer​

Loading interactive playground...

## Request Parameters​

### Base Parameters (All Models)​

| Parameter | Type | Description | Required |
| --- | --- | --- | --- |
| type | string | Must beAUDIO_TRANSLATOR | ✅ |
| model | string | AI model to use | ✅ |
| conversationId | string | Conversation identifier | ✅ |
| promptObject.audioUrl | string | Path to the audio file to translate | ✅ |

### Whisper Model Parameters​

| Parameter | Type | Description | Required |
| --- | --- | --- | --- |
| promptObject.prompt | string | Optional prompt to guide the translation | ❌ |
| promptObject.response_format | string | Output format:text,json,srt,verbose_json,vtt | ❌ |
| promptObject.temperature | number | Randomness (0-1). Lower values for more focused output | ❌ |

### Gemini Model Parameters​

| Parameter | Type | Description | Required |
| --- | --- | --- | --- |
| promptObject.originalLanguage | string | Source language code (e.g.,en,es,fr) | ✅ |
| promptObject.targetLanguage | string | Target language code for translation | ✅ |
| promptObject.domain | string | Content domain for context-aware translation | ❌ |
| promptObject.tone | string | Desired tone of the translation | ❌ |
| promptObject.writingStyle | string | Writing style for the translation | ❌ |

## Response Format​

```
{}
```

## Use Cases​

- **Multilingual Content Creation**: Translate podcasts and videos for global audiences
- **Meeting Documentation**: Convert recorded meetings into translated transcripts
- **Educational Content**: Translate lectures and presentations for international students
- **Media Localization**: Adapt audio content for different markets with appropriate tone
- **Accessibility**: Create translated transcripts for hearing-impaired users

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/music-generator/lyria-music-generator -->

Generate professional-quality music compositions using Google's Lyria 2 model, powered by Vertex AI and DeepMind technology. Lyria creates 30-second WAV audio clips at 48kHz sample rate with advanced control over style, mood, and musical characteristics.

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Must be "MUSIC_GENERATOR" |
| model | string | Yes | Must be "lyria-002" |
| promptObject | object | Yes | Lyria-specific parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| prompt | string | Yes | Describe the music style, mood, genre, and instruments |
| negative_prompt | string | No | Describe what to avoid in the music |
| seed | number | No | Random seed for reproducible results |
| sample_count | number | No | Adjust the number of audio clips to generate for the prompt. (Cannot be used with Seed). |

## Interactive API Testing​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "MUSIC_GENERATOR",  "model": "lyria-002",  "conversationId": "MUSIC_GENERATOR",  "promptObject": {    "prompt": "upbeat electronic dance music",    "negative_prompt": ""  }}'
```

## Response Format​

Successful requests return an AI record with the generated music file URL in `resultObject`.

```
{  "uuid": "record-uuid",  "type": "MUSIC_GENERATOR",  "model": "lyria-002",  "status": "PROCESSING",  "promptObject": {    "prompt": "upbeat electronic dance music...",  },  "resultObject": ["https://storage.url/music-file.wav"]}
```

### Use Cases​

#### 🎬 Film & Video Production​

```
{  "prompt": "cinematic orchestral music with dramatic strings and epic brass, building tension",  "negative_prompt": "no percussion, no electronic elements"}
```

#### 🎮 Game Background Music​

```
{  "prompt": "ambient fantasy music with soft flutes and gentle harp, peaceful atmosphere",}
```

#### 📢 Commercial & Marketing​

```
{  "prompt": "upbeat corporate music with piano and light percussion, inspiring and positive",  "negative_prompt": "no heavy bass, no aggressive sounds"}
```

#### 🎧 Podcast Intros​

```
{  "prompt": "modern tech podcast intro with electronic beats and synthesizers, futuristic",  "seed": 42}
```

## Reference​

- [Vertex AI Music Generation Documentation](https://cloud.google.com/vertex-ai/generative-ai/docs/music/generate-music)
- [Google Lyria Overview](https://deepmind.google/discover/blog/transforming-the-future-of-music-creation/)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/music-generator/music-generator-tag -->

Generate original music compositions using AI

[📄️UdioGenerate original music compositions using Udio AI with flexible lyric types and style control](https://docs.1min.ai/docs/api/ai-for-audio/music-generator/udio-music-generator)
[📄️SunoGenerate original music compositions using Suno with latest model versions and custom lyric support](https://docs.1min.ai/docs/api/ai-for-audio/music-generator/suno-ttapi-music-generator)
[📄️MusicGenGenerate original music compositions using Meta's MusicGen with audio continuation and advanced sampling parameters](https://docs.1min.ai/docs/api/ai-for-audio/music-generator/musicgen-music-generator)
[📄️LyriaGenerate high-quality music using Google's Lyria AI model powered by Vertex AI](https://docs.1min.ai/docs/api/ai-for-audio/music-generator/lyria-music-generator)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/music-generator/musicgen-music-generator -->

Generate original music compositions using Meta's MusicGen model with advanced features including audio continuation, multiple model versions, and precise sampling control for professional music production.

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Must be "MUSIC_GENERATOR" |
| model | string | Yes | Must be "meta/musicgen:671ac645ce5e552cc63a54a2bbff63fcf798043055d2dac5fc9e36a837eedcfb" |
| conversationId | string | No | Conversation ID for context |
| promptObject | object | Yes | MusicGen-specific parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| model_version | string | Yes | Model size: "stereo-melody-large", "stereo-large", "melody-large", "large" |
| prompt | string | Conditional | Text description (required if noaudioUrl) |
| audioUrl | string | Conditional | Audio file URL for continuation (required if noprompt) |
| duration | number | Yes | Duration in seconds (1-30) |
| output_format | string | Yes | Output format: "mp3" or "wav" |
| normalization_strategy | string | Yes | Audio normalization: "loudness", "clip", "peak", "rms" |
| temperature | number | No | Sampling temperature (default: 1.0) |
| top_k | number | No | Top-k sampling (default: 250) |
| top_p | number | No | Top-p sampling (default: 0, disabled) |
| classifier_free_guidance | number | No | CFG scale (default: 3.0) |
| seed | number | No | Random seed for reproducibility |
| multi_band_diffusion | boolean | No | Enhanced audio quality (disabled for stereo models) |
| continuation | boolean | No | Enable audio continuation mode |
| continuation_start | number | Conditional | Start time for continuation (required ifcontinuationis true) |
| continuation_end | number | Conditional | End time for continuation (-1 for full audio) |

## Model Versions​

| Version | Channels | Features | Best For |
| --- | --- | --- | --- |
| stereo-melody-large | Stereo | Melody conditioning, largest model | High-quality stereo with melody input |
| stereo-large | Stereo | Large model, stereo output | High-quality stereo music |
| melody-large | Mono | Melody conditioning, large model | Melody-guided generation |
| large | Mono | Standard large model | General music generation |

## Key Features​

### Audio Continuation​

- **Continue Existing Audio**: Extend audio files seamlessly
- **Melody Conditioning**: Use audio as melodic reference without continuation
- **Precise Control**: Specify exact start/end points for continuation

### Advanced Sampling​

- **Temperature**: Control randomness and creativity
- **Top-k/Top-p**: Fine-tune token selection for quality vs diversity
- **Classifier-Free Guidance**: Balance prompt adherence vs creative freedom
- **Seed Control**: Reproducible results for consistent output

## Interactive API Testing​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "MUSIC_GENERATOR",  "model": "meta/musicgen:671ac645ce5e552cc63a54a2bbff63fcf798043055d2dac5fc9e36a837eedcfb",  "conversationId": "MUSIC_GENERATOR",  "promptObject": {    "model_version": "stereo-melody-large",    "prompt": "upbeat electronic music with synthesizer leads and driving bass",    "duration": 10,    "output_format": "mp3",    "normalization_strategy": "loudness",    "temperature": 1,    "top_k": 250,    "top_p": 0,    "classifier_free_guidance": 3,    "multi_band_diffusion": false,    "continuation": false  }}'
```

## Response Format​

Successful requests return:

```
{}
```

## Example Requests​

### Electronic Music Generation​

```
{  "type": "MUSIC_GENERATOR",  "model": "meta/musicgen:671ac645ce5e552cc63a54a2bbff63fcf798043055d2dac5fc9e36a837eedcfb",  "promptObject": {    "model_version": "stereo-melody-large",    "prompt": "energetic electronic dance music with pulsing synthesizers, heavy bass drops, and crisp hi-hats",    "duration": 15,    "output_format": "wav",    "normalization_strategy": "loudness",    "temperature": 1.2,    "top_k": 200,    "classifier_free_guidance": 4  }}
```

### Classical Music with High Quality​

```
{  "type": "MUSIC_GENERATOR",  "model": "meta/musicgen:671ac645ce5e552cc63a54a2bbff63fcf798043055d2dac5fc9e36a837eedcfb",  "promptObject": {    "model_version": "large",    "prompt": "elegant classical piano piece in minor key with emotional crescendos and delicate arpeggios",    "duration": 20,    "output_format": "wav",    "normalization_strategy": "peak",    "temperature": 0.8,    "top_k": 150,    "classifier_free_guidance": 3.5,    "multi_band_diffusion": true  }}
```

### Audio Continuation​

```
{  "type": "MUSIC_GENERATOR",  "model": "meta/musicgen:671ac645ce5e552cc63a54a2bbff63fcf798043055d2dac5fc9e36a837eedcfb",  "promptObject": {    "model_version": "stereo-large",    "audioUrl": "https://example.com/audio.wav",    "continuation": true,    "continuation_start": 10,    "continuation_end": 20,    "duration": 10,    "output_format": "mp3",    "normalization_strategy": "loudness",    "temperature": 1.0,    "classifier_free_guidance": 3  }}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/music-generator/suno-piapi-music-generator -->

Generate original music compositions using Suno PiAPI with flexible generation modes. Choose between simple music generation with AI-created lyrics or custom mode with detailed control over all aspects.

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Must be "MUSIC_GENERATOR" |
| model | string | Yes | Must be "suno-piapi" |
| conversationId | string | No | Conversation ID for context |
| promptObject | object | Yes | Suno PiAPI-specific parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| task_type | string | Yes | "generate_music" or "generate_music_custom" |
| gpt_description_prompt | string | Conditional | Required for "generate_music" mode |
| prompt | string | No | Custom lyrics for the song |
| make_instrumental | boolean | No | Whether to create instrumental version |
| title | string | No | Song title |
| tags | string | No | Genre tags, comma-separated |
| negative_tags | string | No | Tags to avoid, comma-separated |

## Generation Modes​

### Simple Mode (generate_music)​

- AI automatically creates both music and lyrics
- Only requires a description prompt
- Best for quick music generation

### Custom Mode (generate_music_custom)​

- Full control over lyrics, title, and tags
- More detailed customization options
- Better for specific creative requirements

## Interactive API Testing​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "MUSIC_GENERATOR",  "model": "suno-piapi",  "conversationId": "MUSIC_GENERATOR",  "promptObject": {    "task_type": "generate_music",    "gpt_description_prompt": "upbeat pop song about summer adventures",    "prompt": "",    "make_instrumental": false,    "title": "",    "tags": "pop, upbeat, summer",    "negative_tags": "sad, slow"  }}'
```

## Response Format​

Successful requests return:

```
{}
```

## Key Features​

### Dual Generation Modes​

- **Simple Mode**: Quick generation with AI-created lyrics based on description
- **Custom Mode**: Full creative control with custom lyrics and detailed settings

### Style Control​

- **Genre Tags**: Specify desired musical styles and genres
- **Negative Tags**: Avoid unwanted styles or elements
- **Instrumental Option**: Create vocal or instrumental versions

### Content Customization​

- **Custom Lyrics**: Provide your own song lyrics
- **Title Influence**: Song title affects the overall theme and style
- **Mood Control**: Description prompt influences the emotional tone

## Example Requests​

### Simple Pop Song​

```
{  "type": "MUSIC_GENERATOR",  "model": "suno-piapi",  "promptObject": {    "task_type": "generate_music",    "gpt_description_prompt": "energetic pop song about friendship and good times with catchy chorus",    "tags": "pop, energetic, friendship",    "negative_tags": "sad, slow",    "make_instrumental": false  }}
```

### Custom Rock Ballad​

```
{  "type": "MUSIC_GENERATOR",  "model": "suno-piapi",  "promptObject": {    "task_type": "generate_music_custom",    "prompt": "[Verse 1]\nStanding on the edge of time\nWondering if you'll still be mine\nMemories fade but love remains\nThrough the joy and through the pain\n\n[Chorus]\nWe'll find our way back home\nNo matter how far we roam\nTogether we are strong\nThis is where we belong",    "title": "Way Back Home",    "tags": "rock, ballad, emotional",    "negative_tags": "fast, electronic",    "make_instrumental": false  }}
```

### Instrumental Jazz​

```
{  "type": "MUSIC_GENERATOR",  "model": "suno-piapi",  "promptObject": {    "task_type": "generate_music",    "gpt_description_prompt": "smooth jazz instrumental with piano and saxophone",    "tags": "jazz, smooth, instrumental, piano, saxophone",    "negative_tags": "vocals, rock, electronic",    "make_instrumental": true  }}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/music-generator/suno-ttapi-music-generator -->

Generate original music compositions using Suno with access to the latest Suno model versions including v4 and v4.5. Features custom lyric support and advanced controls for professional music creation.

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Must be "MUSIC_GENERATOR" |
| model | string | Yes | Must be "suno-ttapi" |
| conversationId | string | No | Conversation ID for context |
| promptObject | object | Yes | Suno - specific parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| mv | string | Yes | Model version: "chirp-v3-0", "chirp-v3-5", "chirp-v4", "chirp-v4-5" |
| custom | boolean | Yes | Whether to use custom mode (true) or auto mode (false) |
| prompt | string | Conditional | Required whencustomis true - custom lyrics |
| gpt_description_prompt | string | Conditional | Required whencustomis false - music description |
| instrumental | boolean | No | Whether to create instrumental version |
| title | string | No | Song title |
| tags | string | No | Genre tags, comma-separated |

## Model Versions​

| Version | Features | Best For |
| --- | --- | --- |
| chirp-v4-5 | Latest model with improved quality | Professional projects |
| chirp-v4 | Advanced model with better coherence | High-quality music |
| chirp-v3-5 | Enhanced v3 with stability improvements | Balanced quality/speed |
| chirp-v3-0 | Original stable model | Basic music generation |

## Generation Modes​

### Custom Mode (custom: true)​

- Provide your own lyrics
- Full control over song structure
- Best for specific lyrical content

### Auto Mode (custom: false)​

- AI generates lyrics from description
- Quick and simple generation
- Best for concept exploration

## Interactive API Testing​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "MUSIC_GENERATOR",  "model": "suno-ttapi",  "conversationId": "MUSIC_GENERATOR",  "promptObject": {    "mv": "chirp-v4",    "custom": false,    "gpt_description_prompt": "upbeat indie rock song about chasing dreams",    "prompt": "",    "instrumental": false,    "title": "",    "tags": "indie rock, upbeat, dreams"  }}'
```

## Response Format​

Successful requests return:

```
{}
```

## Example Requests​

### Auto Mode Rock Song​

```
{  "type": "MUSIC_GENERATOR",  "model": "suno-ttapi",  "promptObject": {    "mv": "chirp-v4-5",    "custom": false,    "gpt_description_prompt": "powerful rock anthem about overcoming obstacles and finding inner strength",    "title": "Rise Above",    "tags": "rock, anthem, powerful, guitar",    "instrumental": false  }}
```

### Custom Folk Song​

```
{  "type": "MUSIC_GENERATOR",  "model": "suno-ttapi",  "promptObject": {    "mv": "chirp-v4",    "custom": true,    "prompt": "[Verse 1]\nBy the riverside where willows grow\nI found a place where time moves slow\nThe water whispers ancient tales\nOf love that never fails\n\n[Chorus]\nTake me to the river\nWhere my heart can heal\nIn the flowing water\nFind what's truly real",    "title": "River Song",    "tags": "folk, acoustic, peaceful, nature",    "instrumental": false  }}
```

### Instrumental Jazz​

```
{  "type": "MUSIC_GENERATOR",  "model": "suno-ttapi",  "promptObject": {    "mv": "chirp-v4-5",    "custom": false,    "gpt_description_prompt": "sophisticated jazz composition with piano, bass, and subtle drums",    "tags": "jazz, instrumental, piano, sophisticated",    "instrumental": true  }}
```

## Model Version Comparison​

### chirp-v4-5 (Recommended)​

- **Quality**: Highest
- **Coherence**: Excellent song structure
- **Naturalness**: Most human-like vocals
- **Use Case**: Professional projects, final versions

### chirp-v4​

- **Quality**: High
- **Coherence**: Good song structure
- **Features**: Improved lyrical flow
- **Use Case**: Quality projects, detailed work

### chirp-v3-5​

- **Quality**: Good
- **Stability**: Enhanced reliability
- **Speed**: Faster than v4 models
- **Use Case**: Balanced quality/performance

### chirp-v3-0​

- **Quality**: Standard
- **Reliability**: Very stable
- **Speed**: Fastest generation
- **Use Case**: Quick prototypes, testing ideas

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/music-generator/udio-music-generator -->

Generate original music compositions using Udio AI with advanced features including flexible lyric types, negative tags for better control, and seed reproduction for consistent results.

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Must be "MUSIC_GENERATOR" |
| model | string | Yes | Must be "music-u" |
| conversationId | string | No | Conversation ID for context |
| promptObject | object | Yes | Udio-specific parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| lyrics_type | string | Yes | Type of lyrics: "generate", "instrumental", "user" |
| task_type | string | Yes | Type of task, must be "generate_music" |
| gpt_description_prompt | string | Yes | Describe the style and mood of music |
| prompt | string | No | Custom lyrics (when lyrics_type is "user") |
| make_instrumental | boolean | No | Whether to create instrumental version |
| title | string | No | Song title |
| tags | string | No | Genre tags, comma-separated |
| negative_tags | string | No | Tags to avoid, comma-separated |
| seed | number | No | Random seed (-1 for random) |

## Interactive API Testing​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "MUSIC_GENERATOR",  "model": "music-u",  "conversationId": "MUSIC_GENERATOR",  "promptObject": {    "lyrics_type": "generate",    "task_type": "generate_music",    "gpt_description_prompt": "upbeat electronic dance music with energetic beats",    "prompt": "",    "make_instrumental": false,    "title": "",    "tags": "electronic, dance, upbeat",    "negative_tags": "slow, acoustic",    "seed": -1  }}'
```

## Response Format​

Successful requests return:

```
{}
```

## Example Requests​

### Electronic Dance Music​

```
{  "type": "MUSIC_GENERATOR",  "model": "music-u",  "promptObject": {    "lyrics_type": "generate",    "task_type": "generate_music",    "gpt_description_prompt": "high-energy electronic dance music with pulsing synths and driving beats",    "tags": "electronic, dance, EDM, synth",    "negative_tags": "acoustic, slow",    "make_instrumental": false  }}
```

### Custom Lyrics Folk Song​

```
{  "type": "MUSIC_GENERATOR",  "model": "music-u",  "promptObject": {    "lyrics_type": "user",    "task_type": "generate_music",    "gpt_description_prompt": "gentle folk song with acoustic guitar and soft vocals",    "prompt": "Walking down the winding road\nCarrying my heavy load\nSunshine breaks through cloudy skies\nHope is dancing in my eyes",    "tags": "folk, acoustic, gentle",    "title": "Winding Road"  }}
```

### Instrumental Jazz​

```
{  "type": "MUSIC_GENERATOR",  "model": "music-u",  "promptObject": {    "lyrics_type": "instrumental",    "task_type": "generate_music",    "gpt_description_prompt": "smooth jazz with saxophone, piano, and walking bass line",    "tags": "jazz, smooth, instrumental, saxophone",    "negative_tags": "vocals, rock",    "make_instrumental": true  }}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/elevenlabs-speech-to-text -->

Convert audio files and speech to accurate text transcriptions using ElevenLabs' advanced AI speech recognition technology.

**Note**: Audio files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before transcription. The `audioUrl` parameter should contain the path returned from the Asset API upload.

## Supported Models​

- `elevenlabs-speech-to-text`: ElevenLabs Speech-to-Text transcription service

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type, must be "SPEECH_TO_TEXT" |
| model | string | Yes | Model identifier, use "elevenlabs-speech-to-text" |
| promptObject.audioUrl | string | Yes | Path to audio file (uploaded via Asset API) |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Supported Audio Formats​

- **MP3** - MPEG Audio Layer III
- **WAV** - Waveform Audio File Format
- **M4A** - MPEG-4 Audio
- **FLAC** - Free Lossless Audio Codec
- **MP4** - MPEG-4 Part 14 (audio only)
- **WEBM** - WebM Audio
- **OGG** - Ogg Vorbis

## Language Support​

The API supports automatic language detection or you can specify:

- `en` - English
- `es` - Spanish
- `fr` - French
- `de` - German
- `it` - Italian
- `pt` - Portuguese
- `ru` - Russian
- `ja` - Japanese
- `ko` - Korean
- `zh` - Chinese
- `ar` - Arabic
- `hi` - Hindi

And many more languages supported by ElevenLabs.

## Code Example​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "SPEECH_TO_TEXT","model": "elevenlabs-speech-to-text","promptObject": {  "audioUrl": "audios/2025_10_21_08_22_58_741_short.mp3"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SPEECH_TO_TEXT',  model: 'elevenlabs-speech-to-text',  promptObject: {    audioUrl: 'audios/2025_10_21_08_22_58_741_short.mp3'  }})});
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {  "Content-Type": "application/json",  "API-KEY": "YOUR_API_KEY"}data = {  "type": "SPEECH_TO_TEXT",  "model": "elevenlabs-speech-to-text",  "promptObject": {      "audioUrl": "audios/2025_10_21_08_22_58_741_short.mp3"  }}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

### API Playground

`https://api.1min.ai/api/features`
Path to the audio file you want to transcribe (upload via Asset API first)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "SPEECH_TO_TEXT",  "model": "elevenlabs-speech-to-text",  "promptObject": {    "audioUrl": "audios/2025_10_21_08_22_58_741_short.mp3"  }}'
```

## Use Cases​

- **Meeting Transcription**: Convert recorded meetings and calls into searchable text
- **Content Creation**: Transcribe podcasts, interviews, and videos for accessibility
- **Research**: Convert research interviews and focus groups into analyzable text
- **Legal Documentation**: Transcribe depositions, hearings, and legal proceedings
- **Education**: Create transcripts of lectures, seminars, and educational content
- **Media Production**: Generate subtitles and captions for videos and broadcasts
- **Customer Service**: Transcribe customer calls for quality assurance and training

## Tips for Best Results​

1. **Upload First**: Use the Asset API to upload your audio file before transcription
2. **Audio Quality**: Use high-quality audio files with minimal background noise
3. **File Size**: Keep files under 50MB for optimal processing speed
4. **Format**: Use common formats like MP3, WAV, or M4A for best compatibility
5. **Clear Speech**: Ensure speakers speak clearly with minimal mumbling or fast speech
6. **File Path**: Use the exact `audioUrl` path returned from the Asset API upload

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/long-speech-speech-to-text -->

Convert long-form audio files and extended speech recordings to accurate text transcriptions with optimized processing for lengthy content. Perfect for podcasts, lectures, meetings, and other extended audio content.

**Note**: Audio files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before transcription. The `audioUrl` parameter should contain the path returned from the Asset API upload.

## Supported Models​

- `latest_long`: Optimized for long-form audio content with enhanced processing capabilities

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Supported Audio Formats​

- **MP3** - MPEG Audio Layer III
- **WAV** - Waveform Audio File Format
- **M4A** - MPEG-4 Audio
- **FLAC** - Free Lossless Audio Codec
- **MP4** - MPEG-4 Part 14 (audio only)
- **WEBM** - WebM Audio
- **OGG** - Ogg Vorbis

## Language Support​

The API supports various languages including:

- `en-US` - English (US)
- `en-GB` - English (UK)
- `vi-VN` - Vietnamese
- `es-ES` - Spanish
- `fr-FR` - French
- `de-DE` - German
- `it-IT` - Italian
- `pt-PT` - Portuguese
- `ru-RU` - Russian
- `ja-JP` - Japanese
- `ko-KR` - Korean
- `zh-CN` - Chinese (Simplified)
- `ar-SA` - Arabic

**Note**: For a complete list of all supported languages and their language codes, please refer to the [Google Cloud Text-to-Speech documentation](https://cloud.google.com/text-to-speech/docs/list-voices-and-types#list_of_all_supported_languages).

## Code Example​

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type, must be "SPEECH_TO_TEXT" |
| model | string | Yes | Model identifier, use "latest_long" |
| promptObject.audioUrl | string | Yes | Path to audio file (uploaded via Asset API) |
| promptObject.language | string | Yes | Language code for transcription (e.g., "en-US", "en-US") |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "SPEECH_TO_TEXT","model": "latest_long","promptObject": {  "audioUrl": "audios/2025_10_21_08_22_58_741_short.mp3",  "language": "en-US"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SPEECH_TO_TEXT',  model: 'latest_long',  promptObject: {    audioUrl: 'audios/2025_10_21_08_22_58_741_short.mp3',    language: 'en-US'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "SPEECH_TO_TEXT","model": "latest_long","promptObject": {  "audioUrl": "audios/2025_10_21_08_22_58_741_short.mp3",  "language": "en-US"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

### API Playground

`https://api.1min.ai/api/features`
Path to the audio file you want to transcribe (upload via Asset API first)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "SPEECH_TO_TEXT",  "model": "latest_long",  "promptObject": {    "audioUrl": "audios/2025_10_21_08_22_58_741_short.mp3",    "language": "en-US"  }}'
```

## Use Cases​

- **Podcast Transcription**: Convert full podcast episodes into searchable text content
- **Lecture Recording**: Transcribe educational content and university lectures
- **Meeting Documentation**: Create complete transcripts of lengthy business meetings
- **Interview Processing**: Convert research interviews and focus group sessions
- **Webinar Content**: Generate text versions of online seminars and training sessions
- **Legal Proceedings**: Transcribe depositions, court hearings, and legal consultations
- **Conference Talks**: Create accessible text versions of conference presentations
- **Documentary Production**: Generate transcripts for documentary interviews and narration

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/medical-conversation-speech-to-text -->

Convert medical conversations and healthcare dialogues to accurate text transcriptions with specialized processing for medical terminology, multi-speaker scenarios, and clinical documentation. Perfect for doctor-patient consultations, medical team discussions, and healthcare meetings.

**Note**: Audio files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before transcription. The `audioUrl` parameter should contain the path returned from the Asset API upload.

## Supported Models​

- `medical_conversation`: Specialized for medical conversations with enhanced medical terminology recognition and multi-speaker identification

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Supported Audio Formats​

- **MP3** - MPEG Audio Layer III
- **WAV** - Waveform Audio File Format
- **M4A** - MPEG-4 Audio
- **FLAC** - Free Lossless Audio Codec
- **MP4** - MPEG-4 Part 14 (audio only)
- **WEBM** - WebM Audio
- **OGG** - Ogg Vorbis

## Language Support​

The API supports various languages including:

- `en-US` - English (US)
- `en-GB` - English (UK)
- `vi-VN` - Vietnamese
- `es-ES` - Spanish
- `fr-FR` - French
- `de-DE` - German
- `it-IT` - Italian
- `pt-PT` - Portuguese
- `ru-RU` - Russian
- `ja-JP` - Japanese
- `ko-KR` - Korean
- `zh-CN` - Chinese (Simplified)
- `ar-SA` - Arabic

**Note**: For a complete list of all supported languages and their language codes, please refer to the [Google Cloud Text-to-Speech documentation](https://cloud.google.com/text-to-speech/docs/list-voices-and-types#list_of_all_supported_languages).

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type, must be "SPEECH_TO_TEXT" |
| model | string | Yes | Model identifier, use "medical_conversation" |
| promptObject.audioUrl | string | Yes | Path to audio file (uploaded via Asset API) |
| promptObject.language | string | Yes | Language code for transcription (e.g., "en-US", "vi-VN") |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "SPEECH_TO_TEXT","model": "medical_conversation","promptObject": {  "audioUrl": "audios/2025_10_21_08_22_58_741_medical_conversation.m4a",  "language": "en-US"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SPEECH_TO_TEXT',  model: 'medical_conversation',  promptObject: {    audioUrl: 'audios/2025_10_21_08_22_58_741_medical_conversation.m4a',    language: 'en-US'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "SPEECH_TO_TEXT","model": "medical_conversation","promptObject": {  "audioUrl": "audios/2025_10_21_08_22_58_741_medical_conversation.m4a",  "language": "en-US"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

### API Playground

`https://api.1min.ai/api/features`
Path to the medical conversation audio file (upload via Asset API first)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "SPEECH_TO_TEXT",  "model": "medical_conversation",  "promptObject": {    "audioUrl": "audios/2025_10_21_08_22_58_741_medical_conversation.m4a",    "language": "en-US"  }}'
```

## Use Cases​

- **Doctor-Patient Consultations**: Transcribe medical appointments and clinical visits
- **Medical Team Meetings**: Document healthcare team discussions and case reviews
- **Patient History Taking**: Convert medical history interviews into structured text
- **Clinical Rounds**: Transcribe bedside discussions and patient presentations
- **Telemedicine Sessions**: Create records of virtual healthcare consultations
- **Medical Training**: Document educational conversations and clinical teaching
- **Multidisciplinary Conferences**: Transcribe complex medical team discussions
- **Emergency Department Conversations**: Capture critical communication in fast-paced environments

## Tips for Best Results​

1. **Upload First**: Use the Asset API to upload your audio file before transcription
2. **Clear Audio Quality**: Ensure all speakers are clearly audible with minimal background noise
3. **Medical Context**: The model is optimized for medical terminology and healthcare conversations
4. **Multi-Speaker**: Works best with 2-5 speakers in medical consultation scenarios
5. **Language Selection**: Choose the correct language for best medical terminology recognition
6. **Audio Length**: Optimal for conversations lasting 1-60 minutes
7. **Speaker Positioning**: Ensure all participants are positioned near the recording device

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/medical-dictation-speech-to-text -->

Convert medical dictation and clinical notes to accurate text transcriptions with specialized processing for medical terminology, clinical abbreviations, and healthcare documentation formats. Perfect for physician dictation, clinical notes, patient records, and medical documentation.

**Note**: Audio files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before transcription. The `audioUrl` parameter should contain the path returned from the Asset API upload.

## Supported Models​

- `medical_dictation`: Specialized for medical dictation with enhanced medical terminology recognition and clinical formatting

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Supported Audio Formats​

- **MP3** - MPEG Audio Layer III
- **WAV** - Waveform Audio File Format
- **M4A** - MPEG-4 Audio
- **FLAC** - Free Lossless Audio Codec
- **MP4** - MPEG-4 Part 14 (audio only)
- **WEBM** - WebM Audio
- **OGG** - Ogg Vorbis

## Language Support​

The API supports various languages including:

- `en-US` - English (US)
- `en-GB` - English (UK)
- `vi-VN` - Vietnamese
- `es-ES` - Spanish
- `fr-FR` - French
- `de-DE` - German
- `it-IT` - Italian
- `pt-PT` - Portuguese
- `ru-RU` - Russian
- `ja-JP` - Japanese
- `ko-KR` - Korean
- `zh-CN` - Chinese (Simplified)
- `ar-SA` - Arabic

**Note**: For a complete list of all supported languages and their language codes, please refer to the [Google Cloud Text-to-Speech documentation](https://cloud.google.com/text-to-speech/docs/list-voices-and-types#list_of_all_supported_languages).

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type, must be "SPEECH_TO_TEXT" |
| model | string | Yes | Model identifier, use "medical_dictation" |
| promptObject.audioUrl | string | Yes | Path to audio file (uploaded via Asset API) |
| promptObject.language | string | Yes | Language code for transcription (e.g., "en-US", "vi-VN") |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "SPEECH_TO_TEXT","model": "medical_dictation","promptObject": {  "audioUrl": "audios/2025_10_21_08_22_58_741_medical_dictation.m4a",  "language": "en-US"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SPEECH_TO_TEXT',  model: 'medical_dictation',  promptObject: {    audioUrl: 'audios/2025_10_21_08_22_58_741_medical_dictation.m4a',    language: 'en-US'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "SPEECH_TO_TEXT","model": "medical_dictation","promptObject": {  "audioUrl": "audios/2025_10_21_08_22_58_741_medical_dictation.m4a",  "language": "en-US"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

### API Playground

`https://api.1min.ai/api/features`
Path to the medical dictation audio file (upload via Asset API first)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "SPEECH_TO_TEXT",  "model": "medical_dictation",  "promptObject": {    "audioUrl": "audios/2025_10_21_08_22_58_741_medical_dictation.m4a",    "language": "en-US"  }}'
```

## Use Cases​

- **Clinical Notes**: Transcribe physician dictation into structured clinical documentation
- **Patient Records**: Convert dictated patient information and medical histories
- **Discharge Summaries**: Create comprehensive discharge documentation from dictation
- **Operative Reports**: Transcribe surgical procedure descriptions and outcomes
- **Diagnostic Reports**: Convert radiology, pathology, and laboratory result dictation
- **Progress Notes**: Document patient care updates and treatment plans
- **Prescription Dictation**: Accurately transcribe medication orders and instructions
- **Medical Letters**: Create referral letters and communication between healthcare providers

## Tips for Best Results​

1. **Upload First**: Use the Asset API to upload your audio file before transcription
2. **Clear Dictation**: Speak clearly and at a moderate pace for best results
3. **Medical Terminology**: The model is optimized for medical terminology and abbreviations
4. **Structured Format**: Works best with organized dictation following clinical documentation patterns
5. **Language Selection**: Choose the correct language for accurate medical terminology recognition
6. **Audio Quality**: Ensure clear, noise-free audio for optimal transcription accuracy
7. **Consistent Speaker**: Single speaker dictation produces the most accurate results

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/phone-call-speech-to-text -->

Convert phone call recordings and telephony audio to accurate text transcriptions with specialized processing optimized for phone call audio quality and characteristics. Perfect for customer service calls, business communications, and phone interviews.

**Note**: Audio files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before transcription. The `audioUrl` parameter should contain the path returned from the Asset API upload.

## Supported Models​

- `phone_call`: Specialized for phone call audio with enhanced processing for telephony audio characteristics

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Supported Audio Formats​

- **MP3** - MPEG Audio Layer III
- **WAV** - Waveform Audio File Format (common for phone recordings)
- **M4A** - MPEG-4 Audio
- **FLAC** - Free Lossless Audio Codec
- **MP4** - MPEG-4 Part 14 (audio only)
- **WEBM** - WebM Audio
- **OGG** - Ogg Vorbis

## Language Support​

The API supports various languages including:

- `en-US` - English (US)
- `en-GB` - English (UK)
- `vi-VN` - Vietnamese
- `es-ES` - Spanish
- `fr-FR` - French
- `de-DE` - German
- `it-IT` - Italian
- `pt-PT` - Portuguese
- `ru-RU` - Russian
- `ja-JP` - Japanese
- `ko-KR` - Korean
- `zh-CN` - Chinese (Simplified)
- `ar-SA` - Arabic

**Note**: For a complete list of all supported languages and their language codes, please refer to the [Google Cloud Text-to-Speech documentation](https://cloud.google.com/text-to-speech/docs/list-voices-and-types#list_of_all_supported_languages).

## Code Example​

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type, must be "SPEECH_TO_TEXT" |
| model | string | Yes | Model identifier, use "phone_call" |
| promptObject.audioUrl | string | Yes | Path to audio file (uploaded via Asset API) |
| promptObject.language | string | Yes | Language code for transcription (e.g., "vi-VN", "en-US") |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "SPEECH_TO_TEXT","model": "phone_call","promptObject": {  "audioUrl": "audios/2025_02_20_16_26_08_652_New_Recording.m4a",  "language": "en-US"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SPEECH_TO_TEXT',  model: 'phone_call',  promptObject: {    audioUrl: 'audios/2025_02_20_16_26_08_652_New_Recording.m4a',    language: 'en-US'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "SPEECH_TO_TEXT","model": "phone_call","promptObject": {  "audioUrl": "audios/2025_02_20_16_26_08_652_New_Recording.m4a",  "language": "en-US"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

### API Playground

`https://api.1min.ai/api/features`
Path to the phone call audio file you want to transcribe (upload via Asset API first)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "SPEECH_TO_TEXT",  "model": "phone_call",  "promptObject": {    "audioUrl": "audios/2025_02_20_16_26_08_652_New_Recording.m4a",    "language": "en-US"  }}'
```

## Use Cases​

- **Customer Service**: Transcribe customer support calls for quality assurance and training
- **Sales Calls**: Convert sales conversations into searchable text for CRM systems
- **Phone Interviews**: Create transcripts of recruitment interviews and research calls
- **Conference Calls**: Document business meetings and conference calls
- **Legal Depositions**: Transcribe legal proceedings conducted over the phone
- **Telehealth**: Convert medical consultations to text for patient records
- **Market Research**: Transcribe phone surveys and market research interviews
- **Call Center Analytics**: Analyze customer interactions and sentiment

## Tips for Best Results​

1. **Upload First**: Use the Asset API to upload your phone call recording before transcription
2. **Audio Quality**: Phone call quality can vary - ensure the recording is as clear as possible
3. **Format Compatibility**: WAV and MP3 are commonly used formats for phone recordings
4. **Language Selection**: Choose the correct language for best accuracy results
5. **Speaker Separation**: The model can identify different speakers in the conversation
6. **Background Noise**: Minimize background noise during phone recordings when possible

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/qwen3-asr-flash -->

High-performance audio-to-text conversion by Alibaba Cloud optimized for short audio files. Qwen3 ASR Flash features multilingual support covering 27 languages and Chinese dialects with advanced noise reduction and emotion recognition.

**Note**: Audio files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before transcription. The `audioUrl` parameter should contain the path returned from the Asset API upload.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type identifier. Must beSPEECH_TO_TEXT |
| model | string | Yes | AI model identifier. Must beqwen3-asr-flash |
| promptObject | object | Yes | Configuration object containing all transcription parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| audioUrl | string | Yes | Path to audio file (uploaded via Asset API).Maximum file size: 10MB.Supported formats: aac, amr, avi, aiff, flac, flv, m4a, mkv, mp3, mpeg, ogg, opus, wav, webm, wma, wmv | - |
| language | string | No | Input language code (see Language Options below) | - |
| enable_itn | boolean | No | Enable Inverse Text Normalization (applicable to Chinese and English only) | false |

### Language Options​

Specify the language of the audio to improve recognition accuracy. If the language is uncertain or includes multiple languages, leave this parameter unspecified for automatic detection.

| Language Code | Language |
| --- | --- |
| zh | Chinese (Mandarin, Sichuanese, Minnan, Wu) |
| yue | Cantonese |
| en | English |
| ja | Japanese |
| de | German |
| ko | Korean |
| ru | Russian |
| fr | French |
| pt | Portuguese |
| ar | Arabic |
| it | Italian |
| es | Spanish |
| hi | Hindi |
| id | Indonesian |
| th | Thai |
| tr | Turkish |
| uk | Ukrainian |
| vi | Vietnamese |
| cs | Czech |
| da | Danish |
| fil | Filipino |
| fi | Finnish |
| is | Icelandic |
| ms | Malay |
| no | Norwegian |
| pl | Polish |
| sv | Swedish |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "SPEECH_TO_TEXT",  "model": "qwen3-asr-flash",  "promptObject": {    "audioUrl": "development/audios/2025_01_15_18_30_45_001_meeting.mp3",    "language": "en",    "enable_itn": true  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SPEECH_TO_TEXT',  model: 'qwen3-asr-flash',  promptObject: {    audioUrl: 'development/audios/2025_01_15_18_30_45_001_meeting.mp3',    language: 'en',    enable_itn: true  }})}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "SPEECH_TO_TEXT","model": "qwen3-asr-flash","promptObject": {"audioUrl": "development/audios/2025_01_15_18_30_45_001_meeting.mp3","language": "en","enable_itn": True}}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the audio file (upload via Asset API first)
Specify if known for better accuracy, or leave blank for auto-detection
Convert spoken form to written form (Chinese and English only)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "SPEECH_TO_TEXT",  "model": "qwen3-asr-flash",  "promptObject": {    "audioUrl": "development/audios/2025_01_15_18_30_45_001_meeting.mp3",    "enable_itn": false  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "acddedab-4525-44d7-a507-0cdcdf51c773",  "userId": "f944dd01-da40-405c-b698-708269eb9664",  "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",  "model": "qwen3-asr-flash",  "type": "SPEECH_TO_TEXT",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2026-01-12T09:39:12.997Z",  "aiRecordDetail": {    "promptObject": {      "audioUrl": "development/audios/2026_01_12_16_27_19_160_812932.wav",      "language": "en",      "enable_itn": false    },    "resultObject": [      "Welcome to Google's Read TTS Flash, offering natural and expressive multilingual speech synthesis."    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": ""}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/short-speech-speech-to-text -->

Convert short-form audio files and brief speech recordings to accurate text transcriptions with fast processing optimized for quick content. Perfect for voice notes, short recordings, commands, and brief audio clips.

**Note**: Audio files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before transcription. The `audioUrl` parameter should contain the path returned from the Asset API upload.

## Supported Models​

- `latest_short`: Optimized for short-form audio content with fast processing capabilities

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Supported Audio Formats​

- **MP3** - MPEG Audio Layer III
- **WAV** - Waveform Audio File Format
- **M4A** - MPEG-4 Audio
- **FLAC** - Free Lossless Audio Codec
- **MP4** - MPEG-4 Part 14 (audio only)
- **WEBM** - WebM Audio
- **OGG** - Ogg Vorbis

## Language Support​

The API supports various languages including:

- `en-US` - English (US)
- `en-GB` - English (UK)
- `vi-VN` - Vietnamese
- `es-ES` - Spanish
- `fr-FR` - French
- `de-DE` - German
- `it-IT` - Italian
- `pt-PT` - Portuguese
- `ru-RU` - Russian
- `ja-JP` - Japanese
- `ko-KR` - Korean
- `zh-CN` - Chinese (Simplified)
- `ar-SA` - Arabic

**Note**: For a complete list of all supported languages and their language codes, please refer to the [Google Cloud Text-to-Speech documentation](https://cloud.google.com/text-to-speech/docs/list-voices-and-types#list_of_all_supported_languages).

## Code Example​

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type, must be "SPEECH_TO_TEXT" |
| model | string | Yes | Model identifier, use "latest_short" |
| promptObject.audioUrl | string | Yes | Path to audio file (uploaded via Asset API) |
| promptObject.language | string | Yes | Language code for transcription (e.g., "en-US", "en-US") |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "SPEECH_TO_TEXT","model": "latest_short","promptObject": {  "audioUrl": "audios/2025_10_21_08_22_58_741_short.mp3",  "language": "en-US"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SPEECH_TO_TEXT',  model: 'latest_short',  promptObject: {    audioUrl: 'audios/2025_10_21_08_22_58_741_short.mp3',    language: 'en-US'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "SPEECH_TO_TEXT","model": "latest_short","promptObject": {  "audioUrl": "audios/2025_10_21_08_22_58_741_short.mp3",  "language": "en-US"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

### API Playground

`https://api.1min.ai/api/features`
Path to the audio file you want to transcribe (upload via Asset API first)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "SPEECH_TO_TEXT",  "model": "latest_short",  "promptObject": {    "audioUrl": "audios/2025_10_21_08_22_58_741_short.mp3",    "language": "en-US"  }}'
```

## Use Cases​

- **Voice Notes**: Convert personal voice memos and quick notes to text
- **Voice Commands**: Transcribe voice commands for applications and assistants
- **Quick Messages**: Convert short voice messages to text for messaging apps
- **Voice Search**: Enable voice search functionality in applications
- **Caption Generation**: Create quick captions for short video clips
- **Dictation**: Convert brief dictated content to text
- **Voice Verification**: Transcribe spoken authentication phrases
- **Audio Feedback**: Convert customer feedback recordings to text

## Tips for Best Results​

1. **Upload First**: Use the Asset API to upload your audio file before transcription
2. **Audio Quality**: Ensure clear audio without background noise for short clips
3. **Duration**: Optimized for audio files under 2 minutes for fastest processing
4. **Clear Speech**: Speak clearly and at a moderate pace for best accuracy
5. **Language Selection**: Choose the correct language for optimal results
6. **Processing Speed**: Short audio files process very quickly, usually within seconds

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/speech-to-text-tag -->

Convert spoken audio into written text using advanced AI models

[📄️Whisper-1Whisper-1 - Speech to Text](https://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/whisper-1-speech-to-text)
[📄️Long SpeechConvert long-form audio and speech to text using optimized transcription for extended content](https://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/long-speech-speech-to-text)
[📄️Short SpeechConvert short-form audio and speech to text using fast transcription optimized for brief content](https://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/short-speech-speech-to-text)
[📄️Phone CallConvert phone call audio and telephony recordings to text using specialized transcription optimized for phone call quality](https://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/phone-call-speech-to-text)
[📄️TelephonyConvert telephony audio and telecommunication recordings to text using specialized transcription optimized for telephony systems](https://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/telephony-speech-to-text)
[📄️Telephony ShortConvert short telephony audio and brief telecommunication recordings to text using fast transcription optimized for short-duration phone calls](https://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/telephony-short-speech-to-text)
[📄️Medical DictationConvert medical dictation and clinical notes to text with specialized medical terminology and formatting recognition](https://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/medical-dictation-speech-to-text)
[📄️Medical ConversationConvert medical conversations and healthcare dialogues to text with specialized medical terminology recognition](https://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/medical-conversation-speech-to-text)
[📄️ElevenLabsConvert audio and speech to text using ElevenLabs AI transcription technology](https://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/elevenlabs-speech-to-text)
[📄️Qwen3 ASR FlashQwen3 ASR Flash - High-performance audio-to-text conversion with multilingual support and advanced features](https://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/qwen3-asr-flash)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/telephony-short-speech-to-text -->

Convert short telephony audio recordings and brief telecommunication content to accurate text transcriptions with fast processing optimized for short-duration phone calls and voice messages. Perfect for quick customer interactions, voice prompts, and brief phone conversations.

**Note**: Audio files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before transcription. The `audioUrl` parameter should contain the path returned from the Asset API upload.

## Supported Models​

- `telephony_short`: Optimized for short telephony audio with fast processing for brief telecommunication content

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Supported Audio Formats​

- **MP3** - MPEG Audio Layer III
- **WAV** - Waveform Audio File Format (common for phone recordings)
- **M4A** - MPEG-4 Audio
- **FLAC** - Free Lossless Audio Codec
- **MP4** - MPEG-4 Part 14 (audio only)
- **WEBM** - WebM Audio
- **OGG** - Ogg Vorbis

## Language Support​

The API supports various languages including:

- `en-US` - English (US)
- `en-GB` - English (UK)
- `vi-VN` - Vietnamese
- `es-ES` - Spanish
- `fr-FR` - French
- `de-DE` - German
- `it-IT` - Italian
- `pt-PT` - Portuguese
- `ru-RU` - Russian
- `ja-JP` - Japanese
- `ko-KR` - Korean
- `zh-CN` - Chinese (Simplified)
- `ar-SA` - Arabic

**Note**: For a complete list of all supported languages and their language codes, please refer to the [Google Cloud Text-to-Speech documentation](https://cloud.google.com/text-to-speech/docs/list-voices-and-types#list_of_all_supported_languages).

## Code Example​

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type, must be "SPEECH_TO_TEXT" |
| model | string | Yes | Model identifier, use "telephony_short" |
| promptObject.audioUrl | string | Yes | Path to audio file (uploaded via Asset API) |
| promptObject.language | string | Yes | Language code for transcription (e.g., "en-US", "vi-VN") |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "SPEECH_TO_TEXT","model": "telephony_short","promptObject": {  "audioUrl": "audios/2025_02_20_16_26_08_652_New_Recording.m4a",  "language": "en-US"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SPEECH_TO_TEXT',  model: 'telephony_short',  promptObject: {    audioUrl: 'audios/2025_02_20_16_26_08_652_New_Recording.m4a',    language: 'en-US'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "SPEECH_TO_TEXT","model": "telephony_short","promptObject": {  "audioUrl": "audios/2025_02_20_16_26_08_652_New_Recording.m4a",  "language": "en-US"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

### API Playground

`https://api.1min.ai/api/features`
Path to the short telephony audio file you want to transcribe (upload via Asset API first)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "SPEECH_TO_TEXT",  "model": "telephony_short",  "promptObject": {    "audioUrl": "audios/2025_02_20_16_26_08_652_New_Recording.m4a",    "language": "en-US"  }}'
```

## Response Format​

```
{"success": true,"data": {  "transcription": "Thank you for calling. How can I help you today? Yes, I need to check my account balance please.",  "duration": "00:00:45",  "language": "en-US",  "confidence": 0.94}}
```

## Use Cases​

- **Quick Customer Inquiries**: Transcribe brief customer support interactions
- **Voice Prompts**: Convert automated phone system prompts to text
- **Short Voice Messages**: Transcribe brief voicemail messages
- **IVR Interactions**: Convert interactive voice response recordings
- **Quick Confirmations**: Transcribe brief confirmation calls
- **Voice Commands**: Convert telephony-based voice commands to text
- **Short Surveys**: Transcribe brief phone survey responses
- **Appointment Confirmations**: Convert short appointment verification calls

## Tips for Best Results​

1. **Upload First**: Use the Asset API to upload your short telephony recording before transcription
2. **Duration**: Optimized for audio files under 2 minutes for fastest processing
3. **Audio Quality**: Even short calls benefit from clear audio quality
4. **Language Selection**: Choose the correct language for optimal accuracy
5. **Processing Speed**: Short telephony audio processes very quickly
6. **Format**: Common telephony formats like WAV and MP3 work best

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/telephony-speech-to-text -->

Convert telephony audio recordings and telecommunication content to accurate text transcriptions with specialized processing optimized for telephony systems and communication networks. Perfect for call center operations, PBX recordings, and telecommunication infrastructure.

**Note**: Audio files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before transcription. The `audioUrl` parameter should contain the path returned from the Asset API upload.

## Supported Models​

- `telephony`: Specialized for telephony audio with enhanced processing for telecommunication system characteristics

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Supported Audio Formats​

- **MP3** - MPEG Audio Layer III
- **WAV** - Waveform Audio File Format (preferred for telephony)
- **M4A** - MPEG-4 Audio
- **FLAC** - Free Lossless Audio Codec
- **MP4** - MPEG-4 Part 14 (audio only)
- **WEBM** - WebM Audio
- **OGG** - Ogg Vorbis

## Language Support​

The API supports various languages including:

- `en-US` - English (US)
- `en-GB` - English (UK)
- `vi-VN` - Vietnamese
- `es-ES` - Spanish
- `fr-FR` - French
- `de-DE` - German
- `it-IT` - Italian
- `pt-PT` - Portuguese
- `ru-RU` - Russian
- `ja-JP` - Japanese
- `ko-KR` - Korean
- `zh-CN` - Chinese (Simplified)
- `ar-SA` - Arabic

**Note**: For a complete list of all supported languages and their language codes, please refer to the [Google Cloud Text-to-Speech documentation](https://cloud.google.com/text-to-speech/docs/list-voices-and-types#list_of_all_supported_languages).

## Code Example​

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type, must be "SPEECH_TO_TEXT" |
| model | string | Yes | Model identifier, use "telephony" |
| promptObject.audioUrl | string | Yes | Path to audio file (uploaded via Asset API) |
| promptObject.language | string | Yes | Language code for transcription (e.g., "en-US", "vi-VN") |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "SPEECH_TO_TEXT","model": "telephony","promptObject": {  "audioUrl": "audios/2025_02_20_16_26_08_652_New_Recording.m4a",  "language": "en-US"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SPEECH_TO_TEXT',  model: 'telephony',  promptObject: {    audioUrl: 'audios/2025_02_20_16_26_08_652_New_Recording.m4a',    language: 'en-US'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "SPEECH_TO_TEXT","model": "telephony","promptObject": {  "audioUrl": "audios/2025_02_20_16_26_08_652_New_Recording.m4a",  "language": "en-US"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

### API Playground

`https://api.1min.ai/api/features`
Path to the telephony audio file you want to transcribe (upload via Asset API first)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "SPEECH_TO_TEXT",  "model": "telephony",  "promptObject": {    "audioUrl": "audios/2025_02_20_16_26_08_652_New_Recording.m4a",    "language": "en-US"  }}'
```

## Response Format​

```
{"success": true,"data": {  "transcription": "Welcome to our customer service line. Your call is important to us. Please hold while we connect you to the next available agent. Thank you for your patience.",  "duration": "00:03:45",   "language": "en-US",  "confidence": 0.93,  "telephony_metadata": {    "call_quality": "standard",    "codec": "G.711",    "sample_rate": "8kHz"  }}}
```

## Use Cases​

- **Call Center Operations**: Transcribe customer service and support calls
- **PBX Recordings**: Convert private branch exchange system recordings
- **VoIP Communications**: Transcribe Voice over IP call recordings
- **Telecommunication Analytics**: Analyze call patterns and customer interactions
- **Quality Assurance**: Monitor and evaluate call center performance
- **Compliance Recording**: Document regulatory compliance calls
- **Conference Bridge**: Transcribe multi-party conference calls
- **IVR Integration**: Convert interactive voice response system interactions

## Tips for Best Results​

1. **Upload First**: Use the Asset API to upload your telephony recording before transcription
2. **Telephony Quality**: Works well with standard telephony audio quality (8kHz sampling)
3. **Format Compatibility**: WAV format is preferred for telephony recordings
4. **Language Selection**: Choose the correct language for optimal accuracy
5. **Call Quality**: Standard telephony codecs (G.711, G.729) are well supported
6. **Processing Time**: Processing time varies with call duration and complexity

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/speech-to-text/whisper-1-speech-to-text -->

Convert speech to text using OpenAI's powerful Whisper-1 model, offering exceptional accuracy across multiple languages and audio qualities. Whisper is a state-of-the-art automatic speech recognition system trained on diverse multilingual data.

**Note**: Audio files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before transcription. The `audioUrl` parameter should contain the path returned from the Asset API upload.

## Supported Models​

- `whisper-1`: OpenAI's Whisper model with multilingual support and robust performance across various audio conditions

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Supported Audio Formats​

- **MP3** - MPEG Audio Layer III
- **WAV** - Waveform Audio File Format
- **M4A** - MPEG-4 Audio
- **FLAC** - Free Lossless Audio Codec
- **MP4** - MPEG-4 Part 14 (audio only)
- **WEBM** - WebM Audio
- **OGG** - Ogg Vorbis

## Language Support​

OpenAI's Whisper model supports 99+ languages. The model uses ISO 639-1 language codes. Some of the most commonly used languages include:

- `af` - Afrikaans
- `am` - Amharic
- `ar` - Arabic
- `as` - Assamese
- `az` - Azerbaijani
- `ba` - Bashkir
- `be` - Belarusian
- `bg` - Bulgarian
- `bn` - Bengali
- `bo` - Tibetan
- `br` - Breton
- `bs` - Bosnian
- `ca` - Catalan
- `cs` - Czech
- `cy` - Welsh
- `da` - Danish
- `de` - German
- `el` - Greek
- `en` - English
- `es` - Spanish
- `et` - Estonian
- `eu` - Basque
- `fa` - Persian
- `fi` - Finnish
- `fo` - Faroese
- `fr` - French
- `gl` - Galician
- `gu` - Gujarati
- `ha` - Hausa
- `haw` - Hawaiian
- `he` - Hebrew
- `hi` - Hindi
- `hr` - Croatian
- `ht` - Haitian Creole
- `hu` - Hungarian
- `hy` - Armenian
- `id` - Indonesian
- `is` - Icelandic
- `it` - Italian
- `ja` - Japanese
- `jw` - Javanese
- `ka` - Georgian
- `kk` - Kazakh
- `km` - Khmer
- `kn` - Kannada
- `ko` - Korean
- `la` - Latin
- `lb` - Luxembourgish
- `ln` - Lingala
- `lo` - Lao
- `lt` - Lithuanian
- `lv` - Latvian
- `mg` - Malagasy
- `mi` - Maori
- `mk` - Macedonian
- `ml` - Malayalam
- `mn` - Mongolian
- `mr` - Marathi
- `ms` - Malay
- `mt` - Maltese
- `my` - Myanmar
- `ne` - Nepali
- `nl` - Dutch
- `nn` - Norwegian Nynorsk
- `no` - Norwegian
- `oc` - Occitan
- `pa` - Punjabi
- `pl` - Polish
- `ps` - Pashto
- `pt` - Portuguese
- `ro` - Romanian
- `ru` - Russian
- `sa` - Sanskrit
- `sd` - Sindhi
- `si` - Sinhala
- `sk` - Slovak
- `sl` - Slovenian
- `sn` - Shona
- `so` - Somali
- `sq` - Albanian
- `sr` - Serbian
- `su` - Sundanese
- `sv` - Swedish
- `sw` - Swahili
- `ta` - Tamil
- `te` - Telugu
- `tg` - Tajik
- `th` - Thai
- `tk` - Turkmen
- `tl` - Tagalog
- `tr` - Turkish
- `tt` - Tatar
- `uk` - Ukrainian
- `ur` - Urdu
- `uz` - Uzbek
- `vi` - Vietnamese
- `yi` - Yiddish
- `yo` - Yoruba
- `zh` - Chinese

**Note**: For the complete and most up-to-date list of all supported languages, please refer to the [OpenAI Whisper Supported Languages documentation](https://platform.openai.com/docs/guides/speech-to-text/supported-languages).

## Response Formats​

Whisper supports multiple response formats:

- `text` - Plain text transcription (default)
- `json` - JSON object with transcription text
- `srt` - SubRip subtitle format
- `verbose_json` - JSON with additional metadata including timestamps and confidence scores
- `vtt` - WebVTT subtitle format

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type, must be "SPEECH_TO_TEXT" |
| model | string | Yes | Model identifier, use "whisper-1" |
| promptObject.audioUrl | string | Yes | Path to audio file (uploaded via Asset API) |
| promptObject.response_format | string | No | Format of transcription response (default: "text") |
| promptObject.language | string | No | Language code for transcription (auto-detected if not specified) |
| promptObject.prompt | string | No | Optional text prompt to guide the transcription style |
| promptObject.temperature | number | No | Sampling temperature between 0 and 1 (default: 0) |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "SPEECH_TO_TEXT","model": "whisper-1","promptObject": {  "audioUrl": "audios/2025_10_21_08_22_58_741_whisper_audio.mp3",  "response_format": "text"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SPEECH_TO_TEXT',  model: 'whisper-1',  promptObject: {    audioUrl: 'audios/2025_10_21_08_22_58_741_whisper_audio.mp3',    response_format: 'text',    language: 'en'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "SPEECH_TO_TEXT","model": "whisper-1","promptObject": {  "audioUrl": "audios/2025_10_21_08_22_58_741_whisper_audio.mp3",  "response_format": "text",  "language": "en"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

### API Playground

`https://api.1min.ai/api/features`
Path to the audio file you want to transcribe (upload via Asset API first)
Sampling temperature between 0 and 1. Higher values make output more random.

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "SPEECH_TO_TEXT",  "model": "whisper-1",  "promptObject": {    "audioUrl": "audios/2025_10_21_08_22_58_741_whisper_audio.mp3",    "response_format": "text",    "language": "en"  }}'
```

## Use Cases​

- **Podcast Transcription**: Convert podcast episodes and audio content to searchable text
- **Meeting Documentation**: Transcribe business meetings, conferences, and interviews
- **Educational Content**: Create transcripts for lectures, training sessions, and educational videos
- **Content Creation**: Generate text versions of audio content for blogs and articles
- **Accessibility**: Create captions and transcripts for audio/video content
- **Multilingual Content**: Transcribe content in 99+ supported languages
- **Voice Memos**: Convert personal voice recordings to text notes
- **Customer Service**: Transcribe customer calls and support interactions
- **Media Production**: Generate subtitles and closed captions for video content
- **Research**: Transcribe interviews, focus groups, and research recordings

## Tips for Best Results​

1. **Upload First**: Use the Asset API to upload your audio file before transcription
2. **Audio Quality**: High-quality audio with clear speech produces the best results
3. **Language Specification**: While optional, specifying the language can improve accuracy
4. **Response Format**: Choose the appropriate format based on your needs (text, JSON, SRT, etc.)
5. **Temperature Setting**: Use 0 for consistent results, higher values for more creative transcription
6. **File Size**: Whisper handles files up to 25MB effectively
7. **Background Noise**: Minimize background noise for optimal transcription quality
8. **Multiple Speakers**: Whisper can handle multiple speakers but works best with clear audio

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/text-to-sound/elevenlabs -->

Generate realistic sound effects from text descriptions using ElevenLabs' advanced AI sound synthesis technology.

## Supported Models​

- `elevenlabs-text-to-sound`: ElevenLabs Text-to-Sound Effects service

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| text | string | Yes | Description of the sound effect to generate |
| duration_seconds | number | Yes | Duration of the sound effect in seconds (range: 0.5 to 30) |
| prompt_influence | number | Yes | How closely the generation follows the prompt |
| output_format | string | Yes | Audio output format |
| loop | boolean | No | Enable seamless looping of the generated sound (default: false) |

### Output Format Options​

- `mp3_44100_128` - MP3, 44.1kHz, 128kbps
- `mp3_22050_32` - MP3, 22.05kHz, 32kbps
- `mp3_44100_192` - MP3, 44.1kHz, 192kbps
- `mp3_44100_32` - MP3, 44.1kHz, 32kbps
- `mp3_44100_64` - MP3, 44.1kHz, 64kbps
- `mp3_44100_96` - MP3, 44.1kHz, 96kbps

## Request Example​

### API Playground

`http://localhost:3000/api/features`

#### Generated cURL Command:

```
curl -X POST "http://localhost:3000/api/features" \  -H "API-KEY: c919a70cfbef2ab75b870d7148973926854e4605245a5fde8dc537198568b584" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_SOUND",  "model": "elevenlabs-text-to-sound",  "conversationId": "TEXT_TO_SOUND",  "promptObject": {    "text": "A dog barking in the distance, followed by gentle rain falling on leaves",    "duration_seconds": 5,    "prompt_influence": 0.3,    "output_format": "mp3_44100_128",    "loop": false  }}'
```

## Response Format​

```
{  "aiRecord": {    "uuid": "bb5c2d5d-8f8b-4888-b646-b253dd8969f3",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "teamUser": {      "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",      "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",      "userName": "Dương Nguyễn",      "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",      "status": "ACTIVE",      "role": "ADMIN",      "creditLimit": 100000000,      "usedCredit": 1108243,      "createdAt": "2025-10-20T04:13:40.847Z",      "createdBy": "SYSTEM",      "updatedAt": "2025-10-21T10:51:55.853Z",      "updatedBy": "SYSTEM"    },    "model": "elevenlabs-text-to-sound",    "type": "TEXT_TO_SOUND",    "metadata": null,    "rating": null,    "feedback": null,    "conversationId": null,    "status": "SUCCESS",    "createdAt": "2025-10-21T10:52:19.827Z",    "aiRecordDetail": {      "promptObject": {        "loop": false,        "text": "A dog barking in the distance, followed by gentle rain falling on leaves",        "output_format": "mp3_44100_128",        "duration_seconds": 5,        "prompt_influence": 0.3      },      "resultObject": [        "development/audios/2025_10_21_17_52_25_414_538984.mp3"      ],      "responseObject": {}    },    "additionalData": null,    "temporaryUrl": ""  }}
```

## Use Cases​

- **Sound Design**: Create custom sound effects for videos, games, and multimedia projects
- **Audio Production**: Generate ambient sounds, foley effects, and background audio
- **Content Creation**: Add realistic sound effects to podcasts, videos, and presentations
- **Game Development**: Generate dynamic sound effects based on in-game events
- **Film Production**: Create custom sound effects for scenes and transitions

## Tips for Best Results​

1. **Be Specific**: Describe the sound in detail including texture, distance, and environment
2. **Duration**: Shorter durations (2-5 seconds) often produce more focused effects
3. **Prompt Influence**: Higher values (0.5-0.8) make the output follow your description more closely
4. **Looping**: Enable for background ambience or continuous effects
5. **Examples**: 
"Thunder rumbling in the distance during a heavy storm""Footsteps on gravel getting closer""Ocean waves crashing against rocks""Keyboard typing in a quiet office""Wind chimes tinkling in a gentle breeze"

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/text-to-sound/text-to-sound-tag -->

Generate realistic sound effects and audio from text descriptions using AI

[📄️ElevenLabsGenerate sound effects from text descriptions using ElevenLabs AI](https://docs.1min.ai/docs/api/ai-for-audio/text-to-sound/elevenlabs)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/text-to-speech/elevenlabs -->

Generate high-quality, expressive speech from text using ElevenLabs' advanced AI voice synthesis technology.

## Supported Models​

- `elevenlabs-tts`: ElevenLabs Text-to-Speech service

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| text | string | Yes | Text to convert to speech |
| voice_id | string | Yes | ElevenLabs voice ID |
| model_id | string | No | Model to use (default: eleven_multilingual_v2) |
| voice_settings | object | No | Voice customization settings |
| voice_settings.stability | number | No | Voice stability (0.0 to 1.0, default: 0.5) |
| voice_settings.similarity_boost | number | No | Voice similarity boost (0.0 to 1.0, default: 0.5) |
| voice_settings.style | number | No | Voice style exaggeration (0.0 to 1.0, default: 0.0) |
| voice_settings.use_speaker_boost | boolean | No | Enable speaker boost (default: true) |
| output_format | string | No | Audio output format (default: mp3_44100_128) |
| optimize_streaming_latency | number | No | Streaming optimization (0 to 4, default: 0) |
| language_code | string | No | Language code for multilingual models |

### Available Voice IDs​

Voice options are fetched dynamically from our asset API:

```
GET https://asset.1min.ai/resources/ai-voices/elevenlabs-voices.json
```

The playground below loads voices automatically from this endpoint.

### Model Options​

- `eleven_multilingual_v2` - High-quality multilingual model (default)
- `eleven_turbo_v2_5` - Fast generation with good quality
- `eleven_flash_v2_5` - Fastest generation
- `eleven_monolingual_v1` - English-only, highest quality

### Output Format Options​

- `mp3_44100_128` - MP3, 44.1kHz, 128kbps (default)
- `mp3_22050_32` - MP3, 22.05kHz, 32kbps
- `mp3_44100_192` - MP3, 44.1kHz, 192kbps
- `mp3_44100_32` - MP3, 44.1kHz, 32kbps
- `mp3_44100_64` - MP3, 44.1kHz, 64kbps
- `mp3_44100_96` - MP3, 44.1kHz, 96kbps

### Language Codes (for Multilingual Models)​

- `en` - English
- `es` - Spanish
- `fr` - French
- `de` - German
- `it` - Italian
- `pt` - Portuguese
- `pl` - Polish
- `tr` - Turkish
- `ru` - Russian
- `nl` - Dutch
- `cs` - Czech
- `ar` - Arabic
- `zh` - Chinese
- `ja` - Japanese
- `hi` - Hindi
- `ko` - Korean

## Request Example​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_SPEECH",  "model": "elevenlabs-tts",  "conversationId": "TEXT_TO_SPEECH",  "promptObject": {    "text": "Hello, this is a sample text to speech conversion using ElevenLabs.",    "voice_id": "Xb7hH8MSUJpSbSDYk0k2",    "model_id": "eleven_multilingual_v2",    "voice_settings": {      "stability": 0.5,      "similarity_boost": 0.5,      "style": 0,      "use_speaker_boost": true    },    "output_format": "mp3_44100_128",    "optimize_streaming_latency": 0,    "language_code": "en"  }}'
```

## Response Format​

The API returns an audio file in the specified format. The response will be a binary audio stream.

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/text-to-speech/google -->

Generate natural-sounding speech from text using Google Cloud Text-to-Speech with neural voices and advanced customization options.

## Supported Models​

- `google-tts`: Google Cloud Text-to-Speech service

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| text | string | Yes | Text to convert to speech |
| languageCode | string | Yes | BCP-47 language code (e.g., 'en-US', 'es-ES') |
| name | string | Yes | Voice name (e.g., 'en-US-Standard-A') |
| ssmlGender | string | No | Voice gender preference |
| speakingRate | number | No | Speaking rate (0.25 to 4.0, default: 1.0) |
| pitch | number | No | Voice pitch (-20.0 to 20.0, default: 0.0) |
| volumeGainDb | number | No | Volume gain in dB (-96.0 to 16.0, default: 0.0) |
| audioEncoding | string | No | Audio encoding format (default: MP3) |

### Key Features​

- **49 supported language codes** including major world languages
- **Multiple voice types**: Standard, WaveNet (neural), Neural2, News, Studio, Journey, Casual, and Polyglot voices
- **Voice customization** with pitch, speaking rate, and volume controls
- **Multiple audio formats** supported

## Request Example​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_SPEECH",  "model": "google-tts",  "conversationId": "TEXT_TO_SPEECH",  "promptObject": {    "text": "Hello, this is a sample text to speech conversion using Google Cloud.",    "languageCode": "en-US",    "name": "en-US-Standard-A",    "ssmlGender": "FEMALE",    "speakingRate": 1,    "pitch": 0,    "volumeGainDb": 0,    "audioEncoding": "MP3"  }}'
```

## Response Format​

The API returns an audio file in the specified format. The response will be a binary audio stream.

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/text-to-speech/openai -->

Generate natural-sounding speech from text using OpenAI's text-to-speech models.

## Supported Models​

- `tts-1`: Standard quality, faster generation
- `tts-1-hd`: High quality, slower generation

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| text | string | Yes | Text to convert to speech (max 4096 characters) |
| voice | string | Yes | Voice to use for speech generation |
| response_format | string | No | Audio format (default: mp3) |
| speed | number | No | Speech speed (0.25 to 4.0, default: 1.0) |

### Voice Options​

- `alloy` - Neutral, balanced voice
- `echo` - Clear, expressive voice
- `fable` - Warm, engaging voice
- `onyx` - Deep, authoritative voice
- `nova` - Bright, energetic voice
- `shimmer` - Gentle, soothing voice

### Response Format Options​

- `mp3` - MP3 audio format (default)
- `opus` - Opus audio format
- `aac` - AAC audio format
- `flac` - FLAC audio format
- `wav` - WAV audio format
- `pcm` - PCM audio format

## Request Example​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_SPEECH",  "model": "tts-1",  "conversationId": "TEXT_TO_SPEECH",  "promptObject": {    "text": "Hello, this is a sample text to speech conversion using OpenAI.",    "voice": "alloy",    "response_format": "mp3",    "speed": 1  }}'
```

## Response Format​

The API returns an audio file in the specified format. The response will be a binary audio stream.

```
{  "aiRecord": {    "uuid": "df33ba69-599a-4bb7-957b-98df4bf2aed4",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "teamUser": {      "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",      "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",      "userName": "Dương Nguyễn",      "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",      "status": "ACTIVE",      "role": "ADMIN",      "creditLimit": 100000000,      "usedCredit": 1105408,      "createdAt": "2025-10-20T04:13:40.847Z",      "createdBy": "SYSTEM",      "updatedAt": "2025-10-21T10:49:09.448Z",      "updatedBy": "SYSTEM"    },    "model": "tts-1",    "type": "TEXT_TO_SPEECH",    "metadata": null,    "rating": null,    "feedback": null,    "conversationId": null,    "status": "SUCCESS",    "createdAt": "2025-10-21T10:51:49.693Z",    "aiRecordDetail": {      "promptObject": {        "text": "Hello, this is a sample text to speech conversion using OpenAI.",        "speed": 1,        "voice": "alloy",        "response_format": "mp3"      },      "resultObject": [        "development/audios/2025_10_21_17_51_52_314_169846.mp3"      ],      "responseObject": {}    },    "additionalData": null,    "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/audios/2025_10_21_17_51_52_314_169846.mp3?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251021%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251021T105155Z&X-Amz-Expires=604800&X-Amz-Signature=ce1b6b3e40583fed39be021a56c66da4c3244a68605409bd835af2c4ea218785&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"  }}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/text-to-speech/qwen3-tts-flash -->

Flagship text-to-speech model by Alibaba Cloud featuring multi-timbre, multi-lingual, and multi-dialect support. Qwen3 TTS Flash offers 49 expressive voices covering 10 languages and multiple Chinese dialects.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type identifier. Must beTEXT_TO_SPEECH |
| model | string | Yes | AI model identifier. Must beqwen3-tts-flash |
| promptObject | object | Yes | Configuration object containing all text-to-speech parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| text | string | Yes | Text to convert to speech (max 600 characters) | - |
| voice | string | Yes | Voice identifier (see Voice Options below) | - |
| language_type | string | No | Target language for synthesis (see Language Options below) | Auto |

### Language Options​

| Language |
| --- |
| Auto |
| Chinese |
| English |
| Spanish |
| Russian |
| Italian |
| French |
| Korean |
| Japanese |
| German |
| Portuguese |

### Voice Options​

Select from 49 expressive voices with unique personalities

| Voice Name | Gender | Description | Supported Languages | Audio Preview |
| --- | --- | --- | --- | --- |
| Cherry | Female | A sunny, positive, friendly, and natural young woman. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Serena | Female | A gentle young woman | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Ethan | Male | A bright, warm, energetic, and vibrant male voice with a standard Mandarin pronunciation and a slight northern accent. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Chelsie | Female | An anime-style virtual girlfriend. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Momo | Female | A playful and cute female voice designed to be cheerful. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Vivian | Female | A cool, cute, and slightly feisty female voice. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Moon | Male | Moon, a spontaneous and handsome male. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Maia | Female | A female voice that blends intelligence with gentleness. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Kai | Neutral | A soothing voice that is like a spa for your ears. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Nofish | Male | A male designer who cannot pronounce retroflex sounds. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Bella | Female | A petite girl who drinks, but without the drunken boxing. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Jennifer | Female | A premium, cinematic American English female voice. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Ryan | Male | A rhythmic and dramatic voice with a sense of realism and tension. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Katerina | Female | A mature female voice with a rich rhythm and lingering resonance. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Aiden | Male | A young American man who is a skilled chef. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Eldric Sage | Male | A calm and wise old man. Although weathered by time, his mind remains as clear as a mirror. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Mia | Female | Gentle as spring water, pure as the first snow. (female) | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Mochi | Male | The voice of a clever and bright "little adult" who retains childlike innocence yet possesses Zen-like wisdom. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Bellona | Female | A powerful and sonorous voice with clear articulation that brings characters to life and stirs passion in the listener. The clash of swords and the thunder of hooves echo in your dreams, revealing a world of countless voices through perfectly clear and resonant tones. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Vincent | Male | A uniquely raspy and smoky voice that instantly evokes tales of vast armies and heroic adventures. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Bunny | Female | A young girl whose cuteness factor is extremely high. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Neil | Male | A professional news anchor's voice with a flat baseline intonation and precise, clear pronunciation. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Elias | Female | A voice that maintains academic rigor while using storytelling techniques to transform complex knowledge into digestible cognitive modules. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Arthur | Male | A rustic voice, weathered by time and dry tobacco, that leisurely recounts village tales and oddities. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Nini | Female | A soft and sticky voice, like mochi, whose drawn-out calls of "older brother" are sweet enough to melt your bones. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Ebona | Female | A whispery voice that is like a rusty key slowly turning in the darkest corners of your innermost self, where all your unacknowledged childhood shadows and unknown fears lie hidden. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Seren | Female | A gentle and soothing voice to help you fall asleep faster. Good night and sweet dreams. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Pip | Male | Mischievous yet full of childlike innocence. Is this the Shin-chan you remember? (male) | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Stella | Female | A voice that is normally sickeningly sweet and dazed, but when shouting "In the name of the moon, I'll punish you!", it instantly fills with undeniable love and justice. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Bodega | Male | Enthusiastic Spanish man | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Sonrisa | Female | A warm and cheerful Latin American woman. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Alek | Male | A voice that sounds cold at first, like Russia, yet is warm beneath the wool coat. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Dolce | Male | A laid-back, middle-aged Italian man. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Sohee | Female | A gentle, cheerful, and emotionally expressive Korean unnie. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Ono Anna | Female | A quirky and mischievous female childhood friend. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Lenn | Male | The voice of a young German man who is rational at heart and rebellious in the details, who wears a suit and listens to post-punk. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Emilien | Male | A romantic French man | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Andre | Male | A magnetic, natural, comfortable, and calm male voice. | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Radio Gol | Male | The voice of the football poet Rádio Gol! "Today I will call the football match for you using names." | Chinese, English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Jada | Female | An energetic woman from Shanghai. | Chinese (Shanghainese), English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Dylan | Male | A teenage boy who grew up in the hutongs of Beijing. | Chinese (Beijing dialect), English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Li | Male | Patient male yoga instructor | Chinese (Nanjing dialect), English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Marcus | Male | A voice that is broad-faced and brief-spoken, sincere-hearted and deep-voiced—the authentic flavor of Shaanxi. | Chinese (Shaanxi dialect), English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Roy | Male | The voice of a humorous, straightforward, and lively young Taiwanese man. | Chinese (Min Nan), English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Peter | Male | The voice of a professional straight man in Tianjin crosstalk. | Chinese (Tianjin dialect), English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Sunny | Female | The voice of a Sichuan girl whose sweetness melts your heart. | Chinese (Sichuanese), English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Eric | Male | An unconventional man from Chengdu, Sichuan. | Chinese (Sichuanese), English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Rocky | Male | The voice of the humorous and witty Rocky, here for online chatting. | Chinese (Cantonese), English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |
| Kiki | Female | A sweet female companion from Hong Kong. | Chinese (Cantonese), English, French, German, Russian, Italian, Spanish, Portuguese, Japanese, Korean | Listen |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "TEXT_TO_SPEECH",  "model": "qwen3-tts-flash",  "conversationId": "TEXT_TO_SPEECH",  "promptObject": {    "text": "Welcome to Qwen3 TTS Flash, offering natural and expressive multilingual speech synthesis.",    "voice": "Cherry",    "language_type": "Auto"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'TEXT_TO_SPEECH',  model: 'qwen3-tts-flash',  conversationId: 'TEXT_TO_SPEECH',  promptObject: {    text: 'Welcome to Qwen3 TTS Flash, offering natural and expressive multilingual speech synthesis.',    voice: 'Cherry',    language_type: 'Auto'  }})}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "TEXT_TO_SPEECH","model": "qwen3-tts-flash","conversationId": "TEXT_TO_SPEECH","promptObject": {"text": "Welcome to Qwen3 TTS Flash, offering natural and expressive multilingual speech synthesis.","voice": "Cherry","language_type": "Auto"}}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Text to convert to speech (max 600 characters)
Select from 49 expressive voices with unique personalities
Specify language for better quality, or use Auto for mixed content

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_TO_SPEECH",  "model": "qwen3-tts-flash",  "conversationId": "TEXT_TO_SPEECH",  "promptObject": {    "text": "Welcome to Qwen3 TTS Flash, offering natural and expressive multilingual speech synthesis.",    "voice": "Cherry",    "language_type": "Auto"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "4db77d6b-6b40-454c-81dd-eebf3121c1df",  "userId": "f944dd01-da40-405c-b698-708269eb9664",  "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",  "model": "qwen3-tts-flash",  "type": "TEXT_TO_SPEECH",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2026-01-12T09:27:15.338Z",  "aiRecordDetail": {    "promptObject": {      "text": "Welcome to Qwen3 TTS Flash, offering natural and expressive multilingual speech synthesis.",      "voice": "Cherry",      "language_type": "Auto"    },    "resultObject": [      "development/audios/2026_01_12_16_27_19_160_812932.wav"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset-staging.1min.ai/development/audios/2026_01_12_16_27_19_160_812932.wav?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20260112%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20260112T092723Z&X-Amz-Expires=604800&X-Amz-Signature=e4e7171de351ca001ccb7494dabed762299af96d2f7b2dc3dec1703ceb615f12&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/voice-changer -->

Transform the voice in your audio files while preserving the original speech content and timing. Choose from a variety of high-quality voices with different characteristics, accents, and speaking styles.

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Authentication​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Request Parameters​

| Parameter | Type | Description | Required |
| --- | --- | --- | --- |
| type | string | Feature name:VOICE_CHANGER | ✔️ |
| model | string | Model name:elevenlabs-voice-changer | ✔️ |
| conversationId | string | Conversation identifier | ✔️ |
| promptObject.audioUrl | string | Path to the audio file to be voice changed | ✔️ |
| promptObject.voice_id | string | Target voice ID | ✔️ |
| promptObject.output_format | string | Audio output format | ❌ |
| promptObject.model_id | string | Speech-to-Speech model ID | ❌ |
| promptObject.seed | number | Seed for deterministic generation (0-4294967295) | ❌ |
| promptObject.remove_background_noise | boolean | Remove background noise from audio | ❌ |

### Voice Options (voice_id)​

Voice options are fetched dynamically from our asset API:

```
GET https://asset.1min.ai/resources/ai-voices/elevenlabs-voices.json
```

The playground below loads voices automatically from this endpoint.

### Output Format Options (output_format)​

| Format | Sample Rate | Bitrate | Description |
| --- | --- | --- | --- |
| mp3_44100_128 | 44.1 kHz | 128 kbps | Default - Good quality balance |
| mp3_22050_32 | 22.05 kHz | 32 kbps | Lower quality, smaller file |
| mp3_44100_192 | 44.1 kHz | 192 kbps | High quality |
| mp3_44100_32 | 44.1 kHz | 32 kbps | Lower bitrate |
| mp3_44100_64 | 44.1 kHz | 64 kbps | Medium quality |
| mp3_44100_96 | 44.1 kHz | 96 kbps | Good quality |

### Speech-to-Speech Models (model_id)​

| Model ID | Description |
| --- | --- |
| eleven_english_sts_v2 | Eleven English v2 |
| eleven_multilingual_sts_v2 | Eleven Multilingual v2 |

## Interactive Example​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "VOICE_CHANGER",  "model": "elevenlabs-voice-changer",  "conversationId": "VOICE_CHANGER",  "promptObject": {    "audioUrl": "development/audios/sample-audio.wav",    "voice_id": "Xb7hH8MSUJpSbSDYk0k2",    "output_format": "mp3_44100_128",    "model_id": "eleven_english_sts_v2",    "remove_background_noise": false  }}'
```

## Response​

The API returns a URL to the generated audio file with the transformed voice.

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/voice-cloning/elevenlabs-voice-cloning -->

Clone any voice from an audio sample and generate speech with that cloned voice using ElevenLabs' advanced AI voice cloning technology. Upload an audio file containing the voice you want to clone, provide text to convert to speech, and receive high-quality audio output in the cloned voice.

**Note**: Audio files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before voice cloning. The `audioUrl` parameter should contain the path returned from the Asset API upload.

## Supported Models​

- `elevenlabs-voice-cloning`: ElevenLabs Voice Cloning service with Eleven Flash v2.5

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type, must be "VOICE_CLONING" |
| model | string | Yes | Model identifier, use "elevenlabs-voice-cloning" |
| promptObject.audioUrl | string | Yes | Path to audio file containing voice to clone (uploaded via Asset API) |
| promptObject.text | string | Yes | Text to convert to speech using the cloned voice |
| promptObject.output_format | string | No | Output audio format (default: "mp3_44100_128") |
| promptObject.model_id | string | No | ElevenLabs model ID (default: "eleven_flash_v2_5") |
| promptObject.language_code | string | No | Language code for the voice (default: "en") |
| promptObject.remove_background_noise | boolean | No | Remove background noise from source audio (default: false) |
| promptObject.voice_settings.stability | number | No | Voice stability (0.0-1.0, default: 0.5) |
| promptObject.voice_settings.similarity_boost | number | No | Voice similarity boost (0.0-1.0, default: 0.75) |
| promptObject.voice_settings.style | number | No | Voice style exaggeration (0.0-1.0, default: 0.0) |
| promptObject.voice_settings.use_speaker_boost | boolean | No | Use speaker boost for better clarity (default: true) |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Supported Audio Formats​

### Input Formats (Voice Source)​

- **MP3** - MPEG Audio Layer III
- **WAV** - Waveform Audio File Format
- **M4A** - MPEG-4 Audio
- **FLAC** - Free Lossless Audio Codec
- **MP4** - MPEG-4 Part 14 (audio only)
- **WEBM** - WebM Audio
- **OGG** - Ogg Vorbis

### Output Formats​

- `mp3_44100_128` - MP3, 44.1kHz, 128kbps (default)
- `mp3_44100_64` - MP3, 44.1kHz, 64kbps
- `mp3_44100_96` - MP3, 44.1kHz, 96kbps
- `mp3_44100_192` - MP3, 44.1kHz, 192kbps
- `mp3_22050_32` - MP3, 22.05kHz, 32kbps
- `pcm_16000` - PCM, 16kHz
- `pcm_22050` - PCM, 22.05kHz
- `pcm_24000` - PCM, 24kHz
- `pcm_44100` - PCM, 44.1kHz

## Supported Models​

### ElevenLabs Voice Models​

- `eleven_flash_v2_5` - Eleven Flash v2.5 (default, fastest)
- `eleven_turbo_v2_5` - Eleven Turbo v2.5 (balanced speed and quality)
- `eleven_multilingual_v2` - Eleven Multilingual v2 (supports multiple languages)

## Language Support​

The API supports automatic language detection for voice cloning and text-to-speech conversion in multiple languages:

- `en` - English
- `es` - Spanish
- `fr` - French
- `de` - German
- `it` - Italian
- `pt` - Portuguese
- `ru` - Russian
- `ja` - Japanese
- `ko` - Korean
- `zh` - Chinese
- `ar` - Arabic
- `hi` - Hindi

And many more languages supported by ElevenLabs.

## Voice Settings Explained​

### Stability (0.0 - 1.0)​

- **Low (0.0-0.3)**: More variable and expressive, but may be inconsistent
- **Medium (0.4-0.7)**: Balanced stability and expressiveness (recommended)
- **High (0.8-1.0)**: Very stable but may sound monotone

### Similarity Boost (0.0 - 1.0)​

- **Low (0.0-0.3)**: More creative interpretation of the voice
- **Medium (0.4-0.7)**: Balanced similarity to original voice
- **High (0.8-1.0)**: Maximum similarity to the source voice (recommended)

### Style (0.0 - 1.0)​

- **Low (0.0)**: Natural speech patterns (recommended for most use cases)
- **High (1.0)**: Exaggerated style and emotion

### Speaker Boost​

- **Enabled**: Enhances speaker similarity and audio clarity (recommended)
- **Disabled**: Standard processing without additional enhancement

## Code Example​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "VOICE_CLONING","model": "elevenlabs-voice-cloning","promptObject": {  "audioUrl": "audios/2025_10_21_10_25_35_749_short.mp3",  "text": "Hello, this is a test of voice cloning technology. The AI has learned to speak in my voice.",  "output_format": "mp3_22050_32",  "model_id": "eleven_flash_v2_5",  "language_code": "en",  "remove_background_noise": true,  "voice_settings": {    "stability": 0.5,    "similarity_boost": 0.75,    "style": 0.0,    "use_speaker_boost": true  }}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'VOICE_CLONING',  model: 'elevenlabs-voice-cloning',  promptObject: {    audioUrl: 'audios/2025_10_21_10_25_35_749_short.mp3',    text: 'Hello, this is a test of voice cloning technology. The AI has learned to speak in my voice.',    output_format: 'mp3_22050_32',    model_id: 'eleven_flash_v2_5',    language_code: 'en',    remove_background_noise: true,    voice_settings: {      stability: 0.5,      similarity_boost: 0.75,      style: 0.0,      use_speaker_boost: true    }  }})});
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {  "Content-Type": "application/json",  "API-KEY": "YOUR_API_KEY"}data = {  "type": "VOICE_CLONING",  "model": "elevenlabs-voice-cloning",  "promptObject": {      "audioUrl": "audios/2025_10_21_10_25_35_749_short.mp3",      "text": "Hello, this is a test of voice cloning technology. The AI has learned to speak in my voice.",      "output_format": "mp3_22050_32",      "model_id": "eleven_flash_v2_5",      "language_code": "en",      "remove_background_noise": True,      "voice_settings": {          "stability": 0.5,          "similarity_boost": 0.75,          "style": 0.0,          "use_speaker_boost": True      }  }}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

### API Playground

`https://api.1min.ai/api/features`
Path to the audio file containing the voice to clone (upload via Asset API first)
The text that will be spoken in the cloned voice
Clean up background noise from the source audio
Voice stability - higher values are more stable but less expressive
How closely to match the original voice - higher values for better similarity
Style exaggeration - 0.0 for natural speech, higher for more dramatic delivery
Enhance speaker similarity and audio clarity

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "VOICE_CLONING",  "model": "elevenlabs-voice-cloning",  "promptObject": {    "audioUrl": "audios/2025_10_21_10_25_35_749_short.mp3",    "model_id": "eleven_flash_v2_5",    "text": "Hello, this is a test of voice cloning technology.",    "outputFormat": "mp3_44100_128",    "remove_background_noise": true,    "stability": 0.5,    "similarity_boost": 0.75,    "style": 0,    "use_speaker_boost": true  }}'
```

## Response Format​

The API returns an audio file path that can be accessed via the Asset API:

```
{  "aiRecord": {    "uuid": "ab6fc10b-53f6-46d5-9c43-119723922138",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "teamUser": {      "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",      "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",      "userName": "John Doe",      "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",      "status": "ACTIVE",      "role": "ADMIN",      "creditLimit": 100000000,      "usedCredit": 324208,      "createdAt": "2025-10-20T04:13:40.847Z",      "createdBy": "SYSTEM",      "updatedAt": "2025-10-21T10:36:11.166Z",      "updatedBy": "SYSTEM"    },    "model": "elevenlabs-voice-cloning",    "type": "VOICE_CLONING",    "metadata": null,    "rating": null,    "feedback": null,    "conversationId": null,    "status": "SUCCESS",    "createdAt": "2025-10-21T10:39:31.287Z",    "aiRecordDetail": {      "promptObject": {        "text": "Hello, this is a test of voice cloning technology.",        "style": 0,        "audioUrl": "audios/2025_10_21_10_25_35_749_short.mp3",        "model_id": "eleven_flash_v2_5",        "stability": 0.5,        "outputFormat": "mp3_44100_128",        "similarity_boost": 0.75,        "use_speaker_boost": true,        "remove_background_noise": true      },      "resultObject": [        "development/audios/2025_10_21_17_39_38_149_155254.mp3"      ],      "responseObject": {}    },    "additionalData": null,    "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/audios/2025_10_21_17_39_38_149_155254.mp3?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251021%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251021T103939Z&X-Amz-Expires=604800&X-Amz-Signature=e89abbc8095df3d3a857cd7840ba96f0ef0559dcadf7fc11be5393dc5e8fc308&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"  }}
```

## Use Cases​

- **Content Creation**: Create consistent voiceovers for videos, podcasts, and presentations
- **Personalization**: Generate personalized audio messages and notifications
- **Accessibility**: Convert text to speech using familiar voices for better user experience
- **Entertainment**: Create character voices for games, animations, and interactive media
- **Education**: Develop educational content with consistent narrator voices
- **Marketing**: Create brand-consistent audio content and advertisements
- **Audiobooks**: Generate audiobook narration in specific voice styles
- **Voice Assistants**: Build custom voice assistants with unique personality voices

## Tips for Best Results​

1. **Quality Source Audio**: Use clear, high-quality recordings with minimal background noise
2. **Speaker Duration**: Provide at least 10-30 seconds of the target voice for better cloning quality
3. **Clean Audio**: Enable `remove_background_noise` for recordings with background sounds
4. **Single Speaker**: Use audio samples containing only one speaker for best results
5. **Natural Speech**: Source audio should contain natural conversational speech patterns
6. **File Size**: Keep source audio files under 50MB for optimal processing speed
7. **Voice Settings**: Start with default settings and adjust based on your needs: 
Highsimilarity_boost(0.7-0.9) for close voice matchingMediumstability(0.4-0.7) for balanced expressionLowstyle(0.0-0.2) for natural speech
8. **Text Length**: Break long texts into shorter segments for better quality
9. **Pronunciation**: The cloned voice will follow the pronunciation patterns from the source audio

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/voice-design/elevenlabs-voice-design -->

Create custom AI voices from text descriptions using ElevenLabs' advanced AI voice design technology. Describe the voice characteristics you want, provide text to convert to speech, and receive high-quality audio output with a uniquely generated voice.

## Supported Models​

- `elevenlabs-voice-design`: ElevenLabs Voice Design service

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type, must be "VOICE_DESIGN" |
| model | string | Yes | Model identifier, use "elevenlabs-voice-design" |
| promptObject.voice_description | string | Yes | Text description of the voice characteristics you want to create |
| promptObject.text | string | Yes | Text to convert to speech using the designed voice |
| promptObject.output_format | string | No | Output audio format (default: "mp3_44100_128") |
| promptObject.loudness | number | No | Audio loudness level (0.0-1.0, default: 0.5) |
| promptObject.guidance_scale | number | No | How closely to follow the voice description (0.0-1.0, default: 0.5) |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Supported Audio Formats​

### Output Formats​

- `mp3_44100_128` - MP3, 44.1kHz, 128kbps (default)
- `mp3_44100_64` - MP3, 44.1kHz, 64kbps
- `mp3_44100_96` - MP3, 44.1kHz, 96kbps
- `mp3_44100_192` - MP3, 44.1kHz, 192kbps
- `mp3_22050_32` - MP3, 22.05kHz, 32kbps
- `pcm_16000` - PCM, 16kHz
- `pcm_22050` - PCM, 22.05kHz
- `pcm_24000` - PCM, 24kHz
- `pcm_44100` - PCM, 44.1kHz

## Voice Description Guide​

### Effective Voice Descriptions​

When describing voices, include these characteristics for best results:

**Gender & Age**

- "A young female voice" / "An elderly male voice"
- "A middle-aged woman" / "A teenage boy"

**Tone & Personality**

- "Calm and soothing" / "Energetic and enthusiastic"
- "Professional and authoritative" / "Warm and friendly"
- "Mysterious and deep" / "Cheerful and upbeat"

**Accent & Origin**

- "With a slight British accent" / "Southern American drawl"
- "Neutral American accent" / "With a hint of Irish accent"

**Voice Quality**

- "Deep and gravelly" / "Light and airy"
- "Rich and resonant" / "Soft and whispered"
- "Clear and articulate" / "Raspy and textured"

### Example Descriptions​

- "A calm, tough and gruff old cowboy with a deep, gravelly, southern American accent"
- "A young, energetic female voice with a bright, cheerful tone and clear articulation"
- "A professional, authoritative middle-aged male voice with a neutral accent"
- "A warm, motherly female voice with a soft, soothing quality"

## Parameters Explained​

### Loudness (0.0 - 1.0)​

Controls the volume level of the generated audio:

- **Low (0.0-0.3)**: Quiet, subtle volume
- **Medium (0.4-0.7)**: Balanced, natural volume (recommended)
- **High (0.8-1.0)**: Loud, prominent volume

### Guidance Scale (0.0 - 1.0)​

Controls how closely the AI follows your voice description:

- **Low (0.0-0.3)**: More creative interpretation, less adherence to description
- **Medium (0.4-0.7)**: Balanced interpretation (recommended)
- **High (0.8-1.0)**: Strict adherence to description, less creative variation

## Code Example​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "VOICE_DESIGN","model": "elevenlabs-voice-design","promptObject": {  "voice_description": "A calm, tough and gruff old cowboy with a deep, gravelly, southern American accent",  "text": "Howdy there, partner. Welcome to the wild west where anything can happen. I am the oldest one here!",  "output_format": "mp3_44100_128",  "loudness": 0.5,  "guidance_scale": 0.5}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'VOICE_DESIGN',  model: 'elevenlabs-voice-design',  promptObject: {    voice_description: 'A calm, tough and gruff old cowboy with a deep, gravelly, southern American accent',    text: 'Howdy there, partner. Welcome to the wild west where anything can happen. I am the oldest one here!',    output_format: 'mp3_44100_128',    loudness: 0.5,    guidance_scale: 0.5  }})});
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {  "Content-Type": "application/json",  "API-KEY": "YOUR_API_KEY"}data = {  "type": "VOICE_DESIGN",  "model": "elevenlabs-voice-design",  "promptObject": {      "voice_description": "A calm, tough and gruff old cowboy with a deep, gravelly, southern American accent",      "text": "Howdy there, partner. Welcome to the wild west where anything can happen. I am the oldest one here!",      "output_format": "mp3_44100_128",      "loudness": 0.5,      "guidance_scale": 0.5  }}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

### API Playground

`https://api.1min.ai/api/features`
Detailed description of the voice characteristics you want to generate
The text that will be spoken in the designed voice
Audio volume level - 0.0 for quiet, 1.0 for loud
How closely to follow the voice description - higher values for stricter adherence

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "VOICE_DESIGN",  "model": "elevenlabs-voice-design",  "promptObject": {    "voice_description": "A calm, tough and gruff old cowboy with a deep, gravelly, southern American accent",    "text": "Howdy there, partner. Welcome to the wild west where anything can happen — the land of dust, dreams, and danger. The sun blazes high above the desert plains, painting the horizon gold as tumbleweeds roll lazily by. In this place, courage is currency, and every man carves his own fate with grit and a six-shooter. Saloon doors creak, boots clatter on wooden floors, and the air smells of whiskey and gunpowder. Outlaws roam freely, sheriffs keep a wary eye, and fortune favors the bold. So saddle up, stranger — your story’s just beginning in this untamed frontier of endless possibility.",    "output_format": "mp3_44100_128",    "loudness": 0.5,    "guidance_scale": 0.5  }}'
```

## Response Format​

The API returns multiple audio file paths (previews) that can be accessed via the Asset API:

```
{  "aiRecord": {    "uuid": "96af970c-0e7b-4f18-bf69-a56d84339112",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "teamUser": {      "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",      "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",      "userName": "John",      "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",      "status": "ACTIVE",      "role": "ADMIN",      "creditLimit": 100000000,      "usedCredit": 576208,      "createdAt": "2025-10-20T04:13:40.847Z",      "createdBy": "SYSTEM",      "updatedAt": "2025-10-21T10:47:50.537Z",      "updatedBy": "SYSTEM"    },    "model": "elevenlabs-voice-design",    "type": "VOICE_DESIGN",    "metadata": null,    "rating": null,    "feedback": null,    "conversationId": null,    "status": "SUCCESS",    "createdAt": "2025-10-21T10:48:51.978Z",    "aiRecordDetail": {      "promptObject": {        "text": "Howdy there, partner. Welcome to the wild west where anything can happen — the land of dust, dreams, and danger. The sun blazes high above the desert plains, painting the horizon gold as tumbleweeds roll lazily by. In this place, courage is currency, and every man carves his own fate with grit and a six-shooter. Saloon doors creak, boots clatter on wooden floors, and the air smells of whiskey and gunpowder. Outlaws roam freely, sheriffs keep a wary eye, and fortune favors the bold. So saddle up, stranger — your story’s just beginning in this untamed frontier of endless possibility.",        "loudness": 0.5,        "output_format": "mp3_44100_128",        "guidance_scale": 0.5,        "voice_description": "A calm, tough and gruff old cowboy with a deep, gravelly, southern American accent"      },      "resultObject": [        "development/audios/2025_10_21_17_49_04_791_124705_preview_1.mp3",        "development/audios/2025_10_21_17_49_07_333_267627_preview_2.mp3",        "development/audios/2025_10_21_17_49_08_452_450166_preview_3.mp3"      ],      "responseObject": {}    },    "additionalData": null,    "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/audios/2025_10_21_17_49_04_791_124705_preview_1.mp3?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251021%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251021T104909Z&X-Amz-Expires=604800&X-Amz-Signature=4ca55283a218c16403e293672576163ff9739a8d06b589f62f3e0e6bdbaaf8bb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"  }}
```

## Use Cases​

- **Character Creation**: Generate unique voices for game characters, animations, and storytelling
- **Content Creation**: Create distinct narrator voices for audiobooks, podcasts, and videos
- **Prototype Development**: Quickly test different voice styles for applications and products
- **Brand Voice Development**: Explore voice characteristics for brand representation
- **Accessibility**: Create voices that match specific user preferences or requirements
- **Education**: Generate voices for educational content with specific personality traits
- **Marketing**: Create memorable brand voices for advertisements and campaigns
- **Entertainment**: Develop voices for virtual assistants, chatbots, and interactive experiences

## Tips for Best Results​

1. **Be Descriptive**: Include multiple characteristics (age, gender, accent, tone, quality)
2. **Use Examples**: Reference well-known voice types or personalities when applicable
3. **Specify Accent**: Include regional accents or linguistic characteristics
4. **Describe Emotion**: Mention the emotional tone or personality traits
5. **Voice Quality**: Include texture descriptions (smooth, raspy, deep, light)
6. **Professional Terms**: Use audio-related terms (resonant, gravelly, breathy, crisp)
7. **Age Specification**: Clearly define the perceived age of the voice
8. **Guidance Scale**: Start with 0.5 and adjust based on how closely you want to match the description
9. **Loudness**: Use 0.5 for natural volume, adjust based on your specific needs
10. **Iterate**: Try different descriptions to find the perfect voice for your needs

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-audio/voice-isolator/elevenlabs-voice-isolator -->

Isolate and extract voice from audio files using ElevenLabs' advanced AI voice isolation technology. Remove background noise, music, and other audio elements to get clean, isolated voice recordings from mixed audio sources.

**Note**: Audio files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before voice isolation. The `audioUrl` parameter should contain the path returned from the Asset API upload.

## Supported Models​

- `elevenlabs-voice-isolator`: ElevenLabs Voice Isolation service

## Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes | Feature type, must be "VOICE_ISOLATOR" |
| model | string | Yes | Model identifier, use "elevenlabs-voice-isolator" |
| promptObject.audioUrl | string | Yes | Path to audio file to isolate voice from (uploaded via Asset API) |

## Endpoint​

POST
`https://api.1min.ai/api/features`

## Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |
| Content-Type | application/json |

## Supported Audio Formats​

### Input Formats​

- **MP3** - MPEG Audio Layer III
- **WAV** - Waveform Audio File Format
- **M4A** - MPEG-4 Audio
- **FLAC** - Free Lossless Audio Codec
- **MP4** - MPEG-4 Part 14 (audio only)
- **WEBM** - WebM Audio
- **OGG** - Ogg Vorbis

### Output Format​

The voice isolator returns clean, isolated voice audio in high-quality format suitable for further processing or direct use.

## Code Example​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "VOICE_ISOLATOR","model": "elevenlabs-voice-isolator","promptObject": {  "audioUrl": "audios/2025_10_21_mixed_audio_with_music.mp3"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'VOICE_ISOLATOR',  model: 'elevenlabs-voice-isolator',  promptObject: {    audioUrl: 'audios/2025_10_21_mixed_audio_with_music.mp3'  }})});
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {  "Content-Type": "application/json",  "API-KEY": "YOUR_API_KEY"}data = {  "type": "VOICE_ISOLATOR",  "model": "elevenlabs-voice-isolator",  "promptObject": {      "audioUrl": "audios/2025_10_21_mixed_audio_with_music.mp3"  }}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

### API Playground

`https://api.1min.ai/api/features`
Path to the audio file containing mixed audio with voice to isolate (upload via Asset API first)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "VOICE_ISOLATOR",  "model": "elevenlabs-voice-isolator",  "promptObject": {    "audioUrl": "audios/mixed_audio_sample.mp3"  }}'
```

## Use Cases​

- **Podcast Production**: Extract clean voice tracks from recordings with background music
- **Interview Enhancement**: Isolate speaker voices from noisy environments
- **Content Creation**: Clean up audio recordings for video production
- **Audio Restoration**: Recover voice content from old or damaged recordings
- **Music Production**: Separate vocals from instrumental tracks
- **Conference Calls**: Extract clear voice from calls with background noise
- **Educational Content**: Clean up lecture recordings for better clarity
- **Accessibility**: Improve audio quality for hearing-impaired users
- **Voice Analysis**: Prepare clean voice samples for further analysis
- **Broadcasting**: Clean up audio for radio or podcast broadcasting

---

