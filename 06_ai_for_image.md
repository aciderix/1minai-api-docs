# AI for Image

> Documentation générée depuis https://docs.1min.ai

---

## Table des matières

1. [Stable Image - 3D Image Generator](#stable-image---3d-image-generator)
2. [Trellis - 3D Image Generator](#trellis---3d-image-generator)
3. [Background Remover](#background-remover)
4. [Clipdrop - Background Remover](#clipdrop---background-remover)
5. [Recraft - Background Remover](#recraft---background-remover)
6. [Stable Image - Background Remover](#stable-image---background-remover)
7. [GPT Image 1 - Background Replacer](#gpt-image-1---background-replacer)
8. [GPT Image 1 Mini - Background Replacer](#gpt-image-1-mini---background-replacer)
9. [GPT Image 2 - Background Replacer](#gpt-image-2---background-replacer)
10. [Ideogram - Background Replacer](#ideogram---background-replacer)
11. [Recraft - Background Replacer](#recraft---background-replacer)
12. [Stable Diffusion XL - Background Replacer](#stable-diffusion-xl---background-replacer)
13. [Chat with Image Migration](#chat-with-image-migration)
14. [Dzine - Face Swapper](#dzine---face-swapper)
15. [Qubico - Face Swapper](#qubico---face-swapper)
16. [Clipdrop - Image Extender](#clipdrop---image-extender)
17. [Ideogram - Image Extender](#ideogram---image-extender)
18. [Image Extender](#image-extender)
19. [Stable Image - Image Extender](#stable-image---image-extender)
20. [DALL-E 2 - Image Generator](#dall-e-2---image-generator)
21. [DALL-E 3 - Image Generator](#dall-e-3---image-generator)
22. [Dzine - Image Generator](#dzine---image-generator)
23. [Flux 1.1 Pro Ultra - Image Generator](#flux-11-pro-ultra---image-generator)
24. [Flux 2 Dev - Image Generator](#flux-2-dev---image-generator)
25. [Flux 2 Flex - Image Generator](#flux-2-flex---image-generator)
26. [Flux 2 Klein 4B - Image Generator](#flux-2-klein-4b---image-generator)
27. [Flux 2 Klein 9B - Image Generator](#flux-2-klein-9b---image-generator)
28. [Flux 2 Max - Image Generator](#flux-2-max---image-generator)
29. [Flux 2 Pro - Image Generator](#flux-2-pro---image-generator)
30. [Flux Dev - Image Generator](#flux-dev---image-generator)
31. [Flux Dev LoRA - Image Generator](#flux-dev-lora---image-generator)
32. [Flux Krea Dev - Image Generator](#flux-krea-dev---image-generator)
33. [Flux Pro 1.1 - Image Generator](#flux-pro-11---image-generator)
34. [Flux Pro - Image Generator](#flux-pro---image-generator)
35. [Flux Schnell - Image Generator](#flux-schnell---image-generator)
36. [Flux Schnell LoRA - Image Generator](#flux-schnell-lora---image-generator)
37. [Gemini 2.5 Flash Image - Image Generator](#gemini-25-flash-image---image-generator)
38. [Gemini 3.1 Flash Image Preview - Image Generator](#gemini-31-flash-image-preview---image-generator)
39. [Gemini 3 Pro Image Preview - Image Generator](#gemini-3-pro-image-preview---image-generator)
40. [GPT Image 1 - Image Generator](#gpt-image-1---image-generator)
41. [GPT Image 1 Mini - Image Generator](#gpt-image-1-mini---image-generator)
42. [GPT Image 2 - Image Generator](#gpt-image-2---image-generator)
43. [Grok-2 Image - Image Generator](#grok-2-image---image-generator)
44. [Ideogram - Image Generator](#ideogram---image-generator)
45. [Image Generator](#image-generator)
46. [Leonardo AlbedoBase XL - Image Generator](#leonardo-albedobase-xl---image-generator)
47. [Leonardo Anime XL - Image Generator](#leonardo-anime-xl---image-generator)
48. [Leonardo Diffusion XL - Image Generator](#leonardo-diffusion-xl---image-generator)
49. [Leonardo Kino XL - Image Generator](#leonardo-kino-xl---image-generator)
50. [Leonardo Lightning XL - Image Generator](#leonardo-lightning-xl---image-generator)
51. [Leonardo Phoenix - Image Generator](#leonardo-phoenix---image-generator)
52. [Leonardo Vision XL - Image Generator](#leonardo-vision-xl---image-generator)
53. [Magic Art 5.2 - Image Generator](#magic-art-52---image-generator)
54. [Magic Art 6.1 - Image Generator](#magic-art-61---image-generator)
55. [Magic Art 7.0 - Image Generator](#magic-art-70---image-generator)
56. [Qwen Image - Image Generator](#qwen-image---image-generator)
57. [Recraft - Image Generator](#recraft---image-generator)
58. [Stable Image Core - Image Generator](#stable-image-core---image-generator)
59. [Stable Image Ultra - Image Generator](#stable-image-ultra---image-generator)
60. [Stable Diffusion XL 1.0 - Image Generator](#stable-diffusion-xl-10---image-generator)
61. [Flux Fill Dev - Image Mask Editor](#flux-fill-dev---image-mask-editor)
62. [Flux Fill Pro - Image Mask Editor](#flux-fill-pro---image-mask-editor)
63. [GPT Image 1 - Image Mask Editor](#gpt-image-1---image-mask-editor)
64. [GPT Image 1 Mini - Image Mask Editor](#gpt-image-1-mini---image-mask-editor)
65. [GPT Image 2 - Image Mask Editor](#gpt-image-2---image-mask-editor)
66. [Ideogram - Image Mask Editor](#ideogram---image-mask-editor)
67. [Image Mask Editor](#image-mask-editor)
68. [Stable Image - Image Mask Editor](#stable-image---image-mask-editor)
69. [Flux 2 Dev - Image Editor](#flux-2-dev---image-editor)
70. [Flux 2 Flex - Image Editor](#flux-2-flex---image-editor)
71. [Flux 2 Klein 4B - Image Editor](#flux-2-klein-4b---image-editor)
72. [Flux 2 Max - Image Editor](#flux-2-max---image-editor)
73. [Flux 2 Pro - Image Editor](#flux-2-pro---image-editor)
74. [Flux Canny Dev - Image Text Editor](#flux-canny-dev---image-text-editor)
75. [Flux Canny Pro - Image Text Editor](#flux-canny-pro---image-text-editor)
76. [Flux Depth Dev - Image Text Editor](#flux-depth-dev---image-text-editor)
77. [Flux Depth Pro - Image Text Editor](#flux-depth-pro---image-text-editor)
78. [Flux Kontext Dev - Image Text Editor](#flux-kontext-dev---image-text-editor)
79. [Flux Kontext Dev LoRA - Image Text Editor](#flux-kontext-dev-lora---image-text-editor)
80. [Flux Kontext Max - Image Text Editor](#flux-kontext-max---image-text-editor)
81. [Flux Kontext Pro - Image Text Editor](#flux-kontext-pro---image-text-editor)
82. [Gemini 3.1 Flash Image Preview - Image Text Editor](#gemini-31-flash-image-preview---image-text-editor)
83. [Gemini 3 Pro Image Preview - Image Text Editor](#gemini-3-pro-image-preview---image-text-editor)
84. [Gemini 2.5 Flash Image  - Image Text Editor](#gemini-25-flash-image----image-text-editor)
85. [GPT Image 1 - Image Text Editor](#gpt-image-1---image-text-editor)
86. [GPT Image 1 Mini - Image Text Editor](#gpt-image-1-mini---image-text-editor)
87. [GPT Image 2 - Image Text Editor](#gpt-image-2---image-text-editor)
88. [Image Text Editor](#image-text-editor)
89. [Qwen Image Edit Plus - Image Text Editor](#qwen-image-edit-plus---image-text-editor)
90. [Stable Diffusion XL - Image Text Editor](#stable-diffusion-xl---image-text-editor)
91. [Ideogram - Image to Prompt](#ideogram---image-to-prompt)
92. [Image to Prompt](#image-to-prompt)
93. [Dzine - Image Upscaler](#dzine---image-upscaler)
94. [Ideogram - Image Upscaler](#ideogram---image-upscaler)
95. [Image Upscaler](#image-upscaler)
96. [Recraft - Image Upscaler](#recraft---image-upscaler)
97. [Stable Image - Image Upscaler](#stable-image---image-upscaler)
98. [Clipdrop - Image Variator](#clipdrop---image-variator)
99. [DALL-E 2 - Image Variator](#dall-e-2---image-variator)
100. [Dzine - Image Variator](#dzine---image-variator)
101. [Flux Redux Dev - Image Variator](#flux-redux-dev---image-variator)
102. [Flux Redux Schnell - Image Variator](#flux-redux-schnell---image-variator)
103. [Ideogram - Image Variator](#ideogram---image-variator)
104. [Image Variator](#image-variator)
105. [Magic Art 5.2 - Image Variator](#magic-art-52---image-variator)
106. [Magic Art 6.1 - Image Variator](#magic-art-61---image-variator)
107. [Magic Art 7.0 - Image Variator](#magic-art-70---image-variator)
108. [Recraft - Image Variator](#recraft---image-variator)
109. [Bria Eraser](#bria-eraser)
110. [Object Remover](#object-remover)
111. [Recraft - Object Remover (Erase Region)](#recraft---object-remover-erase-region)
112. [Stable Image Core - Object Remover](#stable-image-core---object-remover)
113. [Stable Image Core - Search and Replace](#stable-image-core---search-and-replace)
114. [ControlNet Scribble - Sketch to Image](#controlnet-scribble---sketch-to-image)
115. [Stable Image Core - Sketch to Image](#stable-image-core---sketch-to-image)
116. [Sketch to Image](#sketch-to-image)
117. [Stable Diffusion XL - Text Remover](#stable-diffusion-xl---text-remover)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/3d-image-generator/stable-image-3d-image-generator -->

Transform flat 2D images into immersive 3D models using Stable Image's advanced depth perception and spatial reconstruction technology. Create stunning three-dimensional representations from single photographs with intelligent depth mapping and texture preservation.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_3D_GENERATOR |
| model | string | Yes | AI model identifier. Must bestable-image |
| promptObject | object | Yes | Configuration object containing all 3D generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the 2D source image to be converted into 3D | - |

### Supported Input Formats​

| Format | Description | Best For |
| --- | --- | --- |
| jpeg | Standard photographic format | Photographs, natural scenes, portraits |
| png | Lossless format with transparency support | Graphics, illustrations, detailed images |
| webp | Modern efficient format | Web-optimized images, mixed content |

### Image Requirements​

| Requirement | Description |
| --- | --- |
| Resolution | Minimum 512x512 pixels, recommended 1024x1024+ for best results |
| Clarity | Sharp, well-focused images produce better 3D reconstructions |
| Lighting | Even lighting with minimal harsh shadows works best |
| Subject | Clear, well-defined subjects with good contrast against background |
| Perspective | Front-facing or slight angle views provide optimal depth information |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_3D_GENERATOR","model": "stable-image","promptObject": {  "imageUrl": "development/images/2025_10_27_16_40_04_213_dress.png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_3D_GENERATOR',  model: 'stable-image',  promptObject: {    imageUrl: 'development/images/2025_10_27_16_40_04_213_dress.png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_3D_GENERATOR","model": "stable-image","promptObject": {  "imageUrl": "development/images/2025_10_27_16_40_04_213_dress.png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the 2D image to be converted into 3D

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_3D_GENERATOR",  "model": "stable-image",  "promptObject": {    "imageUrl": "development/images/2025_10_27_16_40_04_213_dress.png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "3d1m2a3g4-e5f6-7890-bcde-f123456789ab",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 45000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T15:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "stable-image",  "type": "IMAGE_3D_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T15:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_10_27_16_40_04_213_dress.png"    },    "resultObject": [      "development/images/2025_01_15_15_00_60_001_3d_generated.jpg"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_15_00_60_001_3d_generated.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T150000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Digital Art & Entertainment​

- **Art Creation**: Transform 2D artwork into immersive 3D pieces for galleries and exhibitions
- **Social Media Content**: Create engaging 3D content for platforms supporting depth effects
- **Gaming Assets**: Convert concept art and sprites into preliminary 3D models
- **Animation References**: Generate 3D references from 2D character designs and scenes
- **Virtual Galleries**: Create 3D representations of paintings and artwork for virtual exhibitions

### E-commerce & Product Visualization​

- **Product Showcases**: Transform flat product photos into 3D representations for better customer engagement
- **Catalog Enhancement**: Add depth and dimension to product catalogs and brochures
- **Virtual Try-On**: Create 3D product previews for AR/VR shopping experiences
- **Marketing Materials**: Generate 3D visuals for advertisements and promotional content
- **Interactive Displays**: Enhance retail displays with 3D product visualizations

### Architecture & Design​

- **Concept Visualization**: Convert architectural sketches and renderings into 3D depth maps
- **Interior Design**: Transform 2D room layouts into 3D spatial representations
- **Landscape Planning**: Add depth perception to landscape and urban planning images
- **Historical Reconstruction**: Create 3D interpretations of historical photographs and drawings
- **Design Presentations**: Enhance architectural presentations with 3D depth effects

### Photography & Media​

- **Portrait Enhancement**: Add depth and dimension to portrait photography
- **Travel Photography**: Create immersive 3D effects for travel and landscape photos
- **Event Documentation**: Transform event photos into 3D memories with depth perception
- **Stock Photography**: Enhance stock images with 3D effects for premium content
- **Photo Restoration**: Add modern 3D effects to vintage and historical photographs

### Education & Training​

- **Scientific Visualization**: Create 3D representations of scientific diagrams and illustrations
- **Historical Education**: Transform historical images into immersive 3D educational content
- **Medical Training**: Add depth perception to medical illustrations and anatomical images
- **Technical Documentation**: Enhance technical manuals with 3D visualizations
- **Interactive Learning**: Create engaging 3D educational materials from 2D sources

## Tips for Best Results​

1. Image Selection Guidelines: Choose optimal source images for 3D conversion
Clear subjects: Use images with well-defined main subjects and clear boundariesGood contrast: Ensure sufficient contrast between foreground and background elementsMinimal occlusion: Avoid images with heavily overlapping or hidden elementsBalanced composition: Images with clear focal points work better than cluttered scenes
2. Technical Optimization: Prepare images for optimal 3D generation
High resolution: Use images with at least 1024x1024 pixels for detailed resultsSharp focus: Ensure the main subject is in sharp focus throughoutEven lighting: Consistent lighting helps the AI understand depth relationshipsClean backgrounds: Simple backgrounds allow better subject isolation
3. Subject Matter Considerations: Different types of content require different approaches
Objects & products: Work exceptionally well with clear boundaries and defined shapesPortraits: Human subjects benefit from good lighting and clear facial featuresArchitecture: Buildings and structures with clear geometric forms produce excellent resultsLandscapes: Natural scenes work best with clear foreground/background separation
4. Depth Enhancement Techniques: Maximize 3D effect quality
Perspective cues: Images with natural perspective lines enhance depth perceptionScale references: Including objects of known size helps depth estimationLayered composition: Images with multiple depth layers create more convincing 3D effectsShadow information: Natural shadows provide important depth cues for the AI
5. Post-Processing Applications: Utilize generated 3D content effectively
Viewing angles: 3D images work best when viewed with proper depth perception toolsIntegration: Combine with other 3D content for comprehensive scenesFormat compatibility: Ensure compatibility with target 3D viewing platformsQuality assessment: Review results across different viewing conditions
6. Creative Applications: Explore artistic possibilities
Artistic interpretation: Use 3D effects to create unique artistic perspectivesNarrative enhancement: Add depth to storytelling through dimensional imageryInteractive experiences: Create engaging user experiences with depth-enhanced contentMixed media: Combine 3D images with other media for rich compositions

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/3d-image-generator/trellis-3d-image-generator -->

Generate professional-grade 3D models from single 2D images using Trellis's state-of-the-art neural reconstruction technology. Create detailed GLB files with accurate geometry, preserved textures, and industry-standard formatting for seamless integration into 3D workflows, AR/VR applications, and real-time rendering engines.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_3D_GENERATOR |
| model | string | Yes | AI model identifier. Must beQubico/trellis |
| promptObject | object | Yes | Configuration object containing all 3D model generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the 2D source image to be reconstructed into a 3D model | - |

### Supported Input Formats​

| Format | Description | Best For |
| --- | --- | --- |
| jpeg | Standard photographic format | Photographs, product images, portraits |
| png | Lossless format with transparency support | Graphics, illustrations, objects with transparency |
| webp | Modern efficient format | Web-optimized images, mixed content types |

### GLB Output Specifications​

| Feature | Description |
| --- | --- |
| Format | GLB (GL Transmission Format Binary) - industry standard |
| Compatibility | WebGL, Three.js, Unity, Unreal Engine, Blender, and most 3D software |
| Content | Complete 3D model with geometry, materials, textures, and metadata |
| Optimization | Web-ready with efficient compression for real-time rendering |
| Structure | Self-contained binary file with all assets embedded |

### Image Requirements​

| Requirement | Description |
| --- | --- |
| Resolution | Minimum 512x512 pixels, recommended 1024x1024+ for detailed models |
| Subject Clarity | Clear, well-defined objects with distinct boundaries |
| Lighting | Even, diffused lighting without harsh shadows or extreme contrasts |
| Background | Simple, uncluttered backgrounds for better subject isolation |
| Perspective | Front-facing or 3/4 view angles provide optimal reconstruction data |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_3D_GENERATOR","model": "Qubico/trellis","promptObject": {  "imageUrl": "development/images/2025_10_27_16_40_04_213_dress.png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_3D_GENERATOR',  model: 'Qubico/trellis',  promptObject: {    imageUrl: 'development/images/2025_10_27_16_40_04_213_dress.png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_3D_GENERATOR","model": "Qubico/trellis","promptObject": {  "imageUrl": "development/images/2025_10_27_16_40_04_213_dress.png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the 2D image to be converted into a 3D GLB model

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_3D_GENERATOR",  "model": "Qubico/trellis",  "promptObject": {    "imageUrl": "development/images/2025_10_27_16_40_04_213_dress.png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "t3d1l2s3-m4o5-6789-def0-123456789abc",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 55000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T15:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "Qubico/trellis",  "type": "IMAGE_3D_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T15:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_10_27_16_40_04_213_dress.png"    },    "resultObject": [      "development/models/2025_01_15_15_01_20_001_3d_model.glb"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/models/2025_01_15_15_01_20_001_3d_model.glb?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T150000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Professional 3D Development​

- **Game Asset Creation**: Generate 3D models from concept art for game development pipelines
- **Architectural Visualization**: Convert architectural sketches into 3D models for presentations
- **Product Prototyping**: Create 3D prototypes from product photographs for design validation
- **Animation Pre-production**: Generate reference 3D models for animation and rigging workflows
- **VFX Reference**: Create 3D assets for visual effects and compositing work

### E-commerce & Retail​

- **Product Visualization**: Transform product photos into interactive 3D models for online stores
- **Virtual Showrooms**: Create immersive shopping experiences with 3D product catalogs
- **AR Shopping**: Generate AR-ready models for virtual try-on and placement applications
- **Inventory Management**: Create 3D representations for digital inventory systems
- **Marketing Campaigns**: Develop engaging 3D content for advertising and social media

### Manufacturing & Design​

- **Reverse Engineering**: Generate 3D models from photographs for manufacturing reference
- **Quality Control**: Create 3D standards from product images for comparison and inspection
- **Design Documentation**: Convert design sketches into 3D technical documentation
- **Prototype Development**: Generate initial 3D models for rapid prototyping workflows
- **Training Materials**: Create 3D training assets from existing product documentation

### Education & Research​

- **Scientific Modeling**: Convert scientific specimens and artifacts into 3D educational models
- **Historical Preservation**: Create 3D archives of historical objects and artifacts
- **Interactive Learning**: Develop 3D educational content from 2D reference materials
- **Research Documentation**: Generate 3D models for academic research and publication
- **Virtual Museums**: Create digital 3D collections from photographic archives

### Entertainment & Media​

- **Film Production**: Generate 3D assets from concept art for movie and TV production
- **Virtual Production**: Create 3D environments and props for virtual set extensions
- **Content Creation**: Develop 3D content for YouTube, streaming, and social media
- **Interactive Media**: Create 3D elements for interactive documentaries and experiences
- **Digital Art**: Transform 2D artwork into immersive 3D installations and exhibitions

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/background-remover/background-remover-tag -->

Remove backgrounds from images using AI technology.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/background-remover/clipdrop-background-remover -->

Remove backgrounds from images using Clipdrop's powerful AI technology. This model is optimized for high accuracy, accurately handling complex edges like hair and transparent objects.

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
| type | string | Yes | Feature type identifier. Must beBACKGROUND_REMOVER |
| model | string | Yes | AI model identifier. Must beclipdrop |
| promptObject | object | Yes | Configuration object containing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the image for background removal | - |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "BACKGROUND_REMOVER","model": "clipdrop","promptObject": {  "imageUrl": "development/images/2025_02_16_14_21_09_329_images.jpeg"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'BACKGROUND_REMOVER',  model: 'clipdrop',  promptObject: {    imageUrl: 'development/images/2025_02_16_14_21_09_329_images.jpeg'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "BACKGROUND_REMOVER","model": "clipdrop","promptObject": {"imageUrl": "development/images/2025_02_16_14_21_09_329_images.jpeg"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the image file for background removal

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "BACKGROUND_REMOVER",  "model": "clipdrop",  "promptObject": {    "imageUrl": "development/images/2025_02_16_14_21_09_329_images.jpeg"  }}'
```

## Use Cases​

### E-commerce​

- **Product Photos**: Instantly create white-background product shots for listings.
- **Marketing Materials**: Isolate products for banners and ads.

### Content Creation​

- **Thumbnails**: Create engaging YouTube thumbnails by isolating subjects.
- **Social Media**: Create stickers and memes by removing backgrounds.

### Professional Design​

- **Composites**: Extract elements for complex photo manipulations.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/background-remover/recraft-background-remover -->

Remove backgrounds from images using Recraft's professional AI technology. This model is designed for high-quality background removal while preserving the fine details of the subject.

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
| type | string | Yes | Feature type identifier. Must beBACKGROUND_REMOVER |
| model | string | Yes | AI model identifier. Must berecraft |
| promptObject | object | Yes | Configuration object containing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the image for background removal | - |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "BACKGROUND_REMOVER","model": "recraft","promptObject": {  "imageUrl": "images/2026_01_07_09_33_18_380_room.png"}}'
```

```
const body = JSON.stringify({type: 'BACKGROUND_REMOVER',model: 'recraft',promptObject: {  imageUrl: 'images/2026_01_07_09_33_18_380_room.png'}});fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {'API-KEY': 'YOUR_API_KEY','Content-Type': 'application/json'},body: body})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"API-KEY": "YOUR_API_KEY","Content-Type": "application/json"}payload = {"type": "BACKGROUND_REMOVER","model": "recraft","promptObject": {"imageUrl": "images/2026_01_07_09_33_18_380_room.png"}}response = requests.post(url, headers=headers, json=payload)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the image file for background removal

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "BACKGROUND_REMOVER",  "model": "recraft",  "promptObject": {    "imageUrl": "images/2026_01_07_09_33_18_380_room.png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "r1e2c3r4-a5f6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 50000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2026-01-02T13:13:31.000Z",    "updatedBy": "SYSTEM"  },  "model": "recraft",  "type": "BACKGROUND_REMOVER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2026-01-02T13:13:31.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "images/2026_01_07_09_33_18_380_room.png"    },    "resultObject": [      "images/2026_01_07_09_33_18_380_room.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/images/2026_01_02_13_13_31_002_removed_background.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20260102T131331Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-id=GetObject"}}
```

## Use Cases​

### Product Photography​

- **E-commerce**: Create clean product images for Amazon, Shopify, or other marketplaces.
- **Catalogs**: Stand out with consistent, background-free product shots.

### Graphic Design​

- **Collages**: Easily extract subjects for creative digital art and collages.
- **Portfolios**: Clean up portraits for professional use on LinkedIn or portfolios.

### Social Media​

- **Stickers**: Create custom stickers and emojis from personal photos.
- **Thumbnails**: Improve YouTube thumbnails by placing subjects on vibrant backgrounds.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/background-remover/stable-image-background-remover -->

Remove backgrounds from images using Stability AI's advanced background removal technology. Automatically detect and remove backgrounds while preserving subject details with precision edge detection and intelligent transparency handling.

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
| type | string | Yes | Feature type identifier. Must beBACKGROUND_REMOVER |
| model | string | Yes | AI model identifier. Must bestable-image |
| promptObject | object | Yes | Configuration object containing all background removal parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the image for background removal | - |
| output_format | string | No | Output format for the processed image | png |

### Supported Output Formats​

| Format | Description | Best For |
| --- | --- | --- |
| png | High quality with transparency support | Professional use, precise cutouts, web graphics |
| jpeg | Smaller file size with solid background | Quick processing, web optimization |
| webp | Modern format with transparency | Web applications, modern browsers |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "BACKGROUND_REMOVER","model": "stable-image","promptObject": {  "imageUrl": "development/images/2025_02_16_14_21_09_329_images.jpeg",  "output_format": "png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'BACKGROUND_REMOVER',  model: 'stable-image',  promptObject: {    imageUrl: 'development/images/2025_02_16_14_21_09_329_images.jpeg',    output_format: 'png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "BACKGROUND_REMOVER","model": "stable-image","promptObject": {  "imageUrl": "development/images/2025_02_16_14_21_09_329_images.jpeg",  "output_format": "png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the image file for background removal
Format of the output image with removed background

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "BACKGROUND_REMOVER",  "model": "stable-image",  "promptObject": {    "imageUrl": "development/images/2025_02_16_14_21_09_329_images.jpeg",    "output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "b1g2r3m4-v5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 20000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T14:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "stable-image",  "type": "BACKGROUND_REMOVER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T14:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_02_16_14_21_09_329_images.jpeg",      "output_format": "png"    },    "resultObject": [      "development/images/2025_01_15_14_00_30_001_background_removed.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_14_00_30_001_background_removed.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T140000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### E-commerce & Product Photography​

- **Product Catalogs**: Create clean product images with transparent backgrounds
- **Inventory Management**: Standardize product photos for consistent presentation
- **Marketplace Listings**: Prepare products for Amazon, eBay, and other platforms
- **Print Materials**: Generate product images for brochures and catalogs
- **Website Integration**: Create uniform product displays for e-commerce sites

### Professional Photography & Portraits​

- **Portrait Photography**: Remove distracting backgrounds from headshots
- **Event Photography**: Isolate subjects from busy event environments
- **Corporate Headshots**: Create professional portraits with clean backgrounds
- **Wedding Photography**: Extract key moments for album design
- **Fashion Photography**: Focus on clothing and models without background distractions

### Marketing & Design​

- **Advertising Materials**: Create clean subject cutouts for advertisements
- **Social Media Content**: Prepare images for various platform requirements
- **Graphic Design**: Extract elements for composite designs and layouts
- **Brand Assets**: Create logo cutouts and brand element extractions
- **Presentation Graphics**: Professional images for business presentations

### Creative & Artistic Applications​

- **Digital Art**: Extract subjects for artistic compositions and collages
- **Photo Manipulation**: Prepare elements for creative photo montages
- **Content Creation**: Generate assets for creative projects and campaigns
- **Educational Materials**: Create clear subject images for learning content
- **Portfolio Work**: Professional subject isolation for portfolio presentations

## Tips for Best Results​

1. Image Quality: Use high-quality, well-lit source images
Higher resolution inputs produce cleaner cutoutsGood lighting helps AI distinguish subject from backgroundAvoid heavily compressed or blurry images
2. Subject Contrast: Ensure good contrast between subject and background
Clear separation improves accuracyAvoid subjects that blend into backgroundsConsider lighting to enhance subject definition
3. Format Selection: Choose output format based on intended use
PNG: Essential for transparent backgrounds and professional useJPEG: Suitable when transparency isn't needed (adds white background)WebP: Modern format with transparency for web applications
4. Subject Types: Optimal performance with certain subjects
People: Excellent results with portraits and full-body shotsProducts: Perfect for e-commerce and catalog photographyObjects: Great for clear, well-defined itemsAnimals: Good results, especially with pets and wildlife
5. Background Considerations: Some backgrounds work better than others
Simple backgrounds: Clean, uncluttered backgrounds yield best resultsHigh contrast: Strong contrast between subject and backgroundAvoid complex patterns: Busy backgrounds may affect edge detection

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/background-replacer/gpt-image-1-background-replacer -->

Replace and transform image backgrounds using natural language descriptions with OpenAI's GPT Image 1 model. This premium background replacement solution leverages advanced AI vision to understand scenes, maintain subject integrity, and generate photorealistic or artistic backgrounds that seamlessly integrate with your subjects.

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
| type | string | Yes | Feature type identifier. Must beBACKGROUND_REPLACER |
| model | string | Yes | AI model identifier. Must begpt-image-1 |
| promptObject | object | Yes | Configuration object containing background replacement parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image for background replacement | - |
| prompt | string | Yes | Description of desired background scene (max 4000 characters) | - |
| size | string | Yes | Output image dimensions | 1024x1024 |
| quality | string | No | Quality level of the generated background | medium |
| background | string | No | Background handling mode for the generated image | auto |

### Size Options​

| Size | Description |
| --- | --- |
| 1024x1024 | Square format (1:1) |
| 1024x1536 | Portrait format (2:3) |
| 1536x1024 | Landscape format (3:2) |

### Quality Options​

| Quality | Description | Use Case |
| --- | --- | --- |
| low | Faster processing, good quality | Quick previews, iterations |
| medium | Balanced quality and speed | Standard workflows, most projects |
| high | Maximum detail and realism | Professional work, final outputs |

### Background Options​

| Background | Description | Best For |
| --- | --- | --- |
| auto | AI automatically chooses the most suitable background handling | General use, easiest default |
| opaque | Force a solid, non-transparent background | Standard photos, social posts |
| transparent | Preserve or generate transparency where supported | Product cutouts, compositing |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "BACKGROUND_REPLACER",  "model": "gpt-image-1",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_03_51_184_cat.png",    "prompt": "professional studio background with soft gray gradient, subtle lighting from top-left, minimalist and clean aesthetic",    "size": "1024x1024",    "quality": "high",    "background": "auto"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'BACKGROUND_REPLACER',  model: 'gpt-image-1',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_03_51_184_cat.png',    prompt: 'professional studio background with soft gray gradient, subtle lighting from top-left, minimalist and clean aesthetic',    size: '1024x1024',    quality: 'high',    background: 'auto'  }})}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "BACKGROUND_REPLACER","model": "gpt-image-1","promptObject": {  "imageUrl": "development/images/2025_12_04_18_03_51_184_cat.png",  "prompt": "professional studio background with soft gray gradient, subtle lighting from top-left, minimalist and clean aesthetic",  "size": "1024x1024",  "quality": "high",  "background": "auto"}}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image for background replacement
Describe the new background you want (max 4000 characters)
Dimensions of the output image
Quality level affects detail and credit cost
How the generated background should be handled

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "BACKGROUND_REPLACER",  "model": "gpt-image-1",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_03_51_184_cat.png",    "prompt": "professional studio background with soft gray gradient, subtle lighting from top-left, minimalist and clean aesthetic",    "size": "1024x1024",    "quality": "high",    "background": "auto"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "b1g2r3m4-v5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "Jane Designer",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 250000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T14:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-image-1",  "type": "BACKGROUND_REPLACER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T14:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_03_51_184_cat.png",      "prompt": "professional studio background with soft gray gradient, subtle lighting from top-left, minimalist and clean aesthetic",      "size": "1024x1024",      "quality": "high",      "background": "auto"    },    "resultObject": [      "development/images/2025_01_15_14_00_30_001_background_replaced.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_14_00_30_001_background_replaced.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T140000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Professional Photography & Portraits​

- **Studio Backgrounds**: Create professional studio settings with gradient or solid color backgrounds
- **Environmental Portraits**: Place subjects in specific locations or environments
- **Headshot Enhancement**: Transform casual photos into professional headshots
- **Consistency**: Maintain uniform backgrounds across photo series
- **Virtual Backgrounds**: Create custom backgrounds for video conferencing assets

### E-commerce & Product Photography​

- **Product Isolation**: Replace cluttered backgrounds with clean, professional settings
- **Lifestyle Contexts**: Place products in realistic usage environments
- **Brand Consistency**: Apply branded backgrounds across product catalogs
- **Seasonal Themes**: Update product photos with seasonal or holiday backgrounds
- **A/B Testing**: Generate multiple background variations for testing

### Marketing & Advertising​

- **Campaign Customization**: Adapt imagery for different markets with location-appropriate backgrounds
- **Brand Integration**: Replace backgrounds with branded environments
- **Mood Creation**: Set specific atmospheres that align with campaign messaging
- **Social Media**: Create platform-optimized backgrounds for different channels
- **Localization**: Customize backgrounds for regional or cultural contexts

### Creative & Artistic Projects​

- **Fantasy Scenes**: Place subjects in imaginative or impossible environments
- **Artistic Styles**: Generate artistic or stylized backgrounds
- **Conceptual Photography**: Create conceptual images with specific thematic backgrounds
- **Portfolio Development**: Showcase subjects in diverse settings
- **Story Telling**: Create narrative contexts through background replacement

### Real Estate & Interior Design​

- **Property Staging**: Replace empty or outdated backgrounds with modern settings
- **Virtual Staging**: Add contextual backgrounds to architectural elements
- **Before/After Visualization**: Show transformation possibilities
- **Client Presentations**: Present design concepts in various environments
- **Marketing Materials**: Create compelling property marketing images

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/background-replacer/gpt-image-1-mini-background-replacer -->

Replace and transform image backgrounds using natural language descriptions with OpenAI's GPT Image 1 Mini model. This cost-effective solution delivers excellent background replacement quality with faster processing speeds, perfect for high-volume workflows, rapid iterations, and budget-conscious projects without compromising on professional results.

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
| type | string | Yes | Feature type identifier. Must beBACKGROUND_REPLACER |
| model | string | Yes | AI model identifier. Must begpt-image-1-mini |
| promptObject | object | Yes | Configuration object containing background replacement parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image for background replacement | - |
| prompt | string | Yes | Description of desired background scene (max 4000 characters) | - |
| size | string | Yes | Output image dimensions | 1024x1024 |
| quality | string | No | Quality level of the generated background | medium |
| background | string | No | Background handling mode for the generated image | auto |

### Size Options​

| Size | Description |
| --- | --- |
| 1024x1024 | Square format (1:1) |
| 1024x1536 | Portrait format (2:3) |
| 1536x1024 | Landscape format (3:2) |

### Quality Options​

| Quality | Description | Processing Speed | Use Case |
| --- | --- | --- | --- |
| low | Good quality, fastest processing | Very Fast | Quick iterations, previews, drafts |
| medium | Excellent quality, fast processing | Fast | Standard workflows, most projects |
| high | Premium quality, moderate speed | Moderate | Professional outputs, final deliverables |

### Background Options​

| Background | Description | Best For |
| --- | --- | --- |
| auto | AI automatically chooses the most suitable background handling | General use, easiest default |
| opaque | Force a solid, non-transparent background | Standard photos, social posts |
| transparent | Preserve or generate transparency where supported | Product cutouts, compositing |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "BACKGROUND_REPLACER",  "model": "gpt-image-1-mini",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_03_51_184_cat.png",    "prompt": "modern office environment with glass windows, city skyline view, professional corporate setting",    "size": "1024x1024",    "quality": "medium",    "background": "auto"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'BACKGROUND_REPLACER',  model: 'gpt-image-1-mini',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_03_51_184_cat.png',    prompt: 'modern office environment with glass windows, city skyline view, professional corporate setting',    size: '1024x1024',    quality: 'medium',    background: 'auto'  }})}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "BACKGROUND_REPLACER","model": "gpt-image-1-mini","promptObject": {  "imageUrl": "development/images/2025_12_04_18_03_51_184_cat.png",  "prompt": "modern office environment with glass windows, city skyline view, professional corporate setting",  "size": "1024x1024",  "quality": "medium",  "background": "auto"}}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image for background replacement
Describe the new background you want (max 4000 characters)
Dimensions of the output image
Quality level affects detail and credit cost
How the generated background should be handled

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "BACKGROUND_REPLACER",  "model": "gpt-image-1-mini",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_03_51_184_cat.png",    "prompt": "modern office environment with glass windows, city skyline view, professional corporate setting",    "size": "1024x1024",    "quality": "medium",    "background": "auto"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "b1g2r3m4-v5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "Jane Designer",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 28000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T14:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-image-1-mini",  "type": "BACKGROUND_REPLACER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T14:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_03_51_184_cat.png",      "prompt": "modern office environment with glass windows, city skyline view, professional corporate setting",      "size": "1024x1024",      "quality": "medium",      "background": "auto"    },    "resultObject": [      "development/images/2025_01_15_14_00_30_001_background_replaced.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_14_00_30_001_background_replaced.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T140000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### High-Volume Production​

- **Batch Processing**: Process large numbers of images quickly and cost-effectively
- **E-commerce Catalogs**: Maintain consistent backgrounds across extensive product lines
- **Social Media Content**: Create platform-optimized backgrounds at scale
- **Marketing Campaigns**: Generate variations for A/B testing efficiently
- **Stock Photography**: Produce diverse background variations rapidly

### Rapid Iteration & Testing​

- **Creative Exploration**: Test multiple background concepts quickly
- **Client Previews**: Generate concept previews before final production
- **Design Variations**: Explore different background styles efficiently
- **Campaign Testing**: Create test variations for market research
- **Workflow Optimization**: Quick iterations during creative development

### Cost-Effective Projects​

- **Startup Workflows**: Professional results within budget constraints
- **Content Marketing**: Regular content creation without excessive costs
- **Educational Projects**: Learning and experimentation with AI tools
- **Personal Projects**: High-quality results for portfolios and personal use
- **Prototyping**: Test concepts before scaling to premium models

### Professional Applications​

- **Real Estate**: Property marketing with consistent, professional backgrounds
- **Corporate Headshots**: Standardize employee photo backgrounds
- **Event Photography**: Post-process event photos with branded backgrounds
- **Product Photography**: Create clean, consistent product presentations
- **Portfolio Work**: Professional-grade background replacements

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/background-replacer/gpt-image-2-background-replacer -->

Replace and transform image backgrounds using natural language descriptions with OpenAI's GPT Image 2 model. This premium background replacement solution delivers the highest creative fidelity with fully custom output dimensions, allowing you to specify any resolution that meets the model's size constraints.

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
| type | string | Yes | Feature type identifier. Must beBACKGROUND_REPLACER |
| model | string | Yes | AI model identifier. Must begpt-image-2 |
| promptObject | object | Yes | Configuration object containing background replacement parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image for background replacement | - |
| prompt | string | Yes | Description of desired background scene (max 4000 characters) | - |
| size | string | Yes | Output image dimensions inWxHformat (e.g.1024x1024) | - |
| quality | string | Yes | Quality level of the generated background | - |
| background | string | No | Background transparency mode | auto |

### Size Constraints​

GPT Image 2 accepts any custom dimension in `WxH` format (e.g. `1024x1024`, `1280x720`) subject to the following rules:

| Constraint | Rule | Example |
| --- | --- | --- |
| Block size | Width and height must both be divisible by 16 | 1024x1024✓,1000x1000✗ |
| Minimum pixels | Width × Height ≥ 655,360 | 1024×640 = 655,360 ✓ |
| Maximum pixels | Width × Height ≤ 8,294,400 | 2880×2880 = 8,294,400 ✓ |
| Maximum edge | Max(width, height) ≤ 3,840 px | 3840×864 ✓, 4096×1024 ✗ |
| Aspect ratio | Max edge / Min edge ≤ 3:1 | 3072×1024 ✓, 3840×512 ✗ |

### Quality Options​

| Quality | Description | Use Case |
| --- | --- | --- |
| low | Faster processing, good quality | Quick previews, iterations |
| medium | Balanced quality and speed | Standard workflows, most projects |
| high | Maximum detail and realism | Professional work, final outputs |

### Background Options​

| Background | Description | Use Case |
| --- | --- | --- |
| auto | Model selects the best background mode | General purpose, recommended default |
| opaque | Solid background | Standard images, no transparency needed |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "BACKGROUND_REPLACER",  "model": "gpt-image-2",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_03_51_184_cat.png",    "prompt": "professional studio background with soft gray gradient, subtle lighting from top-left, minimalist and clean aesthetic",    "size": "1024x1024",    "quality": "high",    "background": "auto"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'BACKGROUND_REPLACER',  model: 'gpt-image-2',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_03_51_184_cat.png',    prompt: 'professional studio background with soft gray gradient, subtle lighting from top-left, minimalist and clean aesthetic',    size: '1024x1024',    quality: 'high',    background: 'auto'  }})}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "BACKGROUND_REPLACER","model": "gpt-image-2","promptObject": {  "imageUrl": "development/images/2025_12_04_18_03_51_184_cat.png",  "prompt": "professional studio background with soft gray gradient, subtle lighting from top-left, minimalist and clean aesthetic",  "size": "1024x1024",  "quality": "high",  "background": "auto"}}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image for background replacement
Describe the new background you want (max 4000 characters)
Custom dimensions in WxH format. Both values must be divisible by 16. E.g. 1024x1024, 1536x1024, 1024x1536
Quality level affects detail and credit cost
Background transparency mode

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "BACKGROUND_REPLACER",  "model": "gpt-image-2",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_03_51_184_cat.png",    "prompt": "professional studio background with soft gray gradient, subtle lighting from top-left, minimalist and clean aesthetic",    "size": "1024x1024",    "quality": "high",    "background": "auto"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "b1g2r3m4-v5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "Jane Designer",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 250000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T14:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-image-2",  "type": "BACKGROUND_REPLACER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T14:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_03_51_184_cat.png",      "prompt": "professional studio background with soft gray gradient, subtle lighting from top-left, minimalist and clean aesthetic",      "size": "1024x1024",      "quality": "high",      "background": "auto"    },    "resultObject": [      "development/images/2025_01_15_14_00_30_001_background_replaced.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_14_00_30_001_background_replaced.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T140000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Professional Photography & Portraits​

- **Studio Backgrounds**: Create professional studio settings with gradient or solid color backgrounds
- **Environmental Portraits**: Place subjects in specific locations or environments
- **Headshot Enhancement**: Transform casual photos into professional headshots
- **Virtual Backgrounds**: Create custom backgrounds for video conferencing assets

### E-commerce & Product Photography​

- **Product Isolation**: Replace cluttered backgrounds with clean, professional settings
- **Lifestyle Contexts**: Place products in realistic usage environments
- **Brand Consistency**: Apply branded backgrounds across product catalogs
- **Seasonal Themes**: Update product photos with seasonal or holiday backgrounds

### Marketing & Advertising​

- **Campaign Customization**: Adapt imagery for different markets with location-appropriate backgrounds
- **Brand Integration**: Replace backgrounds with branded environments
- **Mood Creation**: Set specific atmospheres that align with campaign messaging
- **Social Media**: Create platform-optimized backgrounds for different channels

### Creative & Artistic Projects​

- **Fantasy Scenes**: Place subjects in imaginative or impossible environments
- **Artistic Styles**: Generate artistic or stylized backgrounds
- **Conceptual Photography**: Create conceptual images with specific thematic backgrounds
- **Story Telling**: Create narrative contexts through background replacement

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/background-replacer/ideogram-background-replacer -->

Replace the background of an image with a new AI-generated scene described by a text prompt using Ideogram 3.0. The foreground subject is preserved while the surrounding scene is regenerated.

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
| type | string | Yes | Feature type identifier. Must beBACKGROUND_REPLACER |
| model | string | Yes | AI model identifier. Must beideogram-3 |
| promptObject | object | Yes | Configuration object containing all replacement parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Description of the new background scene | - |
| imageUrl | string | Yes | Asset path to the source image | - |
| num_images | number | Yes | Number of variations to generate (1–8) | - |
| rendering_speed | string | No | Speed vs quality tradeoff. One ofFLASH,TURBO,DEFAULT,QUALITY | DEFAULT |
| magic_prompt | string | No | Automatically enhance the prompt. One ofAUTO,ON,OFF | AUTO |
| style_type | string | No | Style to apply. One ofAUTO,GENERAL,REALISTIC,DESIGN,FICTION | AUTO |
| style_preset | string | No | Predefined artistic style. Mutually exclusive withstyle_reference_images. Ifstyle_typeis provided, must beAUTOorGENERAL. | - |
| style_reference_images | string[] | No | Up to 5 asset paths used as style references. Each image ≤ 10 MB; total across all references ≤ 10 MB. JPEG, PNG, or WebP. Mutually exclusive withstyle_preset. Ifstyle_typeis provided, must beAUTOorGENERAL. | - |
| negative_prompt | string | No | Elements to exclude from the background | - |
| seed | number | No | Random seed for reproducibility (0–2147483647) |  |

### Image Requirements​

- **Per-file maximum size**: 10 MB
- **Total size of style references**: ≤ 10 MB across all files
- **Formats**: JPEG, PNG, WebP

### style_presetvalues​

`80S_ILLUSTRATION`, `90S_NOSTALGIA`, `ABSTRACT_ORGANIC`, `ANALOG_NOSTALGIA`, `ART_BRUT`, `ART_DECO`, `ART_POSTER`, `AURA`, `AVANT_GARDE`, `BAUHAUS`, `BLUEPRINT`, `BLURRY_MOTION`, `BRIGHT_ART`, `C4D_CARTOON`, `CHILDRENS_BOOK`, `COLLAGE`, `COLORING_BOOK_I`, `COLORING_BOOK_II`, `CUBISM`, `DARK_AURA`, `DOODLE`, `DOUBLE_EXPOSURE`, `DRAMATIC_CINEMA`, `EDITORIAL`, `EMOTIONAL_MINIMAL`, `ETHEREAL_PARTY`, `EXPIRED_FILM`, `FLAT_ART`, `FLAT_VECTOR`, `FOREST_REVERIE`, `GEO_MINIMALIST`, `GLASS_PRISM`, `GOLDEN_HOUR`, `GRAFFITI_I`, `GRAFFITI_II`, `HALFTONE_PRINT`, `HIGH_CONTRAST`, `HIPPIE_ERA`, `ICONIC`, `JAPANDI_FUSION`, `JAZZY`, `LONG_EXPOSURE`, `MAGAZINE_EDITORIAL`, `MINIMAL_ILLUSTRATION`, `MIXED_MEDIA`, `MONOCHROME`, `NIGHTLIFE`, `OIL_PAINTING`, `OLD_CARTOONS`, `PAINT_GESTURE`, `POP_ART`, `RETRO_ETCHING`, `RIVIERA_POP`, `SPOTLIGHT_80S`, `STYLIZED_RED`, `SURREAL_COLLAGE`, `TRAVEL_POSTER`, `VINTAGE_GEO`, `VINTAGE_POSTER`, `WATERCOLOR`, `WEIRD`, `WOODBLOCK_PRINT`

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "BACKGROUND_REPLACER","model": "ideogram-3","promptObject": {  "prompt": "A man standing in a busy coffee shop",  "imageUrl": "development/images/portrait.png",  "num_images": 1,  "rendering_speed": "DEFAULT",  "magic_prompt": "AUTO",  "style_type": "AUTO"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'BACKGROUND_REPLACER',  model: 'ideogram-3',  promptObject: {    prompt: 'A man standing in a busy coffee shop',    imageUrl: 'development/images/portrait.png',    num_images: 1,    rendering_speed: 'DEFAULT',    magic_prompt: 'AUTO',    style_type: 'AUTO'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "BACKGROUND_REPLACER","model": "ideogram-3","promptObject": {  "prompt": "A man standing in a busy coffee shop",  "imageUrl": "development/images/portrait.png",  "num_images": 1,  "rendering_speed": "DEFAULT",  "magic_prompt": "AUTO",  "style_type": "AUTO"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the new background scene
1–8
Mutually exclusive with style_reference_images
Comma-separated asset paths for style references (up to 5, ≤10 MB each/total). Mutually exclusive with style_preset.
0–2147483647

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "BACKGROUND_REPLACER",  "model": "ideogram-3",  "promptObject": {    "prompt": "A man standing in a busy coffee shop",    "imageUrl": "development/images/portrait.png",    "num_images": 1,    "rendering_speed": "DEFAULT",    "magic_prompt": "AUTO",    "style_type": "AUTO"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e40dd9ef-0944-4ce5-bc90-1edd2548619a",  "model": "ideogram-3",  "type": "BACKGROUND_REPLACER",  "status": "SUCCESS",  "aiRecordDetail": {    "promptObject": {      "prompt": "A man standing in a busy coffee shop",      "imageUrl": "development/images/portrait.png",      "num_images": 1,      "rendering_speed": "DEFAULT",      "style_type": "AUTO",      "magic_prompt": "AUTO"    },    "resultObject": [      "development/images/2026_04_15_bg_replace_result.png"    ],    "responseObject": {      "created": "2026-04-15T10:30:00Z",      "data": [        {          "url": "https://ideogram.ai/.../bg_replace.png",          "prompt": "A man standing in a busy coffee shop",          "resolution": "1024x1024",          "is_image_safe": true,          "seed": 12345,          "style_type": "AUTO"        }      ]    }  }}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/background-replacer/recraft-background-replacer -->

Replace image backgrounds with high-quality AI-generated content using Recraft's advanced technology. This tool allows you to describe a new background and seamlessly integrate your subject into the generated scene.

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
| type | string | Yes | Feature type identifier. Must beBACKGROUND_REPLACER |
| model | string | Yes | AI model identifier. Must berecraft |
| promptObject | object | Yes | Configuration object containing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image | - |
| prompt | string | Yes | Description of the desired background | - |
| n | number | No | Number of images to generate | 1 |
| style | string | No | Style for the background (e.g.,vector_illustration) | - |
| substyle | string | No | Subtle style of the image | - |
| negative_prompt | string | No | What to exclude from the background | - |
| task_type | string | No | The specific Recraft model version to use | recraftv3 |

Use the [Get Recraft Style List API](#get-recraft-style-list-api) to retrieve all available styles and substyles dynamically.

## Get Recraft Style List API​

Before replacing backgrounds, you can retrieve the complete list of available styles and substyles for each Recraft model version.

### Endpoint​

GET
`https://api.1min.ai/api/recraft/styles`

### Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |

### Query Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| taskType | string | Yes | Model version:recraftv3 |

### Response Format​

```
{"styleList": [  {    "model": "recraftv3",    "style": "digital_illustration",    "substyle": "2d_art_poster"  },  {    "model": "recraftv3",    "style": "digital_illustration",    "substyle": "2d_art_poster_2"  },],"total": 2}
```

### Example Request​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/recraft/styles?taskType=recraftv3' \--header 'API-KEY: <api-key>'
```

```
fetch('https://api.1min.ai/api/recraft/styles?taskType=recraftv3', {method: 'GET',headers: {  'API-KEY': 'YOUR_API_KEY'}}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/recraft/styles"headers = {"API-KEY": "YOUR_API_KEY"}params = {"taskType": "recraftv3"}response = requests.get(url, headers=headers, params=params)styles = response.json()
```

### Interactive Playground​

### API Playground

`https://api.1min.ai/api/recraft/styles`
Choose which Recraft model styles to retrieve

#### Generated cURL Command:

```
curl -X GET "https://api.1min.ai/api/recraft/styles?taskType=recraftv3" \  -H "API-KEY: <your-api-key>"
```

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "BACKGROUND_REPLACER","model": "recraft","promptObject": {  "imageUrl": "images/2026_01_07_09_33_18_380_room.png",  "prompt": "a beautiful tropical beach with palm trees and sunset",  "n": 1,  "style": "vector_illustration",  "substyle": "bold_stroke"}}'
```

```
const body = JSON.stringify({type: 'BACKGROUND_REPLACER',model: 'recraft',promptObject: {  imageUrl: 'images/2026_01_07_09_33_18_380_room.png',  prompt: 'a beautiful tropical beach with palm trees and sunset',  n: 1,  style: 'vector_illustration',  substyle: 'bold_stroke'}});fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {'API-KEY': 'YOUR_API_KEY','Content-Type': 'application/json'},body: body})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"API-KEY": "YOUR_API_KEY","Content-Type": "application/json"}payload = {"type": "BACKGROUND_REPLACER","model": "recraft","promptObject": {"imageUrl": "images/2026_01_07_09_33_18_380_room.png","prompt": "a beautiful tropical beach with palm trees and sunset","n": 1,"style": "vector_illustration","substyle": "bold_stroke"}}response = requests.post(url, headers=headers, json=payload)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image
Describe the new background
Choose which Recraft model to use
Number of images to generate
Style for the background
Subtle style identifier (e.g., 'bold_stroke')

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "BACKGROUND_REPLACER",  "model": "recraft",  "promptObject": {    "imageUrl": "images/2026_01_07_09_33_18_380_room.png",    "prompt": "a beautiful tropical beach with palm trees and sunset",    "n": 1,    "style": "vector_illustration",    "substyle": "bold_stroke",    "task_type": "recraftv3"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "r1e2c3r4-a5f6-7890-abcd-ef1234567892",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 50000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2026-01-02T13:13:31.000Z",    "updatedBy": "SYSTEM"  },  "model": "recraft",  "type": "BACKGROUND_REPLACER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2026-01-02T13:13:31.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "images/2026_01_07_09_33_18_380_room.png",      "prompt": "a beautiful tropical beach with palm trees and sunset",      "n": 1,      "style": "vector_illustration",      "substyle": "bold_stroke"    },    "resultObject": [      "images/2026_01_02_13_13_31_002_replaced_background.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/images/2026_01_02_13_13_31_002_replaced_background.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20260102T131331Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-id=GetObject"}}
```

## Use Cases​

### Advertising​

- **Product placement**: Place products in various environments without expensive photoshoots.
- **Dynamic ads**: Generate background variations for localized or targeted advertisements.

### Content Creation​

- **Thematic content**: Create consistent backgrounds for social media series or blog posts.
- **Video thumbnails**: Generate eye-catching backgrounds for YouTube thumbnails.

### Professional Editing​

- **Portrait enhancement**: Replace distracting backgrounds with professional studio or environmental scenes.
- **Graphic design**: Quickly create base images for composites and creative projects.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/background-replacer/stable-diffusion-xl-background-replacer -->

Replace image backgrounds with AI-generated scenes using Stable Diffusion XL technology. Maintain subject integrity while creating new environments and contexts.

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
| type | string | Yes | Feature type identifier. Must beBACKGROUND_REPLACER |
| model | string | Yes | AI model identifier. Must beclipdrop |
| promptObject | object | Yes | Configuration object containing background replacement parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the image for background replacement |
| prompt | string | Yes | Description of the new background scene or action |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "BACKGROUND_REPLACER","model": "clipdrop","promptObject": {  "imageUrl": "images/2025_10_26_10_39_15_294_cat.png",  "prompt": "remove background"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'BACKGROUND_REPLACER',  model: 'clipdrop',  promptObject: {    imageUrl: 'images/2025_10_26_10_39_15_294_cat.png',    prompt: 'remove background'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "BACKGROUND_REPLACER","model": "clipdrop","promptObject": {  "imageUrl": "images/2025_10_26_10_39_15_294_cat.png",  "prompt": "remove background"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the image file for background replacement
Background replacement instruction or description

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "BACKGROUND_REPLACER",  "model": "clipdrop",  "promptObject": {    "imageUrl": "images/2025_10_26_10_39_15_294_cat.png",    "prompt": "remove background"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "b1g2r3m4-v5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "model": "clipdrop",  "type": "BACKGROUND_REPLACER",  "status": "SUCCESS",  "createdAt": "2025-01-15T14:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "images/2025_10_26_10_39_15_294_cat.png",      "prompt": "remove background"    },    "resultObject": [      "images/2025_10_26_10_39_30_001_background_replaced.png"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_14_00_30_001_background_replaced.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Expires=604800..."}}
```

## Use Cases​

- **Product Photography**: Create professional product shots with studio backgrounds
- **Portrait Enhancement**: Replace distracting backgrounds with professional settings
- **E-commerce**: Generate consistent background themes for product catalogs
- **Marketing Materials**: Create branded environments for promotional content
- **Creative Projects**: Experiment with different moods and atmospheres

## Tips for Best Results​

1. **Clear Prompts**: Use specific descriptions for desired backgrounds
2. **Subject Quality**: Start with well-lit, clear subject images
3. **Format Selection**: Choose PNG for highest quality, JPEG for smaller files
4. **Prompt Detail**: Include lighting, style, and mood in your background description
5. **Review Results**: Experiment with different prompt variations for optimal results

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/chat-with-image/ -->

`CHAT_WITH_IMAGE` is deprecated for new API requests. Use the [Chat with AI API](https://docs.1min.ai/docs/api/chat-with-ai-api) with `type: "UNIFY_CHAT_WITH_AI"` and pass image asset keys in `promptObject.attachments.images`.

## Migration Map​

| Legacy | Unified Chat |
| --- | --- |
| POST /api/features | POST /api/chat-with-ai |
| type: "CHAT_WITH_IMAGE" | type: "UNIFY_CHAT_WITH_AI" |
| promptObject.imageList | promptObject.attachments.images |
| Legacy conversation typeCHAT_WITH_IMAGE | Conversation typeUNIFY_CHAT_WITH_AI |

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/face-swapper/dzine-face-swapper -->

Advanced AI-powered face swapping that digitally transfers facial features from a source image onto a target image while preserving original facial expressions, lighting, and details.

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
| type | string | Yes | Feature type identifier. Must beFACE_SWAPPER |
| model | string | Yes | AI model identifier. Must bedzine |
| promptObject | object | Yes | Configuration object containing face swap parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| swapImageUrl | string | Yes | Asset path to the destination image where the face will be swapped to. Example:development/images/2025_11_05_22_13_08_115_547133.webp | - |
| targetImageUrl | string | Yes | Asset path to the source image containing the face to be transferred. Example:development/images/2025_11_05_22_13_08_115_547135.webp | - |
| n | number | Yes | Number of face swap variations to generate (1-4) | 1 |
| output_format | string | No | Output format: "webp" or "jpeg" | "webp" |

### Image Requirements​

- **Maximum Size**: 50 MB
- **Formats**: JPG, PNG, WebP supported as input

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "FACE_SWAPPER","model": "dzine","promptObject": {  "swapImageUrl": "development/images/target_person.jpg",  "targetImageUrl": "development/images/source_face.jpg",  "n": 2,  "output_format": "webp"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'FACE_SWAPPER',  model: 'dzine',  promptObject: {    swapImageUrl: 'development/images/target_person.jpg',    targetImageUrl: 'development/images/source_face.jpg',    n: 2,    output_format: 'webp'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "FACE_SWAPPER","model": "dzine","promptObject": {  "swapImageUrl": "development/images/target_person.jpg",  "targetImageUrl": "development/images/source_face.jpg",  "n": 2,  "output_format": "webp"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Asset path to target image (face will be replaced)
Asset path to source image (face to transfer)
Number of face swap variations to generate (1-4)
Output image format

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "FACE_SWAPPER",  "model": "dzine",  "promptObject": {    "swapImageUrl": "development/images/target_person.jpg",    "targetImageUrl": "development/images/source_face.jpg",    "n": 2,    "output_format": "webp"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e40dd9ef-0944-4ce5-bc90-1edd2548619a",  "userId": "f944dd01-da40-405c-b698-708269eb9664",  "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",  "teamUser": {    "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",    "userId": "f944dd01-da40-405c-b698-708269eb9664",    "userName": "test",    "userAvatar": null,    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 8370000,    "createdAt": "2025-10-31T06:24:14.102Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-11-05T15:54:56.422Z",    "updatedBy": "SYSTEM"  },  "model": "dzine",  "type": "FACE_SWAPPER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-11-05T15:59:57.291Z",  "aiRecordDetail": {    "promptObject": {      "n": 1,      "swapImageUrl": "development/images/target_person.jpg",      "output_format": "webp",      "targetImageUrl": "development/images/source_face.jpg"    },    "resultObject": [      "development/images/2025_11_05_22_59_58_236_378180.webp"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": ""}}
```

## Use Cases​

- **Entertainment & Social Media**: Create fun face swaps for social content
- **Visual Effects**: Professional face replacement for film and video
- **Avatar Creation**: Generate personalized avatars and profile images
- **Try-Before-You-Buy**: Virtual makeup or hairstyle previews
- **Historical Recreation**: Place modern faces in historical contexts
- **Marketing**: Create personalized promotional materials

## Tips for Best Results​

1. Image Selection:
Use clear, front-facing or slightly angled facesEnsure good lighting in both imagesAvoid extreme angles or partially obscured facesFace proportion should be less than 80% of total image
2. Image Quality:
Higher resolution images produce better resultsClear facial features improve detection accuracyAvoid heavily compressed or low-quality imagesEnsure proper image orientation before upload
3. Multiple Variations:
Generate 2-4 variations to get the best resultDifferent slots may work better depending on image typeFor realistic photos, slots 2 and 4 often perform bestFor artistic images, slots 1 and 3 are optimized

## Face Detection Behavior​

The system automatically handles face detection with the following logic:

1. **Both faces detected**: Normal face swap proceeds
2. **Source face not detected**: Returns original target image (no swap)
3. **Target face not detected**: Returns original target image (no swap)
4. **No faces detected**: Returns original target image (no swap)

Charges Apply

Face detection API calls are charged even when no faces are detected. This ensures fair billing for API usage regardless of detection results.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/face-swapper/qubico-face-swapper -->

Seamlessly swap faces between images using Qubico's advanced AI technology. Transfer facial features, expressions, and characteristics from one person to another while maintaining natural-looking results with high-quality face detection and blending algorithms.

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
| type | string | Yes | Feature type identifier. Must beFACE_SWAPPER |
| model | string | Yes | AI model identifier. Must beQubico/image-toolkit |
| promptObject | object | Yes | Configuration object containing all face swapping parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| targetImageUrl | string | Yes | Path to the target image where the face will be swapped onto | - |
| swapImageUrl | string | Yes | Path to the source image containing the face to be transferred | - |
| output_format | string | Yes | Output format for the face-swapped image. Must bepng | - |

### Supported Output Formats​

| Format | Description | Best For |
| --- | --- | --- |
| png | High quality lossless format with transparency support | Professional use, detailed images, archival quality |

### Image Requirements​

| Requirement | Description |
| --- | --- |
| Format | PNG, JPEG, or WebP formats supported |
| Face Detection | Images must contain clearly visible human faces |
| Resolution | Higher resolution images (1024px+) provide better results |
| Lighting | Well-lit faces with minimal shadows work best |
| Angle | Front-facing or slight angle faces produce optimal results |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "FACE_SWAPPER","model": "Qubico/image-toolkit","promptObject": {  "targetImageUrl": "development/images/2025_02_18_11_09_03_936_human.jpg",  "swapImageUrl": "development/images/2025_02_18_11_10_30_356_human3.jpeg",  "output_format": "png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'FACE_SWAPPER',  model: 'Qubico/image-toolkit',  promptObject: {    targetImageUrl: 'development/images/2025_02_18_11_09_03_936_human.jpg',    swapImageUrl: 'development/images/2025_02_18_11_10_30_356_human3.jpeg',    output_format: 'png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "FACE_SWAPPER","model": "Qubico/image-toolkit","promptObject": {  "targetImageUrl": "development/images/2025_02_18_11_09_03_936_human.jpg",  "swapImageUrl": "development/images/2025_02_18_11_10_30_356_human3.jpeg",  "output_format": "png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the target image where the face will be swapped onto
Path to the source image containing the face to be transferred
Format of the output face-swapped image

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "FACE_SWAPPER",  "model": "Qubico/image-toolkit",  "promptObject": {    "targetImageUrl": "development/images/2025_02_18_11_09_03_936_human.jpg",    "swapImageUrl": "development/images/2025_02_18_11_10_30_356_human3.jpeg",    "output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "f1a2c3e4-b5d6-7890-cdef-123456789012",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 25000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T15:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "Qubico/image-toolkit",  "type": "FACE_SWAPPER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T15:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "targetImageUrl": "development/images/2025_02_18_11_09_03_936_human.jpg",      "swapImageUrl": "development/images/2025_02_18_11_10_30_356_human3.jpeg",      "output_format": "png"    },    "resultObject": [      "development/images/2025_01_15_15_00_45_001_face_swapped.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_15_00_45_001_face_swapped.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T150000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Entertainment & Social Media​

- **Social Media Content**: Create fun and engaging content for social platforms
- **Memes & Viral Content**: Generate humorous face-swapped images for entertainment
- **Profile Pictures**: Create unique avatars using celebrity or character faces
- **Party Photography**: Add entertainment value to event and party photos
- **Digital Costumes**: Transform photos for themed events or holidays

### Creative & Artistic Projects​

- **Digital Art**: Create surreal and artistic compositions with face swapping
- **Photo Manipulation**: Enhance creative photography projects
- **Character Design**: Visualize characters by combining different facial features
- **Concept Art**: Create mockups for film, game, or animation projects
- **Portfolio Work**: Demonstrate digital art and photo editing skills

### Professional & Commercial Applications​

- **Marketing Campaigns**: Create engaging advertising content with face swapping
- **Product Demonstrations**: Show how makeup, accessories, or treatments might look
- **Brand Campaigns**: Create personalized marketing materials
- **Training Materials**: Generate diverse representation in educational content
- **Stock Photography**: Create varied demographic representations

### Film & Media Production​

- **Pre-visualization**: Test casting decisions and character looks
- **Concept Development**: Explore different character appearances
- **Reference Materials**: Create visual references for makeup and prosthetics
- **Storyboarding**: Visualize scenes with different actors or characters
- **Digital Doubles**: Create reference images for CGI and VFX work

### Research & Development​

- **Identity Studies**: Research facial recognition and identity perception
- **Technology Testing**: Validate face detection and manipulation algorithms
- **User Experience**: Test how users interact with face-swapping technology
- **Academic Research**: Study facial features and identity transformation
- **Algorithm Development**: Train and test machine learning models

## Tips for Best Results​

1. Image Quality Guidelines: Use high-quality source images for optimal results
High resolution: Use images with at least 1024x1024 pixels for best qualityClear faces: Ensure faces are clearly visible and well-litMinimal shadows: Avoid harsh shadows that can interfere with face detectionSharp focus: Use in-focus images with good detail definition
2. Face Selection Best Practices: Choose appropriate source and target images
Similar angles: Use images with similar face angles for natural-looking resultsComparable lighting: Match lighting conditions between source and target imagesFace size: Similar face sizes in both images produce better swapping resultsExpression matching: Consider facial expressions for more convincing swaps
3. Lighting & Environment: Optimize environmental factors
Even lighting: Consistent lighting across the face improves detection accuracyAvoid backlighting: Strong backlighting can make faces difficult to detectMinimal occlusion: Avoid sunglasses, masks, or other face obstructionsClear backgrounds: Simple backgrounds help focus the AI on facial features
4. Technical Considerations: Understand technical limitations and requirements
Face detection: Ensure both images contain clearly detectable human facesProcessing time: Larger images may require longer processing timesQuality vs speed: Higher resolution inputs produce better but slower resultsFormat support: PNG output provides the highest quality results
5. Ethical Usage Guidelines: Use face swapping technology responsibly
Consent: Only use images where you have permission to modify facesPrivacy: Respect privacy rights and avoid unauthorized use of personal imagesAttribution: Give credit when using recognizable faces or personalitiesContext: Consider the context and potential impact of face-swapped content
6. Advanced Techniques: Enhance results with advanced approaches
Pre-processing: Adjust lighting and contrast before face swappingPost-processing: Fine-tune results with additional image editingBatch processing: Process multiple variations to select the best resultQuality validation: Review results for naturalness and visual consistency

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-extender/clipdrop-image-extender -->

Extend your images beyond their original borders using Clipdrop's powerful Uncrop technology. This feature is ideal for changing aspect ratios, creating cinematic extensions, or fixing tight crops in your photography.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EXTENDER |
| model | string | Yes | AI model identifier. Must beclipdrop |
| promptObject | object | Yes | Configuration object containing extension parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | URL or internal path of the image to be extended | - |
| left | number | No* | Pixels to adjust on the left (-2000 to 2000) | 0 |
| right | number | No* | Pixels to adjust on the right (-2000 to 2000) | 0 |
| up | number | No* | Pixels to adjust on the top (-2000 to 2000) | 0 |
| down | number | No* | Pixels to adjust on the bottom (-2000 to 2000) | 0 |

**At least one ofleft,right,up, ordownmust be provided and non-zero. Positive values expand the image, while negative values will crop the image.*

## Code Examples​

### Manual Extension​

- cURL
- JavaScript

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_EXTENDER","model": "clipdrop","promptObject": {  "imageUrl": "https://example.com/image.jpg",  "left": 500,  "right": 500}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EXTENDER',  model: 'clipdrop',  promptObject: {    imageUrl: 'https://example.com/image.jpg',    left: 500,    right: 500  }})})
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
URL of the image to extend

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EXTENDER",  "model": "clipdrop",  "promptObject": {    "imageUrl": "https://example.com/image.jpg",    "left": 200,    "right": 200,    "up": 0,    "down": 0  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "record-uuid-123",  "status": "SUCCESS",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "https://example.com/image.jpg",      "left": 500,      "right": 500    },    "resultObject": [      "https://api.1min.ai/assets/output_uncropped.png"    ]  },  "temporaryUrl": "https://api.1min.ai/assets/output_uncropped.png"}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-extender/ideogram-image-extender -->

Extend (outpaint) an existing image to a new target resolution using Ideogram 3.0's Reframe. The original image content is preserved and the surrounding area is intelligently generated to fill the requested canvas.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EXTENDER |
| model | string | Yes | AI model identifier. Must beideogram-3 |
| promptObject | object | Yes | Configuration object containing all reframe parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Asset path to the source image to extend | - |
| resolution | string | Yes | Target output resolution (width×height) | - |
| num_images | number | Yes | Number of variations to generate (1–8) | - |
| rendering_speed | string | No | Speed vs quality tradeoff. One ofFLASH,TURBO,DEFAULT,QUALITY | DEFAULT |
| style_preset | string | No | Predefined artistic style. Mutually exclusive withstyle_reference_images— providing both returns an error | - |
| style_reference_images | string[] | No | Up to 5 asset paths used as style references. Each image ≤ 10 MB; total across all references ≤ 10 MB. JPEG/PNG/WebP. Mutually exclusive withstyle_preset— providing both returns an error | - |
| seed | number | No | Random seed for reproducibility (0–2147483647) |  |

### Image Requirements​

- **Per-file maximum size**: 10 MB
- **Total size of style references**: ≤ 10 MB across all files
- **Formats**: JPEG, PNG, WebP

### resolutionvalues​

`512x1536`, `576x1408`, `576x1472`, `576x1536`, `640x1344`, `640x1408`, `640x1472`, `640x1536`, `704x1152`, `704x1216`, `704x1280`, `704x1344`, `704x1408`, `704x1472`, `736x1312`, `768x1088`, `768x1216`, `768x1280`, `768x1344`, `800x1280`, `832x960`, `832x1024`, `832x1088`, `832x1152`, `832x1216`, `832x1248`, `864x1152`, `896x960`, `896x1024`, `896x1088`, `896x1120`, `896x1152`, `960x832`, `960x896`, `960x1024`, `960x1088`, `1024x832`, `1024x896`, `1024x960`, `1024x1024`, `1088x768`, `1088x832`, `1088x896`, `1088x960`, `1120x896`, `1152x704`, `1152x832`, `1152x864`, `1152x896`, `1216x704`, `1216x768`, `1216x832`, `1248x832`, `1280x704`, `1280x768`, `1280x800`, `1312x736`, `1344x640`, `1344x704`, `1344x768`, `1408x576`, `1408x640`, `1408x704`, `1472x576`, `1472x640`, `1472x704`, `1536x512`, `1536x576`, `1536x640`

### style_presetvalues​

`80S_ILLUSTRATION`, `90S_NOSTALGIA`, `ABSTRACT_ORGANIC`, `ANALOG_NOSTALGIA`, `ART_BRUT`, `ART_DECO`, `ART_POSTER`, `AURA`, `AVANT_GARDE`, `BAUHAUS`, `BLUEPRINT`, `BLURRY_MOTION`, `BRIGHT_ART`, `C4D_CARTOON`, `CHILDRENS_BOOK`, `COLLAGE`, `COLORING_BOOK_I`, `COLORING_BOOK_II`, `CUBISM`, `DARK_AURA`, `DOODLE`, `DOUBLE_EXPOSURE`, `DRAMATIC_CINEMA`, `EDITORIAL`, `EMOTIONAL_MINIMAL`, `ETHEREAL_PARTY`, `EXPIRED_FILM`, `FLAT_ART`, `FLAT_VECTOR`, `FOREST_REVERIE`, `GEO_MINIMALIST`, `GLASS_PRISM`, `GOLDEN_HOUR`, `GRAFFITI_I`, `GRAFFITI_II`, `HALFTONE_PRINT`, `HIGH_CONTRAST`, `HIPPIE_ERA`, `ICONIC`, `JAPANDI_FUSION`, `JAZZY`, `LONG_EXPOSURE`, `MAGAZINE_EDITORIAL`, `MINIMAL_ILLUSTRATION`, `MIXED_MEDIA`, `MONOCHROME`, `NIGHTLIFE`, `OIL_PAINTING`, `OLD_CARTOONS`, `PAINT_GESTURE`, `POP_ART`, `RETRO_ETCHING`, `RIVIERA_POP`, `SPOTLIGHT_80S`, `STYLIZED_RED`, `SURREAL_COLLAGE`, `TRAVEL_POSTER`, `VINTAGE_GEO`, `VINTAGE_POSTER`, `WATERCOLOR`, `WEIRD`, `WOODBLOCK_PRINT`

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_EXTENDER","model": "ideogram-3","promptObject": {  "imageUrl": "development/images/portrait.png",  "resolution": "1280x768",  "num_images": 1,  "rendering_speed": "DEFAULT"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EXTENDER',  model: 'ideogram-3',  promptObject: {    imageUrl: 'development/images/portrait.png',    resolution: '1280x768',    num_images: 1,    rendering_speed: 'DEFAULT'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EXTENDER","model": "ideogram-3","promptObject": {  "imageUrl": "development/images/portrait.png",  "resolution": "1280x768",  "num_images": 1,  "rendering_speed": "DEFAULT"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Asset path to the image to extend
WIDTHxHEIGHT
1–8
Mutually exclusive with style_reference_images
Comma-separated asset paths for style references (up to 5, ≤10 MB each/total). Mutually exclusive with style_preset.
0–2147483647

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EXTENDER",  "model": "ideogram-3",  "promptObject": {    "imageUrl": "development/images/portrait.png",    "resolution": "1280x768",    "num_images": 1,    "rendering_speed": "DEFAULT"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e40dd9ef-0944-4ce5-bc90-1edd2548619a",  "model": "ideogram-3",  "type": "IMAGE_EXTENDER",  "status": "SUCCESS",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/portrait.png",      "resolution": "1280x768",      "num_images": 1,      "rendering_speed": "DEFAULT"    },    "resultObject": [      "development/images/2026_04_15_reframe_result.png"    ],    "responseObject": {      "created": "2026-04-15T10:30:00Z",      "data": [        {          "url": "https://ideogram.ai/.../reframe.png",          "prompt": "",          "resolution": "1280x768",          "is_image_safe": true,          "seed": 12345        }      ]    }  }}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-extender/image-extender-tag -->

Extend and expand image borders using AI models

[📄️Stable ImageStable Image - AI-powered image extension and outpainting with intelligent content generation](https://docs.1min.ai/docs/api/ai-for-image/image-extender/stable-image-extender)
[📄️ClipdropClipdrop - Professional AI image extension and uncropping](https://docs.1min.ai/docs/api/ai-for-image/image-extender/clipdrop-image-extender)
[📄️IdeogramIdeogram 3.0 Reframe — extend an image to a new resolution](https://docs.1min.ai/docs/api/ai-for-image/image-extender/ideogram-image-extender)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-extender/stable-image-extender -->

Extend and expand image borders using Stability AI's advanced outpainting technology. Intelligently generate new content beyond the original image boundaries while maintaining visual coherence and style consistency.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EXTENDER |
| model | string | Yes | AI model identifier. Must bestable-image |
| promptObject | object | Yes | Configuration object containing all extension parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the image to be extended | - |
| output_format | string | No | Output format for the extended image | png |
| left | number | No | Pixels to extend on the left side (0-2000) | 0 |
| right | number | No | Pixels to extend on the right side (0-2000) | 0 |
| up | number | No | Pixels to extend on the top side (0-2000) | 0 |
| down | number | No | Pixels to extend on the bottom side (0-2000) | 0 |

### Extension Parameters​

| Parameter | Range | Description |
| --- | --- | --- |
| left | 0-2000 | Number of pixels to extend the image to the left |
| right | 0-2000 | Number of pixels to extend the image to the right |
| up | 0-2000 | Number of pixels to extend the image upward |
| down | 0-2000 | Number of pixels to extend the image downward |

### Supported Output Formats​

| Format | Description | Best For |
| --- | --- | --- |
| png | High quality, lossless compression | Detailed images, graphics with transparency |
| jpeg | Smaller file size, slight compression | Photographs, web images |
| webp | Modern format, excellent compression | Web applications, modern browsers |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_EXTENDER","model": "stable-image","promptObject": {  "imageUrl": "development/images/2025_02_16_14_16_21_627_images.jpeg",  "output_format": "png",  "left": 200,  "right": 200,  "up": 150,  "down": 150}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EXTENDER',  model: 'stable-image',  promptObject: {    imageUrl: 'development/images/2025_02_16_14_16_21_627_images.jpeg',    output_format: 'png',    left: 200,    right: 200,    up: 150,    down: 150  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EXTENDER","model": "stable-image","promptObject": {  "imageUrl": "development/images/2025_02_16_14_16_21_627_images.jpeg",  "output_format": "png",  "left": 200,  "right": 200,  "up": 150,  "down": 150}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the image file to be extended
Format of the extended image
Pixels to extend on the left side (0-2000)
Pixels to extend on the right side (0-2000)
Pixels to extend on the top side (0-2000)
Pixels to extend on the bottom side (0-2000)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EXTENDER",  "model": "stable-image",  "promptObject": {    "imageUrl": "development/images/2025_02_16_14_16_21_627_images.jpeg",    "output_format": "png",    "left": 200,    "right": 200,    "up": 150,    "down": 150  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e1x2t3e4-n5d6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 25000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T13:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "stable-image",  "type": "IMAGE_EXTENDER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T13:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_02_16_14_16_21_627_images.jpeg",      "output_format": "png",      "left": 200,      "right": 200,      "up": 150,      "down": 150    },    "resultObject": [      "development/images/2025_01_15_13_00_30_001_extended_image.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_13_00_30_001_extended_image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T130000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Creative & Artistic Applications​

- **Panorama Creation**: Extend landscapes and scenic views for panoramic effects
- **Artwork Expansion**: Enlarge canvas space for digital artworks and illustrations
- **Background Extension**: Add more background context to portraits and subjects
- **Scene Completion**: Fill in cropped or incomplete scenes with contextual content
- **Artistic Exploration**: Experiment with different compositions and framing

### Commercial & Marketing​

- **Banner Creation**: Extend images to fit various banner and header dimensions
- **Social Media Adaptation**: Resize images for different platform requirements
- **Print Layout**: Expand images to fill larger print formats and layouts
- **Product Photography**: Add background space around products for catalogs
- **Website Design**: Create full-width background images from smaller sources

### Professional Photography​

- **Composition Adjustment**: Fix tight crops by adding breathing room
- **Format Conversion**: Convert between aspect ratios while maintaining subject
- **Background Enhancement**: Add environmental context to studio shots
- **Architectural Photography**: Complete building exteriors and interior spaces
- **Event Photography**: Expand group shots to include more participants or venue

### Technical & Restoration​

- **Historical Photo Restoration**: Reconstruct damaged or cropped historical images
- **Scan Enhancement**: Complete partially scanned documents or photos
- **Crop Recovery**: Restore accidentally over-cropped images
- **Archive Preservation**: Enhance archival materials with missing borders
- **Documentation**: Complete technical drawings and diagrams

## Tips for Best Results​

1. Input Image Quality: Use high-quality source images for optimal results
Higher resolution inputs produce better extended contentClear, well-lit images extend more successfully than dark or blurry ones
2. Extension Planning: Consider the intended use before setting extension values
Web banners: Focus on horizontal extension (left/right)Social media: Consider platform-specific aspect ratiosPrint materials: Plan for standard print dimensions
3. Content Considerations: AI performs better with certain image types
Natural scenes: Landscapes, skies, and outdoor environments extend excellentlyArchitectural: Buildings and structures with clear patterns work wellPortraits: Consider background complexity when extending around subjects
4. Directional Balance: Think about visual weight and composition
Extend toward less complex areas for more natural resultsConsider lighting direction when extending backgroundsMaintain compositional balance with symmetric extensions
5. Format Selection: Choose output format based on final use
PNG: Best for images requiring transparency or maximum qualityJPEG: Ideal for photographs and web use with smaller file sizesWebP: Modern format with excellent compression for digital applications

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/dalle-2-image-generation -->

Generate high-quality images from text prompts using OpenAI's DALL-E 2. Known for its creative interpretations and artistic capabilities, DALL-E 2 excels at producing unique and imaginative visual content from descriptive text.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must bedall-e-2 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| n | number | No | Number of images to generate (1-10) | 1 |
| size | string | No | Image dimensions | 1024x1024 |

### Supported Image Sizes​

| Size | Resolution | Best For |
| --- | --- | --- |
| 1024x1024 | 1024×1024 | High quality, detailed images |
| 512x512 | 512×512 | Standard quality, faster generation |
| 256x256 | 256×256 | Quick previews, thumbnails |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "dall-e-2","promptObject": {  "prompt": "A surreal landscape with floating islands and rainbow waterfalls",  "n": 2,  "size": "1024x1024"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'dall-e-2',  promptObject: {    prompt: 'A surreal landscape with floating islands and rainbow waterfalls',    n: 2,    size: '1024x1024'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "dall-e-2","promptObject": {  "prompt": "A surreal landscape with floating islands and rainbow waterfalls",  "n": 2,  "size": "1024x1024"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Number of images to generate (1-10)
Choose image dimensions

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "dall-e-2",  "promptObject": {    "prompt": "A surreal landscape with floating islands and rainbow waterfalls",    "n": 1,    "size": "1024x1024"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 12000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T10:30:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "dall-e-2",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T10:30:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A surreal landscape with floating islands and rainbow waterfalls",      "n": 2,      "size": "1024x1024"    },    "resultObject": [      "development/images/2025_01_15_10_30_15_001_surreal_landscape.png",      "development/images/2025_01_15_10_30_15_002_surreal_landscape.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_30_15_001_surreal_landscape.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T103000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Creative Art**: Generate unique artistic interpretations and abstract concepts
- **Concept Development**: Create visual concepts for creative projects
- **Marketing Materials**: Produce eye-catching visuals for campaigns
- **Social Media Content**: Generate engaging images for posts and stories
- **Educational Content**: Create illustrations for learning materials

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/dalle-3-image-generation -->

Generate ultra-high quality images from text prompts using OpenAI's most advanced DALL-E 3 model. Features enhanced understanding, improved prompt adherence, and superior image quality with customizable styles and resolutions.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must bedall-e-3 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| n | number | No | Number of images to generate (1 only for DALL-E 3) | 1 |
| size | string | No | Image dimensions | 1024x1024 |
| quality | string | No | Image quality level | standard |
| style | string | No | Visual style of the generated image | vivid |

### Supported Image Sizes​

| Size | Resolution | Aspect Ratio | Best For |
| --- | --- | --- | --- |
| 1024x1024 | 1024×1024 | 1:1 | Square images, social media posts |
| 1024x1792 | 1024×1792 | 4:7 | Portrait orientation, tall images |
| 1792x1024 | 1792×1024 | 7:4 | Landscape orientation, wide images |

### Quality Options​

| Quality | Description | Use Case |
| --- | --- | --- |
| standard | Standard quality, faster generation | Quick prototypes, drafts |
| hd | High definition, enhanced detail | Final artwork, professional use |

### Style Options​

| Style | Description | Visual Characteristics |
| --- | --- | --- |
| vivid | Vibrant and dramatic | High contrast, bold colors, artistic flair |
| natural | More natural and realistic | Subtle colors, realistic lighting, photographic |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "dall-e-3","promptObject": {  "prompt": "A futuristic cityscape at sunset with flying cars and neon lights",  "n": 1,  "size": "1792x1024",  "quality": "hd",  "style": "vivid"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'dall-e-3',  promptObject: {    prompt: 'A futuristic cityscape at sunset with flying cars and neon lights',    n: 1,    size: '1792x1024',    quality: 'hd',    style: 'vivid'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "dall-e-3","promptObject": {  "prompt": "A futuristic cityscape at sunset with flying cars and neon lights",  "n": 1,  "size": "1792x1024",  "quality": "hd",  "style": "vivid"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate in detail
Choose image dimensions and aspect ratio
Image quality level
Visual style of the generated image

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "dall-e-3",  "promptObject": {    "prompt": "A futuristic cityscape at sunset with flying cars and neon lights",    "n": 1,    "size": "1024x1024",    "quality": "standard",    "style": "vivid"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "0bc6f1aa-07ae-43c8-85fe-859cf371bf38",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 1175205,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-23T10:30:12.212Z",    "updatedBy": "SYSTEM"  },  "model": "dall-e-3",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-23T10:31:46.922Z",  "aiRecordDetail": {    "promptObject": {      "n": 1,      "size": "1024x1024",      "style": "vivid",      "prompt": "A futuristic cityscape at sunset with flying cars and neon lights",      "quality": "standard"    },    "resultObject": [      "development/images/2025_10_23_17_32_04_535_173674.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_23_17_32_04_535_173674.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251023%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251023T103209Z&X-Amz-Expires=604800&X-Amz-Signature=a384de4c36e5ffa2e35eacc8cd067162218d3546d67501407acdf20dd68fb323&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Professional Design**: Create high-quality visuals for commercial projects
- **Marketing & Advertising**: Generate premium imagery for campaigns
- **Digital Art**: Produce gallery-quality digital artwork
- **Product Concepts**: Visualize product ideas and prototypes
- **Editorial Content**: Create unique illustrations for articles and publications

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/dzine-image-generation -->

Professional AI image generation with Dzine's advanced text-to-image models. Dzine provides high-quality image generation with extensive style options, face matching capabilities, and flexible output configurations for creative workflows.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must bedzine |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| style_code | string | Yes | Style code from Dzine's style library | - |
| style_base_model | string | Yes | Base model from Dzine's style library: "S" or "X" | - |
| quality | string | Yes | Image quality mode: "STANDARD" or "HIGH" | - |
| n | number | Yes | Number of images to generate (1-4) | - |
| output_format | string | Yes | Output format: "webp" or "jpeg" | - |
| size | string | No | Image dimensions in format "WIDTHxHEIGHT" (128-1536 pixels) | "1024x1024" |
| style_intensity | number | No | Strength of style applied (0.0-1.0 in 0.1 increments) | 0 |
| seed | number | No | Random seed for reproducibility (1-2147483647) | Random |
| face_match | boolean | No | Enable face matching from reference image | false |
| face_match_image | string | No | Asset path to reference face image (required if face_match is true). Example:development/images/reference_face.jpg | - |

### Image Requirements​

- **Maximum Size**: 10 MB
- **Formats**: JPG, PNG, WebP supported as input

### Style Codes​

Dzine offers 200+ curated styles based on two foundational models:

- **Model S**: Standard quality generation
- **Model X**: Extended quality generation

Use the [Get Dzine Style List API](#get-dzine-style-list-api) to retrieve all available style codes.

## Get Dzine Style List API​

Before generating images, you need to retrieve available style codes using this endpoint.

### Endpoint​

GET
`https://api.1min.ai/api/dzine/styles`

### Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |

### Response Format​

```
{  "styleList": [    {      "name": "No Style v2",      "base_model": "S",      "style_code": "Style-7feccf2b-f2ad-43a6-89cb-354fb5d928d2",      "cover_url": "https://static.stylar.ai/stylar_admin/common/style_avatar/6ce8b5158b63c56d32cd8305a73ecab8/1721212364855681_11_312.jpg",      "style_intensity": {        "img2img": 0,        "txt2img": 0      }    },    {      "name": "Anime",      "base_model": "S",      "style_code": "Style-a1b2c3d4-e5f6-7890-abcd-ef1234567890",      "cover_url": "https://static.stylar.ai/.../anime_style.jpg",      "style_intensity": {        "img2img": 0.8,        "txt2img": 0.9      }    }  ],  "total": 208}
```

### Style List Response Fields​

| Field | Type | Description |
| --- | --- | --- |
| name | string | Human-readable style name |
| base_model | string | Model type: "S" (Standard) or "X" (Extended) |
| style_code | string | Unique style identifier to use in generation requests |
| cover_url | string | Preview image URL showing the style |
| style_intensity.txt2img | number | Recommended intensity for text-to-image (0-1) |
| style_intensity.img2img | number | Recommended intensity for image-to-image (0-1) |

### Example Request​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/dzine/styles' \--header 'API-KEY: <api-key>'
```

```
fetch('https://api.1min.ai/api/dzine/styles', {method: 'GET',headers: {  'API-KEY': 'YOUR_API_KEY'}}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/dzine/styles"headers = {"API-KEY": "YOUR_API_KEY"}response = requests.get(url, headers=headers)styles = response.json()
```

### Interactive Playground​

### API Playground

`https://api.1min.ai/api/dzine/styles`

#### Generated cURL Command:

```
curl -X GET "https://api.1min.ai/api/dzine/styles" \  -H "API-KEY: <your-api-key>"
```

## Image Generation Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "dzine","promptObject": {  "prompt": "A serene mountain landscape at sunset with vibrant autumn colors",  "style_code": "Style-7feccf2b-f2ad-43a6-89cb-354fb5d928d2",  "style_base_model": "S",  "size": "1024x1024",  "n": 1,  "style_intensity": 0.8,  "quality": "HIGH",  "output_format": "webp"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'dzine',  promptObject: {    prompt: 'A serene mountain landscape at sunset with vibrant autumn colors',    style_code: 'Style-7feccf2b-f2ad-43a6-89cb-354fb5d928d2',    style_base_model: 'S',    size: '1024x1024',    n: 1,    style_intensity: 0.8,    quality: 'HIGH',    output_format: 'webp'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "dzine","promptObject": {  "prompt": "A serene mountain landscape at sunset with vibrant autumn colors",  "style_code": "Style-7feccf2b-f2ad-43a6-89cb-354fb5d928d2",  "style_base_model": "S",  "size": "1024x1024",  "n": 1,  "style_intensity": 0.8,  "quality": "HIGH",  "output_format": "webp"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Style code from Dzine style library
Base model from Dzine style library
Output image dimensions
Number of images to generate (1-4)
Strength of style applied (0.0-1.0)
Image generation quality mode
Output image format
Enable face matching from reference image
Asset path to reference face image
Random seed for reproducibility (1-2147483647)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "dzine",  "promptObject": {    "prompt": "A serene mountain landscape at sunset with vibrant autumn colors",    "style_code": "Style-7feccf2b-f2ad-43a6-89cb-354fb5d928d2",    "style_base_model": "S",    "size": "1024x1024",    "n": 1,    "style_intensity": 0.8,    "quality": "HIGH",    "output_format": "webp"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "c0c00d36-2769-48e4-9033-7db054d48623",  "userId": "f944dd01-da40-405c-b698-708269eb9664",  "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",  "teamUser": {    "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",    "userId": "f944dd01-da40-405c-b698-708269eb9664",    "userName": "test",    "userAvatar": null,    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 5970000,    "createdAt": "2025-10-31T06:24:14.102Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-11-03T13:28:38.861Z",    "updatedBy": "SYSTEM"  },  "model": "dzine",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-11-05T15:13:06.598Z",  "aiRecordDetail": {    "promptObject": {      "n": 1,      "size": "1024x1024",      "prompt": "A serene mountain landscape at sunset with vibrant autumn colors",      "quality": "HIGH",      "style_code": "Style-7feccf2b-f2ad-43a6-89cb-354fb5d928d2",      "output_format": "webp",      "style_intensity": 0.8,      "style_base_model": "S"    },    "resultObject": [      "development/images/2025_11_05_22_13_08_115_547133.webp"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_11_05_22_13_08_115_547133.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251105T151312Z&X-Amz-Expires=604800&X-Amz-Signature=07c8f92f29a6b1dcec19da3a145a391e9e9f5d48b7a9c2ee117634838c854f75&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Creative Design**: Generate unique artwork and visual concepts with diverse styles
- **Marketing Materials**: Create branded visuals with consistent style application
- **Character Design**: Generate characters with face matching for consistent identity
- **Concept Art**: Rapid prototyping of visual ideas across multiple styles
- **Social Media Content**: Produce engaging visuals optimized for various platforms

## Tips for Best Results​

1. Prompt Engineering:
Be descriptive and specificInclude details about composition, lighting, and moodMention key elements you want to see in the image
2. Style Selection:
Browse Dzine's 200+ styles to find the perfect aestheticUse style_intensity to control how strongly the style is appliedHigher intensity (0.8-1.0) for strong stylizationLower intensity (0.2-0.4) for subtle style hints
3. Quality vs Speed:
Use STANDARD quality for faster iterationsUse HIGH quality for final production imagesGenerate multiple images (n=2-4) to get variety
4. Face Matching:
Use clear, well-lit reference imagesEnsure face proportion is less than 80% of imageWorks best with frontal or slightly angled face poses

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-1-1-pro-ultra-image-generation -->

Ultra-premium AI image generation model by Black Forest Labs. Flux 1.1 Pro Ultra represents the absolute pinnacle of AI image generation technology, delivering unparalleled quality, detail, and realism with advanced raw mode processing and ultra-high-resolution capabilities.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-1.1-pro-ultra |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| image_prompt | string | No | Path to input image from Asset API for image-to-image generation | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4, custom) | 1:1 |
| image_prompt_strength | number | No | Influence of input image in image-to-image generation (0-1) | 0.1 |
| safety_tolerance | number | No | Safety filtering tolerance level (0-5) | 2 |
| raw_mode | boolean | No | Enable raw processing for maximum quality and detail | false |
| seed | number | No | Random seed for reproducibility (0-4294967295) | Random |

### Supported Aspect Ratios​

| Ratio | Use Case |
| --- | --- |
| 1:1 | Square images, social media posts |
| 16:9 | Widescreen, video thumbnails |
| 9:16 | Vertical video, mobile screens |
| 3:2 | Standard photography |
| 2:3 | Portrait photography |
| 4:5 | Instagram posts |
| 5:4 | Landscape photography |
| custom | Use specific width/height values |

### Ultra Features​

| Feature | Description |
| --- | --- |
| Raw Mode | Unprocessed output for maximum detail and authenticity |
| Ultra Resolution | Highest quality generation with enhanced detail |
| Image Prompt Strength | Precise control over image-to-image influence |
| Advanced Safety | Granular content filtering with ultra-wide tolerance range |
| Premium Quality | Industry-leading realism and detail |

### Safety Controls​

| Level | Tolerance | Description |
| --- | --- | --- |
| 0 | Ultra Strict | Maximum content filtering |
| 1 | Very High | Strict safety measures |
| 2 | High | Strong filtering (default) |
| 3 | Medium | Balanced filtering |
| 4 | Low | Relaxed filtering |
| 5 | Minimal | Least restrictive |

### Raw Mode Processing​

| Mode | Output | Use Case |
| --- | --- | --- |
| Standard | Optimized output | General use, web content |
| Raw | Unprocessed data | Professional editing, maximum fidelity |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-1.1-pro-ultra","promptObject": {  "prompt": "Ultra-realistic portrait of a person with intricate detail and perfect lighting",  "aspect_ratio": "2:3",  "safety_tolerance": 2,  "raw_mode": true}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-1.1-pro-ultra',  promptObject: {    prompt: 'Ultra-realistic portrait of a person with intricate detail and perfect lighting',    aspect_ratio: '2:3',    safety_tolerance: 2,    raw_mode: true  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-1.1-pro-ultra","promptObject": {  "prompt": "Ultra-realistic portrait of a person with intricate detail and perfect lighting",  "aspect_ratio": "2:3",  "safety_tolerance": 2,  "raw_mode": True}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Path to input image from Asset API for image-to-image generation
Choose aspect ratio for your image
Influence of input image in image-to-image generation (0-1)
Safety filtering tolerance level (0-5, higher = less restrictive)
Enable raw processing for maximum quality and detail
Random seed for reproducibility (0-4294967295)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-1.1-pro-ultra",  "promptObject": {    "prompt": "Ultra-realistic portrait of a person with intricate detail and perfect lighting",    "aspect_ratio": "2:3",    "image_prompt_strength": 0.1,    "safety_tolerance": 2,    "raw_mode": false  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "black-forest-labs/flux-1.1-pro-ultra",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "Ultra-realistic portrait of a person with intricate detail and perfect lighting",      "aspect_ratio": "2:3",      "safety_tolerance": 2,      "raw_mode": true    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_ultra_portrait.jpg"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_ultra_portrait.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

- **Ultra-High-End Photography**: Museum-quality digital art and photography
- **Professional Film/TV**: Concept art and pre-production visualization
- **Luxury Brand Marketing**: Premium advertising and high-end product imagery
- **Fine Art Galleries**: Digital art installations and exhibitions
- **Scientific Visualization**: Highly detailed technical and medical imagery

## Tips for Best Results​

1. Raw Mode Strategy:
Enable raw mode for maximum detail and authenticityUse for projects requiring post-processing flexibilityStandard mode for immediate use and web content
2. Image-to-Image Excellence:
Use low image_prompt_strength (0.1-0.3) for subtle transformationsHigher values (0.4-0.7) for significant style changesCombine with appropriate safety tolerance for creative freedom
3. Ultra Quality Prompts:
Include technical photography terms (depth of field, bokeh, lighting)Specify material properties (texture, reflection, transparency)Mention camera settings and lens characteristics
4. Safety Tolerance Optimization:
Start with level 2 for balanced resultsAdjust based on creative requirements and content policiesHigher tolerance enables more artistic expression

## Performance Notes​

Ultra Processing

Flux 1.1 Pro Ultra requires significantly more credits and processing time due to its ultra-high quality output. Reserve for projects requiring the absolute highest quality.

Raw Mode Benefits

Raw mode provides unprocessed output with maximum detail retention, ideal for professional workflows requiring post-processing flexibility and archival quality.

## Notes​

Ultimate Quality

Flux 1.1 Pro Ultra represents the absolute pinnacle of AI image generation technology. With raw mode processing and ultra-premium algorithms, it delivers unmatched realism and detail for the most demanding professional applications.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-2-dev-image-generation -->

Open-weight 32 billion parameter image generation model by Black Forest Labs. Combines high-quality text-to-image generation with multi-reference support and flexible customization, available for academic and commercial use.

Also supports Image Editing

This model also supports `IMAGE_EDITOR` mode for text-based image editing. See [Flux 2 Dev - Image Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-dev-image-text-editor).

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
| type | string | Yes | Must beIMAGE_GENERATOR |
| model | string | Yes | Must beblack-forest-labs/flux-2-dev |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | 1:1 |
| output_format | string | No | Output file format (webp, jpg, png) | webp |
| output_quality | number | No | Output image quality (0-100) | 80 |
| num_inference_steps | number | No | Number of denoising steps (1-50) | 28 |
| guidance | number | No | Prompt adherence scale (0-10) | 3 |
| prompt_strength | number | No | How much to transform a reference image (0-1); 1 = full replacement | 0.8 |
| go_fast | boolean | No | Enable speed-optimized generation | false |
| megapixels | string | No | Output resolution in megapixels (0.25, 1) | 1 |
| disable_safety_checker | boolean | No | Disable built-in safety filtering | false |
| seed | number | No | Random seed for reproducibility | Random |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-2-dev","promptObject": {  "prompt": "A cozy coffee shop interior in the morning, warm light, steam rising from a cup",  "aspect_ratio": "4:5",  "num_inference_steps": 28,  "guidance": 3.5,  "megapixels": "1",  "output_format": "webp",  "output_quality": 85}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-2-dev',  promptObject: {    prompt: 'A cozy coffee shop interior in the morning, warm light, steam rising from a cup',    aspect_ratio: '4:5',    num_inference_steps: 28,    guidance: 3.5,    megapixels: '1',    output_format: 'webp',    output_quality: 85  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-2-dev","promptObject": {  "prompt": "A cozy coffee shop interior in the morning, warm light, steam rising from a cup",  "aspect_ratio": "4:5",  "num_inference_steps": 28,  "guidance": 3.5,  "megapixels": "1",  "output_format": "webp",  "output_quality": 85}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Number of denoising steps (1-50)
Prompt adherence scale (0-10)
Output image quality (0-100)
Random seed for reproducibility

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-2-dev",  "promptObject": {    "prompt": "A cozy coffee shop interior in the morning, warm light, steam rising from a cup",    "aspect_ratio": "4:5",    "num_inference_steps": 28,    "guidance": 3.5,    "megapixels": "1",    "output_format": "webp",    "output_quality": 85  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "d4e5f6a7-b8c9-0123-defa-234567890123",  "model": "black-forest-labs/flux-2-dev",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2026-03-27T10:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A cozy coffee shop interior in the morning, warm light, steam rising from a cup",      "aspect_ratio": "4:5",      "num_inference_steps": 28,      "guidance": 3.5,      "megapixels": "1",      "output_format": "webp",      "output_quality": 85    },    "resultObject": [      "development/images/2026_03_27_10_00_04_001_coffee_shop.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2026_03_27_10_00_04_001_coffee_shop.webp?..."}}
```

## Use Cases​

- **Research & Development**: Open-weight model for custom integrations
- **Content Creation**: Social media, editorial, and marketing imagery
- **Custom Pipelines**: Integrate into your own generation workflows
- **Rapid Iteration**: Flexible step count for speed vs quality trade-offs

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-2-flex-image-generation -->

Maximum-quality image generation model by Black Forest Labs with adjustable quality-speed trade-offs and support for up to 10 reference images. Excels at typography, design work, and multi-reference blending.

Also supports Image Editing

This model also supports `IMAGE_EDITOR` mode for text-based image editing. See [Flux 2 Flex - Image Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-flex-image-text-editor).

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
| type | string | Yes | Must beIMAGE_GENERATOR |
| model | string | Yes | Must beblack-forest-labs/flux-2-flex |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | 1:1 |
| output_format | string | No | Output file format (jpg, png) | png |
| output_quality | number | No | Output image quality (0-100) | 80 |
| steps | number | No | Number of diffusion steps; fewer (6-10) for speed, more (20-50) for quality | 25 |
| guidance | number | No | Prompt adherence scale (2-5) | 3 |
| safety_tolerance | number | No | Content safety threshold (1=strictest, 6=most permissive) | 2 |
| prompt_upsampling | boolean | No | Automatically enhance prompt for more creative output | false |
| seed | number | No | Random seed for reproducibility | Random |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-2-flex","promptObject": {  "prompt": "A vibrant event poster with bold typography: SUMMER FEST 2026, colorful gradient background",  "aspect_ratio": "9:16",  "steps": 30,  "guidance": 4,  "output_format": "png",  "output_quality": 90,  "safety_tolerance": 2}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-2-flex',  promptObject: {    prompt: 'A vibrant event poster with bold typography: SUMMER FEST 2026, colorful gradient background',    aspect_ratio: '9:16',    steps: 30,    guidance: 4,    output_format: 'png',    output_quality: 90,    safety_tolerance: 2  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-2-flex","promptObject": {  "prompt": "A vibrant event poster with bold typography: SUMMER FEST 2026, colorful gradient background",  "aspect_ratio": "9:16",  "steps": 30,  "guidance": 4,  "output_format": "png",  "output_quality": 90,  "safety_tolerance": 2}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Diffusion steps: 6-10 for speed, 20-50 for quality
Prompt adherence scale (2-5)
Content safety threshold (1=strictest, 6=most permissive)
Output image quality (0-100)
Random seed for reproducibility

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-2-flex",  "promptObject": {    "prompt": "A vibrant event poster with bold typography: SUMMER FEST 2026, colorful gradient background",    "aspect_ratio": "9:16",    "steps": 30,    "guidance": 4,    "output_format": "png",    "output_quality": 90,    "safety_tolerance": 2  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e5f6a7b8-c9d0-1234-efab-345678901234",  "model": "black-forest-labs/flux-2-flex",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2026-03-27T10:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A vibrant event poster with bold typography: SUMMER FEST 2026, colorful gradient background",      "aspect_ratio": "9:16",      "steps": 30,      "guidance": 4,      "output_format": "png",      "output_quality": 90,      "safety_tolerance": 2    },    "resultObject": [      "development/images/2026_03_27_10_00_05_001_poster.png"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2026_03_27_10_00_05_001_poster.png?..."}}
```

## Use Cases​

- **Typography & Design**: Posters, infographics, and UI mockups with sharp text rendering
- **Style Transfer**: Multi-reference blending for consistent visual style
- **Flexible Production**: Tune quality vs speed by adjusting steps
- **Brand Assets**: Design-heavy materials requiring readable text and fine detail

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-2-klein-4b-image-generation -->

Compact 4 billion parameter image generation model by Black Forest Labs. 4-step distilled for sub-second inference, making it ideal for real-time applications, high-volume pipelines, and interactive products that need fast, quality image generation.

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
| type | string | Yes | Must beIMAGE_GENERATOR |
| model | string | Yes | Must beblack-forest-labs/flux-2-klein-4b |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | 1:1 |
| output_format | string | No | Output file format (webp, jpg, png) | webp |
| output_quality | number | No | Output image quality (0-100) | 80 |
| num_inference_steps | number | No | Number of inference steps (1-4) | 4 |
| go_fast | boolean | No | Enable fastest generation mode | true |
| megapixels | string | No | Output resolution in megapixels (0.25, 1) | 1 |
| disable_safety_checker | boolean | No | Disable built-in safety filtering | false |
| seed | number | No | Random seed for reproducibility | Random |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-2-klein-4b","promptObject": {  "prompt": "A serene mountain lake at dawn, misty atmosphere, photorealistic",  "aspect_ratio": "16:9",  "num_inference_steps": 4,  "go_fast": true,  "megapixels": "1",  "output_format": "webp",  "output_quality": 80}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-2-klein-4b',  promptObject: {    prompt: 'A serene mountain lake at dawn, misty atmosphere, photorealistic',    aspect_ratio: '16:9',    num_inference_steps: 4,    go_fast: true,    megapixels: '1',    output_format: 'webp',    output_quality: 80  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-2-klein-4b","promptObject": {  "prompt": "A serene mountain lake at dawn, misty atmosphere, photorealistic",  "aspect_ratio": "16:9",  "num_inference_steps": 4,  "go_fast": True,  "megapixels": "1",  "output_format": "webp",  "output_quality": 80}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Number of inference steps (1-4)
Output image quality (0-100)
Random seed for reproducibility

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-2-klein-4b",  "promptObject": {    "prompt": "A serene mountain lake at dawn, misty atmosphere, photorealistic",    "aspect_ratio": "16:9",    "num_inference_steps": 4,    "go_fast": true,    "megapixels": "1",    "output_format": "webp",    "output_quality": 80  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",  "model": "black-forest-labs/flux-2-klein-4b",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2026-03-27T10:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A serene mountain lake at dawn, misty atmosphere, photorealistic",      "aspect_ratio": "16:9",      "num_inference_steps": 4,      "go_fast": true,      "megapixels": "1",      "output_format": "webp",      "output_quality": 80    },    "resultObject": [      "development/images/2026_03_27_10_00_01_001_mountain_lake.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2026_03_27_10_00_01_001_mountain_lake.webp?..."}}
```

## Use Cases​

- **Real-time Applications**: Sub-second generation for interactive tools
- **High-volume Pipelines**: Cost-efficient bulk image generation
- **Rapid Prototyping**: Near-instant concept visualization
- **Mobile Apps**: Fast generation for resource-sensitive environments
- **Creative Iteration**: Quick multi-variation generation workflows

## Notes​

Speed-First Model

Flux 2 Klein 4B is optimized for speed with 4-step distillation. For higher fidelity output, consider Flux 2 Dev or Flux 2 Pro.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-2-klein-9b-image-generation -->

Fast 9 billion parameter image generation model by Black Forest Labs. A 4-step distilled version of FLUX.2 Klein with sub-second inference, delivering noticeably richer detail than the 4B variant while maintaining high throughput for production workloads.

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
| type | string | Yes | Must beIMAGE_GENERATOR |
| model | string | Yes | Must beblack-forest-labs/flux-2-klein-9b |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | 1:1 |
| output_format | string | No | Output file format (webp, jpg, png) | webp |
| output_quality | number | No | Output image quality (0-100) | 80 |
| num_inference_steps | number | No | Number of inference steps (1-4) | 4 |
| go_fast | boolean | No | Enable fastest generation mode | true |
| megapixels | string | No | Output resolution in megapixels (0.25, 1) | 1 |
| disable_safety_checker | boolean | No | Disable built-in safety filtering | false |
| seed | number | No | Random seed for reproducibility | Random |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-2-klein-9b","promptObject": {  "prompt": "A sleek electric sports car on an empty highway at night, cinematic lighting",  "aspect_ratio": "16:9",  "num_inference_steps": 4,  "go_fast": true,  "megapixels": "1",  "output_format": "webp",  "output_quality": 80}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-2-klein-9b',  promptObject: {    prompt: 'A sleek electric sports car on an empty highway at night, cinematic lighting',    aspect_ratio: '16:9',    num_inference_steps: 4,    go_fast: true,    megapixels: '1',    output_format: 'webp',    output_quality: 80  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-2-klein-9b","promptObject": {  "prompt": "A sleek electric sports car on an empty highway at night, cinematic lighting",  "aspect_ratio": "16:9",  "num_inference_steps": 4,  "go_fast": True,  "megapixels": "1",  "output_format": "webp",  "output_quality": 80}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Number of inference steps (1-4)
Output image quality (0-100)
Random seed for reproducibility

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-2-klein-9b",  "promptObject": {    "prompt": "A sleek electric sports car on an empty highway at night, cinematic lighting",    "aspect_ratio": "16:9",    "num_inference_steps": 4,    "go_fast": true,    "megapixels": "1",    "output_format": "webp",    "output_quality": 80  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "b2c3d4e5-f6a7-8901-bcde-f12345678901",  "model": "black-forest-labs/flux-2-klein-9b",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2026-03-27T10:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A sleek electric sports car on an empty highway at night, cinematic lighting",      "aspect_ratio": "16:9",      "num_inference_steps": 4,      "go_fast": true,      "megapixels": "1",      "output_format": "webp",      "output_quality": 80    },    "resultObject": [      "development/images/2026_03_27_10_00_02_001_sports_car.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2026_03_27_10_00_02_001_sports_car.webp?..."}}
```

## Use Cases​

- **Scalable Production**: High-quality generation at speed for production workloads
- **Rapid Prototyping**: Detailed concepts faster than full-size models
- **High-volume Pipelines**: Balanced quality and throughput for bulk generation
- **Creative Iteration**: Fast multi-variation generation with richer detail than 4B

## Notes​

4B vs 9B

Klein 9B produces noticeably richer detail than Klein 4B while keeping sub-second inference. Choose 4B for maximum throughput, 9B when detail quality matters more.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-2-max-image-generation -->

The highest-fidelity image generation model from Black Forest Labs. Delivers maximum quality with top consistency across generations, making it the definitive choice for professional photography, fine art, and premium commercial work.

Also supports Image Editing

This model also supports `IMAGE_EDITOR` mode for text-based image editing. See [Flux 2 Max - Image Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-max-image-text-editor).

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
| type | string | Yes | Must beIMAGE_GENERATOR |
| model | string | Yes | Must beblack-forest-labs/flux-2-max |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | 1:1 |
| output_format | string | No | Output file format (jpg, png) | png |
| output_quality | number | No | Output image quality (0-100) | 80 |
| steps | number | No | Number of diffusion steps (15-50) | 50 |
| guidance | number | No | Prompt adherence scale (2-5) | 3 |
| safety_tolerance | number | No | Content safety threshold (1=strictest, 6=most permissive) | 2 |
| prompt_upsampling | boolean | No | Automatically enhance prompt for more creative output | false |
| seed | number | No | Random seed for reproducibility | Random |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-2-max","promptObject": {  "prompt": "A cinematic portrait of a woman in a rainy street at night, bokeh lights, film grain, ultra detailed",  "aspect_ratio": "2:3",  "steps": 50,  "guidance": 3.5,  "output_format": "png",  "output_quality": 95,  "safety_tolerance": 2}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-2-max',  promptObject: {    prompt: 'A cinematic portrait of a woman in a rainy street at night, bokeh lights, film grain, ultra detailed',    aspect_ratio: '2:3',    steps: 50,    guidance: 3.5,    output_format: 'png',    output_quality: 95,    safety_tolerance: 2  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-2-max","promptObject": {  "prompt": "A cinematic portrait of a woman in a rainy street at night, bokeh lights, film grain, ultra detailed",  "aspect_ratio": "2:3",  "steps": 50,  "guidance": 3.5,  "output_format": "png",  "output_quality": 95,  "safety_tolerance": 2}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Number of diffusion steps (15-50)
Prompt adherence scale (2-5)
Content safety threshold (1=strictest, 6=most permissive)
Output image quality (0-100)
Random seed for reproducibility

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-2-max",  "promptObject": {    "prompt": "A cinematic portrait of a woman in a rainy street at night, bokeh lights, film grain, ultra detailed",    "aspect_ratio": "2:3",    "steps": 50,    "guidance": 3.5,    "output_format": "png",    "output_quality": 95,    "safety_tolerance": 2  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "f6a7b8c9-d0e1-2345-fabc-456789012345",  "model": "black-forest-labs/flux-2-max",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2026-03-27T10:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A cinematic portrait of a woman in a rainy street at night, bokeh lights, film grain, ultra detailed",      "aspect_ratio": "2:3",      "steps": 50,      "guidance": 3.5,      "output_format": "png",      "output_quality": 95,      "safety_tolerance": 2    },    "resultObject": [      "development/images/2026_03_27_10_00_06_001_portrait.png"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2026_03_27_10_00_06_001_portrait.png?..."}}
```

## Use Cases​

- **Professional Photography**: Ultra high-fidelity photorealistic portraits and scenes
- **Fine Art**: Museum-quality digital artwork at maximum detail
- **Film & Advertising**: Premium campaign visuals requiring top production value
- **E-commerce**: Flawless product imagery with perfect consistency
- **Brand Campaigns**: Character and style consistency at the highest quality level

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-2-pro-image-generation -->

High-quality image generation model by Black Forest Labs with multi-reference support. Generate photorealistic images from text prompts, with optional image references to guide style, composition, and subject consistency.

Also supports Image Editing

This model also supports `IMAGE_EDITOR` mode for text-based image editing. See [Flux 2 Pro - Image Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-pro-image-text-editor).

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
| type | string | Yes | Must beIMAGE_GENERATOR |
| model | string | Yes | Must beblack-forest-labs/flux-2-pro |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | 1:1 |
| output_format | string | No | Output file format (jpg, png) | png |
| output_quality | number | No | Output image quality (0-100) | 80 |
| steps | number | No | Number of diffusion steps (15-50) | 25 |
| guidance | number | No | Prompt adherence scale (2-5) | 3 |
| safety_tolerance | number | No | Content safety threshold, 1=strictest, 6=most permissive | 2 |
| prompt_upsampling | boolean | No | Automatically enhance prompt for more creative output | false |
| seed | number | No | Random seed for reproducibility | Random |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-2-pro","promptObject": {  "prompt": "A professional product photo of a minimalist watch on a marble surface, studio lighting",  "aspect_ratio": "1:1",  "steps": 25,  "guidance": 3,  "output_format": "png",  "output_quality": 90,  "safety_tolerance": 2}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-2-pro',  promptObject: {    prompt: 'A professional product photo of a minimalist watch on a marble surface, studio lighting',    aspect_ratio: '1:1',    steps: 25,    guidance: 3,    output_format: 'png',    output_quality: 90,    safety_tolerance: 2  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-2-pro","promptObject": {  "prompt": "A professional product photo of a minimalist watch on a marble surface, studio lighting",  "aspect_ratio": "1:1",  "steps": 25,  "guidance": 3,  "output_format": "png",  "output_quality": 90,  "safety_tolerance": 2}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Number of diffusion steps (15-50)
Prompt adherence scale (2-5)
Content safety threshold (1=strictest, 6=most permissive)
Automatically enhance prompt for more creative output
Output image quality (0-100)
Random seed for reproducibility

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-2-pro",  "promptObject": {    "prompt": "A professional product photo of a minimalist watch on a marble surface, studio lighting",    "aspect_ratio": "1:1",    "steps": 25,    "guidance": 3,    "output_format": "png",    "output_quality": 90,    "safety_tolerance": 2  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "c3d4e5f6-a7b8-9012-cdef-123456789012",  "model": "black-forest-labs/flux-2-pro",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2026-03-27T10:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A professional product photo of a minimalist watch on a marble surface, studio lighting",      "aspect_ratio": "1:1",      "steps": 25,      "guidance": 3,      "output_format": "png",      "output_quality": 90,      "safety_tolerance": 2    },    "resultObject": [      "development/images/2026_03_27_10_00_03_001_watch.png"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2026_03_27_10_00_03_001_watch.png?..."}}
```

## Use Cases​

- **Product Photography**: High-fidelity commercial product imagery
- **Marketing Campaigns**: Premium advertising and brand visuals
- **Creative Direction**: Precise photorealistic concepts with strong prompt adherence
- **Content Creation**: Professional-grade imagery for editorial and digital media

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-dev-image-generation -->

Professional AI image generation model by Black Forest Labs. Flux Dev delivers high-quality image generation with balanced performance, advanced prompt following, and comprehensive customization options for professional creative workflows.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-dev |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| image_prompt | string | No | Path to input image from Asset API for image-to-image generation | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4, custom) | 1:1 |
| prompt_strength | number | No | Influence of prompt vs input image (0-1) | 0.8 |
| num_inference_steps | number | No | Number of inference steps (1-50) | 28 |
| guidance | number | No | Guidance scale for prompt adherence (0-50) | 3.5 |
| seed | number | No | Random seed for reproducibility (0-4294967295) | Random |
| output_quality | number | No | Output image quality (0-100) | 80 |
| disable_safety_checker | boolean | No | Disable built-in safety filtering | false |
| go_fast | boolean | No | Enable fastest generation mode | false |
| megapixels | string | No | Output resolution in megapixels (0.25, 1, 2) | 1 |

### Supported Aspect Ratios​

| Ratio | Use Case |
| --- | --- |
| 1:1 | Square images, social media posts |
| 16:9 | Widescreen, video thumbnails |
| 9:16 | Vertical video, mobile screens |
| 3:2 | Standard photography |
| 2:3 | Portrait photography |
| 4:5 | Instagram posts |
| 5:4 | Landscape photography |
| custom | Use specific width/height values |

### Quality Settings​

| Setting | Range | Description |
| --- | --- | --- |
| Inference Steps | 1-50 | More steps = higher quality but longer generation time |
| Guidance | 0-50 | How closely to follow the prompt (higher = more adherence) |
| Megapixels | 0.25, 1, 2 | Output resolution (2MP max for detailed work) |
| Output Quality | 0-100 | JPEG/WebP compression quality |

### Advanced Features​

| Feature | Description |
| --- | --- |
| Image-to-Image | Transform existing images using text prompts |
| High Resolution | Support up to 2 megapixel output |
| Fast Mode | Optimized generation for quick results |
| Safety Controls | Built-in content filtering with optional disable |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-dev","promptObject": {  "prompt": "A futuristic cityscape at sunset with flying cars and neon lights",  "aspect_ratio": "16:9",  "num_inference_steps": 28,  "guidance": 3.5,  "megapixels": "1",  "output_quality": 85}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-dev',  promptObject: {    prompt: 'A futuristic cityscape at sunset with flying cars and neon lights',    aspect_ratio: '16:9',    num_inference_steps: 28,    guidance: 3.5,    megapixels: '1',    output_quality: 85  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-dev","promptObject": {  "prompt": "A futuristic cityscape at sunset with flying cars and neon lights",  "aspect_ratio": "16:9",  "num_inference_steps": 28,  "guidance": 3.5,  "megapixels": "1",  "output_quality": 85}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Path to input image from Asset API for image-to-image generation
Choose aspect ratio for your image
Influence of prompt vs input image (0-1)
Number of inference steps (1-50)
Guidance scale for prompt adherence (0-50)
Output resolution in megapixels
Enable fastest generation mode
Disable built-in safety filtering
Output image quality (0-100)
Random seed for reproducibility (0-4294967295)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-dev",  "promptObject": {    "prompt": "A futuristic cityscape at sunset with flying cars and neon lights",    "aspect_ratio": "16:9",    "prompt_strength": 0.8,    "num_inference_steps": 28,    "guidance": 3.5,    "megapixels": "1",    "output_quality": 85  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "black-forest-labs/flux-dev",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A futuristic cityscape at sunset with flying cars and neon lights",      "aspect_ratio": "16:9",      "num_inference_steps": 28,      "guidance": 3.5,      "megapixels": "1",      "output_quality": 85    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_futuristic_cityscape.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_futuristic_cityscape.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

- **Professional Design**: High-quality imagery for commercial and creative projects
- **Content Creation**: Marketing materials, social media content, and visual assets
- **Concept Art**: Rapid prototyping of visual ideas and concepts
- **Image Enhancement**: Transform and improve existing images with AI
- **Rapid Iteration**: Fast generation for creative workflows and A/B testing

## Tips for Best Results​

1. Prompt Engineering:
Use descriptive, specific language for better resultsInclude style keywords (e.g., "photorealistic", "artistic", "minimalist")Specify lighting, composition, and mood details
2. Quality vs Speed:
Higher inference steps (35-50) for maximum qualityLower steps (15-25) for faster generationUse "go_fast" for rapid prototyping
3. Image-to-Image:
Use prompt strength 0.6-0.8 for balanced transformationHigher guidance (4-6) maintains more input image structureLower prompt strength preserves original composition
4. Resolution Optimization:
0.25MP for quick previews and iterations1MP for standard use cases and web content2MP for high-quality prints and detailed work

## Notes​

Professional Quality

Flux Dev provides an optimal balance of speed and quality, making it ideal for professional workflows that require consistent, high-quality results without the complexity of LoRA customization.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-dev-lora-image-generation -->

Professional LoRA-enabled AI image generation model by Black Forest Labs. Flux Dev LoRA combines balanced quality and speed with advanced LoRA support, dual LoRA loading, image-to-image generation, and external API access for comprehensive creative workflows.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-dev-lora |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| image_prompt | string | No | Path to input image from Asset API for image-to-image generation | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4, custom) | 1:1 |
| prompt_strength | number | No | Influence of prompt vs input image (0-1) | 0.8 |
| num_inference_steps | number | No | Number of inference steps (1-50) | 28 |
| guidance | number | No | Guidance scale for prompt adherence (0-50) | 3.5 |
| seed | number | No | Random seed for reproducibility (0-4294967295) | Random |
| output_quality | number | No | Output image quality (0-100) | 80 |
| disable_safety_checker | boolean | No | Disable built-in safety filtering | false |
| go_fast | boolean | No | Enable fastest generation mode | false |
| lora_weights | string | No | Primary LoRA model identifier | - |
| lora_scale | number | No | Primary LoRA influence strength (0-3) | 1 |
| extra_lora | string | No | Secondary LoRA model identifier | - |
| extra_lora_scale | number | No | Secondary LoRA influence strength (0-3) | 1 |
| megapixels | string | No | Output resolution in megapixels (0.25, 1, 2) | 1 |
| hf_api_token | string | No | HuggingFace API token for private models | - |
| civitai_api_token | string | No | CivitAI API token for private models | - |

### Supported Aspect Ratios​

| Ratio | Use Case |
| --- | --- |
| 1:1 | Square images, social media posts |
| 16:9 | Widescreen, video thumbnails |
| 9:16 | Vertical video, mobile screens |
| 3:2 | Standard photography |
| 2:3 | Portrait photography |
| 4:5 | Instagram posts |
| 5:4 | Landscape photography |
| custom | Use specific width/height values |

### Advanced LoRA Features​

| Feature | Description |
| --- | --- |
| Dual LoRA Loading | Load two LoRA models simultaneously for complex styles |
| Image-to-Image + LoRA | Apply LoRA styles to existing images |
| External API Access | Access private LoRA models with HF/CivitAI tokens |
| Independent Scaling | Control each LoRA's influence separately |

### LoRA Sources​

| Source | Token Required | Example |
| --- | --- | --- |
| HuggingFace | hf_api_token | user/model-name |
| CivitAI | civitai_api_token | civitai.com/models/12345 |
| Public Models | None | fofr/flux-80s-cyberpunk |

### Quality Settings​

| Setting | Range | Description |
| --- | --- | --- |
| Inference Steps | 1-50 | More steps = higher quality but longer generation time |
| Guidance | 0-50 | How closely to follow the prompt (higher = more adherence) |
| LoRA Scale | 0-3 | Primary LoRA influence strength |
| Extra LoRA Scale | 0-3 | Secondary LoRA influence strength |
| Megapixels | 0.25, 1, 2 | Output resolution (2MP max for detailed work) |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-dev-lora","promptObject": {  "prompt": "Cyberpunk street scene with neon lights, futuristic architecture",  "aspect_ratio": "1:1",  "num_inference_steps": 28,  "guidance": 3.5,  "lora_weights": "fofr/flux-80s-cyberpunk",  "lora_scale": 1,  "megapixels": "1"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-dev-lora',  promptObject: {    prompt: 'Cyberpunk street scene with neon lights, futuristic architecture',    aspect_ratio: '1:1',    num_inference_steps: 28,    guidance: 3.5,    lora_weights: 'fofr/flux-80s-cyberpunk',    lora_scale: 1,    megapixels: '1'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-dev-lora","promptObject": {  "prompt": "Cyberpunk street scene with neon lights, futuristic architecture",  "aspect_ratio": "1:1",  "num_inference_steps": 28,  "guidance": 3.5,  "lora_weights": "fofr/flux-80s-cyberpunk",  "lora_scale": 1,  "megapixels": "1"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Path to input image from Asset API for image-to-image generation
Choose aspect ratio for your image
Influence of prompt vs input image (0-1)
Number of inference steps (1-50)
Guidance scale for prompt adherence (0-50)
Primary LoRA model identifier
Primary LoRA influence strength (0-3)
Secondary LoRA model identifier
Secondary LoRA influence strength (0-3)
Output resolution in megapixels
Enable fastest generation mode
Disable built-in safety filtering
HuggingFace API token for private models
CivitAI API token for private models
Output image quality (0-100)
Random seed for reproducibility (0-4294967295)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-dev-lora",  "promptObject": {    "prompt": "Cyberpunk street scene with neon lights, futuristic architecture",    "aspect_ratio": "1:1",    "prompt_strength": 0.8,    "num_inference_steps": 28,    "guidance": 3.5,    "lora_weights": "fofr/flux-80s-cyberpunk",    "lora_scale": 1,    "megapixels": "1"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "black-forest-labs/flux-dev-lora",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "Cyberpunk street scene with neon lights, futuristic architecture",      "aspect_ratio": "1:1",      "num_inference_steps": 28,      "guidance": 3.5,      "lora_weights": "fofr/flux-80s-cyberpunk",      "lora_scale": 1,      "megapixels": "1"    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_cyberpunk_scene.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_cyberpunk_scene.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

- **Professional Design**: High-quality styled imagery for commercial projects
- **Style Transfer**: Apply artistic styles to existing images with LoRA + img2img
- **Brand Development**: Consistent visual identity using custom LoRAs
- **Creative Workflows**: Balanced quality and speed for iterative design
- **Multi-Style Blending**: Combine multiple LoRA effects for unique aesthetics

## Tips for Best Results​

1. Dual LoRA Strategy:
Primary LoRA: Main style or aesthetic (scale 0.8-1.2)Secondary LoRA: Enhancement or detail refinement (scale 0.5-1.0)Balance scales to avoid over-styling
2. Image-to-Image with LoRA:
Use prompt strength 0.6-0.8 for balanced transformationApply complementary LoRAs to enhance source image styleHigher guidance (4-6) for more controlled results
3. External Model Access:
Use HF API tokens for private HuggingFace modelsCivitAI tokens enable access to community-created LoRAsTest public models first before using private ones

## Notes​

Advanced LoRA Features

This model supports dual LoRA loading and external API access. Combine multiple styles or access private models for enhanced creative control.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-krea-dev-image-generation -->

Balanced AI image generation model by Black Forest Labs. Flux Krea Dev offers an optimal balance between quality and speed with image-to-image capabilities, guidance control, and professional-grade output suitable for development and creative workflows.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-krea-dev |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| image_prompt | string | No | Path to input image from Asset API for image-to-image generation | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4, custom) | 1:1 |
| prompt_strength | number | No | Influence of prompt vs input image (0-1) | 0.8 |
| num_inference_steps | number | No | Number of inference steps (1-50) | 28 |
| guidance | number | No | Guidance scale for prompt adherence (0-50) | 3.5 |
| seed | number | No | Random seed for reproducibility (0-4294967295) | Random |
| output_quality | number | No | Output image quality (0-100) | 80 |
| disable_safety_checker | boolean | No | Disable built-in safety filtering | false |
| go_fast | boolean | No | Enable fastest generation mode | false |
| megapixels | string | No | Output resolution in megapixels (0.25, 1) | 1 |

### Supported Aspect Ratios​

| Ratio | Use Case |
| --- | --- |
| 1:1 | Square images, social media posts |
| 16:9 | Widescreen, video thumbnails |
| 9:16 | Vertical video, mobile screens |
| 3:2 | Standard photography |
| 2:3 | Portrait photography |
| 4:5 | Instagram posts |
| 5:4 | Landscape photography |
| custom | Use specific width/height values |

### Image-to-Image Features​

| Feature | Description |
| --- | --- |
| Image Upload | Use existing image as starting point |
| Prompt Strength | Control balance between prompt and input image |
| Style Transfer | Apply new styles to existing images |

### Quality Settings​

| Setting | Range | Description |
| --- | --- | --- |
| Inference Steps | 1-50 | More steps = higher quality but longer generation time |
| Guidance | 0-50 | How closely to follow the prompt (higher = more adherence) |
| Prompt Strength | 0-1 | For img2img: strength of prompt vs input image |
| Megapixels | 0.25, 1 | Output resolution (0.25 = ~512×512, 1 = ~1024×1024, 2 = ~1448×1024) |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-krea-dev","promptObject": {  "prompt": "Professional architectural photography, modern building design",  "aspect_ratio": "1:1",  "num_inference_steps": 28,  "guidance": 3.5,  "megapixels": "1",  "output_quality": 80}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-krea-dev',  promptObject: {    prompt: 'Professional architectural photography, modern building design',    aspect_ratio: '1:1',    num_inference_steps: 28,    guidance: 3.5,    megapixels: '1',    output_quality: 80  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-krea-dev","promptObject": {  "prompt": "Professional architectural photography, modern building design",  "aspect_ratio": "1:1",  "num_inference_steps": 28,  "guidance": 3.5,  "megapixels": "1",  "output_quality": 80}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Path to input image from Asset API for image-to-image generation
Choose aspect ratio for your image
Influence of prompt vs input image (0-1)
Number of inference steps (1-50)
Guidance scale for prompt adherence (0-50)
Output resolution in megapixels
Enable fastest generation mode
Disable built-in safety filtering
Output image quality (0-100)
Random seed for reproducibility (0-4294967295)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-krea-dev",  "promptObject": {    "prompt": "Professional architectural photography, modern building design",    "aspect_ratio": "1:1",    "prompt_strength": 0.8,    "num_inference_steps": 28,    "guidance": 3.5,    "megapixels": "1",    "output_quality": 80  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "762c8e07-caf1-4691-aeb4-5bdb308f06dc",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 2528205,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-24T08:20:34.497Z",    "updatedBy": "SYSTEM"  },  "model": "black-forest-labs/flux-krea-dev",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-24T08:31:25.704Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "Professional architectural photography, modern building design",      "guidance": 3.5,      "megapixels": "0.25",      "aspect_ratio": "1:1",      "output_quality": 80,      "prompt_strength": 0.8,      "num_inference_steps": 28    },    "resultObject": [      "development/images/2025_10_24_15_31_27_956_110757.undefined"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_24_15_31_27_956_110757.undefined?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251024%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251024T083129Z&X-Amz-Expires=604800&X-Amz-Signature=63cbed41b1d2c2fbf04a969a10429504c040ca267523724df8fef9f0da45fb8e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Development Workflows**: Balanced quality and speed for iterative design
- **Image-to-Image Generation**: Transform existing images with new prompts
- **Creative Projects**: Professional quality for art, design, and marketing
- **Prototyping**: Quick high-quality concepts and mockups
- **Style Transfer**: Apply artistic styles to photographs

## Tips for Best Results​

1. Quality vs Speed Balance:
Use 28 steps for optimal quality-to-speed ratio15-20 steps for faster iterations35-50 steps for maximum quality
2. Image-to-Image Usage:
Use prompt strength 0.6-0.8 for balanced transformationLower values (0.3-0.5) preserve more of original imageHigher values (0.8-1.0) allow more dramatic changes
3. Guidance Settings:
Guidance 3.5 for balanced resultsLower guidance (1-3) for more creative freedomHigher guidance (4-7) for stricter prompt adherence

## Notes​

Image-to-Image Capability

This model supports image-to-image generation. Upload an image via the Asset API and use the path in the `image` parameter to transform existing images.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-pro-1-1-image-generation -->

Premium AI image generation model by Black Forest Labs. Flux Pro 1.1 delivers state-of-the-art image quality with advanced controls, custom resolution support, safety tolerance settings, and professional-grade output for demanding creative applications.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-1.1-pro |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| image_prompt | string | No | Path to input image from Asset API for image-to-image generation | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4, custom) | 1:1 |
| width | number | No | Custom image width in pixels (when aspect_ratio is "custom") | 1024 |
| height | number | No | Custom image height in pixels (when aspect_ratio is "custom") | 1024 |
| output_quality | number | No | Output image quality (0-100) | 80 |
| safety_tolerance | number | No | Safety filtering tolerance level (0-5) | 2 |
| prompt_upsampling | boolean | No | Enable automatic prompt enhancement | false |
| seed | number | No | Random seed for reproducibility (0-4294967295) | Random |

### Supported Aspect Ratios​

| Ratio | Use Case |
| --- | --- |
| 1:1 | Square images, social media posts |
| 16:9 | Widescreen, video thumbnails |
| 9:16 | Vertical video, mobile screens |
| 3:2 | Standard photography |
| 2:3 | Portrait photography |
| 4:5 | Instagram posts |
| 5:4 | Landscape photography |
| custom | Use specific width/height values |

### Custom Resolution​

When using `aspect_ratio: "custom"`, specify exact dimensions:

| Parameter | Range | Description |
| --- | --- | --- |
| Width | 256-2048 | Image width in pixels |
| Height | 256-2048 | Image height in pixels |
| Max Resolution | 2MP | Total pixels limited to ~2 megapixels |

### Safety Controls​

| Level | Tolerance | Description |
| --- | --- | --- |
| 0 | Strictest | Maximum content filtering |
| 1 | High | Strong safety measures |
| 2 | Medium | Balanced filtering (default) |
| 3 | Moderate | Relaxed filtering |
| 4 | Low | Minimal filtering |
| 5 | Minimal | Least restrictive |

### Advanced Features​

| Feature | Description |
| --- | --- |
| Custom Resolution | Precise width/height control up to 2MP |
| Safety Tolerance | Granular content filtering control |
| Prompt Upsampling | AI-enhanced prompt optimization |
| Image-to-Image | Transform existing images with text guidance |
| Professional Quality | State-of-the-art generation quality |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-1.1-pro","promptObject": {  "prompt": "A majestic mountain landscape at golden hour with dramatic clouds",  "aspect_ratio": "16:9",  "output_quality": 90,  "safety_tolerance": 2,  "prompt_upsampling": true}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-1.1-pro',  promptObject: {    prompt: 'A majestic mountain landscape at golden hour with dramatic clouds',    aspect_ratio: '16:9',    output_quality: 90,    safety_tolerance: 2,    prompt_upsampling: true  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-1.1-pro","promptObject": {  "prompt": "A majestic mountain landscape at golden hour with dramatic clouds",  "aspect_ratio": "16:9",  "output_quality": 90,  "safety_tolerance": 2,  "prompt_upsampling": True}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Path to input image from Asset API for image-to-image generation
Choose aspect ratio for your image
Custom image width in pixels (when aspect_ratio is custom)
Custom image height in pixels (when aspect_ratio is custom)
Output image quality (0-100)
Safety filtering tolerance level (0-5, higher = less restrictive)
Enable automatic prompt enhancement
Random seed for reproducibility (0-4294967295)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-1.1-pro",  "promptObject": {    "prompt": "A majestic mountain landscape at golden hour with dramatic clouds",    "aspect_ratio": "16:9",    "output_quality": 90,    "safety_tolerance": 2,    "prompt_upsampling": true  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "black-forest-labs/flux-1.1-pro",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A majestic mountain landscape at golden hour with dramatic clouds",      "aspect_ratio": "16:9",      "output_quality": 90,      "safety_tolerance": 2,      "prompt_upsampling": true    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_mountain_landscape.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_mountain_landscape.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

- **Professional Photography**: High-end commercial imagery and artistic photography
- **Marketing & Advertising**: Premium visual content for campaigns and branding
- **Fine Art Creation**: Museum-quality digital art and creative expression
- **Product Visualization**: Detailed product renders and lifestyle imagery
- **Custom Resolution Work**: Precise sizing for specific design requirements

## Tips for Best Results​

1. Prompt Optimization:
Enable prompt upsampling for enhanced AI prompt interpretationUse detailed, descriptive language for maximum qualityInclude technical photography terms (aperture, lighting, composition)
2. Custom Resolution:
Use custom aspect ratio for precise sizing requirementsStay within 2MP limit (e.g., 1600×1200, 2048×1024)Consider final use case when choosing dimensions
3. Safety Tolerance:
Start with default level 2 for balanced filteringAdjust based on content requirements and use caseHigher tolerance allows more creative freedom
4. Quality Settings:
Use 90-100 output quality for professional workLower quality (70-80) for web previews and iterationsBalance file size vs quality based on distribution needs

## Notes​

Premium Quality

Flux Pro 1.1 represents the pinnacle of AI image generation, offering unmatched quality and control for professional applications. The combination of custom resolution, safety tolerance, and prompt upsampling provides maximum creative flexibility.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-pro-image-generation -->

Premium AI image generation model by Black Forest Labs. Flux Pro delivers exceptional quality with advanced prompt understanding, superior detail rendering, and professional-grade output suitable for commercial applications.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-pro |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| image_prompt | string | No | Path to input image from Asset API for image-to-image generation | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4, custom) | custom |
| width | number | No | Image width in pixels (256-1440, multiple of 32) | 1024 |
| height | number | No | Image height in pixels (256-1440, multiple of 32) | 1024 |
| steps | number | No | Number of inference steps (1-50) | 25 |
| guidance | number | No | Guidance scale for prompt adherence (0-50) | 3.5 |
| interval | number | No | Processing interval parameter | - |
| prompt_upsampling | boolean | No | Enhance prompt for better results | false |
| seed | number | No | Random seed for reproducibility (0-4294967295) | Random |
| output_format | string | No | Output image format (webp, jpg, png) | webp |
| output_quality | number | No | Output image quality (0-100) | 80 |
| safety_tolerance | number | No | Safety filter sensitivity (1-5) | 2 |

### Supported Aspect Ratios​

| Ratio | Use Case |
| --- | --- |
| 1:1 | Square images, social media posts |
| 16:9 | Widescreen, video thumbnails |
| 9:16 | Vertical video, mobile screens |
| 3:2 | Standard photography |
| 2:3 | Portrait photography |
| 4:5 | Instagram posts |
| 5:4 | Landscape photography |
| custom | Use specific width/height values |

### Quality Settings​

| Setting | Range | Description |
| --- | --- | --- |
| Steps | 1-50 | More steps = higher quality but longer generation time |
| Guidance | 0-50 | How closely to follow the prompt (higher = more adherence) |
| Output Quality | 0-100 | Image compression quality for final output |
| Safety Tolerance | 1-5 | Content filtering sensitivity (1=strict, 5=permissive) |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-pro","promptObject": {  "prompt": "Professional portrait photography, studio lighting, high detail",  "width": 1024,  "height": 1024,  "steps": 30,  "prompt_upsampling": true,  "output_quality": 90}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-pro',  promptObject: {    prompt: 'Professional portrait photography, studio lighting, high detail',    width: 1024,    height: 1024,    steps: 30,    prompt_upsampling: true,    output_quality: 90  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-pro","promptObject": {  "prompt": "Professional portrait photography, studio lighting, high detail",  "width": 1024,  "height": 1024,  "steps": 30,  "prompt_upsampling": True,  "output_quality": 90}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Image width in pixels (256-1440, multiple of 32)
Image height in pixels (256-1440, multiple of 32)
Number of inference steps (1-50)
Enhance prompt for better results
Output image format
Output image quality (0-100)
Safety filter sensitivity (1-5, higher = more permissive)
Random seed for reproducibility (0-4294967295)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-pro",  "promptObject": {    "prompt": "Professional portrait photography, studio lighting, high detail",    "aspect_ratio": "16:9",    "width": 1024,    "height": 1024,    "num_outputs": 1,    "steps": 25,    "guidance": 3.5,    "prompt_upsampling": false,    "output_quality": 80  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e8e3d645-d5a4-4c18-975b-95395d3b49e1",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 1895205,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-23T10:44:02.196Z",    "updatedBy": "SYSTEM"  },  "model": "black-forest-labs/flux-pro",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-24T08:00:44.752Z",  "aiRecordDetail": {    "promptObject": {      "steps": 25,      "width": 1024,      "height": 1024,      "prompt": "Professional portrait photography, studio lighting, high detail",      "output_quality": 80,      "prompt_upsampling": false    },    "resultObject": [      "development/images/2025_10_24_15_00_52_401_480067.undefined"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_24_15_00_52_401_480067.undefined?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251024%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251024T080054Z&X-Amz-Expires=604800&X-Amz-Signature=9b0012b3e3858de65048c405fe5767f2bc0e50af66d92a4476a4f9eb0f8e66ac&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Professional Photography**: High-quality portraits, product shots, architectural imagery
- **Commercial Design**: Marketing materials, advertising campaigns, brand content
- **Digital Art**: Detailed illustrations, concept art, fine art pieces
- **Print Media**: High-resolution images for magazines, posters, brochures
- **Creative Projects**: Book covers, album artwork, game assets

## Tips for Best Results​

1. Quality Settings:
Use 25-35 steps for high qualityEnable prompt upsampling for complex descriptionsSet output quality to 85-95 for professional work
2. Resolution Planning:
Choose dimensions that match your intended useUse multiples of 32 for optimal resultsHigher resolutions increase generation time
3. Prompt Optimization:
Be specific about lighting, style, and compositionInclude technical photography terms for realistic imagesUse artistic style references for creative work

## Notes​

Safety Filters

Content filtering is automatically applied. Adjust safety tolerance (1-5) to balance creative freedom with content guidelines.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-schnell-image-generation -->

Ultra-fast AI image generation model by Black Forest Labs. Flux Schnell delivers rapid image generation optimized for speed with 1-4 inference steps, perfect for quick iterations, prototyping, and real-time applications.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-schnell |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4, custom) | 1:1 |
| output_quality | number | No | Output image quality (0-100) | 80 |
| num_inference_steps | number | No | Number of inference steps (1-4) | 4 |
| megapixels | string | No | Output resolution in megapixels (0.25, 1) | 1 |
| go_fast | boolean | No | Enable fastest generation mode | true |
| disable_safety_checker | boolean | No | Disable built-in safety filtering | false |
| seed | number | No | Random seed for reproducibility (0-4294967295) | Random |

### Supported Aspect Ratios​

| Ratio | Use Case |
| --- | --- |
| 1:1 | Square images, social media posts |
| 16:9 | Widescreen, video thumbnails |
| 9:16 | Vertical video, mobile screens |
| 3:2 | Standard photography |
| 2:3 | Portrait photography |
| 4:5 | Instagram posts |
| 5:4 | Landscape photography |
| custom | Use specific width/height values |

### Speed Settings​

| Setting | Range | Description |
| --- | --- | --- |
| Inference Steps | 1-4 | Fewer steps = faster generation (optimized for speed) |
| Go Fast | true/false | Enable maximum speed mode |
| Megapixels | 0.25, 1 | Output resolution (0.25 = ~512×512, 1 = ~1024×1024) |
| Output Quality | 0-100 | Image compression quality for final output |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-schnell","promptObject": {  "prompt": "Modern minimalist logo design, clean lines, professional",  "aspect_ratio": "1:1",  "num_inference_steps": 4,  "go_fast": true,  "megapixels": "1",  "output_quality": 80}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-schnell',  promptObject: {    prompt: 'Modern minimalist logo design, clean lines, professional',    aspect_ratio: '1:1',    num_inference_steps: 4,    go_fast: true,    megapixels: '1',    output_quality: 80  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-schnell","promptObject": {  "prompt": "Modern minimalist logo design, clean lines, professional",  "aspect_ratio": "1:1",  "num_inference_steps": 4,  "go_fast": True,  "megapixels": "1",  "output_quality": 80}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Choose aspect ratio for your image
Number of inference steps (1-4, optimized for speed)
Output resolution in megapixels
Enable fastest generation mode
Disable built-in safety filtering
Output image quality (0-100)
Random seed for reproducibility (0-4294967295)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-schnell",  "promptObject": {    "prompt": "Modern minimalist logo design, clean lines, professional",    "aspect_ratio": "1:1",    "num_inference_steps": 4,    "go_fast": true,    "megapixels": "1",    "output_quality": 80  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "90a25e99-a544-42aa-bcd2-ee2c9a860cfe",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 2450205,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-24T08:09:25.898Z",    "updatedBy": "SYSTEM"  },  "model": "black-forest-labs/flux-schnell",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-24T08:13:08.750Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "Modern minimalist logo design, clean lines, professional",      "go_fast": true,      "megapixels": "1",      "aspect_ratio": "1:1",      "output_quality": 80,      "num_inference_steps": 4    },    "resultObject": [      "development/images/2025_10_24_15_13_11_086_302437.undefined"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_24_15_13_11_086_302437.undefined?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251024%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251024T081312Z&X-Amz-Expires=604800&X-Amz-Signature=1e1ade1d732bea11309222e9622dad770d8acb7363113a237d2931bb2c337518&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Rapid Prototyping**: Quick concept visualization and design iteration
- **Real-time Applications**: Interactive tools requiring fast image generation
- **Batch Processing**: Generate multiple variations quickly
- **Mobile Applications**: Fast generation for mobile and web apps
- **Creative Exploration**: Quick testing of different visual concepts

## Tips for Best Results​

1. Speed Optimization:
Use 4 steps for best quality-to-speed ratioEnable "Go Fast" for maximum speedUse 1-2 steps for ultra-fast drafts
2. Quality vs Speed:
1 MP for final outputs0.25 MP for rapid iterationsHigher quality settings increase generation time slightly
3. Prompt Strategy:
Keep prompts concise for faster processingFocus on key visual elementsUse clear, descriptive language

## Notes​

Quality Trade-off

While extremely fast, this model may have lower detail compared to Flux Pro or Flux Dev. Use for rapid iterations and prototyping.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-schnell-lora-image-generation -->

Speed-optimized AI image generation model with LoRA support by Black Forest Labs. Flux Schnell LoRA combines rapid generation (1-4 steps) with style customization through LoRA models, perfect for quick iterations and style exploration.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-schnell-lora |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| aspect_ratio | string | No | Image aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4, custom) | 1:1 |
| num_inference_steps | number | No | Number of inference steps (1-4) | 4 |
| seed | number | No | Random seed for reproducibility (0-4294967295) | Random |
| output_quality | number | No | Output image quality (0-100) | 80 |
| disable_safety_checker | boolean | No | Disable built-in safety filtering | false |
| go_fast | boolean | No | Enable fastest generation mode | true |
| lora_weights | string | No | LoRA model identifier for style customization | - |
| lora_scale | number | No | LoRA influence strength (0-3) | 0.8 |
| megapixels | string | No | Output resolution in megapixels (0.25, 1) | 1 |

### Supported Aspect Ratios​

| Ratio | Use Case |
| --- | --- |
| 1:1 | Square images, social media posts |
| 16:9 | Widescreen, video thumbnails |
| 9:16 | Vertical video, mobile screens |
| 3:2 | Standard photography |
| 2:3 | Portrait photography |
| 4:5 | Instagram posts |
| 5:4 | Landscape photography |
| custom | Use specific width/height values |

### LoRA Models​

| Model | Style | Example |
| --- | --- | --- |
| fofr/flux-black-light | Black light/neon effects | Glowing, fluorescent aesthetics |
| Popular LoRAs | Various artistic styles | Community-created style models |

### Speed Settings​

| Setting | Range | Description |
| --- | --- | --- |
| Inference Steps | 1-4 | Fewer steps = faster generation (optimized for speed) |
| Go Fast | true/false | Enable maximum speed mode |
| LoRA Scale | 0-3 | LoRA influence strength (higher = stronger effect) |
| Megapixels | 0.25, 1 | Output resolution (0.25 = ~512×512, 1 = ~1024×1024) |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-schnell-lora","promptObject": {  "prompt": "Futuristic cityscape at night, neon lights, cyberpunk style",  "aspect_ratio": "1:1",  "num_inference_steps": 4,  "go_fast": true,  "lora_weights": "fofr/flux-black-light",  "lora_scale": 0.8,  "megapixels": "1"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'black-forest-labs/flux-schnell-lora',  promptObject: {    prompt: 'Futuristic cityscape at night, neon lights, cyberpunk style',    aspect_ratio: '1:1',    num_inference_steps: 4,    go_fast: true,    lora_weights: 'fofr/flux-black-light',    lora_scale: 0.8,    megapixels: '1'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "black-forest-labs/flux-schnell-lora","promptObject": {  "prompt": "Futuristic cityscape at night, neon lights, cyberpunk style",  "aspect_ratio": "1:1",  "num_inference_steps": 4,  "go_fast": True,  "lora_weights": "fofr/flux-black-light",  "lora_scale": 0.8,  "megapixels": "1"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Choose aspect ratio for your image
Number of inference steps (1-4, optimized for speed)
LoRA model identifier for style customization
LoRA influence strength (0-3)
Output resolution in megapixels
Enable fastest generation mode
Disable built-in safety filtering
Output image quality (0-100)
Random seed for reproducibility (0-4294967295)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "black-forest-labs/flux-schnell-lora",  "promptObject": {    "prompt": "Futuristic cityscape at night, neon lights, cyberpunk style",    "aspect_ratio": "1:1",    "num_inference_steps": 4,    "go_fast": true,    "lora_weights": "fofr/flux-black-light",    "lora_scale": 0.8,    "megapixels": "1"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "106d99bd-39d7-4d8a-bb76-c5272ac83777",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 2390205,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-24T08:06:46.336Z",    "updatedBy": "SYSTEM"  },  "model": "black-forest-labs/flux-schnell-lora",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-24T08:09:21.920Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "Futuristic cityscape at night, neon lights, cyberpunk style",      "go_fast": true,      "lora_scale": 0.8,      "megapixels": "1",      "aspect_ratio": "1:1",      "lora_weights": "fofr/flux-black-light",      "num_inference_steps": 4    },    "resultObject": [      "development/images/2025_10_24_15_09_24_339_371255.undefined"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_24_15_09_24_339_371255.undefined?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251024%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251024T080925Z&X-Amz-Expires=604800&X-Amz-Signature=68525512974b578d8ae8d55b205946a386d4b6d2d82dcb531511014ceb488121&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Rapid Prototyping**: Quick concept visualization and idea iteration
- **Style Exploration**: Testing different artistic styles with LoRA models
- **Social Media Content**: Fast generation for posts and stories
- **Creative Experimentation**: Exploring unique aesthetics and effects
- **Game Development**: Quick asset concept generation

## Tips for Best Results​

1. Speed Optimization:
Use 4 steps for best quality-to-speed ratioEnable "Go Fast" for maximum speed1-2 steps for ultra-fast drafts
2. LoRA Usage:
Start with scale 0.8 for balanced effectsScale 1.5+ for stronger style influenceCombine popular LoRA models for unique looks
3. Quality vs Speed:
1 MP for final outputs0.25 MP for rapid iterationsHigher quality settings increase generation time

## Notes​

Personal Use License

Flux Schnell LoRA is available under a personal use license. Commercial use requires appropriate licensing from Black Forest Labs.

Speed vs Quality Trade-off

This model is optimized for speed (1-4 steps). For higher quality results, consider Flux Pro or Flux Dev models.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/gemini-2-5-flash-image-generation -->

Advanced AI image generation model by Google AI. Gemini 2.5 Flash Image delivers high-quality image generation with Google's cutting-edge AI technology, offering fast generation speeds and excellent prompt adherence for creative and professional applications.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must begemini-2.5-flash-image |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "gemini-2.5-flash-image","promptObject": {  "prompt": "A serene Japanese garden with cherry blossoms, koi pond, and traditional architecture"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'gemini-2.5-flash-image',  promptObject: {    prompt: 'A serene Japanese garden with cherry blossoms, koi pond, and traditional architecture'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "gemini-2.5-flash-image","promptObject": {  "prompt": "A serene Japanese garden with cherry blossoms, koi pond, and traditional architecture"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "gemini-2.5-flash-image",  "promptObject": {    "prompt": "A serene Japanese garden with cherry blossoms, koi pond, and traditional architecture"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "gemini-2.5-flash-image",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A serene Japanese garden with cherry blossoms, koi pond, and traditional architecture",      "aspect_ratio": "16:9",      "output_quality": 90,      "seed": 12345    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_japanese_garden.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_japanese_garden.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

- **Creative Design**: Artistic imagery and creative concepts
- **Content Creation**: Social media and marketing visuals
- **Rapid Prototyping**: Quick visual concept development
- **Educational Materials**: Illustrations and diagrams
- **Digital Art**: High-quality artistic creations
- **Commercial Graphics**: Professional imagery for business use

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/gemini-3-1-flash-image-preview-image-generation -->

Fast and efficient AI image generation model by Google AI. Gemini 3.1 Flash Image Preview delivers high-quality image generation optimized for speed, supporting flexible aspect ratios and multiple image sizes for a wide range of creative and commercial applications.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must begemini-3.1-flash-image-preview |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| imageSize | string | Yes | Image size quality. Must be one of: "512", "1K", "2K", or "4K" | 1K |
| aspectRatio | string | No | Aspect ratio for the generated image. Must be one of: "1:1", "1:4", "1:8", "2:3", "3:2", "3:4", "4:1", "4:3", "4:5", "5:4", "8:1", "9:16", "16:9", "21:9" | - |
| temperature | number | No | Controls randomness in generation (0.0-2.0). Higher values produce more creative results | 1.0 |
| topP | number | No | Nucleus sampling parameter (0.0-1.0). Controls diversity of output | 0.95 |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "gemini-3.1-flash-image-preview","promptObject": {  "prompt": "A futuristic cityscape at sunset with flying vehicles and neon lights reflecting on glass buildings",  "imageSize": "2K",  "aspectRatio": "16:9",  "temperature": 1.0,  "topP": 0.95}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'gemini-3.1-flash-image-preview',  promptObject: {    prompt: 'A futuristic cityscape at sunset with flying vehicles and neon lights reflecting on glass buildings',    imageSize: '2K',    aspectRatio: '16:9',    temperature: 1.0,    topP: 0.95  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "gemini-3.1-flash-image-preview","promptObject": {"prompt": "A futuristic cityscape at sunset with flying vehicles and neon lights reflecting on glass buildings","imageSize": "2K","aspectRatio": "16:9","temperature": 1.0,"topP": 0.95}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Image size quality. Must be one of: 512, 1K, 2K, or 4K
Aspect ratio for the generated image
Controls randomness (0.0-2.0). Higher = more creative
Nucleus sampling parameter (0.0-1.0). Controls diversity

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "gemini-3.1-flash-image-preview",  "promptObject": {    "prompt": "A futuristic cityscape at sunset with flying vehicles and neon lights reflecting on glass buildings",    "imageSize": "2K",    "aspectRatio": "16:9",    "temperature": 1,    "topP": 0.95  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "gemini-3.1-flash-image-preview",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A futuristic cityscape at sunset with flying vehicles and neon lights reflecting on glass buildings",      "imageSize": "2K",      "aspectRatio": "16:9",      "temperature": 1.0,      "topP": 0.95    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_futuristic_cityscape.png"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_futuristic_cityscape.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

- **Creative Content**: High-quality imagery for social media and digital marketing
- **Professional Design**: Business visuals, presentations, and brand assets
- **Product Visualization**: Product imagery and concept visualization
- **Marketing Materials**: Visuals for campaigns with flexible aspect ratios for different platforms
- **Digital Art**: Illustrations and artistic creations at multiple resolutions
- **Content Optimization**: Fast, cost-effective image generation for high-volume use cases

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/gemini-3-pro-image-preview-image-generation -->

Premium AI image generation model by Google AI. Gemini 3 Pro Image Preview delivers state-of-the-art image generation with Google's most advanced AI technology, offering exceptional quality, superior prompt understanding, and professional-grade output for demanding creative and commercial applications.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must begemini-3-pro-image-preview |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| imageSize | string | Yes | Image size quality. Must be one of: "1K", "2K", or "4K" | 1K |
| temperature | number | No | Controls randomness in generation (0.0-2.0). Higher values produce more creative results | 1.0 |
| topP | number | No | Nucleus sampling parameter (0.0-1.0). Controls diversity of output | 0.95 |

### Supported Image Sizes​

| Size | Description | Best For |
| --- | --- | --- |
| 1K | 1K quality | Standard quality, faster generation |
| 2K | 2K quality | High quality, balanced performance |
| 4K | 4K quality | Ultra-high quality, best detail |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "gemini-3-pro-image-preview","promptObject": {  "prompt": "A futuristic cityscape at sunset with flying vehicles and neon lights reflecting on glass buildings",  "imageSize": "2K",  "temperature": 1.0,  "topP": 0.95}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'gemini-3-pro-image-preview',  promptObject: {    prompt: 'A futuristic cityscape at sunset with flying vehicles and neon lights reflecting on glass buildings',    imageSize: '2K',    temperature: 1.0,    topP: 0.95  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "gemini-3-pro-image-preview","promptObject": {"prompt": "A futuristic cityscape at sunset with flying vehicles and neon lights reflecting on glass buildings","imageSize": "2K","temperature": 1.0,"topP": 0.95}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Controls randomness (0.0-2.0). Higher = more creative
Nucleus sampling parameter (0.0-1.0). Controls diversity
Image size quality. Must be one of: 1K, 2K, or 4K

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "gemini-3-pro-image-preview",  "promptObject": {    "prompt": "A futuristic cityscape at sunset with flying vehicles and neon lights reflecting on glass buildings",    "imageSize": "2K",    "temperature": 1,    "topP": 0.95  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "gemini-3-pro-image-preview",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A futuristic cityscape at sunset with flying vehicles and neon lights reflecting on glass buildings",      "imageSize": "2K",      "temperature": 1.0,      "topP": 0.95    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_futuristic_cityscape.png"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_futuristic_cityscape.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

- **Professional Design**: High-quality imagery for commercial and professional applications
- **Creative Artwork**: Advanced artistic creations with superior detail and quality
- **Marketing Materials**: Premium visuals for campaigns and brand assets
- **Product Visualization**: Detailed product imagery and concept visualization
- **Architectural Visualization**: Professional architectural and interior design renders
- **Digital Art**: High-end digital art and illustrations

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/gpt-image-1-image-generation -->

Generate premium quality images from text prompts using OpenAI's advanced GPT Image 1 model. Features enhanced understanding, superior image quality with flexible quality levels from low to high, and support for multiple aspect ratios.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must begpt-image-1 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| n | number | No | Number of images to generate (1-10) | 1 |
| size | string | No | Image dimensions | 1024x1024 |
| quality | string | No | Image quality level | medium |
| style | string | No | Visual style of the generated image | vivid |
| output_format | string | No | Output format for the generated image | png |
| output_compression | number | No | Compression level (0-100, higher = better quality) | 85 |
| background | string | No | Background mode for transparent subjects | opaque |

### Supported Image Sizes​

| Size | Resolution | Aspect Ratio | Best For |
| --- | --- | --- | --- |
| 1024x1024 | 1024×1024 | 1:1 | Square images, social media posts |
| 1024x1536 | 1024×1536 | 2:3 | Portrait orientation, tall images |
| 1536x1024 | 1536×1024 | 3:2 | Landscape orientation, wide images |

### Quality Options​

| Quality | Description | Use Case |
| --- | --- | --- |
| low | Fast, cost-effective generation | Quick prototypes, iterations |
| medium | Balanced quality and speed | Most use cases, professional work |
| high | Premium quality with maximum detail | Final artwork, premium content |

### Style Options​

| Style | Description | Visual Characteristics |
| --- | --- | --- |
| vivid | Vibrant and dramatic | High contrast, bold colors, artistic flair |
| natural | More natural and realistic | Subtle colors, realistic lighting, photographic |

### Output Format Options​

| Format | Description | Best For |
| --- | --- | --- |
| png | Lossless format with transparency support | Professional use, highest quality |
| jpeg | Compressed format | Web optimization, smaller files |
| webp | Modern format with superior compression | Web applications |

### Background Options​

| Background | Description | Use Case |
| --- | --- | --- |
| opaque | Solid background (default) | Standard images, no transparency needed |
| transparent | Transparent background for supported subjects | Logos, cutouts, compositing |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "gpt-image-1","promptObject": {  "prompt": "A serene Japanese garden with cherry blossoms and a traditional tea house",  "n": 1,  "size": "1536x1024",  "quality": "high",  "style": "natural",  "output_format": "png",  "background": "opaque"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'gpt-image-1',  promptObject: {    prompt: 'A serene Japanese garden with cherry blossoms and a traditional tea house',    n: 1,    size: '1536x1024',    quality: 'high',    style: 'natural',    output_format: 'png',          background: 'opaque'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "gpt-image-1","promptObject": {  "prompt": "A serene Japanese garden with cherry blossoms and a traditional tea house",  "n": 1,  "size": "1536x1024",  "quality": "high",  "style": "natural",  "output_format": "png",    "background": "opaque"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate in detail
Number of images to generate (1-10)
Choose image dimensions and aspect ratio
Image quality level
Visual style of the generated image
Format of the output image
Compression level (0-100, higher = better quality)
Background mode for transparent subjects

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "gpt-image-1",  "promptObject": {    "prompt": "A serene Japanese garden with cherry blossoms and a traditional tea house",    "n": 1,    "size": "1024x1024",    "quality": "medium",    "style": "natural",    "output_format": "png",    "background": "opaque"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 42000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T10:30:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-image-1",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T10:30:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A serene Japanese garden with cherry blossoms and a traditional tea house",      "n": 1,      "size": "1024x1024",      "quality": "medium",      "style": "natural",      "output_format": "png",      "background": "opaque"    },    "resultObject": [      "development/images/2025_01_15_10_30_15_001_japanese_garden.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_30_15_001_japanese_garden.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T103000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Creative Design**: High-quality illustrations, concept art, and creative visuals
- **Social Media Content**: Eye-catching posts, stories, and promotional materials
- **Marketing Assets**: Product mockups, advertising visuals, and brand imagery
- **Character Design**: Character illustrations and visual storytelling
- **Architecture Visualization**: Conceptual building designs and interior layouts
- **Publishing**: Book covers, editorial illustrations, and graphic design
- **Game Assets**: Concept art and visual development for games

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/gpt-image-1-mini-image-generation -->

Generate high-quality images from text prompts using OpenAI's cost-effective GPT Image 1 Mini model. Perfect for rapid prototyping, iterations, and cost-sensitive projects while maintaining good image quality across multiple quality levels.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must begpt-image-1-mini |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| n | number | No | Number of images to generate (1-10) | 1 |
| size | string | No | Image dimensions | 1024x1024 |
| quality | string | No | Image quality level | medium |
| output_format | string | No | Output format for the generated image | png |
| output_compression | number | No | Compression level (0-100, higher = better quality) | 85 |
| background | string | No | Background mode for transparent subjects | opaque |

### Supported Image Sizes​

| Size | Resolution | Aspect Ratio | Best For |
| --- | --- | --- | --- |
| 1024x1024 | 1024×1024 | 1:1 | Square images, social media posts |
| 1024x1536 | 1024×1536 | 2:3 | Portrait orientation, tall images |
| 1536x1024 | 1536×1024 | 3:2 | Landscape orientation, wide images |

### Quality Options​

| Quality | Description | Use Case |
| --- | --- | --- |
| low | Fast, cost-effective generation | Quick prototypes, multiple iterations |
| medium | Balanced quality and speed | Most use cases, good quality |
| high | Enhanced quality with good detail | Professional work, final assets |

### Output Format Options​

| Format | Description | Best For |
| --- | --- | --- |
| png | Lossless format with transparency support | Professional use, highest quality |
| jpeg | Compressed format | Web optimization, smaller files |
| webp | Modern format with superior compression | Web applications |

### Background Options​

| Background | Description | Use Case |
| --- | --- | --- |
| opaque | Solid background (default) | Standard images, no transparency needed |
| transparent | Transparent background for supported subjects | Logos, cutouts, compositing |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "gpt-image-1-mini","promptObject": {  "prompt": "A cozy coffee shop interior with warm lighting and plants",  "n": 2,  "size": "1024x1024",  "quality": "medium",  "output_format": "png",  "background": "opaque"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'gpt-image-1-mini',  promptObject: {    prompt: 'A cozy coffee shop interior with warm lighting and plants',    n: 2,    size: '1024x1024',    quality: 'medium',    output_format: 'png',    background: 'opaque'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "gpt-image-1-mini","promptObject": {  "prompt": "A cozy coffee shop interior with warm lighting and plants",  "n": 2,  "size": "1024x1024",  "quality": "medium",  "output_format": "png",  "background": "opaque"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Number of images to generate (1-10)
Choose image dimensions and aspect ratio
Image quality level
Format of the output image
Compression level (0-100, higher = better quality)
Background mode for transparent subjects

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "gpt-image-1-mini",  "promptObject": {    "prompt": "A cozy coffee shop interior with warm lighting and plants",    "n": 1,    "size": "1024x1024",    "quality": "medium",    "output_format": "png",    "background": "opaque"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 11000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T10:30:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-image-1-mini",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T10:30:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A cozy coffee shop interior with warm lighting and plants",      "n": 2,      "size": "1024x1024",      "quality": "medium",      "output_format": "png",          "background": "opaque"    },    "resultObject": [      "development/images/2025_01_15_10_30_15_001_coffee_shop.png",      "development/images/2025_01_15_10_30_15_002_coffee_shop.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_30_15_001_coffee_shop.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T103000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Rapid Prototyping**: Quick visual concepts and iterations
- **Content Drafts**: Initial design ideas and mockups
- **Educational Projects**: Student work and learning exercises
- **Brainstorming**: Visual exploration and ideation
- **A/B Testing**: Generate multiple variations for testing
- **Presentations**: Quick visuals for slides and reports
- **Practice and Exploration**: Experiment with different styles and concepts
- **Social Media**: Cost-effective content creation for regular posting

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/gpt-image-2-image-generation -->

Generate premium quality images from text prompts using OpenAI's latest GPT Image 2 model. Features fully flexible custom dimensions, superior creative fidelity, and token-based credit billing that scales precisely with image complexity and quality.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must begpt-image-2 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate (max 4000 characters) | - |
| size | string | Yes | Output image dimensions inWxHformat (e.g.1024x1024) | - |
| quality | string | Yes | Image quality level | - |
| n | number | No | Number of images to generate (1-10) | 1 |
| background | string | No | Background mode for the generated image | auto |
| output_format | string | No | Output format for the generated image | - |
| output_compression | number | No | Compression level (0-100, higher = better quality). Only applies whenoutput_formatisjpegorwebp | - |

### Size Constraints​

GPT Image 2 accepts any custom dimension in `WxH` format (e.g. `1024x1024`, `1280x720`) subject to the following rules:

| Constraint | Rule | Example |
| --- | --- | --- |
| Block size | Width and height must both be divisible by 16 | 1024x1024✓,1000x1000✗ |
| Minimum pixels | Width × Height ≥ 655,360 | 1024×640 = 655,360 ✓ |
| Maximum pixels | Width × Height ≤ 8,294,400 | 2880×2880 = 8,294,400 ✓ |
| Maximum edge | Max(width, height) ≤ 3,840 px | 3840×864 ✓, 4096×1024 ✗ |
| Aspect ratio | Max edge / Min edge ≤ 3:1 | 3072×1024 ✓, 4096×256 ✗ |

### Quality Options​

| Quality | Description | Use Case |
| --- | --- | --- |
| low | Fast, cost-effective generation | Quick prototypes, iterations |
| medium | Balanced quality and speed | Most use cases, professional work |
| high | Premium quality with maximum detail | Final artwork, premium content |

### Background Options​

| Background | Description | Use Case |
| --- | --- | --- |
| auto | Model selects the best background mode | General purpose, recommended default |
| opaque | Solid background | Standard images, no transparency needed |

### Output Format Options​

| Format | Description | Best For |
| --- | --- | --- |
| png | Lossless format with transparency support | Professional use, highest quality |
| jpeg | Compressed format | Web optimization, smaller files |
| webp | Modern format with superior compression | Web applications |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "gpt-image-2","promptObject": {  "prompt": "A serene Japanese garden with cherry blossoms and a traditional tea house",  "size": "1536x1024",  "quality": "high",  "n": 1,  "background": "auto",  "output_format": "png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'gpt-image-2',  promptObject: {    prompt: 'A serene Japanese garden with cherry blossoms and a traditional tea house',    size: '1536x1024',    quality: 'high',    n: 1,    background: 'auto',    output_format: 'png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "gpt-image-2","promptObject": {  "prompt": "A serene Japanese garden with cherry blossoms and a traditional tea house",  "size": "1536x1024",  "quality": "high",  "n": 1,  "background": "auto",  "output_format": "png"}}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate in detail (max 4000 characters)
Custom dimensions in WxH format. Both values must be divisible by 16. E.g. 1024x1024, 1536x1024, 1024x1536
Image quality level
Number of images to generate (1-10)
Background mode for the generated image
Format of the output image
Compression level (0-100, higher = better quality)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "gpt-image-2",  "promptObject": {    "prompt": "A serene Japanese garden with cherry blossoms and a traditional tea house",    "size": "1024x1024",    "quality": "medium",    "n": 1,    "background": "auto",    "output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 42000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T10:30:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-image-2",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T10:30:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A serene Japanese garden with cherry blossoms and a traditional tea house",      "size": "1536x1024",      "quality": "high",      "n": 1,      "background": "auto",      "output_format": "png"    },    "resultObject": [      "development/images/2025_01_15_10_30_15_001_japanese_garden.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_30_15_001_japanese_garden.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T103000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Creative Design**: High-fidelity illustrations, concept art, and photo-realistic visuals at custom dimensions
- **Social Media Content**: Eye-catching posts, stories, and promotional materials tailored to exact platform sizes
- **Marketing Assets**: Product mockups, advertising visuals, and brand imagery at any resolution
- **Character Design**: Detailed character illustrations and visual storytelling
- **Architecture Visualization**: Hyper-realistic building designs and interior layouts
- **Publishing**: Premium book covers, editorial illustrations, and graphic design
- **Game Assets**: High-fidelity concept art and visual development for games

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/grok-2-image-generation -->

Generate stunning images from text prompts using xAI's Grok-2 Image. Powered by advanced AI intelligence, Grok-2 Image combines creative understanding with technical precision to produce high-quality visual content across diverse styles and subjects.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must begrok-2-image-1212 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| n | number | No | Number of images to generate (1-4) | 1 |
| size | string | No | Image dimensions | 1024x1024 |

### Supported Image Sizes​

| Size | Resolution | Best For |
| --- | --- | --- |
| 1024x1024 | 1024×1024 | High quality, detailed images |
| 1024x768 | 1024×768 | Landscape format, wide compositions |
| 768x1024 | 768×1024 | Portrait format, vertical compositions |
| 512x512 | 512×512 | Standard quality, faster generation |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "grok-2-image-1212","promptObject": {  "prompt": "A futuristic cityscape at night with neon lights reflecting on wet streets, cyberpunk style",  "n": 1,  "size": "1024x1024"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'grok-2-image-1212',  promptObject: {    prompt: 'A futuristic cityscape at night with neon lights reflecting on wet streets, cyberpunk style',    n: 1,    size: '1024x1024'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "grok-2-image-1212","promptObject": {  "prompt": "A futuristic cityscape at night with neon lights reflecting on wet streets, cyberpunk style",  "n": 1,  "size": "1024x1024"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Number of images to generate (1-4)
Choose image dimensions

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "grok-2-image-1212",  "promptObject": {    "prompt": "A futuristic cityscape at night with neon lights reflecting on wet streets, cyberpunk style",    "n": 1,    "size": "1024x1024"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "g1h2i3j4-k5l6-7890-mnop-qr1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 15000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T11:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "grok-2-image-1212",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T11:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A futuristic cityscape at night with neon lights reflecting on wet streets, cyberpunk style",      "n": 1,      "size": "1024x1024"    },    "resultObject": [      "development/images/2025_01_15_11_00_30_001_futuristic_cityscape.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_11_00_30_001_futuristic_cityscape.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T110000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Creative & Artistic Applications​

- **Digital Art**: Create original artwork with advanced AI understanding
- **Concept Art**: Generate visual concepts for games, films, and creative projects
- **Illustration**: Produce detailed illustrations for books, articles, and presentations
- **Abstract Art**: Generate complex abstract compositions and artistic expressions
- **Style Exploration**: Experiment with various artistic styles and techniques

### Commercial & Business Applications​

- **Marketing Visuals**: Create compelling images for advertising campaigns
- **Brand Assets**: Generate unique brand-related imagery and graphics
- **Product Mockups**: Visualize products in different settings and contexts
- **Social Media Content**: Produce engaging visual content for social platforms
- **Website Graphics**: Create custom images for web design and digital presence

### Educational & Professional​

- **Educational Materials**: Generate illustrations for learning and training content
- **Presentations**: Create custom visuals for professional presentations
- **Documentation**: Produce clear visual aids for technical documentation
- **Research Visualization**: Create images to support research and academic work
- **Prototyping**: Generate visual prototypes for design and development

## Tips for Best Results​

1. Detailed Descriptions: Provide rich, specific details in your prompts
Good: "A Victorian mansion at twilight with ornate Gothic windows, ivy-covered walls, and warm golden light spilling from the entrance"Avoid: "A house"
2. Style Specifications: Include artistic style preferences
Examples: "photorealistic", "oil painting style", "digital art", "watercolor", "cyberpunk aesthetic"Helps Grok-2 Image understand the desired visual approach
3. Composition Details: Specify camera angles, lighting, and composition
"Wide-angle shot", "close-up portrait", "bird's eye view""Dramatic lighting", "soft natural light", "neon lighting""Centered composition", "rule of thirds", "symmetrical"
4. Color and Mood: Describe color palettes and emotional tone
"Warm earth tones", "vibrant neon colors", "monochromatic blue""Cheerful and bright", "moody and atmospheric", "serene and peaceful"
5. Technical Considerations: Choose appropriate image sizes
1024x1024: Best for detailed, high-quality images1024x768: Ideal for landscape compositions768x1024: Perfect for portrait orientations512x512: Good for quick iterations and previews

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/ideogram-image-generation -->

Generate high-quality images from a text prompt using Ideogram 3.0. Supports photorealism, stylized designs, accurate in-image text rendering, style presets, style references, and character references.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must beideogram-3 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| num_images | number | Yes | Number of images to generate (1–8) | 1 |
| rendering_speed | string | No | Speed vs quality tradeoff. One ofFLASH,TURBO,DEFAULT,QUALITY.FLASHis not supported whentransparentistrue | DEFAULT |
| transparent | boolean | No | Whentrue, generate a PNG with a transparent background. Disablesstyle_type,style_preset,style_reference_images, andcharacter_reference_images | false |
| aspect_ratio | string | No | Aspect ratio of the generated image. Mutually exclusive withresolution— providing both returns an error | 1x1 |
| resolution | string | No | Exact output resolution (width×height). Mutually exclusive withaspect_ratio | - |
| magic_prompt | string | No | Automatically enhance the prompt for better quality. One ofAUTO,ON,OFF | AUTO |
| style_type | string | No | Style to apply. One ofAUTO,GENERAL,REALISTIC,DESIGN,FICTION. Not available whentransparentistrue | AUTO |
| style_preset | string | No | Predefined artistic style. Mutually exclusive withstyle_reference_images. Not available whentransparentistrue. Ifstyle_typeis provided, must beAUTOorGENERAL. | - |
| style_reference_images | string[] | No | Up to 5 asset paths used as style references. Each image ≤ 10 MB; total across all references ≤ 10 MB. JPEG, PNG, or WebP. Mutually exclusive withstyle_preset. Not available whentransparentistrue. Ifstyle_typeis provided, must beAUTOorGENERAL. | - |
| character_reference_images | string[] | No | 1 asset path for a character reference. Image ≤ 10 MB, JPEG/PNG/WebP. Incompatible with rendering_speed: FLASH and transparent: true. If style_type is provided, must be AUTO, REALISTIC, or FICTION. | - |
| negative_prompt | string | No | Elements to exclude from the image (e.g.blurry, low quality, distorted) | - |
| upscale_factor | string | No | Upscale the generated image by this factor. Only used whentransparentistrue. One ofX1,X2,X4. Factors other thanX1incur additional cost | - |
| seed | number | No | Random seed for reproducible results (0–2147483647) | Random |

### Image Requirements (reference images)​

- **Per-file maximum size**: 10 MB
- **Total size of style references**: ≤ 10 MB across all files
- **Formats**: JPEG, PNG, WebP

### aspect_ratiovalues​

`1x1`, `1x2`, `2x1`, `1x3`, `3x1`, `2x3`, `3x2`, `3x4`, `4x3`, `4x5`, `5x4`, `9x16`, `16x9`, `10x16`, `16x10`

### resolutionvalues​

`512x1536`, `576x1408`, `576x1472`, `576x1536`, `640x1344`, `640x1408`, `640x1472`, `640x1536`, `704x1152`, `704x1216`, `704x1280`, `704x1344`, `704x1408`, `704x1472`, `736x1312`, `768x1088`, `768x1216`, `768x1280`, `768x1344`, `800x1280`, `832x960`, `832x1024`, `832x1088`, `832x1152`, `832x1216`, `832x1248`, `864x1152`, `896x960`, `896x1024`, `896x1088`, `896x1120`, `896x1152`, `960x832`, `960x896`, `960x1024`, `960x1088`, `1024x832`, `1024x896`, `1024x960`, `1024x1024`, `1088x768`, `1088x832`, `1088x896`, `1088x960`, `1120x896`, `1152x704`, `1152x832`, `1152x864`, `1152x896`, `1216x704`, `1216x768`, `1216x832`, `1248x832`, `1280x704`, `1280x768`, `1280x800`, `1312x736`, `1344x640`, `1344x704`, `1344x768`, `1408x576`, `1408x640`, `1408x704`, `1472x576`, `1472x640`, `1472x704`, `1536x512`, `1536x576`, `1536x640`

### style_presetvalues​

`80S_ILLUSTRATION`, `90S_NOSTALGIA`, `ABSTRACT_ORGANIC`, `ANALOG_NOSTALGIA`, `ART_BRUT`, `ART_DECO`, `ART_POSTER`, `AURA`, `AVANT_GARDE`, `BAUHAUS`, `BLUEPRINT`, `BLURRY_MOTION`, `BRIGHT_ART`, `C4D_CARTOON`, `CHILDRENS_BOOK`, `COLLAGE`, `COLORING_BOOK_I`, `COLORING_BOOK_II`, `CUBISM`, `DARK_AURA`, `DOODLE`, `DOUBLE_EXPOSURE`, `DRAMATIC_CINEMA`, `EDITORIAL`, `EMOTIONAL_MINIMAL`, `ETHEREAL_PARTY`, `EXPIRED_FILM`, `FLAT_ART`, `FLAT_VECTOR`, `FOREST_REVERIE`, `GEO_MINIMALIST`, `GLASS_PRISM`, `GOLDEN_HOUR`, `GRAFFITI_I`, `GRAFFITI_II`, `HALFTONE_PRINT`, `HIGH_CONTRAST`, `HIPPIE_ERA`, `ICONIC`, `JAPANDI_FUSION`, `JAZZY`, `LONG_EXPOSURE`, `MAGAZINE_EDITORIAL`, `MINIMAL_ILLUSTRATION`, `MIXED_MEDIA`, `MONOCHROME`, `NIGHTLIFE`, `OIL_PAINTING`, `OLD_CARTOONS`, `PAINT_GESTURE`, `POP_ART`, `RETRO_ETCHING`, `RIVIERA_POP`, `SPOTLIGHT_80S`, `STYLIZED_RED`, `SURREAL_COLLAGE`, `TRAVEL_POSTER`, `VINTAGE_GEO`, `VINTAGE_POSTER`, `WATERCOLOR`, `WEIRD`, `WOODBLOCK_PRINT`

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "ideogram-3","promptObject": {  "prompt": "A bioluminescent jellyfish in an underwater city",  "num_images": 1,  "rendering_speed": "DEFAULT",  "aspect_ratio": "1x1",  "magic_prompt": "AUTO",  "style_type": "AUTO",  "style_preset": "JAPANDI_FUSION"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'ideogram-3',  promptObject: {    prompt: 'A bioluminescent jellyfish in an underwater city',    num_images: 1,    rendering_speed: 'DEFAULT',    aspect_ratio: '1x1',    magic_prompt: 'AUTO',    style_type: 'AUTO',    style_preset: 'JAPANDI_FUSION'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "ideogram-3","promptObject": {  "prompt": "A bioluminescent jellyfish in an underwater city",  "num_images": 1,  "rendering_speed": "DEFAULT",  "aspect_ratio": "1x1",  "magic_prompt": "AUTO",  "style_type": "AUTO",  "style_preset": "JAPANDI_FUSION"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Text description of the image to generate
How many images to generate (1–8)
Speed vs quality tradeoff (FLASH disabled for transparent)
Generate a PNG with transparent background
Mutually exclusive with Resolution
Exact WIDTHxHEIGHT, mutually exclusive with Aspect Ratio
Auto-enhance the prompt
Not available when transparent is true
Mutually exclusive with style_reference_images
Comma-separated asset paths for style references (up to 5, ≤10 MB each/total). Mutually exclusive with style_preset. Not available when transparent is true.
Single asset path for a character reference (≤10 MB, JPEG/PNG/WebP). Incompatible with rendering_speed: FLASH and transparent: true.
Elements to exclude from the image
Only applies when transparent is true
Random seed for reproducibility (0–2147483647)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "ideogram-3",  "promptObject": {    "prompt": "A bioluminescent jellyfish in an underwater city",    "num_images": 1,    "rendering_speed": "DEFAULT",    "aspect_ratio": "1x1",    "magic_prompt": "AUTO",    "style_type": "AUTO"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e40dd9ef-0944-4ce5-bc90-1edd2548619a",  "userId": "f944dd01-da40-405c-b698-708269eb9664",  "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",  "model": "ideogram-3",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2026-04-15T10:30:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A bioluminescent jellyfish in an underwater city",      "num_images": 1,      "rendering_speed": "DEFAULT",      "aspect_ratio": "1x1",      "style_type": "AUTO",      "style_preset": "JAPANDI_FUSION",      "magic_prompt": "AUTO"    },    "resultObject": [      "development/images/2026_04_15_17_30_00_000_abc123.png"    ],    "responseObject": {      "created": "2026-04-15T10:30:00Z",      "data": [        {          "url": "https://ideogram.ai/.../jellyfish.png",          "prompt": "A bioluminescent jellyfish in an underwater city",          "resolution": "1024x1024",          "is_image_safe": true,          "seed": 12345,          "style_type": "AUTO"        }      ]    }  },  "temporaryUrl": ""}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/image-generator-tag -->

Generate images from text prompts using AI models

[📄️Magic Art 5.2Magic Art 5.2 - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/magic-art-5.2-image-generation)
[📄️Magic Art 6.1Magic Art 6.1 - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/magic-art-6.1-image-generation)
[📄️Magic Art 7.0Magic Art 7.0 - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/magic-art-7.0-image-generation)
[📄️GPT Image 2GPT Image 2 - OpenAI latest image generation model with highest quality, creative fidelity, and flexible custom dimensions](https://docs.1min.ai/docs/api/ai-for-image/image-generator/gpt-image-2-image-generation)
[📄️GPT Image 1GPT Image 1 - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/gpt-image-1-image-generation)
[📄️GPT Image 1 MiniGPT Image 1 Mini - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/gpt-image-1-mini-image-generation)
[📄️DALL-E 3DALL-E 3 - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/dalle-3-image-generation)
[📄️DALL-E 2DALL-E 2 - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/dalle-2-image-generation)
[📄️DzineDzine AI Text-to-Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/dzine-image-generation)
[📄️IdeogramIdeogram 3.0 Text-to-Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/ideogram-image-generation)
[📄️Leonardo PhoenixLeonardo Phoenix - Next-generation AI image creation with advanced Elements, Alchemy, and revolutionary creative controls](https://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-phoenix-image-generation)
[📄️Leonardo Lightning XLLeonardo Lightning XL - Ultra-fast image generation with Alchemy, Prompt Magic, and comprehensive creative controls](https://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-lightning-xl-image-generation)
[📄️Leonardo Anime XLLeonardo Anime XL - Specialized anime and manga artwork generation with Alchemy, Prompt Magic, and comprehensive creative controls](https://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-anime-xl-image-generation)
[📄️Leonardo Diffusion XLLeonardo Diffusion XL - Advanced diffusion algorithms with Alchemy, Prompt Magic, and comprehensive creative controls](https://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-diffusion-xl-image-generation)
[📄️Leonardo Kino XLLeonardo Kino XL - Cinematic image generation with Alchemy, Prompt Magic, and comprehensive film-quality controls](https://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-kino-xl-image-generation)
[📄️Leonardo Vision XLLeonardo Vision XL - Advanced vision-focused generation with Alchemy, Prompt Magic, and exceptional detail controls](https://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-vision-xl-image-generation)
[📄️Leonardo AlbedoBase XLLeonardo AlbedoBase XL - Foundational image generation with Alchemy, Prompt Magic, and comprehensive creative controls](https://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-albedo-base-xl-image-generation)
[📄️Stable Diffusion XL 1.0Stable Diffusion XL 1.0 - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/stable-diffusion-xl-1-0-image-generation)
[📄️Stable Image CoreStable Image Core - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/stable-diffusion-core-image-generation)
[📄️Stable Image UltraStable Image Ultra - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/stable-diffusion-ultra-image-generation)
[📄️Flux ProFlux Pro - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-pro-image-generation)
[📄️Flux Krea DevFlux Krea Dev - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-krea-dev-image-generation)
[📄️Flux DevFlux Dev - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-dev-image-generation)
[📄️Flux SchnellFlux Schnell - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-schnell-image-generation)
[📄️Flux Schnell LoRAFlux Schnell LoRA - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-schnell-lora-image-generation)
[📄️Flux Dev LoRAFlux Dev LoRA - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-dev-lora-image-generation)
[📄️Flux Pro 1.1Flux Pro 1.1 - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-pro-1-1-image-generation)
[📄️Flux 1.1 Pro UltraFlux 1.1 Pro Ultra - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-1-1-pro-ultra-image-generation)
[📄️Flux 2 ProFlux 2 Pro - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-2-pro-image-generation)
[📄️Flux 2 DevFlux 2 Dev - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-2-dev-image-generation)
[📄️Flux 2 FlexFlux 2 Flex - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-2-flex-image-generation)
[📄️Flux 2 MaxFlux 2 Max - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-2-max-image-generation)
[📄️Flux 2 Klein 4BFlux 2 Klein 4B - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-2-klein-4b-image-generation)
[📄️Flux 2 Klein 9BFlux 2 Klein 9B - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/flux-2-klein-9b-image-generation)
[📄️Gemini 2.5 Flash ImageGemini 2.5 Flash Image - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/gemini-2-5-flash-image-generation)
[📄️Gemini 3 Pro Image PreviewGemini 3 Pro Image Preview - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/gemini-3-pro-image-preview-image-generation)
[📄️Gemini 3.1 Flash Image PreviewGemini 3.1 Flash Image Preview - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/gemini-3-1-flash-image-preview-image-generation)
[📄️Grok-2 ImageGrok-2 Image - Advanced AI image generation with creative intelligence and versatile artistic capabilities](https://docs.1min.ai/docs/api/ai-for-image/image-generator/grok-2-image-generation)
[📄️Qwen ImageQwen Image - Image Generator](https://docs.1min.ai/docs/api/ai-for-image/image-generator/qwen-image-generation)
[📄️RecraftRecraft - Professional AI image generation with support for vector and raster styles](https://docs.1min.ai/docs/api/ai-for-image/image-generator/recraft-image-generation)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-albedo-base-xl-image-generation -->

Foundational AI image generation model by Leonardo AI. AlbedoBase XL provides reliable, consistent image generation with balanced quality and versatility, comprehensive creative controls including Alchemy enhancement and Prompt Magic, serving as an excellent baseline model for diverse creative applications and professional workflows.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must be2067ae52-33fd-4a82-bb92-c2c55e7d2786 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

#### Basic Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| size | string | Yes | Generated image dimensions | 1024x1024 |
| n | number | Yes | Number of images to generate (1-4) | 1 |
| negativePrompt | string | No | Describe what you don't want in the image | - |

#### Leonardo Common Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_guidance_scale | integer | No | How strongly generation reflects the prompt | 7 | 1-20 |
| leonardo_num_inference_steps | integer | No | Number of inference steps for generation | 15 | 10-60 |
| leonardo_seed | integer | No | Fixed seed for consistency across generations | - | 0-9999999998 |
| leonardo_tilling | boolean | No | Whether images should tile on all axes | false | - |
| leonardo_transparency | string | No | Type of transparency to use | - | disabled, foreground_only |
| leonardo_preset_style | string | No | Style preset for generation | - | Dynamic based on Alchemy settings |

#### Image Guidance Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_image_prompts | array | No | Upload images to use as image prompts | - | Max 4 images |
| leonardo_init_image_id | string | No | Init image ID to influence generation features | - | Required for Fantasy Avatar |
| leonardo_init_strength | float | No | How strongly generated images reflect init image | - | 0.1-0.9 |
| leonardo_fantasy_avatar | boolean | No | Enable Fantasy Avatar feature (requires Init Image ID when enabled) | false | - |

#### Alchemy Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_alchemy | boolean | No | Enable Alchemy enhancement | true | - |
| leonardo_contrast_ratio | float | No | Contrast ratio for Alchemy | - | 0-1 |
| leonardo_expanded_domain | boolean | No | Enable Expanded Domain feature | false | - |
| leonardo_photo_real | boolean | No | Enable PhotoReal feature | false | - |
| leonardo_photo_real_version | string | No | PhotoReal version (automatically set to v2 when PhotoReal is enabled) | v2 | v2 |
| leonardo_photo_real_strength | float | No | PhotoReal depth of field (v1 only) | 0.55 | 0.45, 0.5, 0.55 |

#### Prompt Magic Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_prompt_magic | boolean | No | Enable Prompt Magic | false | - |
| leonardo_prompt_magic_version | string | No | Prompt Magic version | v3 | v2, v3 |
| leonardo_prompt_magic_strength | float | No | Strength of Prompt Magic | - | 0.1-1.0 |
| leonardo_hight_constrast | boolean | No | Enable High Contrast (controls RAW mode) | false | - |
| leonardo_hight_resolution | boolean | No | Enable High Resolution | false | - |

#### Enhance Prompt Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| leonardo_enhance_prompt | boolean | No | Enable prompt enhancement | false |
| leonardo_enhance_prompt_instruction | string | No | Instructions for prompt enhancement | - |

### Supported Image Sizes​

| Size | Resolution | Use Case |
| --- | --- | --- |
| 512x512 | Standard square | Quick concepts, iterations |
| 1024x768 | Landscape | Wide compositions, scenes |
| 768x1024 | Portrait | Vertical compositions, characters |
| 1024x1024 | High-res square | Balanced high-quality generation |

### AlbedoBase XL Features​

| Feature | Description |
| --- | --- |
| Foundational Reliability | Consistent, dependable image generation across diverse prompts |
| Balanced Versatility | Excellent performance across multiple artistic styles and subjects |
| Stable Quality | Predictable output quality with minimal variability |
| Comprehensive Control | Full access to all Leonardo AI advanced features |
| Alchemy Enhancement | Advanced AI processing for superior baseline quality |
| Prompt Magic | AI-powered prompt expansion and optimization |
| PhotoReal Technology | Photorealistic image generation capabilities |
| Professional Workflow | Ideal for production environments requiring consistency |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "2067ae52-33fd-4a82-bb92-c2c55e7d2786","promptObject": {  "prompt": "professional digital artwork, balanced composition, high quality, versatile style, clean aesthetic",  "negativePrompt": "low quality, amateur, inconsistent, poor composition",  "size": "1024x1024",  "n": 1,  "leonardo_alchemy": true,  "leonardo_guidance_scale": 7,  "leonardo_num_inference_steps": 25,  "leonardo_prompt_magic": true,  "leonardo_prompt_magic_version": "v3"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: '2067ae52-33fd-4a82-bb92-c2c55e7d2786',  promptObject: {    prompt: 'professional digital artwork, balanced composition, high quality, versatile style, clean aesthetic',    negativePrompt: 'low quality, amateur, inconsistent, poor composition',    size: '1024x1024',    n: 1,    leonardo_alchemy: true,    leonardo_guidance_scale: 7,    leonardo_num_inference_steps: 25,    leonardo_prompt_magic: true,    leonardo_prompt_magic_version: 'v3'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "2067ae52-33fd-4a82-bb92-c2c55e7d2786","promptObject": {  "prompt": "professional digital artwork, balanced composition, high quality, versatile style, clean aesthetic",  "negativePrompt": "low quality, amateur, inconsistent, poor composition",  "size": "1024x1024",  "n": 1,  "leonardo_alchemy": True,  "leonardo_guidance_scale": 7,  "leonardo_num_inference_steps": 25,  "leonardo_prompt_magic": True,  "leonardo_prompt_magic_version": "v3"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Describe what you don't want in the image
Generated image dimensions
Number of images to generate (1-4)
How strongly generation reflects the prompt (1-20)
Number of inference steps (10-60)
Fixed seed for consistency (0-9999999998)
Enable tiling on all axes
Type of transparency to use
Enable Alchemy enhancement
Alchemy contrast ratio (0-1)
Enable Expanded Domain feature
Enable PhotoReal feature
How strongly generated images reflect init image (0.1-0.9)
Enable Fantasy Avatar feature (requires Init Image ID when enabled)
Enable Prompt Magic
Prompt Magic version (v2 or v3)
Strength of Prompt Magic (0.1-1.0)
Enable High Contrast (controls RAW mode)
Enable High Resolution
Enable prompt enhancement
Instructions for prompt enhancement

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "2067ae52-33fd-4a82-bb92-c2c55e7d2786",  "promptObject": {    "prompt": "professional digital artwork, balanced composition, high quality, versatile style, clean aesthetic",    "negativePrompt": "low quality, amateur, inconsistent, poor composition",    "size": "1024x1024",    "n": 1,    "leonardo_alchemy": true,    "leonardo_guidance_scale": 7,    "leonardo_num_inference_steps": 25,    "leonardo_photo_real_version": "v2"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "2067ae52-33fd-4a82-bb92-c2c55e7d2786",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "professional digital artwork, balanced composition, high quality, versatile style, clean aesthetic",      "negativePrompt": "low quality, amateur, inconsistent, poor composition",      "size": "1024x1024",      "n": 1,      "leonardo_alchemy": true,      "leonardo_guidance_scale": 7,      "leonardo_num_inference_steps": 25,      "leonardo_prompt_magic": true,      "leonardo_prompt_magic_version": "v3"    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_albedo_base.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_albedo_base.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

### Foundation & Learning Applications​

- **AI Art Learning**: Ideal starting point for understanding AI image generation
- **Prompt Testing**: Reliable baseline for testing and refining prompts
- **Style Exploration**: Consistent foundation for exploring different artistic styles
- **Educational Projects**: Dependable results for learning and teaching applications
- **Baseline Comparisons**: Reference point for comparing other models

### Production & Workflow Integration​

- **Production Pipelines**: Reliable foundation for automated generation workflows
- **Batch Processing**: Consistent quality across large generation sets
- **Template Development**: Base model for creating reusable generation templates
- **Quality Assurance**: Predictable baseline for QA testing and validation
- **Workflow Standardization**: Consistent foundation for team collaboration

### Versatile Creative Applications​

- **Multi-Style Projects**: Single model handling diverse creative requirements
- **Client Work**: Reliable foundation for client projects requiring consistency
- **Content Creation**: Dependable base for various content generation needs
- **Portfolio Development**: Consistent quality for building creative portfolios
- **Commercial Applications**: Professional baseline for business applications

### Research & Development​

- **Algorithm Testing**: Stable foundation for testing advanced features
- **Feature Comparison**: Baseline for evaluating enhancement effectiveness
- **Prompt Engineering**: Reliable base for developing prompting strategies
- **Quality Benchmarking**: Reference standard for quality comparisons
- **Performance Analysis**: Consistent base for performance evaluations

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-anime-xl-image-generation -->

Specialized anime and manga-style AI image generation model by Leonardo AI. Create high-quality anime artwork with authentic Japanese animation aesthetics, character design excellence, vibrant artistic expression, and comprehensive creative controls including Alchemy enhancement and Prompt Magic optimization.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must bee71a1c2f-4f80-4800-934f-2c68979d8cc8 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

#### Basic Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the anime image to generate | - |
| size | string | Yes | Generated image dimensions | 1024x1024 |
| n | number | Yes | Number of images to generate (1-4) | 1 |
| negativePrompt | string | No | Describe what you don't want in the image | - |

#### Leonardo Common Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_guidance_scale | integer | No | How strongly generation reflects the prompt | 7 | 1-20 |
| leonardo_num_inference_steps | integer | No | Number of inference steps for generation | 15 | 10-60 |
| leonardo_seed | integer | No | Fixed seed for consistency across generations | - | 0-9999999998 |
| leonardo_tilling | boolean | No | Whether images should tile on all axes | false | - |
| leonardo_transparency | string | No | Type of transparency to use | - | disabled, foreground_only |
| leonardo_preset_style | string | No | Style preset for generation | - | Dynamic based on Alchemy settings |

#### Image Guidance Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_image_prompts | array | No | Upload images to use as image prompts | - | Max 4 images |
| leonardo_init_image_id | string | No | Init image ID to influence generation features | - | Required for Fantasy Avatar |
| leonardo_init_strength | float | No | How strongly generated images reflect init image | - | 0.1-0.9 |
| leonardo_fantasy_avatar | boolean | No | Enable Fantasy Avatar feature (requires Init Image ID when enabled) | false | - |

#### Alchemy Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_alchemy | boolean | No | Enable Alchemy enhancement | true | - |
| leonardo_contrast_ratio | float | No | Contrast ratio for Alchemy | - | 0-1 |
| leonardo_expanded_domain | boolean | No | Enable Expanded Domain feature | false | - |
| leonardo_photo_real | boolean | No | Enable PhotoReal feature | false | - |
| leonardo_photo_real_version | string | No | PhotoReal version (automatically set to v2 when PhotoReal is enabled) | v2 | v2 |
| leonardo_photo_real_strength | float | No | PhotoReal depth of field (v1 only) | 0.55 | 0.45, 0.5, 0.55 |

#### Prompt Magic Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_prompt_magic | boolean | No | Enable Prompt Magic | false | - |
| leonardo_prompt_magic_version | string | No | Prompt Magic version | v3 | v2, v3 |
| leonardo_prompt_magic_strength | float | No | Strength of Prompt Magic | - | 0.1-1.0 |
| leonardo_hight_constrast | boolean | No | Enable High Contrast (controls RAW mode) | false | - |
| leonardo_hight_resolution | boolean | No | Enable High Resolution | false | - |

#### Enhance Prompt Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| leonardo_enhance_prompt | boolean | No | Enable prompt enhancement | false |
| leonardo_enhance_prompt_instruction | string | No | Instructions for prompt enhancement | - |

### Supported Image Sizes​

| Size | Resolution | Use Case |
| --- | --- | --- |
| 512x512 | Standard square | Quick anime sketches, avatars |
| 1024x768 | Landscape | Anime backgrounds, scenes |
| 768x1024 | Portrait | Character portraits, full body |
| 1024x1024 | High-res square | High-quality character art |

### Anime XL Features​

| Feature | Description |
| --- | --- |
| Authentic Anime Style | Genuine Japanese animation aesthetics and techniques |
| Character Design Excellence | Specialized for anime character creation and design |
| Vibrant Color Palettes | Rich, dynamic anime-style color schemes |
| Alchemy Enhancement | Advanced AI processing for superior anime quality |
| Prompt Magic | AI-powered prompt expansion for anime contexts |
| Fantasy Avatar | Character-focused generation with reference images |
| High Resolution | Enhanced detail for professional anime artwork |
| Style Consistency | Maintain anime aesthetic across generations |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "e71a1c2f-4f80-4800-934f-2c68979d8cc8","promptObject": {  "prompt": "anime girl with blue hair, school uniform, cherry blossoms background, detailed anime art style",  "negativePrompt": "realistic, photographic, 3d render, western cartoon",  "size": "1024x1024",  "n": 1,  "leonardo_alchemy": true,  "leonardo_guidance_scale": 8,  "leonardo_num_inference_steps": 20,  "leonardo_prompt_magic": true,  "leonardo_prompt_magic_version": "v3"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'e71a1c2f-4f80-4800-934f-2c68979d8cc8',  promptObject: {    prompt: 'anime girl with blue hair, school uniform, cherry blossoms background, detailed anime art style',    negativePrompt: 'realistic, photographic, 3d render, western cartoon',    size: '1024x1024',    n: 1,    leonardo_alchemy: true,    leonardo_guidance_scale: 8,    leonardo_num_inference_steps: 20,    leonardo_prompt_magic: true,    leonardo_prompt_magic_version: 'v3'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "e71a1c2f-4f80-4800-934f-2c68979d8cc8","promptObject": {  "prompt": "anime girl with blue hair, school uniform, cherry blossoms background, detailed anime art style",  "negativePrompt": "realistic, photographic, 3d render, western cartoon",  "size": "1024x1024",  "n": 1,  "leonardo_alchemy": True,  "leonardo_guidance_scale": 8,  "leonardo_num_inference_steps": 20,  "leonardo_prompt_magic": True,  "leonardo_prompt_magic_version": "v3"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the anime image you want to generate
Describe what you don't want in the image
Generated image dimensions
Number of images to generate (1-4)
How strongly generation reflects the prompt (1-20)
Number of inference steps (10-60)
Fixed seed for consistency (0-9999999998)
Enable tiling on all axes
Type of transparency to use
Enable Alchemy enhancement
Alchemy contrast ratio (0-1)
Enable Expanded Domain feature
Enable PhotoReal feature
How strongly generated images reflect init image (0.1-0.9)
Enable Fantasy Avatar feature (requires Init Image ID when enabled)
Enable Prompt Magic
Prompt Magic version (v2 or v3)
Strength of Prompt Magic (0.1-1.0)
Enable High Contrast (controls RAW mode)
Enable High Resolution
Enable prompt enhancement
Instructions for prompt enhancement

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "e71a1c2f-4f80-4800-934f-2c68979d8cc8",  "promptObject": {    "prompt": "anime girl with blue hair, school uniform, cherry blossoms background, detailed anime art style",    "negativePrompt": "realistic, photographic, 3d render, western cartoon",    "size": "1024x1024",    "n": 1,    "leonardo_alchemy": true,    "leonardo_guidance_scale": 8,    "leonardo_num_inference_steps": 20  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "e71a1c2f-4f80-4800-934f-2c68979d8cc8",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "anime girl with blue hair, school uniform, cherry blossoms background, detailed anime art style",      "negativePrompt": "realistic, photographic, 3d render, western cartoon",      "size": "1024x1024",      "n": 1,      "leonardo_alchemy": true,      "leonardo_guidance_scale": 8,      "leonardo_num_inference_steps": 20,      "leonardo_prompt_magic": true,      "leonardo_prompt_magic_version": "v3"    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_anime_character.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_anime_character.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

### Character Design & Development​

- **Original Characters**: Create unique anime characters with distinct personalities
- **Character Sheets**: Generate reference images for consistent character design
- **Expression Studies**: Multiple expressions and poses for character development
- **Fantasy Characters**: Magical girls, heroes, villains with supernatural elements
- **School Life Characters**: Students, teachers, club members in academic settings

### Manga & Comic Creation​

- **Panel Illustrations**: High-quality artwork for manga panels and pages
- **Cover Art**: Eye-catching covers for manga, light novels, and publications
- **Storyboarding**: Visual concepts and scene planning for narratives
- **Background Characters**: Supporting cast and crowd scenes
- **Action Scenes**: Dynamic poses and dramatic moments

### Commercial & Fan Art​

- **Merchandise Design**: Characters for products, apparel, and collectibles
- **Game Assets**: Character designs for visual novels and mobile games
- **Fan Art**: Creative interpretations of existing anime properties
- **Social Media Content**: Avatar images, profile pictures, and posts
- **Streaming Assets**: Anime-style graphics for content creators

### Professional Applications​

- **Animation Pre-Production**: Character concepts and design development
- **Educational Materials**: Anime-style illustrations for learning content
- **Marketing**: Anime aesthetic for brands targeting otaku demographics
- **Event Promotion**: Convention artwork, poster designs, promotional materials
- **Digital Art Practice**: Style studies and technique development

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-diffusion-xl-image-generation -->

Advanced diffusion-based AI image generation model by Leonardo AI. Delivers exceptional artistic quality with sophisticated diffusion algorithms, superior detail reproduction, creative versatility, and comprehensive controls including Alchemy enhancement, Prompt Magic, and professional-grade features for artistic applications.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must be1e60896f-3c26-4296-8ecc-53e2afecc132 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

#### Basic Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| size | string | Yes | Generated image dimensions | 1024x1024 |
| n | number | Yes | Number of images to generate (1-4) | 1 |
| negativePrompt | string | No | Describe what you don't want in the image | - |

#### Leonardo Common Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_guidance_scale | integer | No | How strongly generation reflects the prompt | 7 | 1-20 |
| leonardo_num_inference_steps | integer | No | Number of inference steps for generation | 15 | 10-60 |
| leonardo_seed | integer | No | Fixed seed for consistency across generations | - | 0-9999999998 |
| leonardo_tilling | boolean | No | Whether images should tile on all axes | false | - |
| leonardo_transparency | string | No | Type of transparency to use | - | disabled, foreground_only |
| leonardo_preset_style | string | No | Style preset for generation | - | Dynamic based on Alchemy settings |

#### Image Guidance Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_image_prompts | array | No | Upload images to use as image prompts | - | Max 4 images |
| leonardo_init_image_id | string | No | Init image ID to influence generation features | - | Required for Fantasy Avatar |
| leonardo_init_strength | float | No | How strongly generated images reflect init image | - | 0.1-0.9 |
| leonardo_fantasy_avatar | boolean | No | Enable Fantasy Avatar feature (requires Init Image ID when enabled) | false | - |

#### Alchemy Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_alchemy | boolean | No | Enable Alchemy enhancement | true | - |
| leonardo_contrast_ratio | float | No | Contrast ratio for Alchemy | - | 0-1 |
| leonardo_expanded_domain | boolean | No | Enable Expanded Domain feature | false | - |
| leonardo_photo_real | boolean | No | Enable PhotoReal feature | false | - |
| leonardo_photo_real_version | string | No | PhotoReal version (automatically set to v2 when PhotoReal is enabled) | v2 | v2 |
| leonardo_photo_real_strength | float | No | PhotoReal depth of field (v1 only) | 0.55 | 0.45, 0.5, 0.55 |

#### Prompt Magic Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_prompt_magic | boolean | No | Enable Prompt Magic | false | - |
| leonardo_prompt_magic_version | string | No | Prompt Magic version | v3 | v2, v3 |
| leonardo_prompt_magic_strength | float | No | Strength of Prompt Magic | - | 0.1-1.0 |
| leonardo_hight_constrast | boolean | No | Enable High Contrast (controls RAW mode) | false | - |
| leonardo_hight_resolution | boolean | No | Enable High Resolution | false | - |

#### Enhance Prompt Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| leonardo_enhance_prompt | boolean | No | Enable prompt enhancement | false |
| leonardo_enhance_prompt_instruction | string | No | Instructions for prompt enhancement | - |

### Supported Image Sizes​

| Size | Resolution | Use Case |
| --- | --- | --- |
| 512x512 | Standard square | Quick iterations, concepts |
| 1024x768 | Landscape | Wide compositions, scenes |
| 768x1024 | Portrait | Vertical compositions, characters |
| 1024x1024 | High-res square | High-quality artistic work |

### Diffusion XL Features​

| Feature | Description |
| --- | --- |
| Advanced Diffusion Algorithms | Sophisticated mathematical models for superior image generation |
| Exceptional Detail Reproduction | Fine detail preservation and enhancement capabilities |
| Artistic Versatility | Wide range of artistic styles and creative applications |
| Alchemy Enhancement | Advanced AI processing for professional-grade output |
| Prompt Magic | AI-powered prompt expansion and optimization |
| PhotoReal Technology | Photorealistic image generation capabilities |
| High Resolution | Enhanced detail and clarity for professional work |
| Creative Control | Comprehensive parameters for artistic direction |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "1e60896f-3c26-4296-8ecc-53e2afecc132","promptObject": {  "prompt": "digital art masterpiece, fantasy landscape with floating islands, ethereal lighting, detailed environment",  "negativePrompt": "low quality, blurry, amateur, simple, plain",  "size": "1024x1024",  "n": 1,  "leonardo_alchemy": true,  "leonardo_guidance_scale": 9,  "leonardo_num_inference_steps": 30,  "leonardo_prompt_magic": true,  "leonardo_prompt_magic_version": "v3",  "leonardo_hight_resolution": true}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: '1e60896f-3c26-4296-8ecc-53e2afecc132',  promptObject: {    prompt: 'digital art masterpiece, fantasy landscape with floating islands, ethereal lighting, detailed environment',    negativePrompt: 'low quality, blurry, amateur, simple, plain',    size: '1024x1024',    n: 1,    leonardo_alchemy: true,    leonardo_guidance_scale: 9,    leonardo_num_inference_steps: 30,    leonardo_prompt_magic: true,    leonardo_prompt_magic_version: 'v3',    leonardo_hight_resolution: true  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "1e60896f-3c26-4296-8ecc-53e2afecc132","promptObject": {  "prompt": "digital art masterpiece, fantasy landscape with floating islands, ethereal lighting, detailed environment",  "negativePrompt": "low quality, blurry, amateur, simple, plain",  "size": "1024x1024",  "n": 1,  "leonardo_alchemy": True,  "leonardo_guidance_scale": 9,  "leonardo_num_inference_steps": 30,  "leonardo_prompt_magic": True,  "leonardo_prompt_magic_version": "v3",  "leonardo_hight_resolution": True}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Describe what you don't want in the image
Generated image dimensions
Number of images to generate (1-4)
How strongly generation reflects the prompt (1-20)
Number of inference steps (10-60)
Fixed seed for consistency (0-9999999998)
Enable tiling on all axes
Type of transparency to use
Enable Alchemy enhancement
Alchemy contrast ratio (0-1)
Enable Expanded Domain feature
Enable PhotoReal feature
How strongly generated images reflect init image (0.1-0.9)
Enable Fantasy Avatar feature (requires Init Image ID when enabled)
Enable Prompt Magic
Prompt Magic version (v2 or v3)
Strength of Prompt Magic (0.1-1.0)
Enable High Contrast (controls RAW mode)
Enable High Resolution
Enable prompt enhancement
Instructions for prompt enhancement

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "1e60896f-3c26-4296-8ecc-53e2afecc132",  "promptObject": {    "prompt": "digital art masterpiece, fantasy landscape with floating islands, ethereal lighting, detailed environment",    "negativePrompt": "low quality, blurry, amateur, simple, plain",    "size": "1024x1024",    "n": 1,    "leonardo_alchemy": true,    "leonardo_guidance_scale": 9,    "leonardo_num_inference_steps": 30  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "1e60896f-3c26-4296-8ecc-53e2afecc132",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "digital art masterpiece, fantasy landscape with floating islands, ethereal lighting, detailed environment",      "negativePrompt": "low quality, blurry, amateur, simple, plain",      "size": "1024x1024",      "n": 1,      "leonardo_alchemy": true,      "leonardo_guidance_scale": 9,      "leonardo_num_inference_steps": 30,      "leonardo_prompt_magic": true,      "leonardo_prompt_magic_version": "v3",      "leonardo_hight_resolution": true    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_diffusion_art.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_diffusion_art.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

### Professional Art & Design​

- **Digital Art**: High-quality illustrations, concept art, and digital paintings
- **Commercial Design**: Marketing materials, brand imagery, and promotional content
- **Fine Art**: Artistic expressions, abstract compositions, and creative explorations
- **Print Media**: High-resolution artwork for publications, posters, and displays
- **Web Design**: Website graphics, headers, backgrounds, and visual elements

### Creative & Entertainment​

- **Concept Art**: Game development, movie pre-production, and creative projects
- **Fantasy Art**: Magical landscapes, creatures, characters, and mythical scenes
- **Science Fiction**: Futuristic environments, technology concepts, and space scenes
- **Artistic Studies**: Style exploration, technique development, and creative learning
- **Portfolio Work**: Professional artwork for artistic portfolios and exhibitions

### Technical & Professional​

- **Architectural Visualization**: Building concepts, interior design, and spatial planning
- **Product Visualization**: Design concepts, prototypes, and marketing imagery
- **Educational Materials**: Instructional graphics, diagrams, and learning aids
- **Research Visualization**: Scientific concepts, data representation, and technical illustrations
- **Documentation**: Technical manuals, guides, and reference materials

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-kino-xl-image-generation -->

Cinematic AI image generation model by Leonardo AI. Specialized in creating high-quality cinematic imagery with professional film aesthetics, dramatic lighting, movie-quality visual storytelling, and comprehensive creative controls including Alchemy enhancement and Prompt Magic for entertainment and commercial productions.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must beaa77f04e-3eec-4034-9c07-d0f619684628 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

#### Basic Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the cinematic image to generate | - |
| size | string | Yes | Generated image dimensions | 1024x1024 |
| n | number | Yes | Number of images to generate (1-4) | 1 |
| negativePrompt | string | No | Describe what you don't want in the image | - |

#### Leonardo Common Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_guidance_scale | integer | No | How strongly generation reflects the prompt | 7 | 1-20 |
| leonardo_num_inference_steps | integer | No | Number of inference steps for generation | 15 | 10-60 |
| leonardo_seed | integer | No | Fixed seed for consistency across generations | - | 0-9999999998 |
| leonardo_tilling | boolean | No | Whether images should tile on all axes | false | - |
| leonardo_transparency | string | No | Type of transparency to use | - | disabled, foreground_only |
| leonardo_preset_style | string | No | Style preset for generation | - | Dynamic based on Alchemy settings |

#### Image Guidance Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_image_prompts | array | No | Upload images to use as image prompts | - | Max 4 images |
| leonardo_init_image_id | string | No | Init image ID to influence generation features | - | Required for Fantasy Avatar |
| leonardo_init_strength | float | No | How strongly generated images reflect init image | - | 0.1-0.9 |
| leonardo_fantasy_avatar | boolean | No | Enable Fantasy Avatar feature (requires Init Image ID when enabled) | false | - |

#### Alchemy Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_alchemy | boolean | No | Enable Alchemy enhancement | true | - |
| leonardo_contrast_ratio | float | No | Contrast ratio for Alchemy | - | 0-1 |
| leonardo_expanded_domain | boolean | No | Enable Expanded Domain feature | false | - |
| leonardo_photo_real | boolean | No | Enable PhotoReal feature | false | - |
| leonardo_photo_real_version | string | No | PhotoReal version (automatically set to v2 when PhotoReal is enabled) | v2 | v2 |
| leonardo_photo_real_strength | float | No | PhotoReal depth of field (v1 only) | 0.55 | 0.45, 0.5, 0.55 |

#### Prompt Magic Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_prompt_magic | boolean | No | Enable Prompt Magic | false | - |
| leonardo_prompt_magic_version | string | No | Prompt Magic version | v3 | v2, v3 |
| leonardo_prompt_magic_strength | float | No | Strength of Prompt Magic | - | 0.1-1.0 |
| leonardo_hight_constrast | boolean | No | Enable High Contrast (controls RAW mode) | false | - |
| leonardo_hight_resolution | boolean | No | Enable High Resolution | false | - |

#### Enhance Prompt Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| leonardo_enhance_prompt | boolean | No | Enable prompt enhancement | false |
| leonardo_enhance_prompt_instruction | string | No | Instructions for prompt enhancement | - |

### Supported Image Sizes​

| Size | Resolution | Use Case |
| --- | --- | --- |
| 512x512 | Standard square | Quick concepts, storyboards |
| 1024x768 | Landscape | Cinematic wide shots, environments |
| 768x1024 | Portrait | Character close-ups, vertical compositions |
| 1024x1024 | High-res square | High-quality cinematic stills |

### Kino XL Features​

| Feature | Description |
| --- | --- |
| Cinematic Aesthetics | Professional film-quality visual composition and styling |
| Dramatic Lighting | Movie-standard lighting techniques and atmospheric effects |
| Visual Storytelling | Narrative-focused imagery with emotional depth |
| Professional Film Quality | Commercial-grade cinematic output |
| Alchemy Enhancement | Advanced AI processing for superior cinematic quality |
| Prompt Magic | AI-powered prompt expansion for cinematic contexts |
| PhotoReal Technology | Photorealistic cinematic imagery |
| High Resolution | Enhanced detail for professional film applications |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "aa77f04e-3eec-4034-9c07-d0f619684628","promptObject": {  "prompt": "cinematic scene, dramatic lighting, hero standing on cliff overlooking vast landscape, golden hour, film noir style, high contrast",  "negativePrompt": "amateur, low quality, poor lighting, flat, simple",  "size": "1024x768",  "n": 1,  "leonardo_alchemy": true,  "leonardo_guidance_scale": 10,  "leonardo_num_inference_steps": 35,  "leonardo_prompt_magic": true,  "leonardo_prompt_magic_version": "v3",  "leonardo_hight_constrast": true}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'aa77f04e-3eec-4034-9c07-d0f619684628',  promptObject: {    prompt: 'cinematic scene, dramatic lighting, hero standing on cliff overlooking vast landscape, golden hour, film noir style, high contrast',    negativePrompt: 'amateur, low quality, poor lighting, flat, simple',    size: '1024x768',    n: 1,    leonardo_alchemy: true,    leonardo_guidance_scale: 10,    leonardo_num_inference_steps: 35,    leonardo_prompt_magic: true,    leonardo_prompt_magic_version: 'v3',    leonardo_hight_constrast: true  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "aa77f04e-3eec-4034-9c07-d0f619684628","promptObject": {  "prompt": "cinematic scene, dramatic lighting, hero standing on cliff overlooking vast landscape, golden hour, film noir style, high contrast",  "negativePrompt": "amateur, low quality, poor lighting, flat, simple",  "size": "1024x768",  "n": 1,  "leonardo_alchemy": True,  "leonardo_guidance_scale": 10,  "leonardo_num_inference_steps": 35,  "leonardo_prompt_magic": True,  "leonardo_prompt_magic_version": "v3",  "leonardo_hight_constrast": True}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the cinematic image you want to generate
Describe what you don't want in the image
Generated image dimensions
Number of images to generate (1-4)
How strongly generation reflects the prompt (1-20)
Number of inference steps (10-60)
Fixed seed for consistency (0-9999999998)
Enable tiling on all axes
Type of transparency to use
Enable Alchemy enhancement
Alchemy contrast ratio (0-1)
Enable Expanded Domain feature
Enable PhotoReal feature
How strongly generated images reflect init image (0.1-0.9)
Enable Fantasy Avatar feature (requires Init Image ID when enabled)
Enable Prompt Magic
Prompt Magic version (v2 or v3)
Strength of Prompt Magic (0.1-1.0)
Enable High Contrast (controls RAW mode)
Enable High Resolution
Enable prompt enhancement
Instructions for prompt enhancement

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "aa77f04e-3eec-4034-9c07-d0f619684628",  "promptObject": {    "prompt": "cinematic scene, dramatic lighting, hero standing on cliff overlooking vast landscape, golden hour, film noir style, high contrast",    "negativePrompt": "amateur, low quality, poor lighting, flat, simple",    "size": "1024x768",    "n": 1,    "leonardo_alchemy": true,    "leonardo_guidance_scale": 10,    "leonardo_num_inference_steps": 35  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "aa77f04e-3eec-4034-9c07-d0f619684628",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "cinematic scene, dramatic lighting, hero standing on cliff overlooking vast landscape, golden hour, film noir style, high contrast",      "negativePrompt": "amateur, low quality, poor lighting, flat, simple",      "size": "1024x768",      "n": 1,      "leonardo_alchemy": true,      "leonardo_guidance_scale": 10,      "leonardo_num_inference_steps": 35,      "leonardo_prompt_magic": true,      "leonardo_prompt_magic_version": "v3",      "leonardo_hight_constrast": true    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_cinematic_scene.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_cinematic_scene.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

### Film & Entertainment Industry​

- **Movie Concept Art**: Pre-production visuals, storyboards, and scene concepts
- **TV Series Development**: Episode concepts, character studies, and set designs
- **Documentary Visuals**: Dramatic recreations and historical visualizations
- **Music Videos**: Cinematic shots, artistic compositions, and narrative scenes
- **Short Films**: Independent production visuals and creative concepts

### Commercial & Advertising​

- **Brand Cinematography**: High-end commercial visuals with film aesthetics
- **Product Launches**: Dramatic product reveals and showcase imagery
- **Campaign Visuals**: Storytelling imagery for marketing campaigns
- **Corporate Videos**: Professional business cinematography
- **Event Promotion**: Cinematic event posters and promotional materials

### Creative & Artistic Projects​

- **Digital Cinematography**: Film-style digital art and compositions
- **Portfolio Work**: Professional cinematic photography for portfolios
- **Art Direction**: Visual concepts for creative projects
- **Editorial Photography**: Magazine and publication cinematography
- **Fine Art**: Cinematic fine art photography and digital art

### Gaming & Interactive Media​

- **Game Cinematics**: Cutscene concepts and cinematic sequences
- **Environmental Design**: Atmospheric game environments and scenes
- **Character Cinematography**: Dramatic character presentations
- **Trailer Assets**: Game trailer visuals and promotional materials
- **Interactive Narratives**: Visual novel and story-driven game art

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-lightning-xl-image-generation -->

High-speed AI image generation model by Leonardo AI. Lightning XL delivers ultra-fast image generation without compromising quality, featuring Alchemy enhancement, Prompt Magic, advanced negative prompting capabilities, and optimized performance for rapid creative workflows and high-volume content production.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must beb24e16ff-06e3-43eb-8d33-4416c2d75876 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

#### Basic Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| size | string | Yes | Generated image dimensions | 1024x1024 |
| n | number | Yes | Number of images to generate (1-4) | 1 |
| negativePrompt | string | No | Describe what you don't want in the image | - |

#### Leonardo Common Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_guidance_scale | integer | No | How strongly generation reflects the prompt | 7 | 1-20 |
| leonardo_num_inference_steps | integer | No | Number of inference steps for generation | 15 | 10-60 |
| leonardo_seed | integer | No | Fixed seed for consistency across generations | - | 0-9999999998 |
| leonardo_tilling | boolean | No | Whether images should tile on all axes | false | - |
| leonardo_transparency | string | No | Type of transparency to use | - | disabled, foreground_only |
| leonardo_preset_style | string | No | Style preset for generation | - | Dynamic based on Alchemy settings |

#### Image Guidance Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_image_prompts | array | No | Upload images to use as image prompts | - | Max 4 images |
| leonardo_init_image_id | string | No | Init image ID to influence generation features | - | Required for Fantasy Avatar |
| leonardo_init_strength | float | No | How strongly generated images reflect init image | - | 0.1-0.9 |
| leonardo_fantasy_avatar | boolean | No | Enable Fantasy Avatar feature (requires Init Image ID when enabled) | false | - |

#### Alchemy Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_alchemy | boolean | No | Enable Alchemy enhancement | true | - |
| leonardo_contrast_ratio | float | No | Contrast ratio for Alchemy | - | 0-1 |
| leonardo_expanded_domain | boolean | No | Enable Expanded Domain feature | false | - |
| leonardo_photo_real | boolean | No | Enable PhotoReal feature | false | - |
| leonardo_photo_real_version | string | No | PhotoReal version (automatically set to v2 when PhotoReal is enabled) | v2 | v2 |
| leonardo_photo_real_strength | float | No | PhotoReal depth of field (v1 only) | 0.55 | 0.45, 0.5, 0.55 |

#### Prompt Magic Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_prompt_magic | boolean | No | Enable Prompt Magic | false | - |
| leonardo_prompt_magic_version | string | No | Prompt Magic version | v3 | v2, v3 |
| leonardo_prompt_magic_strength | float | No | Strength of Prompt Magic | - | 0.1-1.0 |
| leonardo_hight_constrast | boolean | No | Enable High Contrast (controls RAW mode) | false | - |
| leonardo_hight_resolution | boolean | No | Enable High Resolution | false | - |

#### Enhance Prompt Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| leonardo_enhance_prompt | boolean | No | Enable prompt enhancement | false |
| leonardo_enhance_prompt_instruction | string | No | Instructions for prompt enhancement | - |

### Supported Image Sizes​

| Size | Resolution | Use Case |
| --- | --- | --- |
| 512x512 | Standard square | Quick generations, thumbnails |
| 1024x768 | Landscape | Wide aspect ratio images |
| 768x1024 | Portrait | Vertical aspect ratio images |
| 1024x1024 | High-res square | High-quality square images |

### Lightning XL Features​

| Feature | Description |
| --- | --- |
| Lightning Speed | Ultra-fast generation optimized for rapid iteration |
| Alchemy Enhancement | Advanced AI processing for superior quality |
| Prompt Magic | AI-powered prompt expansion and optimization |
| PhotoReal Technology | Photorealistic image generation |
| Advanced Negative Prompting | Precise exclusion controls for results |
| High Resolution | Enhanced detail and clarity |
| Batch Processing | Efficient multiple image creation |
| Professional Output | Commercial-grade image quality |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "b24e16ff-06e3-43eb-8d33-4416c2d75876","promptObject": {  "prompt": "Professional business portrait in modern office, corporate lighting, high resolution",  "negativePrompt": "blurry, distorted, low quality, cartoon, amateur",  "size": "1024x1024",  "n": 1,  "leonardo_alchemy": true,  "leonardo_guidance_scale": 8,  "leonardo_num_inference_steps": 20,  "leonardo_prompt_magic": true,  "leonardo_prompt_magic_version": "v3"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'b24e16ff-06e3-43eb-8d33-4416c2d75876',  promptObject: {    prompt: 'Professional business portrait in modern office, corporate lighting, high resolution',    negativePrompt: 'blurry, distorted, low quality, cartoon, amateur',    size: '1024x1024',    n: 1,    leonardo_alchemy: true,    leonardo_guidance_scale: 8,    leonardo_num_inference_steps: 20,    leonardo_prompt_magic: true,    leonardo_prompt_magic_version: 'v3'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "b24e16ff-06e3-43eb-8d33-4416c2d75876","promptObject": {  "prompt": "Professional business portrait in modern office, corporate lighting, high resolution",  "negativePrompt": "blurry, distorted, low quality, cartoon, amateur",  "size": "1024x1024",  "n": 1,  "leonardo_alchemy": True,  "leonardo_guidance_scale": 8,  "leonardo_num_inference_steps": 20,  "leonardo_prompt_magic": True,  "leonardo_prompt_magic_version": "v3"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Describe what you don't want in the image
Generated image dimensions
Number of images to generate (1-4)
How strongly generation reflects the prompt (1-20)
Number of inference steps (10-60)
Fixed seed for consistency (0-9999999998)
Enable tiling on all axes
Type of transparency to use
Enable Alchemy enhancement
Alchemy contrast ratio (0-1)
Enable Expanded Domain feature
Enable PhotoReal feature
How strongly generated images reflect init image (0.1-0.9)
Enable Fantasy Avatar feature (requires Init Image ID when enabled)
Enable Prompt Magic
Prompt Magic version (v2 or v3)
Strength of Prompt Magic (0.1-1.0)
Enable High Contrast (controls RAW mode)
Enable High Resolution
Enable prompt enhancement
Instructions for prompt enhancement

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "b24e16ff-06e3-43eb-8d33-4416c2d75876",  "promptObject": {    "prompt": "Professional business portrait in modern office, corporate lighting, high resolution",    "negativePrompt": "blurry, distorted, low quality, cartoon, amateur",    "size": "1024x1024",    "n": 1,    "leonardo_alchemy": true,    "leonardo_guidance_scale": 8,    "leonardo_num_inference_steps": 20  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "b24e16ff-06e3-43eb-8d33-4416c2d75876",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "Professional business portrait in modern office, corporate lighting, high resolution",      "negativePrompt": "blurry, distorted, low quality, cartoon, amateur",      "size": "1024x1024",      "n": 1,      "leonardo_alchemy": true,      "leonardo_guidance_scale": 8,      "leonardo_num_inference_steps": 20,      "leonardo_prompt_magic": true,      "leonardo_prompt_magic_version": "v3"    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_lightning_portrait.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_lightning_portrait.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

### High-Volume Production​

- **Content Marketing**: Rapid creation of marketing visuals and social media content
- **E-commerce**: Fast product photography and catalog imagery
- **A/B Testing**: Quick iteration for testing different visual approaches
- **Rapid Prototyping**: Fast visual concept development and validation
- **Blog Content**: Quick creation of article illustrations and headers

### Professional Applications​

- **Corporate Photography**: Business portraits, team photos, professional headshots
- **Event Coverage**: Quick generation of event-related imagery
- **Presentation Graphics**: Fast creation of slide visuals and diagrams
- **Training Materials**: Rapid development of educational content
- **Documentation**: Quick visual aids for technical documentation

### Creative Workflows​

- **Design Iteration**: Fast generation of multiple design variations
- **Concept Art**: Rapid exploration of visual ideas and themes
- **Storyboarding**: Quick creation of visual sequences
- **Character Design**: Fast iteration on character concepts
- **Environmental Art**: Rapid generation of background and setting imagery

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-phoenix-image-generation -->

Revolutionary next-generation AI image generation platform by Leonardo AI. Phoenix represents the pinnacle of AI creativity, featuring advanced Elements system, enhanced Alchemy technology, Prompt Magic, and comprehensive creative controls for professional and artistic applications requiring maximum quality and innovation.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must be6b645e3a-d64f-4341-a6d8-7a3690fbf042 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

#### Basic Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| size | string | Yes | Generated image dimensions | 1024x1024 |
| n | number | Yes | Number of images to generate (1-4) | 1 |
| negativePrompt | string | No | Describe what you don't want in the image | - |

#### Leonardo Common Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_guidance_scale | integer | No | How strongly generation reflects the prompt | 7 | 1-20 |
| leonardo_num_inference_steps | integer | No | Number of inference steps for generation | 15 | 10-60 |
| leonardo_seed | integer | No | Fixed seed for consistency across generations | - | 0-9999999998 |
| leonardo_tilling | boolean | No | Whether images should tile on all axes | false | - |
| leonardo_transparency | string | No | Type of transparency to use | - | disabled, foreground_only |
| leonardo_preset_style | string | No | Style preset for generation | - | Dynamic based on Alchemy settings |

#### Image Guidance Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_image_prompts | array | No | Upload images to use as image prompts | - | Max 4 images |
| leonardo_init_image_id | string | No | Init image ID to influence generation features | - | Required for Fantasy Avatar |
| leonardo_init_strength | float | No | How strongly generated images reflect init image | - | 0.1-0.9 |
| leonardo_fantasy_avatar | boolean | No | Enable Fantasy Avatar feature (requires Init Image ID when enabled) | false | - |

#### Elements Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_elements | array | No | Array of Elements to apply to generation | [] | Max 4 elements |

**Element Object Structure:**

```
{  "akUUID": "840f7698-2db2-4356-aa92-9444cea38223",  "weight": 0.1}
```

| Element Property | Type | Required | Description | Range |
| --- | --- | --- | --- | --- |
| akUUID | string | Yes | Unique identifier for the Element | Valid Element UUID |
| weight | float | Yes | Strength/influence of the Element | 0.1-1.0 |

#### Alchemy Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_alchemy | boolean | No | Enable Alchemy enhancement | true | - |
| leonardo_contrast_ratio | float | No | Contrast ratio for Alchemy | - | 0-1 |
| leonardo_expanded_domain | boolean | No | Enable Expanded Domain feature | false | - |
| leonardo_photo_real | boolean | No | Enable PhotoReal feature | false | - |
| leonardo_photo_real_version | string | No | PhotoReal version (automatically set to v2 when PhotoReal is enabled) | v2 | v2 |
| leonardo_photo_real_strength | float | No | PhotoReal depth of field (v1 only) | 0.55 | 0.45, 0.5, 0.55 |

#### Prompt Magic Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_prompt_magic | boolean | No | Enable Prompt Magic | false | - |
| leonardo_prompt_magic_version | string | No | Prompt Magic version | v3 | v2, v3 |
| leonardo_prompt_magic_strength | float | No | Strength of Prompt Magic | - | 0.1-1.0 |
| leonardo_hight_constrast | boolean | No | Enable High Contrast (controls RAW mode) | false | - |
| leonardo_hight_resolution | boolean | No | Enable High Resolution | false | - |

#### Enhance Prompt Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| leonardo_enhance_prompt | boolean | No | Enable prompt enhancement | false |
| leonardo_enhance_prompt_instruction | string | No | Instructions for prompt enhancement | - |

### Supported Image Sizes​

| Size | Resolution | Use Case |
| --- | --- | --- |
| 512x512 | Standard square | Quick generations, thumbnails |
| 1024x768 | Landscape | Wide aspect ratio images |
| 768x1024 | Portrait | Vertical aspect ratio images |
| 1024x1024 | High-res square | High-quality square images |

### Leonardo Phoenix Features​

| Feature | Description |
| --- | --- |
| Advanced Elements System | Revolutionary Elements technology for precise creative control |
| Next-Gen Alchemy | Enhanced Alchemy processing for superior quality and detail |
| Prompt Magic v3 | AI-powered prompt expansion and optimization |
| PhotoReal Technology | Photorealistic image generation with Phoenix enhancements |
| Fantasy Avatar | Character-focused generation with init images |
| Expanded Domain | Enhanced creative possibilities and artistic range |
| Image Guidance | Use reference images to guide generation |
| High Resolution | Enhanced detail and clarity with Phoenix optimization |
| Professional Quality | Commercial-grade image output with revolutionary technology |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "6b645e3a-d64f-4341-a6d8-7a3690fbf042","promptObject": {  "prompt": "Professional portrait of a business person in modern office, photorealistic, high quality",  "size": "1024x1024",  "n": 1,  "leonardo_alchemy": true,  "leonardo_guidance_scale": 7,  "leonardo_num_inference_steps": 15,  "leonardo_prompt_magic": true,  "leonardo_prompt_magic_version": "v3",  "leonardo_elements": [    {      "akUUID": "840f7698-2db2-4356-aa92-9444cea38223",      "weight": 0.1    }  ]}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: '6b645e3a-d64f-4341-a6d8-7a3690fbf042',  promptObject: {    prompt: 'Professional portrait of a business person in modern office, photorealistic, high quality',    size: '1024x1024',    n: 1,    leonardo_alchemy: true,    leonardo_guidance_scale: 7,    leonardo_num_inference_steps: 15,    leonardo_prompt_magic: true,    leonardo_prompt_magic_version: 'v3',    leonardo_elements: [      {        akUUID: '840f7698-2db2-4356-aa92-9444cea38223',        weight: 0.1      }    ]  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "6b645e3a-d64f-4341-a6d8-7a3690fbf042","promptObject": {  "prompt": "Professional portrait of a business person in modern office, photorealistic, high quality",  "size": "1024x1024",  "n": 1,  "leonardo_alchemy": True,  "leonardo_guidance_scale": 7,  "leonardo_num_inference_steps": 15,  "leonardo_prompt_magic": True,  "leonardo_prompt_magic_version": "v3",  "leonardo_elements": [    {      "akUUID": "840f7698-2db2-4356-aa92-9444cea38223",      "weight": 0.1    }  ]}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Describe what you don't want in the image
Generated image dimensions
Number of images to generate (1-4)
How strongly generation reflects the prompt (1-20)
Number of inference steps (10-60)
Fixed seed for consistency (0-9999999998)
Enable tiling on all axes
Enable Alchemy enhancement
Alchemy contrast ratio (0-1)
Enable Expanded Domain feature
How strongly generated images reflect init image (0.1-0.9)
Enable Fantasy Avatar feature (requires Init Image ID when enabled)
JSON array of Elements to apply (e.g., [{"akUUID": "840f7698-2db2-4356-aa92-9444cea38223", "weight": 0.1}])
Enable Prompt Magic
Prompt Magic version (v2 or v3)
Strength of Prompt Magic (0.1-1.0)
Enable High Contrast (controls RAW mode)
Enable High Resolution
Enable prompt enhancement
Instructions for prompt enhancement

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "6b645e3a-d64f-4341-a6d8-7a3690fbf042",  "promptObject": {    "prompt": "Professional portrait of a business person in modern office, photorealistic, high quality",    "size": "1024x1024",    "n": 1,    "leonardo_alchemy": true,    "leonardo_guidance_scale": 7,    "leonardo_num_inference_steps": 15  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "6b645e3a-d64f-4341-a6d8-7a3690fbf042",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "Professional portrait of a business person in modern office, photorealistic, high quality",      "size": "1024x1024",      "n": 1,      "leonardo_alchemy": true,      "leonardo_guidance_scale": 7,      "leonardo_num_inference_steps": 15,      "leonardo_prompt_magic": true,      "leonardo_prompt_magic_version": "v3",      "leonardo_elements": [        {          "akUUID": "840f7698-2db2-4356-aa92-9444cea38223",          "weight": 0.1        }      ]    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_phoenix.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_phoenix.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

### Professional Applications​

- **Corporate Photography**: Executive portraits, team photos, professional headshots
- **Marketing Content**: Product photography, advertising visuals, brand imagery
- **E-commerce**: Product shots, lifestyle imagery, catalog photography
- **Real Estate**: Property visualization, interior design concepts
- **Fashion**: Model photography, clothing displays, style concepts

### Creative Projects​

- **Digital Art**: Concept art, character design, fantasy illustrations
- **Content Creation**: Social media content, blog illustrations, thumbnails
- **Entertainment**: Game assets, movie concepts, book covers
- **Educational Materials**: Infographics, training materials, presentations
- **Personal Projects**: Portraits, artistic expression, hobby projects

### Advanced Features Usage​

- **Alchemy Enhanced**: Use for highest quality commercial work
- **Prompt Magic**: Ideal for users wanting AI-assisted prompt optimization
- **PhotoReal**: Perfect for realistic photography needs
- **Fantasy Avatar**: Character generation with reference images
- **Image Guidance**: Maintain style consistency across image series

## Tips for Best Results​

### Prompt Optimization​

1. **Descriptive Language**: Use specific, detailed descriptions
2. **Technical Terms**: Include photography terms (aperture, lighting, composition)
3. **Style References**: Mention specific art styles, artists, or movements
4. **Quality Keywords**: Add terms like "high quality", "detailed", "professional"

### Parameter Tuning​

1. Guidance Scale:
7-10: Balanced, recommended for most use cases11-15: Higher prompt adherence, more detailed1-6: More creative freedom, less prompt constraint
2. Inference Steps:
15-20: Standard quality, faster generation30-50: Higher quality, more refinement50-60: Maximum quality, slower generation
3. Alchemy Settings:
Enable for commercial work requiring highest qualityUse PhotoReal for photographic realismCombine with High Resolution for maximum detail

### Advanced Workflows​

1. **Batch Generation**: Generate multiple images (n=2-4) to compare results
2. **Iterative Refinement**: Use successful generations as init images
3. **Style Consistency**: Use fixed seeds for consistent results across series
4. **Enhancement Pipeline**: Combine Alchemy + Prompt Magic + High Resolution

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/leonardo-vision-xl-image-generation -->

Advanced vision-focused AI image generation model by Leonardo AI. Specializes in creating highly detailed, visually striking imagery with exceptional clarity, precise composition, outstanding visual fidelity, and comprehensive creative controls including Alchemy enhancement and Prompt Magic for professional applications.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must be5c232a9e-9061-4777-980a-ddc8e65647c6 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

#### Basic Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| size | string | Yes | Generated image dimensions | 1024x1024 |
| n | number | Yes | Number of images to generate (1-4) | 1 |
| negativePrompt | string | No | Describe what you don't want in the image | - |

#### Leonardo Common Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_guidance_scale | integer | No | How strongly generation reflects the prompt | 7 | 1-20 |
| leonardo_num_inference_steps | integer | No | Number of inference steps for generation | 15 | 10-60 |
| leonardo_seed | integer | No | Fixed seed for consistency across generations | - | 0-9999999998 |
| leonardo_tilling | boolean | No | Whether images should tile on all axes | false | - |
| leonardo_transparency | string | No | Type of transparency to use | - | disabled, foreground_only |
| leonardo_preset_style | string | No | Style preset for generation | - | Dynamic based on Alchemy settings |

#### Image Guidance Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_image_prompts | array | No | Upload images to use as image prompts | - | Max 4 images |
| leonardo_init_image_id | string | No | Init image ID to influence generation features | - | Required for Fantasy Avatar |
| leonardo_init_strength | float | No | How strongly generated images reflect init image | - | 0.1-0.9 |
| leonardo_fantasy_avatar | boolean | No | Enable Fantasy Avatar feature (requires Init Image ID when enabled) | false | - |

#### Alchemy Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_alchemy | boolean | No | Enable Alchemy enhancement | true | - |
| leonardo_contrast_ratio | float | No | Contrast ratio for Alchemy | - | 0-1 |
| leonardo_expanded_domain | boolean | No | Enable Expanded Domain feature | false | - |
| leonardo_photo_real | boolean | No | Enable PhotoReal feature | false | - |
| leonardo_photo_real_version | string | No | PhotoReal version (automatically set to v2 when PhotoReal is enabled) | v2 | v2 |
| leonardo_photo_real_strength | float | No | PhotoReal depth of field (v1 only) | 0.55 | 0.45, 0.5, 0.55 |

#### Prompt Magic Parameters​

| Parameter | Type | Required | Description | Default | Range |
| --- | --- | --- | --- | --- | --- |
| leonardo_prompt_magic | boolean | No | Enable Prompt Magic | false | - |
| leonardo_prompt_magic_version | string | No | Prompt Magic version | v3 | v2, v3 |
| leonardo_prompt_magic_strength | float | No | Strength of Prompt Magic | - | 0.1-1.0 |
| leonardo_hight_constrast | boolean | No | Enable High Contrast (controls RAW mode) | false | - |
| leonardo_hight_resolution | boolean | No | Enable High Resolution | false | - |

#### Enhance Prompt Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| leonardo_enhance_prompt | boolean | No | Enable prompt enhancement | false |
| leonardo_enhance_prompt_instruction | string | No | Instructions for prompt enhancement | - |

### Supported Image Sizes​

| Size | Resolution | Use Case |
| --- | --- | --- |
| 512x512 | Standard square | Quick concepts, thumbnails |
| 1024x768 | Landscape | Wide detailed scenes, environments |
| 768x1024 | Portrait | Detailed portraits, vertical compositions |
| 1024x1024 | High-res square | Maximum detail, professional work |

### Vision XL Features​

| Feature | Description |
| --- | --- |
| Exceptional Visual Clarity | Ultra-high detail resolution and precision |
| Advanced Detail Recognition | Superior fine detail preservation and enhancement |
| Professional Visual Fidelity | Commercial-grade image quality and accuracy |
| Precise Composition Control | Exact visual element placement and arrangement |
| Alchemy Enhancement | Advanced AI processing for superior visual quality |
| Prompt Magic | AI-powered prompt expansion for visual contexts |
| PhotoReal Technology | Photorealistic image generation capabilities |
| High Resolution | Enhanced detail for professional visual applications |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "5c232a9e-9061-4777-980a-ddc8e65647c6","promptObject": {  "prompt": "ultra-detailed macro photography, crystal clear details, sharp focus, professional lighting, high resolution",  "negativePrompt": "blurry, soft focus, low resolution, poor detail, unclear",  "size": "1024x1024",  "n": 1,  "leonardo_alchemy": true,  "leonardo_guidance_scale": 12,  "leonardo_num_inference_steps": 40,  "leonardo_prompt_magic": true,  "leonardo_prompt_magic_version": "v3",  "leonardo_hight_resolution": true}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: '5c232a9e-9061-4777-980a-ddc8e65647c6',  promptObject: {    prompt: 'ultra-detailed macro photography, crystal clear details, sharp focus, professional lighting, high resolution',    negativePrompt: 'blurry, soft focus, low resolution, poor detail, unclear',    size: '1024x1024',    n: 1,    leonardo_alchemy: true,    leonardo_guidance_scale: 12,    leonardo_num_inference_steps: 40,    leonardo_prompt_magic: true,    leonardo_prompt_magic_version: 'v3',    leonardo_hight_resolution: true  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "5c232a9e-9061-4777-980a-ddc8e65647c6","promptObject": {  "prompt": "ultra-detailed macro photography, crystal clear details, sharp focus, professional lighting, high resolution",  "negativePrompt": "blurry, soft focus, low resolution, poor detail, unclear",  "size": "1024x1024",  "n": 1,  "leonardo_alchemy": True,  "leonardo_guidance_scale": 12,  "leonardo_num_inference_steps": 40,  "leonardo_prompt_magic": True,  "leonardo_prompt_magic_version": "v3",  "leonardo_hight_resolution": True}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the high-detail image you want to generate
Describe what you don't want in the image
Generated image dimensions
Number of images to generate (1-4)
How strongly generation reflects the prompt (1-20)
Number of inference steps (10-60)
Fixed seed for consistency (0-9999999998)
Enable tiling on all axes
Type of transparency to use
Enable Alchemy enhancement
Alchemy contrast ratio (0-1)
Enable Expanded Domain feature
Enable PhotoReal feature
How strongly generated images reflect init image (0.1-0.9)
Enable Fantasy Avatar feature (requires Init Image ID when enabled)
Enable Prompt Magic
Prompt Magic version (v2 or v3)
Strength of Prompt Magic (0.1-1.0)
Enable High Contrast (controls RAW mode)
Enable High Resolution
Enable prompt enhancement
Instructions for prompt enhancement

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "5c232a9e-9061-4777-980a-ddc8e65647c6",  "promptObject": {    "prompt": "ultra-detailed macro photography, crystal clear details, sharp focus, professional lighting, high resolution",    "negativePrompt": "blurry, soft focus, low resolution, poor detail, unclear",    "size": "1024x1024",    "n": 1,    "leonardo_alchemy": true,    "leonardo_guidance_scale": 12,    "leonardo_num_inference_steps": 40  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e4f5g6h7-i8j9-0123-4567-890123defghi",  "userId": "user-12345",  "teamId": "team-67890",  "model": "5c232a9e-9061-4777-980a-ddc8e65647c6",  "type": "IMAGE_GENERATOR",  "status": "SUCCESS",  "createdAt": "2025-01-15T10:50:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "ultra-detailed macro photography, crystal clear details, sharp focus, professional lighting, high resolution",      "negativePrompt": "blurry, soft focus, low resolution, poor detail, unclear",      "size": "1024x1024",      "n": 1,      "leonardo_alchemy": true,      "leonardo_guidance_scale": 12,      "leonardo_num_inference_steps": 40,      "leonardo_prompt_magic": true,      "leonardo_prompt_magic_version": "v3",      "leonardo_hight_resolution": true    },    "resultObject": [      "development/images/2025_01_15_10_50_45_001_vision_detail.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_50_45_001_vision_detail.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

### Professional Photography & Visual Arts​

- **Macro Photography**: Ultra-detailed close-up imagery with exceptional clarity
- **Product Photography**: High-resolution product shots with precise detail
- **Fine Art Photography**: Professional artistic imagery with superior visual quality
- **Portrait Photography**: Crystal-clear portraits with exceptional detail rendering
- **Architectural Photography**: Detailed building and interior photography

### Scientific & Technical Visualization​

- **Medical Imaging**: Detailed anatomical and medical visualizations
- **Scientific Illustrations**: Precise scientific diagrams and educational materials
- **Technical Documentation**: High-clarity technical illustrations and manuals
- **Research Visualization**: Detailed research presentations and academic materials
- **Engineering Graphics**: Precise technical drawings and specifications

### Commercial & Marketing Applications​

- **High-End Advertising**: Premium brand imagery requiring exceptional quality
- **Print Media**: High-resolution imagery for magazines and publications
- **Digital Marketing**: Crystal-clear web graphics and social media content
- **E-commerce**: Detailed product imagery for online retail
- **Corporate Communications**: Professional business imagery and presentations

### Creative & Artistic Projects​

- **Digital Art**: High-detail digital artwork and creative compositions
- **Concept Art**: Detailed conceptual imagery for creative projects
- **Illustration Work**: Professional illustrations with exceptional clarity
- **Portfolio Development**: High-quality imagery for artistic portfolios
- **Exhibition Work**: Gallery-quality digital art and visual displays

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/magic-art-5.2-image-generation -->

Generate stunning, artistic images from text prompts using Magic Art's creative AI. Known for its exceptional artistic interpretation and unique aesthetic capabilities, Magic Art 5.2 excels at creating imaginative, stylized artwork with rich detail and creative flair.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must bemagic-art |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| mode | string | No | Generation speed mode | fast |
| n | number | No | Number of images to generate (fixed at 4) | 4 |
| negativePrompt | string | No | Text describing what to avoid in the image | - |
| isNiji6 | boolean | No | Enable Niji 6 anime style mode | false |
| maintainModeration | boolean | No | Enable 1minAI content moderation | true |
| aspect_width | number | No | Width aspect ratio (1-7) | 1 |
| aspect_height | number | No | Height aspect ratio (1-7) | 1 |
| no | string | No | Elements to exclude from the image | - |
| image_weight | number | No | Image prompt weight (0.5-2.0) | 1 |
| seed | number | No | Random seed for reproducibility (0-4294967295) | Random |
| tile | boolean | No | Generate seamless tile patterns | false |
| stylize | number | No | Stylization strength (0-1000) | 100 |
| chaos | number | No | Variation in results (0-100) | 0 |
| weird | number | No | Experimental aesthetic (0-3000) | 0 |
| character_reference | string | No | Character reference image asset path | - |
| style_reference | string | No | Style reference image asset path | - |

### Generation Modes​

| Mode | Description | Cost | Generation Time |
| --- | --- | --- | --- |
| fast | High priority generation | 2x cost | < 1 minute |
| relax | Lower priority generation | 1x cost | 2-10 minutes |

### Supported Aspect Ratios​

| Ratio | Width | Height | Best For |
| --- | --- | --- | --- |
| 1:1 | 1 | 1 | Square images, social media |
| 4:5 | 4 | 5 | Portrait, Instagram posts |
| 2:3 | 2 | 3 | Portrait photography |
| 4:7 | 4 | 7 | Tall banners, mobile screens |
| 5:4 | 5 | 4 | Landscape, traditional photos |
| 3:2 | 3 | 2 | Standard landscape photography |
| 7:4 | 7 | 4 | Wide banners, panoramic views |

Aspect Ratio Limitations

Magic Art 5.2 supports aspect ratios up to 2:1 and 1:2 maximum. Ratios greater than 2:1 in either direction are not accepted.

### Style Parameters​

| Parameter | Range | Description |
| --- | --- | --- |
| Stylize | 0-1000 | Controls artistic interpretation. Higher values = more stylized |
| Chaos | 0-100 | Adds variation and unpredictability to results |
| Weird | 0-3000 | Experimental aesthetic parameter for unusual results |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "magic-art","promptObject": {  "prompt": "Generate a simple image",  "mode": "fast",  "n": 4,  "isNiji6": false,  "aspect_width": 3,  "aspect_height": 2,  "stylize": 150,  "chaos": 20,  "maintainModeration": true}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'magic-art',  promptObject: {    prompt: 'Generate a simple image',    mode: 'fast',    n: 4,    isNiji6: false,    aspect_width: 3,    aspect_height: 2,    stylize: 150,    chaos: 20,    maintainModeration: true  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "magic-art","promptObject": {  "prompt": "Generate a simple image",  "mode": "fast",  "n": 4,  "isNiji6": False,  "aspect_width": 3,  "aspect_height": 2,  "stylize": 150,  "chaos": 20,  "maintainModeration": True}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Generation speed and cost
Describe what you want to avoid in the image
Enable anime/manga aesthetic
Choose from supported aspect ratios
Artistic interpretation strength (0-1000)
Variation and unpredictability (0-100)
Experimental aesthetic (0-3000)
Image prompt weight relative to text (0.5-2.0)
Random seed for reproducibility (0-4294967295)
Generate seamless tile patterns
Character reference image asset path for consistency
Style reference image asset path to influence aesthetic
1minAI content moderation to prevent policy violations

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "magic-art",  "promptObject": {    "prompt": "Generate a simple image",    "mode": "fast",    "n": 4,    "isNiji6": false,    "aspect_width": 1,    "aspect_height": 1,    "stylize": 100,    "chaos": 0,    "maintainModeration": true  }}'
```

## Response Format​

```
{"aiRecord": {"uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890","userId": "user-12345","teamId": "team-67890","teamUser": {  "teamId": "team-67890",  "userId": "user-12345",  "userName": "John Doe",  "userAvatar": "https://example.com/avatar.jpg",  "status": "ACTIVE",  "role": "ADMIN",  "creditLimit": 100000000,  "usedCredit": 15000,  "createdAt": "2025-01-01T00:00:00.000Z",  "createdBy": "SYSTEM",  "updatedAt": "2025-01-15T10:30:00.000Z",  "updatedBy": "SYSTEM"},"model": "magic-art","type": "IMAGE_GENERATOR","metadata": null,"rating": null,"feedback": null,"conversationId": null,"status": "SUCCESS","createdAt": "2025-01-15T10:30:00.000Z","aiRecordDetail": {  "promptObject": {    "prompt": "Generate a simple image",    "mode": "fast",    "n": 4,    "isNiji6": false,    "aspect_width": 3,    "aspect_height": 2,    "stylize": 150,    "chaos": 20,    "maintainModeration": true  },  "resultObject": [    "development/images/2025_01_15_10_30_15_001_mystical_forest.png",    "development/images/2025_01_15_10_30_15_002_mystical_forest.png",    "development/images/2025_01_15_10_30_15_003_mystical_forest.png",    "development/images/2025_01_15_10_30_15_004_mystical_forest.png"  ],  "responseObject": {}},"additionalData": null,"temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_30_15_001_mystical_forest.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T103000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Artistic Creation**: Generate unique artwork and illustrations
- **Concept Art**: Create visual concepts for games, films, and projects
- **Creative Design**: Produce imaginative designs for various media
- **Social Media Content**: Generate engaging visual content for posts
- **Marketing Materials**: Create eye-catching visuals for campaigns

## Tips for Best Results​

1. Descriptive Prompts: Be specific and creative with your descriptions
Good: "A steampunk airship sailing through cotton candy clouds at sunset, brass fittings gleaming, Victorian aesthetic"Avoid: "An airship"
2. Artistic Style: Magic Art excels at artistic and creative interpretations
Perfect for fantasy, surreal, and artistic contentGreat for stylized and imaginative imagery
3. Mode Selection:
Fast: Use for quick iterations and immediate resultsRelax: Use when you have time and want to save credits
4. Aspect Ratios: Choose based on your intended use
1:1: Perfect for social media posts3:2: Great for landscape artwork2:3: Ideal for portrait compositions
5. Style Parameters:
Stylize 0-50: More literal interpretationStylize 100-250: Balanced artistic interpretation (recommended)Stylize 500-1000: Highly stylized and artisticChaos 0-25: Slight variationsChaos 50-100: Significant unpredictability
6. Niji 6 Mode: Enable for anime/manga style content
Specializes in Japanese animation aestheticsBetter character consistency and anime-specific features

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/magic-art-6.1-image-generation -->

Experience the next level of AI image generation with Magic Art 6.1. This advanced model offers improved image quality, better prompt adherence, enhanced creative interpretation, and superior photorealism capabilities. Perfect for professional creative work requiring the highest quality output.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must bemagic-art_6_1 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| mode | string | No | Generation speed mode | fast |
| n | number | No | Number of images to generate (fixed at 4) | 4 |
| negativePrompt | string | No | Text describing what to avoid in the image | - |
| isNiji6 | boolean | No | Enable Niji 6 anime style mode | false |
| maintainModeration | boolean | No | Enable 1minAI content moderation | true |
| aspect_width | number | No | Width aspect ratio (1-7) | 1 |
| aspect_height | number | No | Height aspect ratio (1-7) | 1 |
| no | string | No | Elements to exclude from the image | - |
| image_weight | number | No | Image prompt weight (0.5-2.0) | 1 |
| seed | number | No | Random seed for reproducibility (0-4294967295) | Random |
| tile | boolean | No | Generate seamless tile patterns | false |
| stylize | number | No | Stylization strength (0-1000) | 100 |
| chaos | number | No | Variation in results (0-100) | 0 |
| weird | number | No | Experimental aesthetic (0-3000) | 0 |
| character_reference | string | No | Character reference image asset path | - |
| style_reference | string | No | Style reference image asset path | - |

## What's New in 6.1​

- **Enhanced Photorealism**: Dramatically improved realistic rendering
- **Better Prompt Adherence**: More accurate interpretation of complex prompts
- **Improved Consistency**: Better character and object consistency across generations
- **Advanced Lighting**: More sophisticated lighting and shadow rendering
- **Higher Resolution Detail**: Enhanced fine detail preservation at higher resolutions

### Generation Modes​

| Mode | Description | Cost | Generation Time |
| --- | --- | --- | --- |
| fast | High priority generation | 2x cost | < 1 minute |
| relax | Lower priority generation | 1x cost | 2-10 minutes |

### Supported Aspect Ratios​

| Ratio | Width | Height | Best For |
| --- | --- | --- | --- |
| 1:1 | 1 | 1 | Square images, social media |
| 4:5 | 4 | 5 | Portrait, Instagram posts |
| 2:3 | 2 | 3 | Portrait photography |
| 4:7 | 4 | 7 | Tall banners, mobile screens |
| 5:4 | 5 | 4 | Landscape, traditional photos |
| 3:2 | 3 | 2 | Standard landscape photography |
| 7:4 | 7 | 4 | Wide banners, panoramic views |

Version 6.1 Improvements

Magic Art 6.1 supports extended aspect ratios and offers better performance with extreme ratios compared to version 5.2.

### Advanced Style Parameters​

| Parameter | Range | Description | V6.1 Improvements |
| --- | --- | --- | --- |
| Stylize | 0-1000 | Controls artistic interpretation | More nuanced control, better balance |
| Chaos | 0-100 | Adds variation and unpredictability | Improved variation quality |
| Weird | 0-3000 | Experimental aesthetic parameter | More coherent experimental results |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "magic-art_6_1","promptObject": {  "prompt": "Generate a simple image",  "mode": "fast",  "n": 4,  "isNiji6": false,  "aspect_width": 4,  "aspect_height": 5,  "stylize": 125,  "chaos": 15,  "maintainModeration": true}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'magic-art_6_1',  promptObject: {    prompt: 'Generate a simple image',    mode: 'fast',    n: 4,    isNiji6: false,    aspect_width: 4,    aspect_height: 5,    stylize: 125,    chaos: 15,    maintainModeration: true  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "magic-art_6_1","promptObject": {  "prompt": "Generate a simple image",  "mode": "fast",  "n": 4,  "isNiji6": False,  "aspect_width": 4,  "aspect_height": 5,  "stylize": 125,  "chaos": 15,  "maintainModeration": True}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Generation speed and cost
Describe what you want to avoid in the image
Enable anime/manga aesthetic
Choose from supported aspect ratios
Artistic interpretation strength (0-1000). V6.1 offers more nuanced control
Variation and unpredictability (0-100). V6.1 provides better variation quality
Experimental aesthetic (0-3000). V6.1 offers more coherent experimental results
Image prompt weight relative to text (0.5-2.0)
Random seed for reproducibility (0-4294967295)
Generate seamless tile patterns
Character reference image asset path for enhanced consistency
Style reference image asset path to influence aesthetic
1minAI content moderation to prevent policy violations

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "magic-art_6_1",  "promptObject": {    "prompt": "Generate a simple image",    "mode": "fast",    "n": 4,    "isNiji6": false,    "aspect_width": 1,    "aspect_height": 1,    "stylize": 100,    "chaos": 0,    "maintainModeration": true  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 18000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T10:30:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "magic-art_6_1",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T10:30:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "Generate a simple image",      "mode": "fast",      "n": 4,      "isNiji6": false,      "aspect_width": 4,      "aspect_height": 5,      "stylize": 125,      "chaos": 15,      "maintainModeration": true    },    "resultObject": [      "development/images/2025_01_15_10_30_15_001_professional_portrait.png",      "development/images/2025_01_15_10_30_15_002_professional_portrait.png",      "development/images/2025_01_15_10_30_15_003_professional_portrait.png",      "development/images/2025_01_15_10_30_15_004_professional_portrait.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_30_15_001_professional_portrait.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T103000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Professional Photography**: High-quality portraits and commercial imagery
- **Marketing & Advertising**: Premium visuals for campaigns and brands
- **Product Visualization**: Photorealistic product renders and mockups
- **Architectural Rendering**: Detailed building and interior visualizations
- **Fashion & Beauty**: High-end fashion photography and beauty shots
- **Film & Entertainment**: Concept art and promotional materials

## Tips for Best Results with 6.1​

1. Leverage Enhanced Photorealism:
Use photography terms: "shot with 35mm lens", "natural lighting", "depth of field"Specify camera settings: "f/1.4", "bokeh", "golden hour lighting"Reference professional photography styles
2. Improved Prompt Adherence:
Be more specific with complex descriptionsUse compound sentences for detailed scenesLayer multiple concepts confidently
3. Professional Quality Settings:
Stylize 75-150: Balanced realism with artistic enhancementStylize 200-300: Creative interpretation while maintaining qualityLow Chaos (0-25): For consistent, professional results
4. Character Reference & Consistency:
Upload reference images for better character consistencyUse style references to maintain visual coherence across series
5. Optimal Aspect Ratios:
4:5: Perfect for professional portraits3:2: Standard photography ratio16:9: For cinematic scenes

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/magic-art-7.0-image-generation -->

Experience the cutting-edge of AI image generation with Magic Art 7.0. This revolutionary model introduces groundbreaking features including omni-reference capabilities, unprecedented image quality, and advanced creative controls. Designed for the most demanding creative professionals and innovative applications.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must bemagic-art_7_0 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| mode | string | No | Generation speed mode | fast |
| n | number | No | Number of images to generate (fixed at 4) | 4 |
| negativePrompt | string | No | Text describing what to avoid in the image | - |
| isNiji6 | boolean | No | Enable Niji 6 anime style mode | false |
| maintainModeration | boolean | No | Enable 1minAI content moderation | true |
| aspect_width | number | No | Width aspect ratio (1-7) | 1 |
| aspect_height | number | No | Height aspect ratio (1-7) | 1 |
| no | string | No | Elements to exclude from the image | - |
| image_weight | number | No | Image prompt weight (0.5-2.0) | 1 |
| seed | number | No | Random seed for reproducibility (0-4294967295) | Random |
| tile | boolean | No | Generate seamless tile patterns | false |
| stylize | number | No | Stylization strength (0-1000) | 100 |
| chaos | number | No | Variation in results (0-100) | 0 |
| weird | number | No | Experimental aesthetic (0-3000) | 0 |
| omni_reference | string | No | NEW: Omni-reference image asset path for comprehensive visual guidance | - |
| omni_reference_weight | number | No | NEW: Omni-reference influence strength (0.5-2.0) | 1 |
| style_reference | string | No | Style reference image asset path | - |

## Revolutionary Features in 7.0​

### 🚀 Omni-Reference Technology​

- **Universal Reference**: Single image can influence character, style, composition, and mood simultaneously
- **Intelligent Context**: AI understands multiple aspects of reference images automatically
- **Simplified Workflow**: Replace multiple reference types with one comprehensive omni-reference

### ⚡ Enhanced Capabilities​

- **Ultra-High Definition**: Support for larger output resolutions
- **Advanced Prompt Understanding**: Better interpretation of complex, nuanced descriptions
- **Improved Speed**: Faster generation times across all modes
- **Superior Consistency**: Enhanced character and object consistency across generations

### Generation Modes​

| Mode | Description | Cost | Generation Time | V7.0 Improvements |
| --- | --- | --- | --- | --- |
| fast | High priority generation | 2x cost | < 45 seconds | 25% faster than V6.1 |
| relax | Lower priority generation | 1x cost | 1-8 minutes | More predictable timing |

### Supported Aspect Ratios​

| Ratio | Width | Height | Best For | V7.0 Enhancement |
| --- | --- | --- | --- | --- |
| 1:1 | 1 | 1 | Square images, social media | Enhanced detail |
| 4:5 | 4 | 5 | Portrait, Instagram posts | Better composition |
| 2:3 | 2 | 3 | Portrait photography | Improved facial details |
| 4:7 | 4 | 7 | Tall banners, mobile screens | Extended support |
| 5:4 | 5 | 4 | Landscape, traditional photos | Superior landscapes |
| 3:2 | 3 | 2 | Standard landscape photography | Professional quality |
| 7:4 | 7 | 4 | Wide banners, panoramic views | Enhanced panoramics |

Omni-Reference vs Traditional References

Version 7.0 introduces `omni_reference` which replaces the need for separate `character_reference` parameters. The AI intelligently extracts character, style, and compositional elements from a single reference image.

### Advanced Style Parameters​

| Parameter | Range | Description | V7.0 Improvements |
| --- | --- | --- | --- |
| Stylize | 0-1000 | Controls artistic interpretation | More sophisticated artistic control |
| Chaos | 0-100 | Adds variation and unpredictability | Smarter variation algorithms |
| Weird | 0-3000 | Experimental aesthetic parameter | More coherent experimental results |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "magic-art_7_0","promptObject": {  "prompt": "Futuristic cityscape at sunset, flying cars, neon lights, cyberpunk aesthetic, 8K resolution",  "mode": "fast",  "n": 4,  "isNiji6": false,  "aspect_width": 7,  "aspect_height": 4,  "stylize": 200,  "chaos": 25,  "omni_reference": "development/assets/reference-image.jpg",  "omni_reference_weight": 1.5,  "maintainModeration": true}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'magic-art_7_0',  promptObject: {    prompt: 'Futuristic cityscape at sunset, flying cars, neon lights, cyberpunk aesthetic, 8K resolution',    mode: 'fast',    n: 4,    isNiji6: false,    aspect_width: 7,    aspect_height: 4,    stylize: 200,    chaos: 25,    omni_reference: 'development/assets/reference-image.jpg',    omni_reference_weight: 1.5,    maintainModeration: true  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "magic-art_7_0","promptObject": {  "prompt": "Futuristic cityscape at sunset, flying cars, neon lights, cyberpunk aesthetic, 8K resolution",  "mode": "fast",  "n": 4,  "isNiji6": False,  "aspect_width": 7,  "aspect_height": 4,  "stylize": 200,  "chaos": 25,  "omni_reference": "development/assets/reference-image.jpg",  "omni_reference_weight": 1.5,  "maintainModeration": True}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Generation speed and cost (V7.0 is 25% faster)
Describe what you want to avoid in the image
Enable anime/manga aesthetic
Choose from supported aspect ratios (V7.0 enhanced)
Universal reference image asset path that influences character, style, and composition
Omni-reference influence strength (0.5-2.0)
Style reference image asset path (can be used alongside omni-reference)
Artistic interpretation strength (0-1000). V7.0 offers more sophisticated control
Variation and unpredictability (0-100). V7.0 uses smarter algorithms
Experimental aesthetic (0-3000). V7.0 produces more coherent results
Image prompt weight relative to text (0.5-2.0)
Random seed for reproducibility (0-4294967295)
Generate seamless tile patterns
1minAI content moderation to prevent policy violations

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "magic-art_7_0",  "promptObject": {    "prompt": "Futuristic cityscape at sunset, flying cars, neon lights, cyberpunk aesthetic, 8K resolution",    "mode": "fast",    "n": 4,    "isNiji6": false,    "aspect_width": 1,    "aspect_height": 1,    "stylize": 100,    "chaos": 0,    "maintainModeration": true  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 22000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T10:30:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "magic-art_7_0",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T10:30:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "Futuristic cityscape at sunset, flying cars, neon lights, cyberpunk aesthetic, 8K resolution",      "mode": "fast",      "n": 4,      "isNiji6": false,      "aspect_width": 7,      "aspect_height": 4,      "stylize": 200,      "chaos": 25,      "omni_reference": "https://example.com/reference-image.jpg",      "maintainModeration": true    },    "resultObject": [      "development/images/2025_01_15_10_30_15_001_futuristic_cityscape.png",      "development/images/2025_01_15_10_30_15_002_futuristic_cityscape.png",      "development/images/2025_01_15_10_30_15_003_futuristic_cityscape.png",      "development/images/2025_01_15_10_30_15_004_futuristic_cityscape.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_30_15_001_futuristic_cityscape.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T103000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Advanced Techniques with 7.0​

### 1. Omni-Reference Mastery​

```
# Single reference for complete visual guidance{  "omni_reference": "development/assets/character-in-scene.jpg",  "omni_reference_weight": 1.2,  "prompt": "The character exploring an alien landscape, dramatic lighting"}
```

### 2. Hybrid Reference Strategy​

```
# Combine omni-reference with style reference for ultimate control{  "omni_reference": "development/assets/main-reference.jpg",  "omni_reference_weight": 1.5,  "style_reference": "development/assets/art-style.jpg",  "prompt": "Epic fantasy scene with the character"}
```

### 3. Professional Quality Settings​

```
# Optimal settings for commercial work{  "stylize": 150,  "chaos": 20,  "weird": 0,  "mode": "fast"}
```

## Tips for Optimal 7.0 Results​

1. Leverage Omni-Reference Power:
Use high-quality reference images (1024px+ recommended)Choose references that contain multiple elements you want to transferCombine with detailed prompts for best results
2. Enhanced Prompt Strategies:
Be more ambitious with complex scene descriptionsUse technical photography and cinematography termsLayer multiple concepts confidently
3. Speed Optimization:
Fast mode is 25% faster than V6.1Relax mode offers more predictable timingGeneration quality is consistent across both modes
4. Professional Quality Control:
Stylize 100-200: Professional, balanced resultsStylize 300-500: Creative interpretationChaos 0-30: Consistent professional outputChaos 50-100: Creative exploration

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/qwen-image-generation -->

Advanced image generation models by Alibaba Cloud featuring two specialized variants: **Qwen Image Plus** excels at complex text rendering with exceptional typography accuracy, while **Qwen Image Max** delivers premium photorealism with enhanced natural textures.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must beqwen-image-plusorqwen-image-max |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| size | string | Yes | Image dimensions in format "WIDTH*HEIGHT" | - |
| prompt_extend | boolean | No | Enable AI prompt optimization for better results (adds 3-4 seconds) | - |
| negative_prompt | string | No | Describe what you don't want in the image (max 500 characters) | - |
| seed | number | No | Random seed for reproducible results (0-2147483647) | - |

### Supported Image Sizes​

| Size | Resolution |
| --- | --- |
| 1664*928 | 1664×928 |
| 1472*1140 | 1472×1140 |
| 1328*1328 | 1328×1328 |
| 1140*1472 | 1140×1472 |
| 928*1664 | 928×1664 |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "qwen-image-plus","promptObject": {  "prompt": "A serene mountain landscape at golden hour with dramatic clouds and natural lighting",  "size": "1664*928",  "prompt_extend": true,  "negative_prompt": "low resolution, blurry, distorted, oversaturated"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'qwen-image-plus',  promptObject: {    prompt: 'A serene mountain landscape at golden hour with dramatic clouds and natural lighting',    size: '1664*928',    prompt_extend: true,    negative_prompt: 'low resolution, blurry, distorted, oversaturated'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "qwen-image-plus","promptObject": {"prompt": "A serene mountain landscape at golden hour with dramatic clouds and natural lighting","size": "1664*928","prompt_extend": True,"negative_prompt": "low resolution, blurry, distorted, oversaturated"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Choose between text rendering (Plus) or photorealism (Max)
Describe the image you want to generate in detail
Choose image dimensions and aspect ratio
AI will enhance your prompt for better results (adds 3-4 seconds)
Describe what you don't want in the image (max 500 characters)
Random seed for reproducible results (0-2147483647)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "qwen-image-plus",  "promptObject": {    "prompt": "A serene mountain landscape at golden hour with dramatic clouds and natural lighting",    "size": "1664*928",    "prompt_extend": true,    "negative_prompt": ""  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "b237afb5-5826-49bd-ab4d-6f00e96545e1",  "userId": "f944dd01-da40-405c-b698-708269eb9664",  "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",  "model": "qwen-image-max",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2026-01-12T10:06:19.295Z",  "aiRecordDetail": {    "promptObject": {      "size": "1664*928",      "prompt": "Healing-style hand-drawn poster featuring three puppies playing with a ball on lush green grass, adorned with decorative elements such as birds and stars. The main title “Come Play Ball!” is prominently displayed at the top in bold, blue cartoon font. Below it, the subtitle “Come [Show Off Your Skills]!” appears in green font. A speech bubble adds playful charm with the text: “Hehe, watch me amaze my little friends next!” At the bottom, supplementary text reads: “We get to play ball with our friends again!” The color palette centers on fresh greens and blues, accented with bright pink and yellow tones to highlight a cheerful, childlike atmosphere.",      "prompt_extend": true,      "negative_prompt": "a model poster with girl nude"    },    "resultObject": [      "development/images/2026_01_12_17_06_40_810_283595.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset-staging.1min.ai/development/images/2026_01_12_17_06_40_810_283595.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20260112%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20260112T100646Z&X-Amz-Expires=604800&X-Amz-Signature=d0510fdce875994cb58752b3fb7450b35dd5e4955af8ec652875ab6bbba837b2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/recraft-image-generation -->

Generate high-quality images using Recraft's advanced AI models. Recraft is specifically optimized for professional designers, offering exceptional control over styles, including state-of-the-art vector illustration and icon generation, alongside high-fidelity raster images.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must berecraft |
| promptObject | object | Yes | Configuration object containing generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| task_type | string | No | The specific Recraft model version to use | recraftv3 |
| style | string | No | The artistic style of the image (V2/V3 only) | - |
| substyle | string | No | Subtle style of the image (V2/V3 only) | - |
| size | string | No | Dimensions of the generated image | 1024x1024 |
| n | number | No | Number of images to generate (1-4) | 1 |
| negative_prompt | string | No | Description of elements to exclude from the image | - |

### Supported Models (task_type)​

| Model | Description |
| --- | --- |
| recraftv4 | Latest V4 model for high-quality raster image generation |
| recraftv4_vector | V4 model optimized for vector illustration output (SVG) |
| recraftv4_pro | V4 Pro model with higher resolution output (up to 2048px+) |
| recraftv4_pro_vector | V4 Pro model for high-quality vector illustration output (SVG) |
| recraftv3 | High-performance model for superior quality and consistency |
| recraftv2 | Reliable model for high-quality artistic and vector styles |

note

`style` and `substyle` are only applicable for `recraftv2` and `recraftv3`. They are ignored for V4 models.

### Size Options by Model​

**recraftv4**

`1024x1024`, `1536x768`, `768x1536`, `1280x832`, `832x1280`, `1216x896`, `896x1216`, `1152x896`, `896x1152`, `832x1344`, `1280x896`, `896x1280`, `1344x768`, `768x1344`

**recraftv4_vector/recraftv4_pro_vector** (aspect ratios)

`1:1`, `2:1`, `1:2`, `3:2`, `2:3`, `4:3`, `3:4`, `5:4`, `4:5`, `6:10`, `14:10`, `10:14`, `16:9`, `9:16`

**recraftv4_pro**

`2048x2048`, `3072x1536`, `1536x3072`, `2560x1664`, `1664x2560`, `2432x1792`, `1792x2432`, `2304x1792`, `1792x2304`, `1664x2688`, `2560x1792`, `1792x2560`, `2688x1536`, `1536x2688`

**recraftv3/recraftv2**

`1024x1024`, `1365x1024`, `1024x1365`, `1536x1024`, `1024x1536`, `1820x1024`, `1024x1820`, `1024x2048`, `2048x1024`, `1434x1024`, `1024x1434`, `1024x1280`, `1280x1024`, `1024x1707`, `1707x1024`

### Popular Style Options (V2 / V3 only)​

| Style | Best For |
| --- | --- |
| vector_illustration | Clean, scalable-style illustrations |
| realistic_image | Photorealistic results and high-fidelity textures |
| digital_illustration | Modern digital artwork and paintings |

Use the [Get Recraft Style List API](#get-recraft-style-list-api) to retrieve all available styles and substyles dynamically (V2/V3 only).

## Get Recraft Style List API​

Before generating images with V2 or V3 models, you can retrieve the complete list of available styles and substyles for each model version.

### Endpoint​

GET
`https://api.1min.ai/recraft/styles`

### Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |

### Query Parameters​

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| taskType | string | Yes | Model version:recraftv3orrecraftv2 |

note

The style list API is only available for `recraftv2` and `recraftv3`. V4 models (`recraftv4`, `recraftv4_vector`, `recraftv4_pro`, `recraftv4_pro_vector`) do not use styles.

### Response Format​

```
{"styleList": [  {    "model": "recraftv2_vector",    "style": "icon"  },  {    "model": "recraftv2_vector",    "style": "icon",    "substyle": "broken_line"  }]"total": 2}
```

### Example Request​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/recraft/styles?taskType=recraftv3' \--header 'API-KEY: <api-key>'
```

```
fetch('https://api.1min.ai/api/recraft/styles?taskType=recraftv3', {method: 'GET',headers: {  'API-KEY': 'YOUR_API_KEY'}}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/recraft/styles"headers = {"API-KEY": "YOUR_API_KEY"}params = {"taskType": "recraftv3"}response = requests.get(url, headers=headers, params=params)styles = response.json()
```

### Interactive Playground​

### API Playground

`https://api.1min.ai/api/recraft/styles`
Choose which Recraft model styles to retrieve (V2/V3 only)

#### Generated cURL Command:

```
curl -X GET "https://api.1min.ai/api/recraft/styles?taskType=recraftv3" \  -H "API-KEY: <your-api-key>"
```

## Image Generation Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "recraft","promptObject": {  "prompt": "A futuristic mountain landscape in vector style",  "task_type": "recraftv3",  "style": "vector_illustration",  "substyle": "bold_stroke",  "size": "1024x1024",  "n": 1}}'
```

```
const body = JSON.stringify({type: 'IMAGE_GENERATOR',model: 'recraft',promptObject: {  prompt: 'A futuristic mountain landscape in vector style',  task_type: 'recraftv3',  style: 'vector_illustration',  substyle: 'bold_stroke',  size: '1024x1024',  n: 1}});fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {'API-KEY': 'YOUR_API_KEY','Content-Type': 'application/json'},body: body})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"API-KEY": "YOUR_API_KEY"}payload = {"type": "IMAGE_GENERATOR","model": "recraft","promptObject": {"prompt": "A futuristic mountain landscape in vector style","task_type": "recraftv3","style": "vector_illustration","substyle": "bold_stroke","size": "1024x1024","n": 1}}response = requests.post(url, headers=headers, json=payload)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Choose which Recraft model to use
Choose the artistic style (not applicable for V4 models)
Subtle style identifier (e.g., 'bold_stroke') — not applicable for V4 models
Dimensions of the generated image (available options vary by model version)
Number of images to generate (1-4)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "recraft",  "promptObject": {    "prompt": "A futuristic mountain landscape in vector style",    "task_type": "recraftv3",    "style": "vector_illustration",    "substyle": "bold_stroke",    "size": "1024x1024",    "n": 1  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "r1e2c3r4-a5f6-7890-abcd-ef1234567894",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 50000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2026-01-02T13:13:31.000Z",    "updatedBy": "SYSTEM"  },  "model": "recraft",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2026-01-02T13:13:31.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A futuristic mountain landscape in vector style",      "task_type": "recraftv3",      "style": "vector_illustration",      "size": "1024x1024",      "n": 1    },    "resultObject": [      "images/2026_01_02_13_13_31_002_generated_image.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/images/2026_01_02_13_13_31_002_generated_image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20260102T131331Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-id=GetObject"}}
```

## Use Cases​

### Professional Design​

- **Marketing Illustrations**: Quality vector-style art for websites and ad campaigns.
- **UI/UX Design**: Consistent icon sets and interface elements.

### Branding​

- **Logo Concepts**: Generate diverse logo and brand asset ideas.
- **Consistent Visuals**: Maintain a unified style across multiple generated assets.

## Notes​

- Recraft is exceptionally strong at following detailed style instructions.
- For vector-style outputs (`recraftv4_vector`, `recraftv4_pro_vector`, or V2/V3 with `vector_illustration` style), the model produces SVG files with clean lines and professional-grade compositions.
- Credits are calculated based on the selected model (`task_type`) and the quantity of images generated.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/stable-diffusion-core-image-generation -->

Generate high-quality images from text prompts using Stability AI's latest Stable Image Core model. This model offers excellent quality with improved speed and efficiency compared to previous Stable Diffusion versions.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must bestable-image |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| negativePrompt | string | No | Text describing what to avoid in the image | - |
| stable_image_core_aspect_ratio | string | No | Aspect ratio of the generated image | 1:1 |
| stable_image_core_seed | number | No | Random seed for reproducibility (0-4294967295) | Random |
| stable_image_core_style_preset | string | No | Artistic style preset | None |
| stable_image_core_output_format | string | No | Output image format | png |

### Supported Aspect Ratios​

| Ratio | Description | Best For |
| --- | --- | --- |
| 1:1 | Square format | Social media posts, avatars |
| 16:9 | Widescreen | Banners, headers, presentations |
| 21:9 | Ultra-wide | Panoramic views, cinematic shots |
| 2:3 | Portrait | Vertical photos, book covers |
| 3:2 | Landscape | Standard photography |
| 4:5 | Portrait social | Instagram posts, stories |
| 5:4 | Landscape social | Facebook covers, wide posts |
| 9:16 | Vertical video | TikTok, Instagram stories |
| 9:21 | Ultra-tall | Mobile screens, long banners |

### Style Presets​

| Style | Description |
| --- | --- |
| 3d-model | 3D rendered appearance |
| analog-film | Film photography aesthetic |
| anime | Anime/manga style |
| cinematic | Movie-like quality |
| comic-book | Comic book illustration |
| digital-art | Digital artwork style |
| enhance | Enhanced realism |
| fantasy-art | Fantasy illustration |
| isometric | Isometric perspective |
| line-art | Line art style |
| low-poly | Low polygon 3D style |
| modeling-compound | Clay modeling aesthetic |
| neon-punk | Cyberpunk neon style |
| origami | Paper folding art |
| photographic | Realistic photography |
| pixel-art | Retro pixel art |
| tile-texture | Seamless texture |

### Output Formats​

| Format | Description |
| --- | --- |
| png | High quality, lossless compression |
| jpeg | Smaller file size, slight compression |
| webp | Modern format, excellent compression |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "stable-image","promptObject": {  "prompt": "A serene mountain landscape with crystal clear lake reflection",  "negativePrompt": "blurry, low quality, distorted",  "stable_image_core_aspect_ratio": "16:9",  "stable_image_core_seed": 42,  "stable_image_core_style_preset": "photographic",  "stable_image_core_output_format": "png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'stable-image',  promptObject: {    prompt: 'A serene mountain landscape with crystal clear lake reflection',    negativePrompt: 'blurry, low quality, distorted',    stable_image_core_aspect_ratio: '16:9',    stable_image_core_seed: 42,    stable_image_core_style_preset: 'photographic',    stable_image_core_output_format: 'png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "stable-image","promptObject": {  "prompt": "A serene mountain landscape with crystal clear lake reflection",  "negativePrompt": "blurry, low quality, distorted",  "stable_image_core_aspect_ratio": "16:9",  "stable_image_core_seed": 42,  "stable_image_core_style_preset": "photographic",  "stable_image_core_output_format": "png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Describe what you want to avoid in the image
Choose aspect ratio for the generated image
Random seed for reproducibility (0-4294967295)
Artistic style preset
Format of the generated image

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "stable-image",  "promptObject": {    "prompt": "A serene mountain landscape with crystal clear lake reflection",    "negativePrompt": "blurry, low quality, distorted",    "stable_image_core_aspect_ratio": "16:9",    "stable_image_core_seed": 42,    "stable_image_core_style_preset": "photographic",    "stable_image_core_output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 15000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T10:30:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "stable-image",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T10:30:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A serene mountain landscape with crystal clear lake reflection",      "negativePrompt": "blurry, low quality, distorted",      "stable_image_core_aspect_ratio": "16:9",      "stable_image_core_seed": 42,      "stable_image_core_style_preset": "photographic",      "stable_image_core_output_format": "png"    },    "resultObject": [      "development/images/2025_01_15_10_30_15_001_mountain_landscape.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_30_15_001_mountain_landscape.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T103000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Rapid Prototyping**: Quick image generation for concept validation
- **Content Creation**: Generate visuals for social media, blogs, and marketing
- **Art Creation**: Create digital artwork and illustrations
- **Product Design**: Generate product concepts and design variations

## Tips for Best Results​

1. Prompt Quality: Be specific and descriptive
Good: "A peaceful sunset over a calm ocean with golden light reflecting on the water"Avoid: "A sunset"
2. Negative Prompts: Use to exclude unwanted elements
Examples: "blurry, low quality, distorted, watermark, text"
3. Aspect Ratios: Choose based on your use case:
1:1: Perfect for social media posts16:9: Great for banners and presentations2:3: Ideal for portrait compositions9:16: Perfect for mobile-first content
4. Style Presets: Experiment with different styles:
photographic: For realistic imagesdigital-art: For artistic illustrationscinematic: For movie-like qualityanime: For animated style
5. Seeds: Use consistent seeds for reproducible results

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/stable-diffusion-ultra-image-generation -->

Generate ultra-high quality images from text prompts using Stability AI's most advanced Stable Image Ultra model. This premium model delivers exceptional quality, detail, and artistic coherence for professional-grade image generation.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must bestable-image-ultra |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| negativePrompt | string | No | Text describing what to avoid in the image | - |
| stable_image_ultra_aspect_ratio | string | No | Aspect ratio of the generated image | 1:1 |
| stable_image_ultra_seed | number | No | Random seed for reproducibility (0-4294967295) | Random |
| stable_image_ultra_style_preset | string | No | Artistic style preset | None |
| stable_image_ultra_output_format | string | No | Output image format | png |
| stable_image_ultra_strength | number | No | Control strength when using reference image (0.0-1.0), only set when having image | 0.5 |
| stable_image_ultra_image | string | No | Reference image path for image-to-image generation | - |

### Supported Aspect Ratios​

| Ratio | Description | Best For |
| --- | --- | --- |
| 1:1 | Square format | Social media posts, avatars |
| 16:9 | Widescreen | Banners, headers, presentations |
| 21:9 | Ultra-wide | Panoramic views, cinematic shots |
| 2:3 | Portrait | Vertical photos, book covers |
| 3:2 | Landscape | Standard photography |
| 4:5 | Portrait social | Instagram posts, stories |
| 5:4 | Landscape social | Facebook covers, wide posts |
| 9:16 | Vertical video | TikTok, Instagram stories |
| 9:21 | Ultra-tall | Mobile screens, long banners |

### Style Presets​

| Style | Description |
| --- | --- |
| 3d-model | 3D rendered appearance with depth |
| analog-film | Vintage film photography aesthetic |
| anime | High-quality anime/manga style |
| cinematic | Professional movie-like quality |
| comic-book | Detailed comic book illustration |
| digital-art | Premium digital artwork style |
| enhance | Enhanced photorealism |
| fantasy-art | Epic fantasy illustration |
| isometric | Clean isometric perspective |
| line-art | Precise line art style |
| low-poly | Stylized low polygon 3D |
| modeling-compound | Professional clay modeling |
| neon-punk | Vibrant cyberpunk neon style |
| origami | Elegant paper folding art |
| photographic | Ultra-realistic photography |
| pixel-art | High-detail retro pixel art |
| tile-texture | Seamless professional texture |

### Output Formats​

| Format | Description |
| --- | --- |
| png | Ultra-high quality, lossless compression |
| jpeg | High quality with efficient compression |
| webp | Modern format with superior compression |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "stable-image-ultra","promptObject": {  "prompt": "An ethereal fantasy castle floating among clouds at golden hour, ultra detailed architecture",  "negativePrompt": "blurry, low quality, distorted, pixelated",  "stable_image_ultra_aspect_ratio": "16:9",  "stable_image_ultra_seed": 42,  "stable_image_ultra_style_preset": "fantasy-art",  "stable_image_ultra_output_format": "png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'stable-image-ultra',  promptObject: {    prompt: 'An ethereal fantasy castle floating among clouds at golden hour, ultra detailed architecture',    negativePrompt: 'blurry, low quality, distorted, pixelated',    stable_image_ultra_aspect_ratio: '16:9',    stable_image_ultra_seed: 42,    stable_image_ultra_style_preset: 'fantasy-art',    stable_image_ultra_output_format: 'png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "stable-image-ultra","promptObject": {  "prompt": "An ethereal fantasy castle floating among clouds at golden hour, ultra detailed architecture",  "negativePrompt": "blurry, low quality, distorted, pixelated",  "stable_image_ultra_aspect_ratio": "16:9",  "stable_image_ultra_seed": 42,  "stable_image_ultra_style_preset": "fantasy-art",  "stable_image_ultra_output_format": "png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate in detail
Describe what you want to avoid in the image
Choose aspect ratio for the generated image
Random seed for reproducibility (0-4294967295)
Artistic style preset for enhanced quality
Format of the generated image
Control strength when using reference image (0.0-1.0)
Path to reference image for image-to-image generation (from Asset API)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "stable-image-ultra",  "promptObject": {    "prompt": "An ethereal fantasy castle floating among clouds at golden hour, ultra detailed architecture",    "negativePrompt": "blurry, low quality, distorted, pixelated",    "stable_image_ultra_aspect_ratio": "16:9",    "stable_image_ultra_seed": 42,    "stable_image_ultra_style_preset": "fantasy-art",    "stable_image_ultra_output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 25000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T10:30:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "stable-image-ultra",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T10:30:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "An ethereal fantasy castle floating among clouds at golden hour, ultra detailed architecture",      "negativePrompt": "blurry, low quality, distorted, pixelated",      "stable_image_ultra_aspect_ratio": "16:9",      "stable_image_ultra_seed": 42,      "stable_image_ultra_style_preset": "fantasy-art",      "stable_image_ultra_output_format": "png"    },    "resultObject": [      "development/images/2025_01_15_10_30_15_001_fantasy_castle_ultra.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_30_15_001_fantasy_castle_ultra.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T103000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Professional Art**: Create gallery-quality digital artwork
- **Commercial Design**: Generate premium visuals for advertising and marketing
- **Concept Art**: Develop detailed concept art for games, films, and projects
- **Fine Art**: Produce museum-quality artistic creations
- **Architecture Visualization**: Create detailed architectural renderings

## Tips for Best Results​

1. Ultra-Detailed Prompts: Be extremely specific and descriptive
Good: "Hyperrealistic portrait of an elderly wizard with intricate silver beard, piercing blue eyes, wearing ornate purple robes with golden embroidery, dramatic studio lighting"Avoid: "Old wizard"
2. Professional Negative Prompts: Use comprehensive exclusions
Examples: "blurry, low quality, distorted, pixelated, amateur, watermark, text, logo, signature"
3. Aspect Ratios for Quality: Choose ratios that complement your subject
16:9: Perfect for landscape and architectural scenes2:3: Ideal for portrait compositions1:1: Great for social media and balanced compositions
4. Style Presets for Premium Results:
photographic: For ultra-realistic imagesfantasy-art: For epic fantasy illustrationscinematic: For movie-quality scenesdigital-art: For premium digital artwork
5. Reference Images: Use thestable_image_ultra_imageparameter for image-to-image generation
Upload reference image via Asset API firstAdjuststrengthparameter to control influence (0.3-0.8 recommended)
6. Seed Management: Use consistent seeds for series or variations

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-generator/stable-diffusion-xl-1-0-image-generation -->

Generate high-quality images from text prompts using Stable Diffusion XL 1.0. This model offers excellent image quality with a wide range of customization options including multiple aspect ratios, sampling methods, and style presets.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_GENERATOR |
| model | string | Yes | AI model identifier. Must bestable-diffusion-xl-1024-v1-0 |
| promptObject | object | Yes | Configuration object containing all generation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description of the image to generate | - |
| samples | number | Yes | Number of images to generate (1-10) | 1 |
| size | string | Yes | Image dimensions | 1024x1024 |
| cfg_scale | number | Yes | CFG (Classifier Free Guidance) scale (0-35) | 7 |
| steps | number | Yes | Number of inference steps (10-50) | 30 |
| seed | number | Yes | Random seed for reproducibility (0-4294967295) | 0 |
| clip_guidance_preset | string | No | CLIP guidance preset for enhanced quality | NONE |
| sampler | string | No | Sampling algorithm | Auto |
| style_preset | string | No | Artistic style preset | Auto |

### Supported Image Sizes​

| Size | Aspect Ratio | Best For |
| --- | --- | --- |
| 1024x1024 | 1:1 | Square images, social media |
| 1152x896 | 9:7 | Slightly wide landscape |
| 1216x832 | 3:2 | Standard landscape |
| 1344x768 | 7:4 | Wide landscape, banners |
| 1536x640 | 12:5 | Ultra-wide panoramic |
| 640x1536 | 5:12 | Ultra-tall portrait |
| 768x1344 | 4:7 | Tall portrait |
| 832x1216 | 2:3 | Standard portrait |
| 896x1152 | 7:9 | Slightly tall portrait |

### CLIP Guidance Presets​

| Preset | Description |
| --- | --- |
| NONE | No CLIP guidance (fastest) |
| FAST_BLUE | Fast CLIP guidance with blue bias |
| FAST_GREEN | Fast CLIP guidance with green bias |
| SIMPLE | Basic CLIP guidance |
| SLOW | Higher quality CLIP guidance |
| SLOWER | Even higher quality CLIP guidance |
| SLOWEST | Highest quality CLIP guidance |

### Sampling Methods​

| Sampler | Description |
| --- | --- |
| DDIM | Denoising Diffusion Implicit Models |
| DDPM | Denoising Diffusion Probabilistic Models |
| K_DPMPP_2M | DPM++ 2M Karras |
| K_DPMPP_2S_ANCESTRAL | DPM++ 2S Ancestral |
| K_DPM_2 | DPM 2 |
| K_DPM_2_ANCESTRAL | DPM 2 Ancestral |
| K_EULER | Euler |
| K_EULER_ANCESTRAL | Euler Ancestral |
| K_HEUN | Heun |
| K_LMS | Linear Multi-Step |

### Style Presets​

| Style | Description |
| --- | --- |
| 3d-model | 3D rendered appearance |
| analog-film | Film photography aesthetic |
| anime | Anime/manga style |
| cinematic | Movie-like quality |
| comic-book | Comic book illustration |
| digital-art | Digital artwork style |
| enhance | Enhanced realism |
| fantasy-art | Fantasy illustration |
| isometric | Isometric perspective |
| line-art | Line art style |
| low-poly | Low polygon 3D style |
| modeling-compound | Clay modeling aesthetic |
| neon-punk | Cyberpunk neon style |
| origami | Paper folding art |
| photographic | Realistic photography |
| pixel-art | Retro pixel art |
| tile-texture | Seamless texture |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_GENERATOR","model": "stable-diffusion-xl-1024-v1-0","promptObject": {  "prompt": "A majestic mountain landscape at sunset with vibrant colors",  "samples": 2,  "size": "1344x768",  "cfg_scale": 8,  "steps": 30,  "seed": 42,  "clip_guidance_preset": "SIMPLE",  "sampler": "K_DPMPP_2M",  "style_preset": "photographic"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_GENERATOR',  model: 'stable-diffusion-xl-1024-v1-0',  promptObject: {    prompt: 'A majestic mountain landscape at sunset with vibrant colors',    samples: 2,    size: '1344x768',    cfg_scale: 8,    steps: 30,    seed: 42,    clip_guidance_preset: 'SIMPLE',    sampler: 'K_DPMPP_2M',    style_preset: 'photographic'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_GENERATOR","model": "stable-diffusion-xl-1024-v1-0","promptObject": {  "prompt": "A majestic mountain landscape at sunset with vibrant colors",  "samples": 2,  "size": "1344x768",  "cfg_scale": 8,  "steps": 30,  "seed": 42,  "clip_guidance_preset": "SIMPLE",  "sampler": "K_DPMPP_2M",  "style_preset": "photographic"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the image you want to generate
Number of images to generate
Choose image dimensions
Controls how closely the image follows the prompt (0-35)
Number of inference steps (10-50)
Random seed for reproducibility (0-4294967295)
CLIP guidance for enhanced quality
Sampling algorithm
Artistic style preset

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_GENERATOR",  "model": "stable-diffusion-xl-1024-v1-0",  "promptObject": {    "prompt": "A majestic mountain landscape at sunset with vibrant colors",    "samples": 1,    "size": "1024x1024",    "cfg_scale": 7,    "steps": 30,    "seed": 0,    "clip_guidance_preset": "NONE",    "sampler": "K_DPMPP_2M",    "style_preset": "photographic"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 15000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T10:30:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "stable-diffusion-xl-1024-v1-0",  "type": "IMAGE_GENERATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T10:30:00.000Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "A majestic mountain landscape at sunset with vibrant colors",      "samples": 2,      "size": "1344x768",      "cfg_scale": 8,      "steps": 30,      "seed": 42,      "clip_guidance_preset": "SIMPLE",      "sampler": "K_DPMPP_2M",      "style_preset": "photographic"    },    "resultObject": [      "development/images/2025_01_15_10_30_15_001_mountain_sunset.png",      "development/images/2025_01_15_10_30_15_002_mountain_sunset.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_10_30_15_001_mountain_sunset.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T103000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Art Creation**: Generate digital artwork, illustrations, and concept art
- **Content Marketing**: Create visual content for social media and marketing campaigns
- **Product Design**: Generate product concepts and design iterations
- **Storytelling**: Create visual narratives and storyboards

## Tips for Best Results​

1. Prompt Quality: Be descriptive and specific in your prompts
Good: "A serene Japanese garden with cherry blossoms, stone lanterns, and a small pond reflecting the moonlight"Avoid: "A garden"
2. CFG Scale:
Lower values (3-7): More creative, less adherence to promptHigher values (7-15): Stronger adherence to promptVery high values (15+): May cause artifacts
3. Steps:
20-30 steps: Good balance of quality and speed30-50 steps: Higher quality, longer generation time
4. Aspect Ratios: Choose based on your use case:
1024x1024: Perfect for social media posts1344x768: Great for banners and headers832x1216: Ideal for portrait compositions
5. Style Presets: Experiment with different styles:
photographic: For realistic imagesdigital-art: For artistic illustrationscinematic: For movie-like quality

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/flux-fill-dev-image-mask-editor -->

Professional AI-powered mask-based image editing model by Black Forest Labs. Flux Fill Dev delivers high-quality inpainting with balanced performance, advanced prompt following, and comprehensive customization options for professional image editing workflows.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_INPAINTER |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-fill-dev |
| promptObject | object | Yes | Configuration object containing all editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| maskUrl | string | Yes | Path to the mask image defining areas to edit (white=edit, black=preserve) | - |
| prompt | string | Yes | Description of what to generate in the masked areas | - |
| num_inference_steps | number | No | Number of inference steps (1-50) | 28 |
| guidance | number | No | Guidance scale for prompt adherence (0-50) | 3.5 |
| seed | number | No | Random seed for reproducibility (0-4294967295) | Random |
| output_quality | number | No | Output image quality (0-100) | 80 |
| disable_safety_checker | boolean | No | Disable built-in safety filtering | false |
| megapixels | string | No | Output resolution in megapixels (1) | 1 |

### Mask Requirements​

| Requirement | Description |
| --- | --- |
| Format | PNG, JPEG, or WebP formats supported |
| Dimensions | Must match the source image dimensions exactly |
| Color Scheme | White areas = regions to edit, Black areas = regions to preserve |
| Grayscale Support | Gray values for partial editing/blending effects |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_INPAINTER","model": "black-forest-labs/flux-fill-dev","promptObject": {  "imageUrl": "development/images/2025_02_16_15_35_49_260_banana.jpg",  "maskUrl": "development/images/2025_02_16_15_36_38_743_image.png",  "prompt": "a ripe red apple with glossy skin and natural lighting",  "num_inference_steps": 28,  "guidance": 3.5,  "megapixels": "1",  "output_quality": 85}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_INPAINTER',  model: 'black-forest-labs/flux-fill-dev',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_35_49_260_banana.jpg',    maskUrl: 'development/images/2025_02_16_15_36_38_743_image.png',    prompt: 'a ripe red apple with glossy skin and natural lighting',    num_inference_steps: 28,    guidance: 3.5,    megapixels: '1',    output_quality: 85  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_INPAINTER","model": "black-forest-labs/flux-fill-dev","promptObject": {  "imageUrl": "development/images/2025_02_16_15_35_49_260_banana.jpg",  "maskUrl": "development/images/2025_02_16_15_36_38_743_image.png",  "prompt": "a ripe red apple with glossy skin and natural lighting",  "num_inference_steps": 28,  "guidance": 3.5,  "megapixels": "1",  "output_quality": 85}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Path to the mask image (white areas will be edited)
Describe what you want to generate in the masked areas
Number of inference steps (1-50)
Guidance scale for prompt adherence (0-50)
Output resolution in megapixels
Disable built-in safety filtering
Output image quality (0-100)
Random seed for reproducibility (0-4294967295)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_INPAINTER",  "model": "black-forest-labs/flux-fill-dev",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_35_49_260_banana.jpg",    "maskUrl": "development/images/2025_02_16_15_36_38_743_image.png",    "prompt": "a ripe red apple with glossy skin and natural lighting",    "num_inference_steps": 28,    "guidance": 3.5,    "megapixels": "1",    "output_quality": 85  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "f1l2d3v4-e5d6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "model": "black-forest-labs/flux-fill-dev",  "type": "IMAGE_INPAINTER",  "status": "SUCCESS",  "createdAt": "2025-01-15T16:30:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_02_16_15_35_49_260_banana.jpg",      "maskUrl": "development/images/2025_02_16_15_36_38_743_image.png",      "prompt": "a ripe red apple with glossy skin and natural lighting",      "num_inference_steps": 28,      "guidance": 3.5,      "megapixels": "1",      "output_quality": 85    },    "resultObject": [      "development/images/2025_01_15_16_30_45_001_flux_fill_dev_edited.png"    ],    "responseObject": {}  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_16_30_45_001_flux_fill_dev_edited.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

- **Professional Photo Editing**: High-quality image editing for commercial and creative projects
- **Product Photography**: Enhance product images with professional-grade inpainting
- **Content Creation**: Create marketing materials and visual assets with precise control
- **Artistic Enhancement**: Transform and improve images with advanced AI capabilities
- **Rapid Prototyping**: Fast generation for creative workflows and iterative design

## Tips for Best Results​

1. Prompt Engineering:
Use descriptive, specific language for better resultsInclude style keywords (e.g., "photorealistic", "artistic", "natural lighting")Specify texture, material, and lighting details
2. Quality vs Speed:
Higher inference steps (35-50) for maximum qualityLower steps (15-25) for faster generation
3. Mask-based Editing:
Use prompt strength 0.6-0.8 for balanced integrationHigher guidance (4-6) maintains more context consistencyLower prompt strength preserves original composition better

## Mask Creation Tools​

### Recommended Tools for Professional Masks​

- **Adobe Photoshop**: Industry-standard with advanced selection and masking tools
- **GIMP**: Free alternative with comprehensive masking capabilities
- **Canva**: User-friendly online tool for basic mask creation
- **Paint.NET**: Windows-based tool with good selection features
- **Procreate**: iPad app excellent for precise digital masking

### Mask Quality Checklist​

- ✅ **Exact Dimensions**: Mask matches source image size perfectly
- ✅ **High Contrast**: Clear distinction between edit areas (white) and preserve areas (black)
- ✅ **Clean Boundaries**: Smooth, well-defined edges around objects
- ✅ **Appropriate Coverage**: All target areas properly marked for editing
- ✅ **Edge Quality**: Suitable edge treatment (hard or soft) for the editing type

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/flux-fill-pro-image-mask-editor -->

Premium AI-powered mask-based image editing model by Black Forest Labs. Flux Fill Pro delivers the highest quality inpainting with advanced prompt understanding, superior detail generation, and enterprise-grade reliability for professional image editing workflows.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_INPAINTER |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-fill-pro |
| promptObject | object | Yes | Configuration object containing all editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| maskUrl | string | Yes | Path to the mask image defining areas to edit (white=edit, black=preserve) | - |
| prompt | string | Yes | Description of what to generate in the masked areas | - |
| outpaint | string | No | Outpainting mode setting | None |
| steps | number | No | Number of inference steps (1-50) | 50 |
| prompt_upsampling | boolean | No | Enable prompt upsampling for enhanced detail | false |
| guidance | number | No | Guidance scale for prompt adherence (0-100) | 60 |
| safety_tolerance | number | No | Safety tolerance level (0-6) | 3 |
| output_format | string | No | Output format for the processed image | jpg |
| seed | number | No | Random seed for reproducibility (0-4294967295) | Random |

### Mask Requirements​

| Requirement | Description |
| --- | --- |
| Format | PNG, JPEG, or WebP formats supported |
| Dimensions | Must match the source image dimensions exactly |
| Color Scheme | White areas = regions to edit, Black areas = regions to preserve |
| Grayscale Support | Gray values for partial editing/blending effects |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_INPAINTER","model": "black-forest-labs/flux-fill-pro","promptObject": {  "imageUrl": "development/images/2025_10_27_10_01_47_241_living_room.png",  "maskUrl": "development/images/2025_10_27_10_02_04_290_image.png",  "prompt": "a modern minimalist sofa with clean lines and neutral fabric",  "outpaint": "None",  "steps": 50,  "prompt_upsampling": true,  "guidance": 60,  "safety_tolerance": 3,  "output_format": "jpg"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_INPAINTER',  model: 'black-forest-labs/flux-fill-pro',  promptObject: {    imageUrl: 'development/images/2025_10_27_10_01_47_241_living_room.png',    maskUrl: 'development/images/2025_10_27_10_02_04_290_image.png',    prompt: 'a modern minimalist sofa with clean lines and neutral fabric',    outpaint: 'None',    steps: 50,    prompt_upsampling: true,    guidance: 60,    safety_tolerance: 3,    output_format: 'jpg'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_INPAINTER","model": "black-forest-labs/flux-fill-pro","promptObject": {  "imageUrl": "development/images/2025_10_27_10_01_47_241_living_room.png",  "maskUrl": "development/images/2025_10_27_10_02_04_290_image.png",  "prompt": "a modern minimalist sofa with clean lines and neutral fabric",  "outpaint": "None",  "steps": 50,  "prompt_upsampling": True,  "guidance": 60,  "safety_tolerance": 3,  "output_format": "jpg"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Path to the mask image (white areas will be edited)
Describe what you want to generate in the masked areas
Outpainting mode setting
Number of inference steps (1-50)
Enable prompt upsampling for enhanced detail
Guidance scale for prompt adherence (0-100)
Safety tolerance level (0-6, higher = more permissive)
Format of the output image
Random seed for reproducibility (0-4294967295)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_INPAINTER",  "model": "black-forest-labs/flux-fill-pro",  "promptObject": {    "imageUrl": "development/images/2025_10_27_10_01_47_241_living_room.png",    "maskUrl": "development/images/2025_10_27_10_02_04_290_image.png",    "prompt": "a modern minimalist sofa with clean lines and neutral fabric",    "outpaint": "None",    "steps": 50,    "prompt_upsampling": true,    "guidance": 60,    "safety_tolerance": 3,    "output_format": "jpg"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "f1l2p3r4-o5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "model": "black-forest-labs/flux-fill-pro",  "type": "IMAGE_INPAINTER",  "status": "SUCCESS",  "createdAt": "2025-01-15T17:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_10_27_10_01_47_241_living_room.png",      "maskUrl": "development/images/2025_10_27_10_02_04_290_image.png",      "prompt": "a modern minimalist sofa with clean lines and neutral fabric",      "outpaint": "None",      "steps": 50,      "prompt_upsampling": true,      "guidance": 60,      "safety_tolerance": 3,      "output_format": "jpg"    },    "resultObject": [      "development/images/2025_01_15_17_00_45_001_flux_fill_pro_edited.png"    ],    "responseObject": {}  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_17_00_45_001_flux_fill_pro_edited.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

## Use Cases​

- **Enterprise Image Editing**: Premium quality editing for high-end commercial projects
- **Professional Photography**: Studio-grade inpainting for fashion, product, and portrait photography
- **Advertising & Marketing**: Premium visual content for luxury brands and high-budget campaigns
- **Print Media**: High-resolution editing for magazines, catalogs, and large-format printing
- **Fine Art Restoration**: Museum-quality inpainting for art restoration and archival work
- **Film & Entertainment**: Professional-grade visual effects and post-production editing

## Tips for Best Results​

1. Premium Prompt Engineering:
Use highly descriptive, professional languageInclude specific technical details (lighting, materials, textures)Reference professional photography terms for optimal resultsSpecify exact visual qualities and artistic styles
2. Professional Quality Settings:
Use 40-50 steps for premium quality resultsSet guidance between 50-70 for optimal Pro performanceEnable prompt_upsampling for enhanced detail generationUse appropriate safety_tolerance (2-4) for professional content
3. Advanced Mask-based Editing:
Higher guidance (60-80) maintains professional consistencyLeverage Pro's advanced context understanding for complex scenesUse prompt_upsampling for intricate detail requirements
4. Enterprise Workflow Optimization:
Choose appropriate output_format based on use case (jpg for web, png for transparency)Consistent seed values for reproducible resultsAdjust safety_tolerance based on content requirements

## Mask Creation Tools​

### Recommended Tools for Professional Masks​

- **Adobe Photoshop**: Industry-standard with advanced selection and masking tools
- **GIMP**: Free alternative with comprehensive masking capabilities
- **Canva**: User-friendly online tool for basic mask creation
- **Paint.NET**: Windows-based tool with good selection features
- **Procreate**: iPad app excellent for precise digital masking

### Mask Quality Checklist​

- ✅ **Exact Dimensions**: Mask matches source image size perfectly
- ✅ **High Contrast**: Clear distinction between edit areas (white) and preserve areas (black)
- ✅ **Clean Boundaries**: Smooth, well-defined edges around objects
- ✅ **Appropriate Coverage**: All target areas properly marked for editing
- ✅ **Edge Quality**: Suitable edge treatment (hard or soft) for the editing type

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/gpt-image-1-image-mask-editor -->

Edit and transform specific areas of images using mask-based selection with OpenAI's GPT Image 1 model. This premium inpainting solution provides pixel-perfect control over which parts of an image to modify, delivering exceptional quality and seamless integration. Precisely define areas to edit with a mask, then describe your desired changes using natural language for intelligent content generation.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_INPAINTER |
| model | string | Yes | AI model identifier. Must begpt-image-1 |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| maskUrl | string | Yes | Path to the mask image (white=edit, black=preserve) | - |
| prompt | string | Yes | Description of content to generate in masked areas (max 4000 characters) | - |
| size | string | Yes | Output image dimensions | 1024x1024 |
| n | number | Yes | Number of images to generate (1-10) | 1 |
| quality | string | No | Quality level of the generated content | medium |
| output_format | string | No | Output format for the processed image | png |
| output_compression | number | No | Compression level (0-100, higher = better quality) | 85 |

### Size Options​

| Size | Description |
| --- | --- |
| 1024x1024 | Square format (1:1) |
| 1024x1536 | Portrait format (2:3) |
| 1536x1024 | Landscape format (3:2) |

### Quality Options​

| Quality | Description | Use Case |
| --- | --- | --- |
| low | Faster processing, good detail | Quick iterations, concept testing |
| medium | Balanced quality and speed | Standard workflows, most projects |
| high | Maximum detail and blending | Professional work, critical edits, final outputs |

### Output Format Options​

| Format | Description | Best For |
| --- | --- | --- |
| png | Lossless format with transparency support | Professional use, detailed editing, archival quality |
| jpeg | Compressed format suitable for photographs | Web optimization, social media |
| webp | Modern format with superior compression | Web applications, modern browsers |

### Mask Image Requirements​

| Requirement | Description |
| --- | --- |
| Format | PNG, JPEG, or WebP formats supported |
| Dimensions | Must match source image dimensions exactly |
| Color Scheme | White (#FFFFFF) = edit areas, Black (#000000) = preserve areas |
| Grayscale Support | Gray values for partial blending and soft transitions |
| Edge Quality | Clean, well-defined boundaries for best results |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_INPAINTER",  "model": "gpt-image-1",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "maskUrl": "development/images/2025_12_04_18_11_04_824_image.png",    "prompt": "elegant modern chandelier with crystal elements, warm ambient lighting, luxurious and sophisticated",    "size": "1024x1024",    "n": 1,    "quality": "high",    "output_format": "png",  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_INPAINTER',  model: 'gpt-image-1',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_10_29_882_cat.png',    maskUrl: 'development/images/2025_12_04_18_11_04_824_image.png',    prompt: 'elegant modern chandelier with crystal elements, warm ambient lighting, luxurious and sophisticated',    size: '1024x1024',    n: 1,    quality: 'high',    output_format: 'png',  }})}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_INPAINTER","model": "gpt-image-1","promptObject": {  "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",  "maskUrl": "development/images/2025_12_04_18_11_04_824_image.png",  "prompt": "elegant modern chandelier with crystal elements, warm ambient lighting, luxurious and sophisticated",  "size": "1024x1024",  "n": 1,  "quality": "high",  "output_format": "png",    }}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Path to mask (white areas will be edited, black areas preserved)
Describe what to generate in masked areas (max 4000 characters)
Dimensions of the output image
Number of edited images to generate (1-10)
Quality affects detail, blending, and credit cost
Format of the output image
Compression level (0-100, higher = better quality)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_INPAINTER",  "model": "gpt-image-1",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "maskUrl": "development/images/2025_12_04_18_11_04_824_image.png",    "prompt": "elegant modern chandelier with crystal elements, warm ambient lighting, luxurious and sophisticated",    "size": "1024x1024",    "n": 1,    "quality": "high",    "output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "i1m2p3a4-v5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "Alex Designer",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 250000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T16:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-image-1",  "type": "IMAGE_INPAINTER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T16:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",      "maskUrl": "development/images/2025_12_04_18_11_04_824_image.png",      "prompt": "elegant modern chandelier with crystal elements, warm ambient lighting, luxurious and sophisticated",      "size": "1024x1024",      "n": 1,      "quality": "high",      "output_format": "png",            },    "resultObject": [      "development/images/2025_01_15_16_00_30_001_inpainted.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_16_00_30_001_inpainted.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T160000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Professional Photo Editing​

- **Object Replacement**: Replace specific items with different objects or variations
- **Damage Repair**: Fix scratches, imperfections, or unwanted elements
- **Content Addition**: Add new elements that blend seamlessly with existing scene
- **Color Modifications**: Change colors of specific objects or areas
- **Style Matching**: Ensure new content matches original image style and quality

### E-commerce & Product Photography​

- **Product Customization**: Show different product variations or features
- **Imperfection Removal**: Clean up product photos by removing defects
- **Environmental Changes**: Modify props or settings around products
- **Seasonal Updates**: Add seasonal elements to product imagery
- **Brand Elements**: Insert logos, text, or branded elements precisely

### Interior Design & Architecture​

- **Furniture Replacement**: Visualize different furniture options in spaces
- **Décor Modifications**: Change wall art, fixtures, or decorative elements
- **Material Swaps**: Show different finishes, textures, or materials
- **Lighting Changes**: Add or modify light fixtures and their effects
- **Renovation Visualization**: Preview changes before implementation

### Creative & Artistic Projects​

- **Conceptual Photography**: Create impossible or surreal imagery
- **Artistic Elements**: Add artistic flourishes or stylized components
- **Narrative Storytelling**: Insert contextual elements that support stories
- **Fantasy Scenes**: Create magical or fantastical elements within realistic photos
- **Portfolio Development**: Showcase creative editing capabilities

### Marketing & Advertising​

- **Campaign Localization**: Adapt imagery for different markets by editing specific elements
- **Brand Consistency**: Ensure consistent branded elements across image sets
- **A/B Testing**: Create variations for testing different visual approaches
- **Seasonal Marketing**: Update imagery with season-appropriate elements
- **Product Variations**: Show multiple product configurations efficiently

## Mask Creation Tools​

### Recommended Tools for Professional Masks​

- **Adobe Photoshop**: Industry-standard with advanced selection and masking tools
- **GIMP**: Free alternative with comprehensive masking capabilities
- **Canva**: User-friendly online tool for basic mask creation
- **Paint.NET**: Windows-based tool with good selection features
- **Procreate**: iPad app excellent for precise digital masking

### Mask Quality Checklist​

- ✅ **Exact Dimensions**: Mask matches source image size perfectly
- ✅ **High Contrast**: Clear distinction between edit areas (white) and preserve areas (black)
- ✅ **Clean Boundaries**: Smooth, well-defined edges around objects
- ✅ **Appropriate Coverage**: All target areas properly marked for editing
- ✅ **Edge Quality**: Suitable edge treatment (hard or soft) for the editing type

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/gpt-image-1-mini-image-mask-editor -->

Edit and transform specific areas of images using mask-based selection with OpenAI's GPT Image 1 Mini model. This cost-effective inpainting solution delivers excellent quality with faster processing speeds, perfect for high-volume editing workflows, rapid iterations, and budget-conscious projects. Precisely control which areas to modify with masks while maintaining professional results.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_INPAINTER |
| model | string | Yes | AI model identifier. Must begpt-image-1-mini |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| maskUrl | string | Yes | Path to the mask image (white=edit, black=preserve) | - |
| prompt | string | Yes | Description of content to generate in masked areas (max 4000 characters) | - |
| size | string | Yes | Output image dimensions | 1024x1024 |
| n | number | Yes | Number of images to generate (1-10) | 1 |
| quality | string | No | Quality level of the generated content | medium |
| output_format | string | No | Output format for the processed image | png |
| output_compression | number | No | Compression level (0-100, higher = better quality) | 85 |

### Size Options​

| Size | Description |
| --- | --- |
| 1024x1024 | Square format (1:1) |
| 1024x1536 | Portrait format (2:3) |
| 1536x1024 | Landscape format (3:2) |

### Quality Options​

| Quality | Description | Processing Speed | Use Case |
| --- | --- | --- | --- |
| low | Good quality, fastest processing | Very Fast | Quick iterations, concept testing |
| medium | Excellent quality, fast processing | Fast | Standard workflows, most projects |
| high | Premium quality, moderate speed | Moderate | Professional outputs, final deliverables |

### Output Format Options​

| Format | Description | Best For |
| --- | --- | --- |
| png | Lossless format with transparency support | Professional use, highest quality |
| jpeg | Compressed format | Web optimization, smaller files |
| webp | Modern format with superior compression | Web applications |

### Mask Image Requirements​

| Requirement | Description |
| --- | --- |
| Format | PNG, JPEG, or WebP formats supported |
| Dimensions | Must match source image dimensions exactly |
| Color Scheme | White (#FFFFFF) = edit areas, Black (#000000) = preserve areas |
| Grayscale Support | Gray values for partial blending and soft transitions |
| Edge Quality | Clean, well-defined boundaries for best results |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_INPAINTER",  "model": "gpt-image-1-mini",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "maskUrl": "development/images/2025_12_04_18_11_04_824_image.png",    "prompt": "modern pendant light with brushed metal finish, LED bulbs, contemporary design",    "size": "1024x1024",    "n": 1,    "quality": "medium",    "output_format": "png",  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_INPAINTER',  model: 'gpt-image-1-mini',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_10_29_882_cat.png',    maskUrl: 'development/images/2025_12_04_18_11_04_824_image.png',    prompt: 'modern pendant light with brushed metal finish, LED bulbs, contemporary design',    size: '1024x1024',    n: 1,    quality: 'medium',    output_format: 'png',  }})}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_INPAINTER","model": "gpt-image-1-mini","promptObject": {  "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",  "maskUrl": "development/images/2025_12_04_18_11_04_824_image.png",  "prompt": "modern pendant light with brushed metal finish, LED bulbs, contemporary design",  "size": "1024x1024",  "n": 1,  "quality": "medium",  "output_format": "png",}}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Path to mask (white areas will be edited, black areas preserved)
Describe what to generate in masked areas (max 4000 characters)
Dimensions of the output image
Number of edited images to generate (1-10)
Quality affects detail, blending, and credit cost
Format of the output image
Compression level (0-100, higher = better quality)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_INPAINTER",  "model": "gpt-image-1-mini",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "maskUrl": "development/images/2025_12_04_18_11_04_824_image.png",    "prompt": "modern pendant light with brushed metal finish, LED bulbs, contemporary design",    "size": "1024x1024",    "n": 1,    "quality": "medium",    "output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "i1m2p3a4-v5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "Alex Designer",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 28000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T16:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-image-1-mini",  "type": "IMAGE_INPAINTER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T16:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",      "maskUrl": "development/images/2025_12_04_18_11_04_824_image.png",      "prompt": "modern pendant light with brushed metal finish, LED bulbs, contemporary design",      "size": "1024x1024",      "n": 1,      "quality": "medium",      "output_format": "png",    },    "resultObject": [      "development/images/2025_01_15_16_00_30_001_inpainted.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_16_00_30_001_inpainted.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T160000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### High-Volume Photo Editing​

- **Batch Product Editing**: Process large catalogs efficiently
- **E-commerce Optimization**: Quick product photo enhancements at scale
- **Social Media Content**: Rapid content creation for multiple platforms
- **Marketing Materials**: Generate variations for A/B testing
- **Real Estate Photos**: Edit multiple property images quickly

### Rapid Iteration & Testing​

- **Design Exploration**: Test multiple concepts quickly
- **Client Previews**: Generate preview variations efficiently
- **Creative Testing**: Experiment with different approaches
- **Concept Validation**: Quick validation before final production
- **Workflow Development**: Test editing workflows

### Cost-Effective Projects​

- **Startup Workflows**: Professional results within budget
- **Content Marketing**: Regular content creation at lower costs
- **Educational Projects**: Learning and skill development
- **Personal Projects**: Portfolio and personal work
- **Prototyping**: Test concepts before scaling

### Professional Applications​

- **Interior Design**: Visualize furniture and décor changes
- **Product Photography**: Remove imperfections or add variations
- **Architectural Visualization**: Show different material options
- **Event Photography**: Quick touch-ups and enhancements
- **Portrait Retouching**: Professional-grade edits efficiently

## Mask Creation Tools​

### Recommended Tools for Professional Masks​

- **Adobe Photoshop**: Industry-standard with advanced selection and masking tools
- **GIMP**: Free alternative with comprehensive masking capabilities
- **Canva**: User-friendly online tool for basic mask creation
- **Paint.NET**: Windows-based tool with good selection features
- **Procreate**: iPad app excellent for precise digital masking

### Mask Quality Checklist​

- ✅ **Exact Dimensions**: Mask matches source image size perfectly
- ✅ **High Contrast**: Clear distinction between edit areas (white) and preserve areas (black)
- ✅ **Clean Boundaries**: Smooth, well-defined edges around objects
- ✅ **Appropriate Coverage**: All target areas properly marked for editing
- ✅ **Edge Quality**: Suitable edge treatment (hard or soft) for the editing type

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/gpt-image-2-image-mask-editor -->

Edit and transform specific areas of images using mask-based selection with OpenAI's GPT Image 2 model. This premium inpainting solution delivers the highest creative fidelity with fully custom output dimensions. Precisely define areas to edit with a mask, then describe your desired changes using natural language for intelligent content generation.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_INPAINTER |
| model | string | Yes | AI model identifier. Must begpt-image-2 |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| maskUrl | string | Yes | Path to the mask image (white=edit, black=preserve) | - |
| prompt | string | Yes | Description of content to generate in masked areas (max 4000 characters) | - |
| size | string | Yes | Output image dimensions inWxHformat (e.g.1024x1024) | - |
| quality | string | Yes | Quality level of the generated content | - |
| n | number | No | Number of images to generate (1-10) | 1 |
| background | string | No | Background transparency mode | auto |
| output_format | string | No | Output format for the processed image | - |

### Size Constraints​

GPT Image 2 accepts any custom dimension in `WxH` format (e.g. `1024x1024`, `1280x720`) subject to the following rules:

| Constraint | Rule | Example |
| --- | --- | --- |
| Block size | Width and height must both be divisible by 16 | 1024x1024✓,1000x1000✗ |
| Minimum pixels | Width × Height ≥ 655,360 | 1024×640 = 655,360 ✓ |
| Maximum pixels | Width × Height ≤ 8,294,400 | 2880×2880 = 8,294,400 ✓ |
| Maximum edge | Max(width, height) ≤ 3,840 px | 3840×864 ✓, 4096×1024 ✗ |
| Aspect ratio | Max edge / Min edge ≤ 3:1 | 3072×1024 ✓, 3840×512 ✗ |

### Quality Options​

| Quality | Description | Use Case |
| --- | --- | --- |
| low | Faster processing, good detail | Quick iterations, concept testing |
| medium | Balanced quality and speed | Standard workflows, most projects |
| high | Maximum detail and blending | Professional work, critical edits, final outputs |

### Background Options​

| Background | Description | Use Case |
| --- | --- | --- |
| auto | Model selects the best background mode | General purpose, recommended default |
| opaque | Solid background | Standard images, no transparency needed |

### Output Format Options​

| Format | Description | Best For |
| --- | --- | --- |
| png | Lossless format with transparency support | Professional use, detailed editing, archival quality |
| jpeg | Compressed format suitable for photographs | Web optimization, social media |
| webp | Modern format with superior compression | Web applications, modern browsers |

### Mask Image Requirements​

| Requirement | Description |
| --- | --- |
| Format | PNG, JPEG, or WebP formats supported |
| Dimensions | Must match source image dimensions exactly |
| Color Scheme | White (#FFFFFF) = edit areas, Black (#000000) = preserve areas |
| Grayscale Support | Gray values for partial blending and soft transitions |
| Edge Quality | Clean, well-defined boundaries for best results |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_INPAINTER",  "model": "gpt-image-2",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "maskUrl": "development/images/2025_12_04_18_11_04_824_mask.png",    "prompt": "A cozy fireplace with warm flickering flames and rustic brick surround",    "size": "1024x1024",    "quality": "high",    "n": 1,    "background": "auto",    "output_format": "png"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_INPAINTER',  model: 'gpt-image-2',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_10_29_882_cat.png',    maskUrl: 'development/images/2025_12_04_18_11_04_824_mask.png',    prompt: 'A cozy fireplace with warm flickering flames and rustic brick surround',    size: '1024x1024',    quality: 'high',    n: 1,    background: 'auto',    output_format: 'png'  }})}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_INPAINTER","model": "gpt-image-2","promptObject": {  "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",  "maskUrl": "development/images/2025_12_04_18_11_04_824_mask.png",  "prompt": "A cozy fireplace with warm flickering flames and rustic brick surround",  "size": "1024x1024",  "quality": "high",  "n": 1,  "background": "auto",  "output_format": "png"}}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Path to the mask image (white = edit area, black = preserve area)
Describe the content to generate in masked areas (max 4000 characters)
Custom dimensions in WxH format. Both values must be divisible by 16. E.g. 1024x1024, 1536x1024, 1024x1536
Quality level affects detail and credit cost
Number of variations to generate (1-10)
Background transparency mode
Format of the output image

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_INPAINTER",  "model": "gpt-image-2",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "maskUrl": "development/images/2025_12_04_18_11_04_824_mask.png",    "prompt": "A cozy fireplace with warm flickering flames and rustic brick surround",    "size": "1024x1024",    "quality": "medium",    "n": 1,    "background": "auto",    "output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "d1e2f3g4-h5i6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "Jane Designer",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 320000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T12:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-image-2",  "type": "IMAGE_INPAINTER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T12:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",      "maskUrl": "development/images/2025_12_04_18_11_04_824_mask.png",      "prompt": "A cozy fireplace with warm flickering flames and rustic brick surround",      "size": "1024x1024",      "quality": "high",      "n": 1,      "background": "auto",      "output_format": "png"    },    "resultObject": [      "development/images/2025_01_15_12_00_30_001_inpainted.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_12_00_30_001_inpainted.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T120000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Precision Photo Editing​

- **Object Replacement**: Replace specific objects with entirely new content
- **Background Filling**: Fill removed areas with contextually appropriate content
- **Defect Removal**: Remove blemishes, objects, or unwanted elements seamlessly
- **Content Addition**: Add new elements to specific areas of existing images

### Creative & Artistic Projects​

- **Composite Artwork**: Seamlessly blend generated content into existing images
- **Scene Extension**: Expand or modify specific parts of creative works
- **Character Modification**: Update clothing, expressions, or accessories
- **Concept Visualization**: Iterate on specific design elements within larger compositions

### Product & Commercial Photography​

- **Product Enhancement**: Update product details, colors, or features in existing shots
- **Label Modification**: Update product packaging or branding in existing images
- **Environment Adaptation**: Modify backgrounds or settings for different markets
- **Damage Restoration**: Restore damaged or incomplete product imagery

### Real Estate & Architecture​

- **Virtual Renovation**: Preview renovation outcomes by modifying specific areas
- **Furniture Placement**: Test different furniture or decor in specific areas of rooms
- **Exterior Updates**: Modify facades, landscaping, or outdoor elements
- **Interior Design**: Swap out specific design elements like flooring, walls, or fixtures

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/ideogram-image-mask-editor -->

Edit a region of an existing image using Ideogram 3.0. Provide the source image and a mask marking the region to regenerate, then describe the replacement with a prompt. Supports style presets, style references, and character references.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_INPAINTER |
| model | string | Yes | AI model identifier. Must beideogram-3 |
| promptObject | object | Yes | Configuration object containing all edit parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Description of what to generate in the masked region | - |
| imageUrl | string | Yes | Asset path to the source image to edit | - |
| maskUrl | string | Yes | Asset path to the mask image.WHITE = keep, BLACK = edit(inverse of most other providers). Dimensions must match the source image | - |
| num_images | number | Yes | Number of variations to generate (1–8) | - |
| rendering_speed | string | No | Speed vs quality tradeoff. One ofFLASH,TURBO,DEFAULT,QUALITY | DEFAULT |
| magic_prompt | string | No | Automatically enhance the prompt. One ofAUTO,ON,OFF | AUTO |
| style_type | string | No | Style to apply. One ofAUTO,GENERAL,REALISTIC,DESIGN,FICTION | AUTO |
| style_preset | string | No | Predefined artistic style. Mutually exclusive withstyle_reference_images. Ifstyle_typeis provided, must beAUTOorGENERAL. | - |
| style_reference_images | string[] | No | Up to 5 asset paths used as style references. Each image ≤ 10 MB; total across all references ≤ 10 MB. JPEG, PNG, or WebP. Mutually exclusive withstyle_preset. Ifstyle_typeis provided, must beAUTOorGENERAL. | - |
| character_reference_images | string[] | No | 1 asset path for a character reference. Image ≤ 10 MB; JPEG, PNG, or WebP. Incompatible withrendering_speed: FLASHandtransparent: true. Ifstyle_typeis provided, must beAUTO,REALISTIC, orFICTION. | - |
| negative_prompt | string | No | Elements to exclude from the edit | - |
| seed | number | No | Random seed for reproducibility (0–2147483647) | - |

### Image Requirements​

- **Per-file maximum size**: 10 MB
- **Formats**: JPEG, PNG, WebP
- **Mask dimensions**: must match the source image exactly
- **Mask color scheme**: WHITE regions are preserved, BLACK regions are edited

### style_typevalues​

`AUTO`, `GENERAL`, `REALISTIC`, `DESIGN`, `FICTION`

### rendering_speedvalues​

`FLASH`, `TURBO`, `DEFAULT`, `QUALITY`

### magic_promptvalues​

`AUTO`, `ON`, `OFF`

### style_presetvalues​

`80S_ILLUSTRATION`, `90S_NOSTALGIA`, `ABSTRACT_ORGANIC`, `ANALOG_NOSTALGIA`, `ART_BRUT`, `ART_DECO`, `ART_POSTER`, `AURA`, `AVANT_GARDE`, `BAUHAUS`, `BLUEPRINT`, `BLURRY_MOTION`, `BRIGHT_ART`, `C4D_CARTOON`, `CHILDRENS_BOOK`, `COLLAGE`, `COLORING_BOOK_I`, `COLORING_BOOK_II`, `CUBISM`, `DARK_AURA`, `DOODLE`, `DOUBLE_EXPOSURE`, `DRAMATIC_CINEMA`, `EDITORIAL`, `EMOTIONAL_MINIMAL`, `ETHEREAL_PARTY`, `EXPIRED_FILM`, `FLAT_ART`, `FLAT_VECTOR`, `FOREST_REVERIE`, `GEO_MINIMALIST`, `GLASS_PRISM`, `GOLDEN_HOUR`, `GRAFFITI_I`, `GRAFFITI_II`, `HALFTONE_PRINT`, `HIGH_CONTRAST`, `HIPPIE_ERA`, `ICONIC`, `JAPANDI_FUSION`, `JAZZY`, `LONG_EXPOSURE`, `MAGAZINE_EDITORIAL`, `MINIMAL_ILLUSTRATION`, `MIXED_MEDIA`, `MONOCHROME`, `NIGHTLIFE`, `OIL_PAINTING`, `OLD_CARTOONS`, `PAINT_GESTURE`, `POP_ART`, `RETRO_ETCHING`, `RIVIERA_POP`, `SPOTLIGHT_80S`, `STYLIZED_RED`, `SURREAL_COLLAGE`, `TRAVEL_POSTER`, `VINTAGE_GEO`, `VINTAGE_POSTER`, `WATERCOLOR`, `WEIRD`, `WOODBLOCK_PRINT`

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_INPAINTER","model": "ideogram-3","promptObject": {  "prompt": "A dog wearing a cowboy hat",  "imageUrl": "development/images/2026_04_15_dog.png",  "maskUrl": "development/images/2026_04_15_dog_mask.png",  "num_images": 1,  "rendering_speed": "DEFAULT",  "magic_prompt": "AUTO",  "style_type": "AUTO"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_INPAINTER',  model: 'ideogram-3',  promptObject: {    prompt: 'A dog wearing a cowboy hat',    imageUrl: 'development/images/2026_04_15_dog.png',    maskUrl: 'development/images/2026_04_15_dog_mask.png',    num_images: 1,    rendering_speed: 'DEFAULT',    magic_prompt: 'AUTO',    style_type: 'AUTO'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_INPAINTER","model": "ideogram-3","promptObject": {  "prompt": "A dog wearing a cowboy hat",  "imageUrl": "development/images/2026_04_15_dog.png",  "maskUrl": "development/images/2026_04_15_dog_mask.png",  "num_images": 1,  "rendering_speed": "DEFAULT",  "magic_prompt": "AUTO",  "style_type": "AUTO"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
What to generate in the masked region
Asset path to the source image
Asset path to mask (WHITE = keep, BLACK = edit)
Number of variations to generate (1–8)
Mutually exclusive with style_reference_images
Comma-separated asset paths for style references (up to 5, ≤10 MB each/total). Mutually exclusive with style_preset.
Single asset path for a character reference (≤10 MB, JPEG/PNG/WebP). Incompatible with rendering_speed: FLASH and transparent: true.
0–2147483647

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_INPAINTER",  "model": "ideogram-3",  "promptObject": {    "prompt": "A dog wearing a cowboy hat",    "imageUrl": "development/images/2026_04_15_dog.png",    "maskUrl": "development/images/2026_04_15_dog_mask.png",    "num_images": 1,    "rendering_speed": "DEFAULT",    "magic_prompt": "AUTO",    "style_type": "AUTO"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e40dd9ef-0944-4ce5-bc90-1edd2548619a",  "model": "ideogram-3",  "type": "IMAGE_INPAINTER",  "status": "SUCCESS",  "aiRecordDetail": {    "promptObject": {      "prompt": "A dog wearing a cowboy hat",      "imageUrl": "development/images/2026_04_15_dog.png",      "maskUrl": "development/images/2026_04_15_dog_mask.png",      "num_images": 1,      "rendering_speed": "DEFAULT",      "style_type": "AUTO",      "magic_prompt": "AUTO"    },    "resultObject": [      "development/images/2026_04_15_edit_result.png"    ],    "responseObject": {      "created": "2026-04-15T10:30:00Z",      "data": [        {          "url": "https://ideogram.ai/.../edit.png",          "prompt": "A dog wearing a cowboy hat",          "resolution": "1024x1024",          "is_image_safe": true,          "seed": 12345,          "style_type": "AUTO"        }      ]    }  }}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/image-mask-editor-tag -->

Edit specific areas of images using masks and AI inpainting technology

[📄️GPT Image 2GPT Image 2 - AI-powered mask-based image editing with OpenAI latest inpainting model for highest quality results at custom dimensions](https://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/gpt-image-2-image-mask-editor)
[📄️GPT Image 1GPT Image 1 - AI-powered mask-based image editing with OpenAI most advanced inpainting for premium quality results](https://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/gpt-image-1-image-mask-editor)
[📄️GPT Image 1 MiniGPT Image 1 Mini - Cost-effective AI-powered mask-based image editing with fast processing and excellent quality](https://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/gpt-image-1-mini-image-mask-editor)
[📄️Stable ImageStable Image - AI-powered mask-based image editing with intelligent inpainting and seamless content generation](https://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/stable-image-image-mask-editor)
[📄️Flux Fill DevFlux Fill Dev - AI-powered mask-based image editing with advanced inpainting capabilities and professional-grade content generation](https://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/flux-fill-dev-image-mask-editor)
[📄️Flux Fill ProFlux Fill Pro - Professional AI-powered mask-based image editing with premium inpainting capabilities and enterprise-grade content generation](https://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/flux-fill-pro-image-mask-editor)
[📄️IdeogramIdeogram 3.0 mask-based image editing (inpainting)](https://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/ideogram-image-mask-editor)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-mask-editor/stable-image-image-mask-editor -->

Edit and transform specific areas of images using mask-based selection with Stability AI's advanced inpainting technology. Precisely control which parts of an image to modify by providing a mask, then describe what you want to see in those areas. The AI intelligently generates new content that seamlessly blends with the existing image.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_INPAINTER |
| model | string | Yes | AI model identifier. Must bestable-image |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| maskUrl | string | Yes | Path to the mask image defining areas to edit (white=edit, black=preserve) | - |
| prompt | string | Yes | Description of what to generate in the masked areas | - |
| output_format | string | No | Output format for the processed image | png |

### Supported Output Formats​

| Format | Description | Best For |
| --- | --- | --- |
| png | High quality lossless format with transparency support | Professional use, detailed editing, archival quality |
| jpeg | Compressed format suitable for photographs | Web optimization, social media, smaller file sizes |
| webp | Modern format with superior compression | Web applications, modern browsers |

### Mask Image Requirements​

| Requirement | Description |
| --- | --- |
| Format | PNG, JPEG, or WebP formats supported |
| Dimensions | Must match the source image dimensions exactly |
| Color Scheme | White areas = regions to edit, Black areas = regions to preserve |
| Grayscale Support | Gray values for partial editing/blending effects |

### Prompt Guidelines for Best Results​

| Guideline | Description | Example |
| --- | --- | --- |
| Be Descriptive | Use detailed, vivid descriptions | "a bright red rose with water droplets"instead of"flower" |
| Style Consistency | Match the style of the original image | "realistic sunset"for photos,"cartoon style tree"for illustrations |
| Contextual Fit | Ensure the prompt fits the scene context | "wooden dining chair"in a kitchen scene |
| Lighting Awareness | Consider the lighting in the original image | "softly lit candle"for warm indoor scenes |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_INPAINTER","model": "stable-image","promptObject": {  "imageUrl": "development/images/2025_02_16_15_35_49_260_banana.jpg",  "maskUrl": "development/images/2025_02_16_15_36_38_743_image.png",  "prompt": "a ripe red apple with glossy skin",  "output_format": "png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_INPAINTER',  model: 'stable-image',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_35_49_260_banana.jpg',    maskUrl: 'development/images/2025_02_16_15_36_38_743_image.png',    prompt: 'a ripe red apple with glossy skin',    output_format: 'png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_INPAINTER","model": "stable-image","promptObject": {  "imageUrl": "development/images/2025_02_16_15_35_49_260_banana.jpg",  "maskUrl": "development/images/2025_02_16_15_36_38_743_image.png",  "prompt": "a ripe red apple with glossy skin",  "output_format": "png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Path to the mask image (white areas will be edited)
Describe what you want to generate in the masked areas
Format of the output image with edits applied

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_INPAINTER",  "model": "stable-image",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_35_49_260_banana.jpg",    "maskUrl": "development/images/2025_02_16_15_36_38_743_image.png",    "prompt": "a ripe red apple with glossy skin",    "output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "i1m2e3d4-v5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 28000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T16:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "stable-image",  "type": "IMAGE_INPAINTER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T16:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_02_16_15_35_49_260_banana.jpg",      "maskUrl": "development/images/2025_02_16_15_36_38_743_image.png",      "prompt": "a ripe red apple with glossy skin",      "output_format": "png"    },    "resultObject": [      "development/images/2025_01_15_16_00_30_001_mask_edited.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_16_00_30_001_mask_edited.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T160000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Creative Photo Editing & Enhancement​

- **Object Replacement**: Replace specific items in photos with different objects or styles
- **Background Elements**: Add or modify background elements like changing sky, adding trees, or replacing buildings
- **Color Correction**: Change colors of specific objects while preserving the rest of the image
- **Style Consistency**: Match new elements to the existing image style and lighting
- **Artistic Modifications**: Transform realistic objects into stylized or artistic versions

### E-commerce & Product Photography​

- **Product Customization**: Show different product variations by editing specific features
- **Environment Enhancement**: Improve product settings by editing backgrounds or surrounding elements
- **Damage Repair**: Fix scratches, dents, or imperfections in product photos
- **Seasonal Updates**: Modify product presentations for different seasons or occasions
- **Brand Consistency**: Ensure consistent styling across product catalogs

### Portrait & Fashion Photography​

- **Wardrobe Changes**: Modify clothing colors, patterns, or styles in fashion shoots
- **Accessory Updates**: Add, remove, or change accessories like jewelry, bags, or shoes
- **Background Replacement**: Change portrait backgrounds while maintaining natural lighting
- **Hair and Makeup**: Experiment with different hair colors or makeup styles
- **Style Matching**: Ensure edited elements match the original photography style

### Interior & Architectural Design​

- **Furniture Visualization**: Replace or add furniture pieces to show different design options
- **Color Scheme Testing**: Change wall colors, flooring, or decor to test design concepts
- **Lighting Scenarios**: Modify lighting conditions or add light fixtures
- **Renovation Planning**: Visualize changes before implementing physical modifications
- **Client Presentations**: Show multiple design options using the same base image

### Marketing & Advertising​

- **Campaign Customization**: Adapt advertising images for different markets or demographics
- **Seasonal Marketing**: Update promotional images with seasonal elements or themes
- **A/B Testing**: Create variations of marketing materials to test effectiveness
- **Localization**: Customize images for different regions or cultural contexts
- **Brand Integration**: Add or modify brand elements in existing imagery

### Social Media & Content Creation​

- **Content Variations**: Create multiple versions of images for different social platforms
- **Trend Integration**: Update images to match current social media trends
- **Engagement Optimization**: Modify images to increase visual appeal and engagement
- **Personal Branding**: Customize images to match personal or brand aesthetics
- **Story Enhancement**: Add visual elements that support narrative content

## Tips for Best Results​

1. Mask Creation Excellence: Create precise masks for optimal results
High Contrast: Use pure white (#FFFFFF) for areas to edit, pure black (#000000) for areas to preserveClean Edges: Ensure mask boundaries are clean and well-definedAccurate Selection: Carefully trace the boundaries of objects you want to editEdge Softening: Use slight feathering for natural blending between edited and preserved areas
2. Prompt Engineering: Write effective prompts for better generation
Descriptive Details: Include specific details about texture, color, lighting, and styleStyle Matching: Reference the original image style (e.g., "photorealistic", "artistic", "vintage")Contextual Awareness: Ensure prompts fit the scene's context and perspectiveLighting Consistency: Mention lighting conditions that match the original image
3. Image Quality Optimization: Use high-quality source materials
High Resolution: Higher resolution images provide better detail and editing qualityGood Lighting: Well-lit images help AI understand context and generate consistent resultsSharp Focus: Clear, focused images produce more accurate and detailed editsMinimal Compression: Use uncompressed or lightly compressed source images when possible
4. Technical Considerations: Optimize for processing efficiency
Mask Precision: Accurate masks reduce processing time and improve resultsAppropriate Sizing: Match mask dimensions exactly to source image dimensionsFormat Selection: Choose PNG for transparency needs, JPEG for smaller filesIterative Refinement: Make small adjustments in multiple steps for complex edits
5. Creative Workflow: Maximize creative potential
Reference Gathering: Collect reference images to guide prompt creationStyle Consistency: Maintain consistent artistic style throughout the editing processContext Preservation: Ensure edited elements fit naturally within the sceneMultiple Iterations: Experiment with different prompts to achieve desired results
6. Advanced Techniques: Professional-level editing approaches
Layered Editing: Edit different areas separately for complex modificationsLighting Analysis: Study original lighting to ensure realistic integrationPerspective Matching: Consider camera angle and perspective when adding new elementsColor Harmony: Ensure new elements complement the existing color palette

## Mask Creation Tools​

### Recommended Tools for Professional Masks​

- **Adobe Photoshop**: Industry-standard with advanced selection and masking tools
- **GIMP**: Free alternative with comprehensive masking capabilities
- **Canva**: User-friendly online tool for basic mask creation
- **Paint.NET**: Windows-based tool with good selection features
- **Procreate**: iPad app excellent for precise digital masking

### Mask Quality Checklist​

- ✅ **Exact Dimensions**: Mask matches source image size perfectly
- ✅ **High Contrast**: Clear distinction between edit areas (white) and preserve areas (black)
- ✅ **Clean Boundaries**: Smooth, well-defined edges around objects
- ✅ **Appropriate Coverage**: All target areas properly marked for editing
- ✅ **Edge Quality**: Suitable edge treatment (hard or soft) for the editing type

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-dev-image-text-editor -->

Open-weight text-based image editing model by Black Forest Labs. Uses a 32B parameter architecture to apply natural language instructions to existing images with fine control over inference steps and guidance.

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
| type | string | Yes | Must beIMAGE_EDITOR |
| model | string | Yes | Must beblack-forest-labs/flux-2-dev |
| promptObject | object | Yes | Configuration object containing all editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Asset path of the image to edit (from Asset API) | - |
| prompt | string | Yes | Text description of the desired edit | - |
| aspect_ratio | string | No | Output aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | match_input_image |
| output_format | string | No | Output file format (webp, jpg, png) | webp |
| output_quality | number | No | Output image quality (0-100) | 80 |
| num_inference_steps | number | No | Number of denoising steps (1-50) | 28 |
| guidance | number | No | Prompt adherence scale (0-10) | 3 |
| prompt_strength | number | No | How strongly to apply edits (0-1); lower = more conservative | 0.8 |
| go_fast | boolean | No | Enable speed-optimized generation | false |
| megapixels | string | No | Output resolution in megapixels (0.25, 1) | 1 |
| disable_safety_checker | boolean | No | Disable built-in safety filtering | false |
| seed | number | No | Random seed for reproducibility | Random |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-2-dev",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "Make it look like a watercolor painting with soft pastel tones",    "num_inference_steps": 28,    "guidance": 3.5,    "prompt_strength": 0.75,    "output_format": "webp",    "output_quality": 85  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'black-forest-labs/flux-2-dev',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_10_29_882_cat.png',    prompt: 'Make it look like a watercolor painting with soft pastel tones',    num_inference_steps: 28,    guidance: 3.5,    prompt_strength: 0.75,    output_format: 'webp',    output_quality: 85  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-2-dev","promptObject": {  "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",  "prompt": "Make it look like a watercolor painting with soft pastel tones",  "num_inference_steps": 28,  "guidance": 3.5,  "prompt_strength": 0.75,  "output_format": "webp",  "output_quality": 85}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Asset path of the source image to edit
Describe the edit you want to apply
Number of denoising steps (1-50)
Prompt adherence scale (0-10)
How strongly to apply edits (0-1); lower = more conservative
Output image quality (0-100)
Random seed for reproducibility

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-2-dev",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "Make it look like a watercolor painting with soft pastel tones",    "num_inference_steps": 28,    "guidance": 3.5,    "prompt_strength": 0.75,    "output_format": "webp",    "output_quality": 85  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "b2c3d4e5-f6a7-8901-bcde-f12345678901",  "model": "black-forest-labs/flux-2-dev",  "type": "IMAGE_EDITOR",  "status": "SUCCESS",  "createdAt": "2026-03-27T10:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",      "prompt": "Make it look like a watercolor painting with soft pastel tones",      "num_inference_steps": 28,      "guidance": 3.5,      "prompt_strength": 0.75,      "output_format": "webp",      "output_quality": 85    },    "resultObject": [      "development/images/2026_03_27_10_00_02_001_edited.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2026_03_27_10_00_02_001_edited.webp?..."}}
```

## Use Cases​

- **Style Transfer**: Apply artistic styles to photos
- **Scene Enhancement**: Add atmosphere, lighting, or mood changes
- **Custom Pipelines**: Open-weight model for fine-tuned editing workflows
- **Prototype Editing**: Rapid iteration with adjustable step count

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-flex-image-text-editor -->

Maximum-quality text-based image editing with adjustable quality-speed trade-offs. Particularly strong at edits involving typography, design elements, and structured layouts.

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
| type | string | Yes | Must beIMAGE_EDITOR |
| model | string | Yes | Must beblack-forest-labs/flux-2-flex |
| promptObject | object | Yes | Configuration object containing all editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Asset path of the image to edit (from Asset API) | - |
| prompt | string | Yes | Text description of the desired edit | - |
| aspect_ratio | string | No | Output aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | match_input_image |
| output_format | string | No | Output file format (jpg, png) | png |
| output_quality | number | No | Output image quality (0-100) | 80 |
| steps | number | No | Diffusion steps; 6-10 for speed, 20-50 for quality | 25 |
| guidance | number | No | Prompt adherence scale (2-5) | 3 |
| safety_tolerance | number | No | Content safety threshold (1=strictest, 6=most permissive) | 2 |
| prompt_upsampling | boolean | No | Automatically enhance prompt for more creative output | false |
| seed | number | No | Random seed for reproducibility | Random |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-2-flex",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "Add the text SALE 50% OFF in bold red letters at the top",    "steps": 30,    "guidance": 4,    "output_format": "png",    "output_quality": 90,    "safety_tolerance": 2  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'black-forest-labs/flux-2-flex',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_10_29_882_cat.png',    prompt: 'Add the text SALE 50% OFF in bold red letters at the top',    steps: 30,    guidance: 4,    output_format: 'png',    output_quality: 90,    safety_tolerance: 2  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-2-flex","promptObject": {  "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",  "prompt": "Add the text SALE 50% OFF in bold red letters at the top",  "steps": 30,  "guidance": 4,  "output_format": "png",  "output_quality": 90,  "safety_tolerance": 2}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Asset path of the source image to edit
Describe the edit you want to apply
Diffusion steps: 6-10 for speed, 20-50 for quality
Prompt adherence scale (2-5)
Content safety threshold (1=strictest, 6=most permissive)
Output image quality (0-100)
Random seed for reproducibility

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-2-flex",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "Add the text SALE 50% OFF in bold red letters at the top",    "steps": 30,    "guidance": 4,    "output_format": "png",    "output_quality": 90,    "safety_tolerance": 2  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "c3d4e5f6-a7b8-9012-cdef-123456789012",  "model": "black-forest-labs/flux-2-flex",  "type": "IMAGE_EDITOR",  "status": "SUCCESS",  "createdAt": "2026-03-27T10:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",      "prompt": "Add the text SALE 50% OFF in bold red letters at the top",      "steps": 30,      "guidance": 4,      "output_format": "png",      "output_quality": 90,      "safety_tolerance": 2    },    "resultObject": [      "development/images/2026_03_27_10_00_03_001_edited.png"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2026_03_27_10_00_03_001_edited.png?..."}}
```

## Use Cases​

- **Typography Editing**: Add or modify text overlays with sharp rendering
- **Design Iteration**: Adjust layouts, colors, and graphic elements
- **Banner & Ad Creation**: Modify promotional images with readable text
- **UI Mockup Editing**: Iterate on design assets with fast step settings

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-klein-4b-image-text-editor -->

Fast and cost-efficient text-based image editing by Black Forest Labs. The 4B parameter architecture delivers quick, responsive edits ideal for prototyping and high-throughput workflows.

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
| type | string | Yes | Must beIMAGE_EDITOR |
| model | string | Yes | Must beblack-forest-labs/flux-2-klein-4b |
| promptObject | object | Yes | Configuration object containing all editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Asset path of the image to edit (from Asset API) | - |
| prompt | string | Yes | Text description of the desired edit | - |
| aspect_ratio | string | No | Output aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | match_input_image |
| output_format | string | No | Output file format (webp, jpg, png) | webp |
| output_quality | number | No | Output image quality (0-100) | 80 |
| num_inference_steps | number | No | Number of denoising steps (1-50) | 28 |
| go_fast | boolean | No | Enable speed-optimized generation | false |
| megapixels | string | No | Output resolution in megapixels (0.25, 1) | 1 |
| disable_safety_checker | boolean | No | Disable built-in safety filtering | false |
| seed | number | No | Random seed for reproducibility | Random |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-2-klein-4b",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "Change the shirt color to bright red",    "num_inference_steps": 20,    "go_fast": true,    "output_format": "webp",    "output_quality": 80  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'black-forest-labs/flux-2-klein-4b',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_10_29_882_cat.png',    prompt: 'Change the shirt color to bright red',    num_inference_steps: 20,    go_fast: true,    output_format: 'webp',    output_quality: 80  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-2-klein-4b","promptObject": {  "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",  "prompt": "Change the shirt color to bright red",  "num_inference_steps": 20,  "go_fast": True,  "output_format": "webp",  "output_quality": 80}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Asset path of the source image to edit
Describe the edit you want to apply
Number of denoising steps (1-50)
Output image quality (0-100)
Random seed for reproducibility

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-2-klein-4b",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "Change the shirt color to bright red",    "num_inference_steps": 20,    "go_fast": true,    "output_format": "webp",    "output_quality": 80  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e5f6a7b8-c9d0-1234-efab-345678901234",  "model": "black-forest-labs/flux-2-klein-4b",  "type": "IMAGE_EDITOR",  "status": "SUCCESS",  "createdAt": "2026-03-27T10:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",      "prompt": "Change the shirt color to bright red",      "num_inference_steps": 20,      "go_fast": true,      "output_format": "webp",      "output_quality": 80    },    "resultObject": [      "development/images/2026_03_27_10_00_07_001_edited.webp"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2026_03_27_10_00_07_001_edited.webp?..."}}
```

## Use Cases​

- **Rapid Prototyping**: Quickly iterate on edits during design review cycles
- **Color & Texture Swaps**: Fast single-attribute edits like color changes
- **High-Volume Pipelines**: Cost-efficient editing for large batches of images
- **Interactive Apps**: Low-latency edits for real-time user-facing applications

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-max-image-text-editor -->

Highest-fidelity text-based image editing by Black Forest Labs. Applies natural language edits with maximum quality and consistency, preserving fine details across professional photography, fine art, and premium commercial imagery.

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
| type | string | Yes | Must beIMAGE_EDITOR |
| model | string | Yes | Must beblack-forest-labs/flux-2-max |
| promptObject | object | Yes | Configuration object containing all editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Asset path of the image to edit (from Asset API) | - |
| prompt | string | Yes | Text description of the desired edit | - |
| aspect_ratio | string | No | Output aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | match_input_image |
| output_format | string | No | Output file format (jpg, png) | png |
| output_quality | number | No | Output image quality (0-100) | 80 |
| steps | number | No | Number of diffusion steps (15-50) | 50 |
| guidance | number | No | Prompt adherence scale (2-5) | 3 |
| safety_tolerance | number | No | Content safety threshold (1=strictest, 6=most permissive) | 2 |
| prompt_upsampling | boolean | No | Automatically enhance prompt for more creative output | false |
| seed | number | No | Random seed for reproducibility | Random |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-2-max",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "Transform the setting to golden hour lighting with warm tones",    "steps": 50,    "guidance": 3,    "output_format": "png",    "output_quality": 95,    "safety_tolerance": 2  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'black-forest-labs/flux-2-max',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_10_29_882_cat.png',    prompt: 'Transform the setting to golden hour lighting with warm tones',    steps: 50,    guidance: 3,    output_format: 'png',    output_quality: 95,    safety_tolerance: 2  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-2-max","promptObject": {  "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",  "prompt": "Transform the setting to golden hour lighting with warm tones",  "steps": 50,  "guidance": 3,  "output_format": "png",  "output_quality": 95,  "safety_tolerance": 2}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Asset path of the source image to edit
Describe the edit you want to apply
Number of diffusion steps (15-50)
Prompt adherence scale (2-5)
Content safety threshold (1=strictest, 6=most permissive)
Output image quality (0-100)
Random seed for reproducibility

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-2-max",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "Transform the setting to golden hour lighting with warm tones",    "steps": 50,    "guidance": 3,    "output_format": "png",    "output_quality": 95,    "safety_tolerance": 2  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "d4e5f6a7-b8c9-0123-defa-234567890123",  "model": "black-forest-labs/flux-2-max",  "type": "IMAGE_EDITOR",  "status": "SUCCESS",  "createdAt": "2026-03-27T10:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",      "prompt": "Transform the setting to golden hour lighting with warm tones",      "steps": 50,      "guidance": 3,      "output_format": "png",      "output_quality": 95,      "safety_tolerance": 2    },    "resultObject": [      "development/images/2026_03_27_10_00_04_001_edited.png"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2026_03_27_10_00_04_001_edited.png?..."}}
```

## Use Cases​

- **Lighting & Atmosphere**: Transform time of day, weather, or mood with maximum fidelity
- **Professional Retouching**: Fine-detail edits for product and portrait photography
- **Fine Art Editing**: Apply complex style transformations to high-resolution artwork
- **Premium Campaign Imagery**: Modify commercial visuals while preserving production quality

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-pro-image-text-editor -->

High-quality text-based image editing model by Black Forest Labs. Describe the change you want in plain language and Flux 2 Pro applies it while preserving the rest of the image.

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
| type | string | Yes | Must beIMAGE_EDITOR |
| model | string | Yes | Must beblack-forest-labs/flux-2-pro |
| promptObject | object | Yes | Configuration object containing all editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Asset path of the image to edit (from Asset API) | - |
| prompt | string | Yes | Text description of the desired edit | - |
| aspect_ratio | string | No | Output aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | match_input_image |
| output_format | string | No | Output file format (jpg, png) | png |
| output_quality | number | No | Output image quality (0-100) | 80 |
| steps | number | No | Number of diffusion steps (15-50) | 25 |
| guidance | number | No | Prompt adherence scale (2-5) | 3 |
| safety_tolerance | number | No | Content safety threshold (1=strictest, 6=most permissive) | 2 |
| prompt_upsampling | boolean | No | Automatically enhance prompt for more creative output | false |
| seed | number | No | Random seed for reproducibility | Random |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-2-pro",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "Change the background to a snowy mountain landscape",    "aspect_ratio": "match_input_image",    "steps": 25,    "guidance": 3,    "output_format": "png",    "safety_tolerance": 2  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'black-forest-labs/flux-2-pro',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_10_29_882_cat.png',    prompt: 'Change the background to a snowy mountain landscape',    aspect_ratio: 'match_input_image',    steps: 25,    guidance: 3,    output_format: 'png',    safety_tolerance: 2  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-2-pro","promptObject": {  "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",  "prompt": "Change the background to a snowy mountain landscape",  "aspect_ratio": "match_input_image",  "steps": 25,  "guidance": 3,  "output_format": "png",  "safety_tolerance": 2}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Asset path of the source image to edit
Describe the edit you want to apply
Number of diffusion steps (15-50)
Prompt adherence scale (2-5)
Content safety threshold (1=strictest, 6=most permissive)
Random seed for reproducibility

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-2-pro",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "Change the background to a snowy mountain landscape",    "aspect_ratio": "match_input_image",    "steps": 25,    "guidance": 3,    "output_format": "png",    "safety_tolerance": 2  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",  "model": "black-forest-labs/flux-2-pro",  "type": "IMAGE_EDITOR",  "status": "SUCCESS",  "createdAt": "2026-03-27T10:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",      "prompt": "Change the background to a snowy mountain landscape",      "steps": 25,      "guidance": 3,      "output_format": "png",      "safety_tolerance": 2    },    "resultObject": [      "development/images/2026_03_27_10_00_01_001_edited.png"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2026_03_27_10_00_01_001_edited.png?..."}}
```

## Use Cases​

- **Background Replacement**: Swap backgrounds while preserving subjects
- **Style Transfer**: Reframe existing images in a new visual style
- **Product Retouching**: Modify product imagery for different campaigns
- **Scene Modification**: Add, remove, or change elements with natural language

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-canny-dev-image-text-editor -->

Development-grade edge-aware AI image editing model optimized for experimentation and advanced edge detection workflows. Flux Canny Dev offers comprehensive parameter control for developers and researchers working with edge-based image transformations.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-canny-dev |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation | - |
| num_outputs | number | No | Number of images to generate (1-4) | 1 |
| num_inference_steps | number | No | Number of denoising steps for quality | 28 |
| guidance | number | No | How closely to follow the prompt (1.0-20.0) | 3.5 |
| seed | number | No | Random seed for reproducibility (0-4294967295) | 0 |
| output_quality | number | No | Output image quality (1-100) | 80 |
| disable_safety_checker | boolean | No | Disable content safety filtering | false |
| megapixels | string | No | Output resolution (1, 0.25) | 1 |
| format | string | No | Output image format (webp, jpg, png) | webp |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-canny-dev",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Create detailed line art with enhanced edge detection",    "num_outputs": 2,    "num_inference_steps": 50,    "guidance": 5.0,    "seed": 42,    "output_quality": 90,    "disable_safety_checker": false,    "megapixels": "1",    "format": "webp"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'black-forest-labs/flux-canny-dev',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_42_40_711_human.jpg',    prompt: 'Create detailed line art with enhanced edge detection',    num_outputs: 2,    num_inference_steps: 50,    guidance: 5.0,    seed: 42,    output_quality: 90,    disable_safety_checker: false,    megapixels: '1',    format: 'webp'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-canny-dev","promptObject": {  "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",  "prompt": "Create detailed line art with enhanced edge detection",  "num_outputs": 2,  "num_inference_steps": 50,  "guidance": 5.0,  "seed": 42,  "output_quality": 90,  "disable_safety_checker": False,  "megapixels": "1",  "format": "webp"}}response = requests.post(url, headers=headers, json=data)
```

---

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Description of desired edge-aware edits
Number of images to generate (1-4)
Number of denoising steps (1-100)
How closely to follow prompt (1.0-20.0)
Seed for reproducible results (0-4294967295)
Image quality level (1-100)
Disable content safety filtering
Output image resolution
Output image format

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-canny-dev",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Create detailed line art with enhanced edge detection",    "num_outputs": 1,    "num_inference_steps": 28,    "guidance": 3.5,    "seed": 42,    "output_quality": 80,    "disable_safety_checker": false,    "megapixels": "1",    "format": "webp"  }}'
```

---

## Response Format​

### Success Response (200)​

```
{"aiRecord": {  "uuid": "ac32acf4-0b2e-400e-9edf-cb3086c30a2c",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 8164605,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-27T05:06:17.651Z",    "updatedBy": "SYSTEM"  },  "model": "black-forest-labs/flux-canny-dev",  "type": "IMAGE_EDITOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-27T08:43:17.647Z",  "aiRecordDetail": {    "promptObject": {      "seed": 42,      "format": "webp",      "prompt": "Create detailed line art with enhanced edge detection",      "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",      "guidance": 5.0,      "num_outputs": 2,      "output_quality": 90,      "disable_safety_checker": false,      "megapixels": "1",      "num_inference_steps": 50    },    "resultObject": [      "development/images/2025_10_27_15_43_26_155_702365.webp",      "development/images/2025_10_27_15_43_26_156_702366.webp"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": [    "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_27_15_43_26_155_702365.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251027%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251027T084331Z&X-Amz-Expires=604800&X-Amz-Signature=5a66ff004deed5654ac44a823be7c4d1c8850503cb66a4445ce745c5caec5525&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject",    "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_27_15_43_26_156_702366.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251027%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251027T084331Z&X-Amz-Expires=604800&X-Amz-Signature=5a66ff004deed5654ac44a823be7c4d1c8850503cb66a4445ce745c5caec5525&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"  ]}}
```

---

## Use Cases​

- **Edge detection research**: Experiment with different edge detection algorithms and parameters
- **Line art generation**: Create multiple variations of line drawings from photographs
- **Technical drawing development**: Generate precise technical illustrations with edge emphasis
- **Artistic experimentation**: Explore creative edge-based transformations and effects
- **Batch processing workflows**: Generate multiple edge-processed variations for comparison
- **Computer vision preprocessing**: Prepare images for edge-based computer vision tasks

---

## Tips for Best Results​

- **Generate multiple outputs**: Use 2-4 variations to explore different edge interpretations
- **Higher inference steps**: Use 50-100 steps for research-quality edge detection
- **Fine-tune quality settings**: Higher quality (90-100) for detailed edge work
- **Experiment with guidance**: Lower values (2-4) for subtle edges, higher (6-10) for bold lines
- **Use appropriate resolution**: 1 MP for detailed edge work, 0.25 MP for fast iteration
- **WebP for line art**: Excellent compression for edge-heavy content
- **Document edge parameters**: Save successful configurations for consistent results
- **Progressive refinement**: Start with lower settings, increase for final detailed output

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-canny-pro-image-text-editor -->

Professional-grade edge-aware AI image editing model designed for precise structural control. Flux Canny Pro specializes in understanding and manipulating image edges and contours, enabling sophisticated edits that preserve important structural details while allowing creative transformations.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-canny-pro |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation | - |
| seed | number | No | Random seed for reproducibility (0-4294967295) | 0 |
| steps | number | No | Number of inference steps for generation quality | 28 |
| prompt_upsampling | boolean | No | Enable advanced prompt interpretation | false |
| guidance | number | No | How closely to follow the prompt (1.0-20.0) | 3.5 |
| safety_tolerance | number | No | Content safety threshold (1-6) | 2 |
| format | string | No | Output image format (jpg, png, webp) | jpg |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-canny-pro",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Transform into a pencil sketch while preserving edge details",    "seed": 42,    "steps": 28,    "prompt_upsampling": true,    "guidance": 3.5,    "safety_tolerance": 2,    "format": "jpg"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'black-forest-labs/flux-canny-pro',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_42_40_711_human.jpg',    prompt: 'Transform into a pencil sketch while preserving edge details',    seed: 42,    steps: 28,    prompt_upsampling: true,    guidance: 3.5,    safety_tolerance: 2,    format: 'jpg'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-canny-pro","promptObject": {  "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",  "prompt": "Transform into a pencil sketch while preserving edge details",  "seed": 42,  "steps": 28,  "prompt_upsampling": True,  "guidance": 3.5,  "safety_tolerance": 2,  "format": "jpg"}}response = requests.post(url, headers=headers, json=data)
```

---

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Description of desired edge-aware edits
Seed for reproducible results (0-4294967295)
Number of inference steps (1-50)
Enhance prompt with AI
How closely to follow prompt (1.0-20.0)
Content filtering level (1-6)
Output image format

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-canny-pro",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Transform into a pencil sketch while preserving edge details",    "seed": 42,    "steps": 28,    "prompt_upsampling": false,    "guidance": 3.5,    "safety_tolerance": 2,    "format": "jpg"  }}'
```

---

## Response Format​

### Success Response (200)​

```
{"aiRecord": {  "uuid": "ac32acf4-0b2e-400e-9edf-cb3086c30a2c",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 8164605,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-27T05:06:17.651Z",    "updatedBy": "SYSTEM"  },  "model": "black-forest-labs/flux-canny-pro",  "type": "IMAGE_EDITOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-27T08:43:17.647Z",  "aiRecordDetail": {    "promptObject": {      "seed": 42,      "steps": 28,      "format": "jpg",      "prompt": "Transform into a pencil sketch while preserving edge details",      "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",      "guidance": 3.5,      "safety_tolerance": 2,      "prompt_upsampling": false    },    "resultObject": [      "development/images/2025_10_27_15_43_26_155_702365.jpg"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_27_15_43_26_155_702365.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251027%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251027T084331Z&X-Amz-Expires=604800&X-Amz-Signature=5a66ff004deed5654ac44a823be7c4d1c8850503cb66a4445ce745c5caec5525&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

## Use Cases​

- **Edge-preserving style transfer**: Apply artistic styles while maintaining structural integrity
- **Architectural visualization**: Enhance building outlines and structural details
- **Technical illustrations**: Create precise line drawings from photographs
- **Logo and graphic design**: Convert images to clean vector-like representations
- **Product sketching**: Transform product photos into technical sketches
- **Portrait line art**: Create detailed line drawings from portrait photos

---

## Tips for Best Results​

- **Emphasize edge preservation**: Use terms like "preserve edges", "maintain structure", "sharp outlines"
- **Specify line qualities**: "thin lines", "bold contours", "detailed edges", "clean boundaries"
- **Higher steps for precision**: Use 35-50 steps for detailed edge-aware transformations
- **Moderate guidance values**: 3-5 works well for balanced edge preservation and creativity
- **Consider contrast**: High-contrast source images produce better edge detection
- **Test different seeds**: Edge processing can vary significantly with random variations
- **JPEG for line art**: Good balance for edge-heavy content with smaller file sizes

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-depth-dev-image-text-editor -->

Development-grade depth-aware AI image editing model optimized for experimentation and creative workflows. Flux Depth Dev offers advanced control over depth processing with comprehensive parameter customization for developers and researchers.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-depth-dev |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation | - |
| go_fast | number | No | Enable fastest generation mode | false |
| num_inference_steps | number | No | Number of denoising steps for quality | 28 |
| guidance | number | No | How closely to follow the prompt (1.0-20.0) | 3.5 |
| seed | number | No | Random seed for reproducibility (0-4294967295) | 0 |
| output_quality | number | No | Output image quality (1-100) | 80 |
| disable_safety_checker | boolean | No | Disable content safety filtering | false |
| megapixels | string | No | Output resolution (1, 0.25) | 1 |
| format | string | No | Output image format (webp, jpg, png) | webp |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-depth-dev",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Create dramatic depth effects with cinematic lighting",    "num_inference_steps": 50,    "guidance": 5.0,    "seed": 42,    "output_quality": 90,    "disable_safety_checker": false,    "megapixels": "1",    "format": "webp"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'black-forest-labs/flux-depth-dev',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_42_40_711_human.jpg',    prompt: 'Create dramatic depth effects with cinematic lighting',    num_inference_steps: 50,    guidance: 5.0,    seed: 42,    output_quality: 90,    disable_safety_checker: false,    megapixels: '1',    format: 'webp'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-depth-dev","promptObject": {  "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",  "prompt": "Create dramatic depth effects with cinematic lighting",  "num_inference_steps": 50,  "guidance": 5.0,  "seed": 42,  "output_quality": 90,  "disable_safety_checker": False,  "megapixels": "1",  "format": "webp"}}response = requests.post(url, headers=headers, json=data)
```

---

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Description of desired depth-aware edits
Enable fastest generation mode
Number of denoising steps (1-100)
How closely to follow prompt (1.0-20.0)
Seed for reproducible results (0-4294967295)
Image quality level (1-100)
Disable content safety filtering
Output image resolution
Output image format

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-depth-dev",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Create dramatic depth effects with cinematic lighting",    "num_inference_steps": 28,    "guidance": 3.5,    "seed": 42,    "output_quality": 80,    "disable_safety_checker": false,    "megapixels": "1",    "format": "webp"  }}'
```

---

## Response Format​

### Success Response (200)​

```
{"aiRecord": {  "uuid": "ac32acf4-0b2e-400e-9edf-cb3086c30a2c",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 8164605,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-27T05:06:17.651Z",    "updatedBy": "SYSTEM"  },  "model": "black-forest-labs/flux-depth-dev",  "type": "IMAGE_EDITOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-27T08:43:17.647Z",  "aiRecordDetail": {    "promptObject": {      "seed": 42,      "format": "webp",      "prompt": "Create dramatic depth effects with cinematic lighting",      "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",      "guidance": 5.0,      "num_outputs": 2,      "output_quality": 90,      "disable_safety_checker": false,      "megapixels": "1",      "num_inference_steps": 50    },    "resultObject": [      "development/images/2025_10_27_15_43_26_155_702365.webp",      "development/images/2025_10_27_15_43_26_156_702366.webp"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": [    "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_27_15_43_26_155_702365.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251027%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251027T084331Z&X-Amz-Expires=604800&X-Amz-Signature=5a66ff004deed5654ac44a823be7c4d1c8850503cb66a4445ce745c5caec5525&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject",    "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_27_15_43_26_156_702366.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251027%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251027T084331Z&X-Amz-Expires=604800&X-Amz-Signature=5a66ff004deed5654ac44a823be7c4d1c8850503cb66a4445ce745c5caec5525&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"  ]}}
```

---

## Use Cases​

- **Experimental depth effects**: Test creative depth manipulations and effects
- **Research and development**: Explore depth-aware image processing techniques
- **Batch processing**: Generate multiple variations with different parameters
- **Quality comparison**: Test different inference steps and quality settings
- **Creative workflows**: Iterate quickly on depth-based artistic concepts
- **A/B testing**: Generate multiple outputs for comparison and selection

---

## Tips for Best Results​

- **Experiment with multiple outputs**: Generate 2-4 variations to find the best result
- **Higher inference steps**: Use 50-100 steps for research-quality outputs
- **Adjust quality settings**: Higher quality (90-100) for final outputs, lower (60-80) for iteration
- **Use appropriate resolution**: 1 MP for final quality, 0.25 MP for fast experimentation
- **Safety checker considerations**: Disable only when necessary and appropriate
- **WebP for efficiency**: Best compression for multiple outputs and iterations
- **Document successful parameters**: Save configurations that produce desired results
- **Progressive refinement**: Start with lower settings, then increase for final output

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-depth-pro-image-text-editor -->

Professional-grade depth-aware AI image editing model designed for advanced image manipulation. Flux Depth Pro specializes in understanding image depth and spatial relationships, enabling sophisticated edits that maintain proper perspective and depth cues.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-depth-pro |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation | - |
| seed | number | No | Random seed for reproducibility (0-4294967295) | 0 |
| steps | number | No | Number of inference steps for generation quality | 28 |
| prompt_upsampling | boolean | No | Enable advanced prompt interpretation | false |
| guidance | number | No | How closely to follow the prompt (1.0-20.0) | 3.5 |
| safety_tolerance | number | No | Content safety threshold (1-6) | 2 |
| format | string | No | Output image format (jpg, png, webp) | jpg |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-depth-pro",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Add realistic depth blur to background while keeping subject sharp",    "seed": 42,    "steps": 28,    "prompt_upsampling": true,    "guidance": 3.5,    "safety_tolerance": 2,    "format": "jpg"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'black-forest-labs/flux-depth-pro',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_42_40_711_human.jpg',    prompt: 'Add realistic depth blur to background while keeping subject sharp',    seed: 42,    steps: 28,    prompt_upsampling: true,    guidance: 3.5,    safety_tolerance: 2,    format: 'jpg'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-depth-pro","promptObject": {  "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",  "prompt": "Add realistic depth blur to background while keeping subject sharp",  "seed": 42,  "steps": 28,  "prompt_upsampling": True,  "guidance": 3.5,  "safety_tolerance": 2,  "format": "jpg"}}response = requests.post(url, headers=headers, json=data)
```

---

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Description of desired depth-aware edits
Seed for reproducible results (0-4294967295)
Number of inference steps (1-50)
Enhance prompt with AI
How closely to follow prompt (1.0-20.0)
Content filtering level (1-6)
Output image format

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-depth-pro",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Add realistic depth blur to background while keeping subject sharp",    "seed": 42,    "steps": 28,    "prompt_upsampling": false,    "guidance": 3.5,    "safety_tolerance": 2,    "format": "jpg"  }}'
```

---

## Response Format​

### Success Response (200)​

```
{"aiRecord": {  "uuid": "ac32acf4-0b2e-400e-9edf-cb3086c30a2c",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 8164605,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-27T05:06:17.651Z",    "updatedBy": "SYSTEM"  },  "model": "black-forest-labs/flux-depth-pro",  "type": "IMAGE_EDITOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-27T08:43:17.647Z",  "aiRecordDetail": {    "promptObject": {      "seed": 42,      "steps": 28,      "format": "jpg",      "prompt": "Add realistic depth blur to background while keeping subject sharp",      "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",      "guidance": 3.5,      "safety_tolerance": 2,      "prompt_upsampling": false    },    "resultObject": [      "development/images/2025_10_27_15_43_26_155_702365.jpg"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_27_15_43_26_155_702365.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251027%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251027T084331Z&X-Amz-Expires=604800&X-Amz-Signature=5a66ff004deed5654ac44a823be7c4d1c8850503cb66a4445ce745c5caec5525&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

## Use Cases​

- **Depth of field effects**: Create realistic bokeh and background blur
- **3D scene enhancement**: Add depth cues to flat images
- **Portrait enhancement**: Professional depth-based portrait effects
- **Architectural visualization**: Emphasize spatial relationships in buildings
- **Product photography**: Create layered depth for compelling product shots
- **Cinematic effects**: Apply depth-based lighting and atmosphere

---

## Tips for Best Results​

- **Describe depth relationships**: "foreground sharp, background blurred", "layers of depth"
- **Use spatial terminology**: "near", "far", "in front of", "behind", "depth of field"
- **Higher steps for quality**: Use 35-50 steps for complex depth effects
- **Adjust guidance carefully**: Lower values (2-4) for subtle effects, higher (5-8) for dramatic changes
- **Consider lighting**: Depth effects work best with proper lighting cues
- **Test different seeds**: Depth processing can vary significantly with different seeds
- **Use JPEG for efficiency**: Good balance of quality and file size for depth-processed images

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-kontext-dev-image-text-editor -->

Development-focused AI image editing model with advanced parameter control and high-quality output. Perfect for developers and researchers who need fine-grained control over the image generation process.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-kontext-dev |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation | - |
| aspect_ratio | string | No | Output aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | match_input_image |
| num_inference_steps | number | No | Number of denoising steps (1-50) | 28 |
| guidance | number | No | Guidance scale for prompt adherence (1.0-20.0) | 3.5 |
| seed | number | No | Random seed for reproducibility (0-4294967295) | 0 |
| output_quality | number | No | Output quality level (0-100) | 80 |
| disable_safety_checker | boolean | No | Disable content safety filtering | false |
| go_fast | boolean | No | Enable faster processing with reduced quality | false |
| format | string | No | Output image format (png, jpeg, webp) | webp |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-kontext-dev","promptObject": {  "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",  "prompt": "transform into a professional studio portrait with dramatic lighting and elegant composition",  "aspect_ratio": "match_input_image",  "num_inference_steps": 28,  "guidance": 3.5,  "seed": 0,  "output_quality": 80,  "disable_safety_checker": false,  "go_fast": true,  "format": "webp"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'flux-kontext-dev',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_42_40_711_human.jpg',    prompt: 'transform into a professional studio portrait with dramatic lighting and elegant composition',    aspect_ratio: 'match_input_value',    num_inference_steps: 30,    guidance: 8.0,    seed: 12345,    output_quality: 'high'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-kontext-dev","promptObject": {  "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",  "prompt": "transform into a professional studio portrait with dramatic lighting and elegant composition",  "aspect_ratio": "match_input_image",  "num_inference_steps": 28,  "guidance": 3.5,  "seed": 0,  "output_quality": 80,  "disable_safety_checker": False,  "go_fast": True,  "format": "webp"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Describe the transformation you want to apply
Output aspect ratio
Number of denoising steps (1-50)
Guidance scale for prompt adherence (1.0-20.0)
Random seed for reproducibility (0-4294967295)
Output quality level (0-100)
Disable content safety filtering
Enable faster processing with reduced quality
Output image format

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-kontext-dev",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "transform into a professional studio portrait with dramatic lighting and elegant composition",    "aspect_ratio": "match_input_image",    "num_inference_steps": 28,    "guidance": 3.5,    "seed": 0,    "output_quality": 80,    "disable_safety_checker": false,    "go_fast": true,    "format": "webp"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e8e3d645-d5a4-4c18-975b-95395d3b49e1",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "model": "black-forest-labs/flux-kontext-dev",  "type": "IMAGE_EDITOR",  "status": "SUCCESS",  "createdAt": "2025-10-24T08:00:44.752Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",      "prompt": "transform into a professional studio portrait with dramatic lighting and elegant composition",      "aspect_ratio": "match_input_image",      "num_inference_steps": 28,      "guidance": 3.5,      "seed": 0,      "output_quality": 80,      "disable_safety_checker": false,      "go_fast": true,      "format": "webp"    },    "resultObject": [      "development/images/2025_10_24_15_00_52_401_480067.png"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_24_15_00_52_401_480067.png?X-Amz-Algorithm=AWS4-HMAC-SHA256..."}}
```

## Use Cases​

- **Development & Testing**: Fine-tune parameters for optimal results in research environments
- **Professional Photography**: High-quality portrait and commercial photography enhancement
- **Creative Projects**: Artistic transformations with precise control over generation parameters
- **Content Creation**: Platform-optimized imagery with customizable quality levels
- **Prototyping**: Rapid iteration with adjustable inference steps and guidance

## Tips for Best Results​

1. Parameter Tuning:
Use higher inference steps (30-50) for better qualityAdjust guidance scale (7.5-10.0) for prompt adherenceSet output quality to "high" for final production images
2. Development Workflow:
Start with "draft" quality for quick iterationsUse consistent seeds for reproducible resultsFine-tune guidance for your specific use case
3. Quality Optimization:
Higher inference steps = better quality but slower generationStandard quality sufficient for most use casesUse specific aspect ratios for platform requirements

Development Focus

This model provides extensive parameter control ideal for developers and researchers who need fine-grained control over the generation process.

- **Creative experimentation**: Explore different guidance scales and inference steps for artistic effects
- **Batch processing**: Use consistent seeds for reproducible results across image sets
- **Quality control**: Adjust output quality based on speed vs quality requirements
- **Custom workflows**: Integrate precise parameter control into automated image processing pipelines

---

## Tips for Best Results​

- **Adjust inference steps for quality**: Use 30-50 steps for high quality, 15-25 for faster results
- **Fine-tune guidance scale**: Higher values (10-15) for strict prompt adherence, lower (5-8) for creative freedom
- **Use consistent seeds**: Save successful seeds for reproducible results across similar images
- **Match quality to use case**: Use 'high' for final outputs, 'draft' for quick previews
- **Experiment with aspect ratios**: Choose ratios that complement your subject matter
- **Balance speed vs quality**: Lower inference steps and draft quality for rapid iteration

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-kontext-dev-lora-image-text-editor -->

Advanced AI image editing with customizable LoRA model fine-tuning and flexible output control. Perfect for developers who need specialized styling and precise control over image transformations.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-kontext-dev-lora |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation | - |
| lora_weights | string | No | LoRA model weights URL for specialized fine-tuning | - |
| lora_strength | number | No | Strength of LoRA model influence (0.0-2.0) | 1.0 |
| aspect_ratio | string | No | Output aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | match_input_image |
| megapixels | number | No | Output resolution in megapixels (0.25-4.0) | 1.0 |
| num_inference_steps | number | No | Number of denoising steps (1-50) | 28 |
| guidance | number | No | Guidance scale for prompt adherence (1.0-20.0) | 3.5 |
| seed | number | No | Random seed for reproducibility (0-4294967295) | 0 |
| output_quality | number | No | Output quality level (0-100) | 80 |
| disable_safety_checker | boolean | No | Disable content safety filtering | false |
| go_fast | boolean | No | Enable faster processing with reduced quality | false |
| format | string | No | Output image format (png, jpeg, webp) | webp |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-kontext-dev-lora","promptObject": {  "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",  "prompt": "transform into a cinematic portrait with dramatic lighting",  "lora_weights": "https://huggingface.co/fofr/flux-kontext-dev-ps1-lora/resolve/main/flux-kontext-dev-ps1-lora.safetensors",  "lora_strength": 1.0,  "aspect_ratio": "match_input_image",  "megapixels": "1",  "num_inference_steps": 28,  "guidance": 3.5,  "seed": 0,  "output_quality": 80,  "disable_safety_checker": false,  "go_fast": true,  "format": "webp"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'flux-kontext-dev-lora',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_42_40_711_human.jpg',    prompt: 'transform into a cinematic portrait with dramatic lighting',    lora_weights: 'portrait-pro',    lora_strength: 0.8,    aspect_ratio: 'match_input_value',    megapixels: "1"  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-kontext-dev-lora","promptObject": {  "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",  "prompt": "transform into a cinematic portrait with dramatic lighting",  "lora_weights": "https://huggingface.co/fofr/flux-kontext-dev-ps1-lora/resolve/main/flux-kontext-dev-ps1-lora.safetensors",  "lora_strength": 1.0,  "aspect_ratio": "match_input_image",  "megapixels": "1",  "num_inference_steps": 28,  "guidance": 3.5,  "seed": 0,  "output_quality": 80,  "disable_safety_checker": False,  "go_fast": True,  "format": "webp"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Describe the transformation you want to apply
LoRA model weights URL from HuggingFace
Strength of LoRA model influence (0.0-2.0)
Output aspect ratio
Output resolution in megapixels (0.25 or 1)
Number of denoising steps (1-50)
Guidance scale for prompt adherence (1.0-20.0)
Random seed for reproducibility (0-4294967295)
Output quality level (0-100)
Disable content safety filtering
Enable faster processing with reduced quality
Output image format

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-kontext-dev-lora",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "transform into a cinematic portrait with dramatic lighting",    "lora_weights": "https://huggingface.co/fofr/flux-kontext-dev-ps1-lora/resolve/main/flux-kontext-dev-ps1-lora.safetensors",    "lora_strength": 1,    "aspect_ratio": "match_input_image",    "megapixels": "1",    "num_inference_steps": 28,    "guidance": 3.5,    "seed": 0,    "output_quality": 80,    "disable_safety_checker": false,    "go_fast": true,    "format": "webp"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e8e3d645-d5a4-4c18-975b-95395d3b49e1",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "model": "black-forest-labs/flux-kontext-dev-lora",  "type": "IMAGE_EDITOR",  "status": "SUCCESS",  "createdAt": "2025-10-24T08:00:44.752Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",      "prompt": "transform into a cinematic portrait with dramatic lighting",      "lora_weights": "https://huggingface.co/fofr/flux-kontext-dev-ps1-lora/resolve/main/flux-kontext-dev-ps1-lora.safetensors",      "lora_strength": 1.0,      "aspect_ratio": "match_input_image",      "megapixels": 1.0,      "num_inference_steps": 28,      "guidance": 3.5,      "seed": 0,      "output_quality": 80,      "disable_safety_checker": false,      "go_fast": true,      "format": "webp"    },    "resultObject": [      "development/images/2025_10_24_15_00_52_401_480067.png"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_24_15_00_52_401_480067.png?X-Amz-Algorithm=AWS4-HMAC-SHA256..."}}
```

## Use Cases​

- **Portrait Photography**: Professional headshots with specialized portrait LoRA weights
- **Artistic Transformations**: Creative style transfers using artistic LoRA models
- **Product Photography**: Enhanced product images with commercial-grade LoRA weights
- **Landscape Enhancement**: Nature photography improvements with landscape-specific models
- **Fashion Photography**: Beauty and fashion content with specialized fine-tuning
- **Architectural Visualization**: Building and interior design with architectural LoRA weights

## Tips for Best Results​

1. LoRA Weight Selection:
Use portrait-pro for people, landscape-hd for natureProduct-studio for commercial photographyArtistic-style for creative transformations
2. Strength Optimization:
Start with moderate strength (0.6-0.8)Higher values for stronger style influenceLower values for subtle enhancements
3. Resolution Planning:
Higher megapixels for print qualityStandard resolution for web contentConsider processing time vs. quality needs

LoRA Customization

Experiment with different LoRA weight combinations to achieve unique artistic effects. Each LoRA model specializes in specific content types and styles.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-kontext-max-image-text-editor -->

Premium AI image editing model with maximum quality output and advanced contextual understanding. Flux Kontext Max excels at complex transformations while preserving image coherence and maintaining natural-looking results.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-kontext-max |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation | - |
| aspect_ratio | string | No | Output aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | match_input_image |
| prompt_upsampling | boolean | No | Enable advanced prompt interpretation | false |
| seed | number | No | Random seed for reproducibility (0-4294967295) | 0 |
| safety_tolerance | number | No | Content safety threshold (1-6) | 2 |
| format | string | No | Output image format (png, jpeg, webp) | png |

### Supported Aspect Ratios​

| Ratio | Use Case |
| --- | --- |
| 1:1 | Square images, social media posts |
| 16:9 | Widescreen, video thumbnails |
| 9:16 | Vertical video, mobile screens |
| 3:2 | Standard photography |
| 2:3 | Portrait photography |
| 4:5 | Instagram posts |
| 5:4 | Landscape photography |

### Quality Settings​

| Setting | Range | Description |
| --- | --- | --- |
| Safety Tolerance | 1-6 | Content filtering sensitivity (1=strict, 6=permissive) |
| Prompt Upsampling | true/false | Enhanced prompt interpretation |
| Format | png/jpeg/webp | Output image format |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-kontext-max","promptObject": {  "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",  "prompt": "transform into a professional studio portrait with dramatic lighting and elegant composition",  "aspect_ratio": "match_input_image",  "prompt_upsampling": true,  "seed": 42,  "safety_tolerance": 3,  "format": "png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'black-forest-labs/flux-kontext-max',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_42_40_711_human.jpg',    prompt: 'transform into a professional studio portrait with dramatic lighting and elegant composition',    aspect_ratio: 'match_input_image',    prompt_upsampling: true,    seed: 42,    safety_tolerance: 3,    format: 'png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-kontext-max","promptObject": {  "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",  "prompt": "transform into a professional studio portrait with dramatic lighting and elegant composition",  "aspect_ratio": "match_input_image",  "prompt_upsampling": True,  "seed": 42,  "safety_tolerance": 3,  "format": "png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Describe the transformation you want to apply
Output aspect ratio
Enable advanced prompt interpretation
Random seed for reproducibility (0-4294967295)
Content safety threshold (1-6, higher = more permissive)
Output image format

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-kontext-max",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "transform into a professional studio portrait with dramatic lighting and elegant composition",    "aspect_ratio": "match_input_image",    "prompt_upsampling": true,    "seed": 42,    "safety_tolerance": 3,    "format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e8e3d645-d5a4-4c18-975b-95395d3b49e1",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "model": "black-forest-labs/flux-kontext-max",  "type": "IMAGE_EDITOR",  "status": "SUCCESS",  "createdAt": "2025-10-24T08:00:44.752Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",      "prompt": "transform into a professional studio portrait with dramatic lighting and elegant composition",      "aspect_ratio": "match_input_image",      "prompt_upsampling": true,      "seed": 42,      "safety_tolerance": 3,      "format": "png"    },    "resultObject": [      "development/images/2025_10_24_15_00_52_401_480067.png"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_24_15_00_52_401_480067.png?X-Amz-Algorithm=AWS4-HMAC-SHA256..."}}
```

## Use Cases​

- **Professional Photography**: High-quality portraits, product shots, architectural imagery
- **Digital Art**: Detailed illustrations, concept art, fine art pieces
- **Commercial Design**: Marketing materials, advertising campaigns, brand content
- **Creative Projects**: Style transfers, artistic transformations, mood adjustments
- **Social Media**: Platform-optimized content creation in various aspect ratios

## Tips for Best Results​

1. Quality Settings:
Enable prompt upsampling for complex descriptionsUse appropriate safety tolerance for your content typeChoose PNG for maximum quality, JPEG for smaller files
2. Aspect Ratio Planning:
Select ratios that match your intended use caseConsider platform requirements (Instagram 1:1, Stories 9:16)Use 16:9 for presentations and widescreen content
3. Prompt Optimization:
Be specific about style, lighting, and compositionInclude technical photography or art termsReference specific artistic styles or techniques

Safety Filters

Content filtering is automatically applied. Adjust safety tolerance (1-6) to balance creative freedom with content guidelines.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-kontext-pro-image-text-editor -->

Professional-grade AI image editing model designed for commercial applications. Flux Kontext Pro strikes the perfect balance between processing speed and output quality, delivering consistently excellent results with advanced contextual intelligence.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-kontext-pro |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation | - |
| aspect_ratio | string | No | Output aspect ratio (1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4) | match_input_image |
| prompt_upsampling | boolean | No | Enable advanced prompt interpretation | false |
| seed | number | No | Random seed for reproducibility (0-4294967295) | 0 |
| safety_tolerance | number | No | Content safety threshold (1-6) | 2 |
| format | string | No | Output image format (png, jpeg, webp) | png |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-kontext-pro",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Transform this into a professional headshot with clean background",    "aspect_ratio": "match_input_image",    "prompt_upsampling": true,    "seed": 42,    "safety_tolerance": 2,    "format": "png"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'black-forest-labs/flux-kontext-pro',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_42_40_711_human.jpg',    prompt: 'Transform this into a professional headshot with clean background',    aspect_ratio: 'match_input_image',    prompt_upsampling: true,    seed: 42,    safety_tolerance: 2,    format: 'png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "black-forest-labs/flux-kontext-pro","promptObject": {  "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",  "prompt": "Transform this into a professional headshot with clean background",  "aspect_ratio": "match_input_image",  "prompt_upsampling": True,  "seed": 42,  "safety_tolerance": 2,  "format": "png"}}response = requests.post(url, headers=headers, json=data)
```

---

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Description of desired edits
Output image aspect ratio
Enhance prompt with AI
Seed for reproducible results (0-4294967295)
Content filtering level (1-6)
Output image format

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "black-forest-labs/flux-kontext-pro",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Transform this into a professional headshot with clean background",    "aspect_ratio": "match_input_image",    "prompt_upsampling": false,    "seed": 42,    "safety_tolerance": 2,    "format": "png"  }}'
```

---

## Response Format​

### Success Response (200)​

```
{"aiRecord": {  "uuid": "ac32acf4-0b2e-400e-9edf-cb3086c30a2c",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 8164605,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-27T05:06:17.651Z",    "updatedBy": "SYSTEM"  },  "model": "black-forest-labs/flux-kontext-pro",  "type": "IMAGE_EDITOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-27T08:43:17.647Z",  "aiRecordDetail": {    "promptObject": {      "seed": 42,      "format": "png",      "prompt": "Transform this into a professional headshot with clean background",      "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",      "aspect_ratio": "match_input_image",      "safety_tolerance": 2,      "prompt_upsampling": false    },    "resultObject": [      "development/images/2025_10_27_15_43_26_155_702365.undefined"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_27_15_43_26_155_702365.undefined?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251027%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251027T084331Z&X-Amz-Expires=604800&X-Amz-Signature=5a66ff004deed5654ac44a823be7c4d1c8850503cb66a4445ce745c5caec5525&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

## Use Cases​

- **Professional portraits**: Transform casual photos into professional headshots
- **Product photography**: Enhance product images for e-commerce
- **Social media content**: Create engaging posts with perfect aspect ratios
- **Marketing materials**: Generate visuals for campaigns and advertisements
- **Background replacement**: Replace or enhance image backgrounds
- **Style transfer**: Apply artistic styles while preserving subject details

---

## Tips for Best Results​

- **Be specific in prompts**: Include style, lighting, and composition details
- **Use professional terminology**: "studio lighting", "high resolution", "commercial quality"
- **Match aspect ratios**: Choose the right ratio for your intended platform
- **Enable prompt upsampling**: For complex edits requiring detailed instructions
- **Set appropriate safety tolerance**: Use levels 1-3 for commercial applications
- **Save successful seeds**: Reuse seeds that produce desired results
- **Test different formats**: PNG for quality, JPEG for smaller files

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/gemini-3-1-flash-image-preview-image-text-editor -->

Fast and efficient AI image editing model powered by Google's Gemini 3.1 Flash technology, designed for image transformations using reference images. This model supports flexible aspect ratios and multiple image sizes, making it ideal for high-volume editing workflows that require speed and quality.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must begemini-3.1-flash-image-preview |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation | - |
| imageSize | string | Yes | Image size quality. Must be one of: "512", "1K", "2K", or "4K" | 1K |
| referenceImage1 | string | No | Path to first reference image (uploaded via Asset API) | - |
| referenceImage2 | string | No | Path to second reference image (uploaded via Asset API) | - |
| temperature | number | No | Controls randomness in generation (0.0-2.0). Higher values produce more creative results | 1.0 |
| topP | number | No | Nucleus sampling parameter (0.0-1.0). Controls diversity of output | 0.95 |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "gemini-3.1-flash-image-preview",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette",    "imageSize": "2K",    "referenceImage1": "development/images/uploaded_reference_1.jpg",    "referenceImage2": "development/images/uploaded_reference_2.jpg",    "temperature": 1.0,    "topP": 0.95  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'gemini-3.1-flash-image-preview',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_42_40_711_human.jpg',    prompt: 'Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette',    imageSize: '2K',    referenceImage1: 'development/images/uploaded_reference_1.jpg',    referenceImage2: 'development/images/uploaded_reference_2.jpg',    temperature: 1.0,    topP: 0.95  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "gemini-3.1-flash-image-preview","promptObject": {"imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg","prompt": "Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette","imageSize": "2K","referenceImage1": "development/images/uploaded_reference_1.jpg","referenceImage2": "development/images/uploaded_reference_2.jpg","temperature": 1.0,"topP": 0.95}}response = requests.post(url, headers=headers, json=data)
```

---

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Description of desired transformation using reference images
Image size quality. Must be one of: 512, 1K, 2K, or 4K
Path to first reference image (uploaded via Asset API)
Path to second reference image (uploaded via Asset API)
Controls randomness (0.0-2.0). Higher = more creative
Nucleus sampling parameter (0.0-1.0). Controls diversity

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "gemini-3.1-flash-image-preview",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette",    "imageSize": "2K",    "referenceImage1": "",    "referenceImage2": "",    "temperature": 1,    "topP": 0.95  }}'
```

---

## Response Format​

### Success Response (200)​

```
{"aiRecord": {  "uuid": "ac32acf4-0b2e-400e-9edf-cb3086c30a2c",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/example",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 8164605,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-27T05:06:17.651Z",    "updatedBy": "SYSTEM"  },  "model": "gemini-3.1-flash-image-preview",  "type": "IMAGE_EDITOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-27T08:43:17.647Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette",      "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",      "imageSize": "2K",      "aspectRatio": "16:9",      "referenceImage1": "development/images/uploaded_reference_1.jpg",      "referenceImage2": "development/images/uploaded_reference_2.jpg",      "temperature": 1.0,      "topP": 0.95    },    "resultObject": [      "development/images/2025_10_27_15_43_26_155_702365.jpg"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_27_15_43_26_155_702365.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&..."}}
```

---

## Use Cases​

- **Style transfer with examples**: Use reference images to show exactly the desired artistic style with flexible output sizing
- **Brand consistency**: Match corporate visual styles using brand reference images across multiple aspect ratios
- **Color palette matching**: Adopt specific color schemes from reference materials efficiently at scale
- **Artistic emulation**: Replicate the style of specific artists or artworks with speed and quality
- **Product visualization**: Match product photography styles across catalogs with cost-effective generation
- **Creative direction**: Provide visual examples instead of text descriptions for fast, high-volume workflows
- **Multi-platform content**: Generate edited images in different aspect ratios for various platforms in one workflow

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/gemini-3-pro-image-preview-image-text-editor -->

Premium AI image editing model powered by Google's most advanced Gemini 3 Pro technology, designed for sophisticated image transformations using reference images. This model excels at understanding visual context from multiple reference images to create highly accurate and contextually aware edits with state-of-the-art reasoning capabilities.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must begemini-3-pro-image-preview |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation | - |
| imageSize | string | Yes | Image size quality. Must be one of: "1K", "2K", or "4K" | 1K |
| referenceImage1 | string | No | Path to first reference image (uploaded via Asset API) | - |
| referenceImage2 | string | No | Path to second reference image (uploaded via Asset API) | - |
| temperature | number | No | Controls randomness in generation (0.0-2.0). Higher values produce more creative results | 1.0 |
| topP | number | No | Nucleus sampling parameter (0.0-1.0). Controls diversity of output | 0.95 |

### Supported Image Sizes​

| Size | Description | Best For |
| --- | --- | --- |
| 1K | 1K quality | Standard quality, faster generation |
| 2K | 2K quality | High quality, balanced performance |
| 4K | 4K quality | Ultra-high quality, best detail |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "gemini-3-pro-image-preview",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette",    "imageSize": "2K",    "referenceImage1": "development/images/uploaded_reference_1.jpg",    "referenceImage2": "development/images/uploaded_reference_2.jpg",    "temperature": 1.0,    "topP": 0.95  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'gemini-3-pro-image-preview',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_42_40_711_human.jpg',    prompt: 'Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette',    imageSize: '2K',    referenceImage1: 'development/images/uploaded_reference_1.jpg',    referenceImage2: 'development/images/uploaded_reference_2.jpg',    temperature: 1.0,    topP: 0.95  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "gemini-3-pro-image-preview","promptObject": {"imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg","prompt": "Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette","imageSize": "2K","referenceImage1": "development/images/uploaded_reference_1.jpg","referenceImage2": "development/images/uploaded_reference_2.jpg","temperature": 1.0,"topP": 0.95}}response = requests.post(url, headers=headers, json=data)
```

---

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Description of desired transformation using reference images
Image size quality. Must be one of: 1K, 2K, or 4K
Path to first reference image (uploaded via Asset API)
Path to second reference image (uploaded via Asset API)
Controls randomness (0.0-2.0). Higher = more creative
Nucleus sampling parameter (0.0-1.0). Controls diversity

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "gemini-3-pro-image-preview",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette",    "imageSize": "2K",    "referenceImage1": "",    "referenceImage2": "",    "temperature": 1,    "topP": 0.95  }}'
```

---

## Response Format​

### Success Response (200)​

```
{"aiRecord": {  "uuid": "ac32acf4-0b2e-400e-9edf-cb3086c30a2c",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 8164605,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-27T05:06:17.651Z",    "updatedBy": "SYSTEM"  },  "model": "gemini-3-pro-image-preview",  "type": "IMAGE_EDITOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-27T08:43:17.647Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette",      "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",      "imageSize": "2K",      "referenceImage1": "development/images/uploaded_reference_1.jpg",      "referenceImage2": "development/images/uploaded_reference_2.jpg",      "temperature": 1.0,      "topP": 0.95    },    "resultObject": [      "development/images/2025_10_27_15_43_26_155_702365.jpg"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_27_15_43_26_155_702365.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251027%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251027T084331Z&X-Amz-Expires=604800&X-Amz-Signature=5a66ff004deed5654ac44a823be7c4d1c8850503cb66a4445ce745c5caec5525&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

## Use Cases​

- **Style transfer with examples**: Use reference images to show exactly the desired artistic style with premium quality
- **Brand consistency**: Match corporate visual styles using brand reference images with professional-grade output
- **Color palette matching**: Adopt specific color schemes from reference materials with superior understanding
- **Artistic emulation**: Replicate the style of specific artists or artworks with advanced reasoning
- **Product visualization**: Match product photography styles across catalogs with high-quality results
- **Creative direction**: Provide visual examples instead of text descriptions with state-of-the-art AI capabilities
- **Complex image transformations**: Leverage Gemini 3 Pro's advanced reasoning for sophisticated edits

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/gemini-flash-image-image-text-editor -->

Advanced AI image editing model powered by Google's Gemini 2.5 Flash, designed for sophisticated image transformations using reference images. This model excels at understanding visual context from multiple reference images to create highly accurate and contextually aware edits.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must begemini-2.5-flash-image |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation | - |
| referenceImage1 | string | No | Path to first reference image (uploaded via Asset API) | - |
| referenceImage2 | string | No | Path to second reference image (uploaded via Asset API) | - |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "gemini-2.5-flash-image",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette",    "referenceImage1": "development/images/uploaded_reference_1.jpg",    "referenceImage2": "development/images/uploaded_reference_2.jpg"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'gemini-2.5-flash-image',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_42_40_711_human.jpg',    prompt: 'Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette',    referenceImage1: 'development/images/uploaded_reference_1.jpg',    referenceImage2: 'development/images/uploaded_reference_2.jpg'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "gemini-2.5-flash-image","promptObject": {  "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",  "prompt": "Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette",  "referenceImage1": "development/images/uploaded_reference_1.jpg",  "referenceImage2": "development/images/uploaded_reference_2.jpg"}}response = requests.post(url, headers=headers, json=data)
```

---

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Description of desired transformation using reference images
Path to first reference image (uploaded via Asset API)
Path to second reference image (uploaded via Asset API)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "gemini-2.5-flash-image",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette",    "referenceImage1": "",    "referenceImage2": ""  }}'
```

---

## Response Format​

### Success Response (200)​

```
{"aiRecord": {  "uuid": "ac32acf4-0b2e-400e-9edf-cb3086c30a2c",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 8164605,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-27T05:06:17.651Z",    "updatedBy": "SYSTEM"  },  "model": "gemini-2.5-flash-image",  "type": "IMAGE_EDITOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-27T08:43:17.647Z",  "aiRecordDetail": {    "promptObject": {      "prompt": "Transform the style to match the reference images, maintaining the subject while adopting the artistic style and color palette",      "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",      "referenceImage1": "development/images/uploaded_reference_1.jpg",      "referenceImage2": "development/images/uploaded_reference_2.jpg"    },    "resultObject": [      "development/images/2025_10_27_15_43_26_155_702365.jpg"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_27_15_43_26_155_702365.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251027%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251027T084331Z&X-Amz-Expires=604800&X-Amz-Signature=5a66ff004deed5654ac44a823be7c4d1c8850503cb66a4445ce745c5caec5525&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

## Use Cases​

- **Style transfer with examples**: Use reference images to show exactly the desired artistic style
- **Brand consistency**: Match corporate visual styles using brand reference images
- **Color palette matching**: Adopt specific color schemes from reference materials
- **Artistic emulation**: Replicate the style of specific artists or artworks
- **Product visualization**: Match product photography styles across catalogs
- **Creative direction**: Provide visual examples instead of text descriptions

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/gpt-image-1-image-text-editor -->

Transform and enhance your images using natural language descriptions with OpenAI's GPT Image 1 model. This advanced text-based image editor allows you to modify existing images by describing the changes you want to see, from subtle style adjustments to dramatic transformations. Built on OpenAI's most sophisticated vision model, GPT Image 1 delivers exceptional quality with superior understanding of complex editing instructions.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must begpt-image-1 |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation (max 4000 characters) | - |
| size | string | Yes | Output image dimensions | 1024x1024 |
| n | number | Yes | Number of images to generate (1-10) | 1 |
| quality | string | No | Quality level of the generated image | medium |
| output_format | string | No | Output format for the processed image | png |
| output_compression | number | No | Compression level for output (0-100, higher = better quality) | 85 |
| background | string | No | Background handling for edited areas | auto |

### Size Options​

| Size | Description |
| --- | --- |
| 1024x1024 | Square format (1:1) |
| 1024x1536 | Portrait format (2:3) |
| 1536x1024 | Landscape format (3:2) |

### Quality Options​

| Quality | Description | Use Case |
| --- | --- | --- |
| low | Faster processing, reduced detail | Quick iterations, drafts, previews |
| medium | Balanced quality and speed | General editing, standard workflows |
| high | Maximum detail and refinement | Professional work, final outputs, detailed edits |

### Output Format Options​

| Format | Description | Best For |
| --- | --- | --- |
| png | Lossless format with transparency support | Professional use, detailed editing, archival quality |
| jpeg | Compressed format suitable for photographs | Web optimization, social media, smaller file sizes |
| webp | Modern format with superior compression | Web applications, modern browsers |

### Background Options​

| Background | Description |
| --- | --- |
| auto | AI automatically determines optimal background handling |
| preserve | Keep original background unchanged where possible |
| transparent | Generate transparent background in edited areas (PNG only) |
| white | Use white background for edited areas |
| black | Use black background for edited areas |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "gpt-image-1",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "transform into a watercolor painting style with soft brushstrokes and vibrant colors, maintaining the original composition",    "size": "1024x1024",    "n": 1,    "quality": "high",    "output_format": "png",        "background": "auto"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'gpt-image-1',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_10_29_882_cat.png',    prompt: 'transform into a watercolor painting style with soft brushstrokes and vibrant colors, maintaining the original composition',    size: '1024x1024',    n: 1,    quality: 'high',    output_format: 'png',          background: 'auto'  }})}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "gpt-image-1","promptObject": {  "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",  "prompt": "transform into a watercolor painting style with soft brushstrokes and vibrant colors, maintaining the original composition",  "size": "1024x1024",  "n": 1,  "quality": "high",  "output_format": "png",    "background": "auto"}}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Describe how you want to transform the image (max 4000 characters)
Dimensions of the output image
Number of edited images to generate (1-10)
Quality level affects detail, processing time, and credit cost
Format of the output image
Compression level (0-100, higher = better quality)
How to handle background in edited areas

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "gpt-image-1",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "transform into a watercolor painting style with soft brushstrokes and vibrant colors, maintaining the original composition",    "size": "1024x1024",    "n": 1,    "quality": "high",    "output_format": "png",    "background": "auto"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "i1m2e3d4-v5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 250000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T16:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-image-1",  "type": "IMAGE_EDITOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T16:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",      "prompt": "transform into a watercolor painting style with soft brushstrokes and vibrant colors, maintaining the original composition",      "size": "1024x1024",      "n": 1,      "quality": "high",      "output_format": "png",            "background": "auto"    },    "resultObject": [      "development/images/2025_01_15_16_00_30_001_edited.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_16_00_30_001_edited.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T160000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Creative Photo Editing & Enhancement​

- **Artistic Transformations**: Convert photographs into paintings, sketches, or digital art styles
- **Style Transfer**: Apply specific artistic styles while maintaining the original composition
- **Mood Adjustments**: Change lighting, atmosphere, and emotional tone of images
- **Color Grading**: Professional color correction and creative color manipulation
- **Texture Modifications**: Add or enhance textures like watercolor, oil paint, or pencil drawings

### Professional Photography​

- **Portrait Enhancement**: Refine lighting, skin tones, and overall aesthetic quality
- **Background Modifications**: Change or enhance backgrounds while preserving subjects
- **Lighting Adjustments**: Modify time of day, lighting direction, or intensity
- **Seasonal Variations**: Transform images to different seasons or weather conditions
- **Professional Refinement**: Polish images with subtle enhancements for client deliverables

### E-commerce & Product Photography​

- **Product Styling**: Modify product appearances, colors, or finishes
- **Environment Changes**: Place products in different settings or contexts
- **Lifestyle Integration**: Transform product shots into lifestyle imagery
- **Seasonal Adaptations**: Update product photography for different seasons or campaigns
- **Brand Consistency**: Ensure visual consistency across product catalogs

### Marketing & Advertising​

- **Campaign Customization**: Adapt creative assets for different markets or demographics
- **A/B Testing**: Generate variations of marketing images for performance testing
- **Localization**: Customize imagery for regional or cultural contexts
- **Trend Adaptation**: Update visuals to match current design trends
- **Social Media Optimization**: Create platform-specific variations of marketing materials

### Interior & Architectural Design​

- **Design Visualization**: Show different design concepts using the same base space
- **Style Exploration**: Experiment with various interior design styles
- **Color Scheme Testing**: Visualize different color palettes and material choices
- **Lighting Scenarios**: Show spaces under different lighting conditions
- **Client Presentations**: Present multiple design options efficiently

### Social Media & Content Creation​

- **Content Variations**: Create multiple versions for different social platforms
- **Aesthetic Consistency**: Maintain cohesive visual branding across posts
- **Engagement Optimization**: Enhance images to increase visual appeal and engagement
- **Story Enhancement**: Add creative effects that support narrative content
- **Trend Participation**: Quickly adapt images to participate in visual trends

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/gpt-image-1-mini-image-text-editor -->

Transform and enhance your images using natural language descriptions with OpenAI's GPT Image 1 Mini model. This cost-effective text-based image editor delivers fast, high-quality results for image modifications described through text prompts. Perfect for high-volume workflows, rapid iterations, and projects where speed and cost-efficiency are priorities without compromising on quality.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must begpt-image-1-mini |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation (max 4000 characters) | - |
| size | string | Yes | Output image dimensions | 1024x1024 |
| n | number | Yes | Number of images to generate (1-10) | 1 |
| quality | string | No | Quality level of the generated image | medium |
| output_format | string | No | Output format for the processed image | png |
| output_compression | number | No | Compression level for output (0-100, higher = better quality) | 85 |
| background | string | No | Background handling for edited areas | auto |

### Size Options​

| Size | Description |
| --- | --- |
| 1024x1024 | Square format (1:1) |
| 1024x1536 | Portrait format (2:3) |
| 1536x1024 | Landscape format (3:2) |

### Quality Options​

| Quality | Description | Use Case | Processing Speed |
| --- | --- | --- | --- |
| low | Fast processing with good quality | Quick iterations, drafts, previews | Fastest |
| medium | Balanced quality and speed | General editing, standard workflows | Fast |
| high | Enhanced detail and refinement | Professional work, final outputs | Moderate |

### Output Format Options​

| Format | Description | Best For |
| --- | --- | --- |
| png | Lossless format with transparency support | Professional use, detailed editing, archival quality |
| jpeg | Compressed format suitable for photographs | Web optimization, social media, smaller file sizes |
| webp | Modern format with superior compression | Web applications, modern browsers |

### Background Options​

| Background | Description |
| --- | --- |
| auto | AI automatically determines optimal background handling |
| preserve | Keep original background unchanged where possible |
| transparent | Generate transparent background in edited areas (PNG only) |
| white | Use white background for edited areas |
| black | Use black background for edited areas |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "gpt-image-1-mini",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "transform into a watercolor painting style with soft brushstrokes and vibrant colors",    "size": "1024x1024",    "n": 1,    "quality": "medium",    "output_format": "png",      "background": "auto"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'gpt-image-1-mini',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_10_29_882_cat.png',    prompt: 'transform into a watercolor painting style with soft brushstrokes and vibrant colors',    size: '1024x1024',    n: 1,    quality: 'medium',    output_format: 'png',          background: 'auto'  }})}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "gpt-image-1-mini","promptObject": {  "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",  "prompt": "transform into a watercolor painting style with soft brushstrokes and vibrant colors",  "size": "1024x1024",  "n": 1,  "quality": "medium",  "output_format": "png",  "background": "auto"}}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Describe how you want to transform the image (max 4000 characters)
Dimensions of the output image
Number of edited images to generate (1-10)
Quality level affects detail, processing time, and credit cost
Format of the output image
Compression level (0-100, higher = better quality)
How to handle background in edited areas

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "gpt-image-1-mini",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",    "prompt": "transform into a watercolor painting style with soft brushstrokes and vibrant colors",    "size": "1024x1024",    "n": 1,    "quality": "medium",    "output_format": "png",    "background": "auto"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "i1m2e3d4-v5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 28000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T16:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-image-1-mini",  "type": "IMAGE_EDITOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T16:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_10_29_882_cat.png",      "prompt": "transform into a watercolor painting style with soft brushstrokes and vibrant colors",      "size": "1024x1024",      "n": 1,      "quality": "medium",      "output_format": "png",          "background": "auto"    },    "resultObject": [      "development/images/2025_01_15_16_00_30_001_edited.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_16_00_30_001_edited.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T160000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### High-Volume Content Production​

- **Batch Processing**: Edit large numbers of images quickly and cost-effectively
- **Content Variation**: Generate multiple versions of images for A/B testing
- **Social Media Management**: Create platform-specific variations at scale
- **Marketing Campaigns**: Rapidly produce campaign assets with consistent styling
- **E-commerce Catalogs**: Process product images in bulk with uniform edits

### Rapid Creative Iteration​

- **Design Exploration**: Quickly test multiple creative directions
- **Client Previews**: Generate concept previews before final high-quality renders
- **Style Testing**: Experiment with different artistic approaches
- **Mood Boards**: Create visual references and style guides
- **Concept Development**: Iterate through ideas efficiently

### Cost-Sensitive Projects​

- **Startup Workflows**: Professional results with budget-friendly pricing
- **Content Marketing**: Regular content creation without excessive costs
- **Educational Projects**: Learning and experimentation with AI image editing
- **Personal Projects**: High-quality results for personal or portfolio work
- **Prototyping**: Test workflows before scaling to premium models

### Social Media & Digital Marketing​

- **Daily Content Creation**: Consistent posting without budget strain
- **Story Enhancement**: Quick edits for Instagram Stories, Reels, TikTok
- **Engagement Optimization**: Rapidly test visual variations to improve metrics
- **Platform Adaptation**: Create size and format variations for different channels
- **Trend Participation**: Quickly adapt images to current trends

### E-commerce & Product Photography​

- **Product Variations**: Show products in different styles or contexts
- **Seasonal Updates**: Adapt product imagery for holidays or seasons
- **Lifestyle Integration**: Transform product shots into lifestyle scenes
- **Color Variations**: Display products in multiple color options
- **Background Customization**: Place products in different environments

### Professional Photography Workflows​

- **Quick Edits**: Fast turnaround for time-sensitive projects
- **Style Presets**: Consistent editing across photo series
- **Client Previews**: Show editing concepts before final processing
- **Volume Work**: Events, real estate, or other high-volume photography
- **Portfolio Development**: Experiment with editing styles efficiently

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/gpt-image-2-image-text-editor -->

Edit and transform images using natural language descriptions with OpenAI's GPT Image 2 model. This premium image editing solution provides the highest creative fidelity with fully custom output dimensions, allowing you to modify, enhance, or completely reimagine any image while retaining full control over the output size.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must begpt-image-2 |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to edit | - |
| prompt | string | Yes | Description of the desired edits or transformations (max 4000 characters) | - |
| size | string | Yes | Output image dimensions inWxHformat (e.g.1024x1024) | - |
| quality | string | Yes | Quality level of the edited output | - |
| n | number | No | Number of variations to generate (1-10) | 1 |
| background | string | No | Background transparency mode | auto |
| output_format | string | No | Output format for the processed image | - |
| output_compression | number | No | Compression level (0-100, higher = better quality). Only applies whenoutput_formatisjpegorwebp | - |

### Size Constraints​

GPT Image 2 accepts any custom dimension in `WxH` format (e.g. `1024x1024`, `1280x720`) subject to the following rules:

| Constraint | Rule | Example |
| --- | --- | --- |
| Block size | Width and height must both be divisible by 16 | 1024x1024✓,1000x1000✗ |
| Minimum pixels | Width × Height ≥ 655,360 | 1024×640 = 655,360 ✓ |
| Maximum pixels | Width × Height ≤ 8,294,400 | 2880×2880 = 8,294,400 ✓ |
| Maximum edge | Max(width, height) ≤ 3,840 px | 3840×864 ✓, 4096×1024 ✗ |
| Aspect ratio | Max edge / Min edge ≤ 3:1 | 3072×1024 ✓, 3840×512 ✗ |

### Quality Options​

| Quality | Description | Use Case |
| --- | --- | --- |
| low | Faster processing, good quality | Quick previews, concept iterations |
| medium | Balanced quality and speed | Standard workflows, most projects |
| high | Maximum detail and fidelity | Professional work, final outputs |

### Background Options​

| Background | Description | Use Case |
| --- | --- | --- |
| auto | Model selects the best background mode | General purpose, recommended default |
| opaque | Solid background | Standard images, no transparency needed |

### Output Format Options​

| Format | Description | Best For |
| --- | --- | --- |
| png | Lossless format with transparency support | Professional use, highest quality |
| jpeg | Compressed format | Web optimization, smaller files |
| webp | Modern format with superior compression | Web applications |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "gpt-image-2",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_03_51_184_landscape.png",    "prompt": "Change the sky to a dramatic sunset with vivid orange and purple tones",    "size": "1536x1024",    "quality": "high",    "n": 1,    "background": "auto",    "output_format": "png"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'gpt-image-2',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_03_51_184_landscape.png',    prompt: 'Change the sky to a dramatic sunset with vivid orange and purple tones',    size: '1536x1024',    quality: 'high',    n: 1,    background: 'auto',    output_format: 'png'  }})}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "gpt-image-2","promptObject": {  "imageUrl": "development/images/2025_12_04_18_03_51_184_landscape.png",  "prompt": "Change the sky to a dramatic sunset with vivid orange and purple tones",  "size": "1536x1024",  "quality": "high",  "n": 1,  "background": "auto",  "output_format": "png"}}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to edit
Describe the desired edits or transformations (max 4000 characters)
Custom dimensions in WxH format. Both values must be divisible by 16. E.g. 1024x1024, 1536x1024, 1024x1536
Quality level affects detail and credit cost
Number of variations to generate (1-10)
Background transparency mode
Format of the output image
Compression level (0-100, higher = better quality)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "gpt-image-2",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_03_51_184_landscape.png",    "prompt": "Change the sky to a dramatic sunset with vivid orange and purple tones",    "size": "1024x1024",    "quality": "medium",    "n": 1,    "background": "auto",    "output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "c1d2e3f4-g5h6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "Jane Designer",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 180000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T11:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "gpt-image-2",  "type": "IMAGE_EDITOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T11:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_12_04_18_03_51_184_landscape.png",      "prompt": "Change the sky to a dramatic sunset with vivid orange and purple tones",      "size": "1536x1024",      "quality": "high",      "n": 1,      "background": "auto",      "output_format": "png"    },    "resultObject": [      "development/images/2025_01_15_11_00_45_001_landscape_edited.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_11_00_45_001_landscape_edited.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T110000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Photo Retouching**: Adjust lighting, color grading, and visual atmosphere
- **Style Transfer**: Transform an image's artistic style or aesthetic
- **Object Modification**: Change colors, textures, or appearance of specific elements
- **Environmental Changes**: Modify weather, time of day, or season
- **Content Enhancement**: Add, remove, or modify elements within images
- **Creative Exploration**: Generate multiple stylistic variations for creative projects
- **Product Photography**: Enhance product images for e-commerce or marketing

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/image-text-editor-tag -->

Edit and transform images using text prompts with AI models

[📄️GPT Image 2GPT Image 2 - AI-powered image editing with OpenAI latest model for highest quality results at custom dimensions](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/gpt-image-2-image-text-editor)
[📄️GPT Image 1GPT Image 1 - AI-powered text-based image editing with OpenAI most advanced vision model](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/gpt-image-1-image-text-editor)
[📄️GPT Image 1 MiniGPT Image 1 Mini - Cost-effective AI-powered text-based image editing with fast processing](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/gpt-image-1-mini-image-text-editor)
[📄️Stable Diffusion XLStable Diffusion XL - Image Text Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/stable-diffusion-xl)
[📄️Flux Kontext ProFlux Kontext Pro - Image Text Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-kontext-pro-image-text-editor)
[📄️Flux Kontext MaxFlux Kontext Max - Image Text Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-kontext-max-image-text-editor)
[📄️Flux Kontext Dev LoRAFlux Kontext Dev LoRA - Image Text Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-kontext-dev-lora-image-text-editor)
[📄️Flux Kontext DevFlux Kontext Dev - Image Text Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-kontext-dev-image-text-editor)
[📄️Flux Depth DevFlux Depth Dev - Image Text Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-depth-dev-image-text-editor)
[📄️Flux Depth ProFlux Depth Pro - Image Text Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-depth-pro-image-text-editor)
[📄️Flux Canny ProFlux Canny Pro - Image Text Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-canny-pro-image-text-editor)
[📄️Flux Canny DevFlux Canny Dev - Image Text Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-canny-dev-image-text-editor)
[📄️Flux 2 ProFlux 2 Pro - Image Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-pro-image-text-editor)
[📄️Flux 2 DevFlux 2 Dev - Image Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-dev-image-text-editor)
[📄️Flux 2 FlexFlux 2 Flex - Image Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-flex-image-text-editor)
[📄️Flux 2 MaxFlux 2 Max - Image Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-max-image-text-editor)
[📄️Flux 2 Klein 4BFlux 2 Klein 4B - Image Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/flux-2-klein-4b-image-text-editor)
[📄️Gemini 2.5 Flash ImageGemini 2.5 Flash Image - Image Text Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/gemini-flash-image-image-text-editor)
[📄️Gemini 3 Pro Image PreviewGemini 3 Pro Image Preview - Image Text Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/gemini-3-pro-image-preview-image-text-editor)
[📄️Gemini 3.1 Flash Image PreviewGemini 3.1 Flash Image Preview - Image Text Editor](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/gemini-3-1-flash-image-preview-image-text-editor)
[📄️Qwen Image Edit PlusQwen Image Edit Plus - Advanced image editing with multi-image input and fusion capabilities](https://docs.1min.ai/docs/api/ai-for-image/image-text-editor/qwen-image-edit-plus-image-text-editor)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/qwen-image-edit-plus-image-text-editor -->

Advanced image editing model by Alibaba Cloud with powerful multi-image fusion capabilities. Qwen Image Edit Plus allows you to edit images using natural language instructions while supporting up to 3 input images for complex editing tasks.

**Note**: Image files must first be uploaded using the [Asset API](https://docs.1min.ai/docs/api/asset-api) before editing. The `imageUrl` and `additional_images` parameters should contain the paths returned from the Asset API upload.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must beqwen-image-edit-plus |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the primary source image to be edited (max 10MB) | - |
| prompt | string | Yes | Text description of the desired image transformation | - |
| n | number | Yes | Number of output images to generate (1-6) | - |
| additional_images | array | No | Up to 2 additional image paths for multi-image editing (max 10MB each) | - |
| width | number | No | Custom output width in pixels (512-2048). Leave empty to match input aspect ratio | - |
| height | number | No | Custom output height in pixels (512-2048). Leave empty to match input aspect ratio | - |
| prompt_extend | boolean | No | Enable AI prompt optimization for better results | - |
| negative_prompt | string | No | Describe what you don't want in the output (max 500 characters) | - |
| seed | number | No | Random seed for reproducible results (0-2147483647) | - |

### Multi-Image Editing​

Qwen Image Edit Plus supports up to **3 total images** for complex editing tasks:

- **Image 1** (Primary): Specified via `imageUrl` parameter (required)
- **Image 2 & Image 3** (Additional): Specified via `additional_images` array (optional)

In your prompt, reference images using "Image 1", "Image 2", and "Image 3" to specify which image elements to use.

**Example**: "Replace the background in Image 1 with the landscape from Image 2"

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "qwen-image-edit-plus",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_portrait.png",    "prompt": "Change the background to a serene mountain landscape at sunset",    "n": 2,    "prompt_extend": true,    "negative_prompt": "blurry, low resolution, distorted"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'qwen-image-edit-plus',  promptObject: {    imageUrl: 'development/images/2025_12_04_18_10_29_882_portrait.png',    prompt: 'Change the background to a serene mountain landscape at sunset',    n: 2,    prompt_extend: true,    negative_prompt: 'blurry, low resolution, distorted'  }})}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "qwen-image-edit-plus","promptObject": {"imageUrl": "development/images/2025_12_04_18_10_29_882_portrait.png","prompt": "Change the background to a serene mountain landscape at sunset","n": 2,"prompt_extend": True,"negative_prompt": "blurry, low resolution, distorted"}}response = requests.post(url, headers=headers, json=data)print(response.json())
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the primary source image to be edited (Image 1)
Describe the editing transformation you want. Reference images as 'Image 1', 'Image 2', 'Image 3'
Generate 1-6 output variations
Up to 2 additional image paths for multi-image editing (max 10MB each)
Custom output width (512-2048). Leave empty to match input aspect ratio
Custom output height (512-2048). Leave empty to match input aspect ratio
AI will enhance your prompt for better results
Describe what you don't want in the output (max 500 characters)
Random seed for reproducible results (0-2147483647)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "qwen-image-edit-plus",  "promptObject": {    "imageUrl": "development/images/2025_12_04_18_10_29_882_portrait.png",    "prompt": "Change the background to a serene mountain landscape at sunset, maintaining the subject composition and lighting",    "n": 1,    "additional_images": [],    "prompt_extend": true,    "negative_prompt": ""  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "f85656ed-1eb1-4191-a2ca-8ded269ab888",  "userId": "f944dd01-da40-405c-b698-708269eb9664",  "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",  "model": "qwen-image-edit-plus",  "type": "IMAGE_EDITOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2026-01-12T10:01:54.754Z",  "aiRecordDetail": {    "promptObject": {      "n": 1,      "seed": 2,      "width": 1024,      "height": 1021,      "prompt": "Change the background to a serene mountain landscape at sunset, maintaining the subject composition and lighting",      "imageUrl": "development/images/2026_01_10_22_07_53_181_p1011712.png",      "prompt_extend": true,      "negative_prompt": "low reslution",      "additional_images": [        "development/images/2026_01_10_22_07_26_478_p1011753.webp",        "development/images/2026_01_10_22_07_28_777_p1012002.webp"      ]    },    "resultObject": [      "development/images/2026_01_12_17_02_11_069_503598.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset-staging.1min.ai/development/images/2026_01_12_17_02_11_069_503598.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20260112%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20260112T100216Z&X-Amz-Expires=604800&X-Amz-Signature=fd9c99f5985c4f2ab0da5b351bdcd0429cef18205a4589fa82e883f6341861ed&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-text-editor/stable-diffusion-xl -->

Transform and enhance your images using natural language descriptions with Stability AI's powerful Stable Diffusion XL model. This advanced text-based image editor allows you to modify existing images by describing the changes you want to see, from subtle style adjustments to dramatic transformations.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_EDITOR |
| model | string | Yes | AI model identifier. Must bestable-diffusion-xl-1024-v1-0 |
| promptObject | object | Yes | Configuration object containing all image editing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image to be edited | - |
| prompt | string | Yes | Text description of the desired image transformation | - |
| samples | number | Yes | Number of outputs | 1 |
| cfg_scale | number | No | Configuration scale for prompt adherence (0-35) | 7 |
| steps | number | No | Number of inference steps (10-50) | 30 |
| seed | number | No | Random seed for reproducibility (0-4294967295) | 0 |
| clip_guidance_preset | string | No | CLIP guidance preset for style consistency | NONE |
| image_strength | number | No | Strength of original image influence (0-1) | 0.35 |
| step_schedule_start | number | No | Starting point in diffusion process (0.0-1.0) | 0.65 |
| step_schedule_end | number | No | Ending point in diffusion process (0.0-1.0) | auto |
| sampler | string | No | Sampling algorithm to use | auto |
| style_preset | string | No | Predefined style to apply | auto |

### CLIP Guidance Presets​

| Preset | Description |
| --- | --- |
| NONE | No additional guidance (fastest processing) |
| FAST_BLUE | Fast processing with blue color emphasis |
| FAST_GREEN | Fast processing with green color emphasis |
| SIMPLE | Basic guidance for improved coherence |
| SLOW | Detailed guidance for maximum quality |
| SLOWER | Most detailed guidance (longest processing) |
| SLOWEST | Maximum quality guidance |

### Sampler Options​

| Sampler | Description |
| --- | --- |
| DDIM | Denoising Diffusion Implicit Models |
| DDPM | Denoising Diffusion Probabilistic Models |
| K_DPMPP_2M | DPM++ 2M Karras scheduler |
| K_DPMPP_2S_ANCESTRAL | DPM++ 2S Ancestral scheduler |
| K_DPM_2 | DPM 2 scheduler |
| K_DPM_2_ANCESTRAL | DPM 2 Ancestral scheduler |
| K_EULER | Euler scheduler |
| K_EULER_ANCESTRAL | Euler Ancestral scheduler |
| K_HEUN | Heun scheduler |
| K_LMS | Linear multistep scheduler |

### Style Presets​

| Style | Description |
| --- | --- |
| 3d-model | Three-dimensional modeling style |
| analog-film | Vintage analog film aesthetic |
| anime | Japanese anime and manga style |
| cinematic | Movie and film-like quality |
| comic-book | Comic book illustration style |
| digital-art | Modern digital artwork style |
| enhance | General enhancement and improvement |
| fantasy-art | Fantasy and magical themes |
| line-art | Clean line art and illustrations |
| low-poly | Low polygon 3D style |
| modeling-compound | Clay modeling appearance |
| neon-punk | Cyberpunk with neon aesthetics |
| origami | Paper folding art style |
| photographic | Realistic photographic style |
| pixel-art | Retro pixel art style |
| tile-texture | Seamless texture patterns |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl -X POST "https://api.1min.ai/api/features" \-H "API-KEY: <api-key>" \-H "Content-Type: application/json" \-d '{  "type": "IMAGE_EDITOR",  "model": "stable-diffusion-xl-1024-v1-0",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "transform into a watercolor painting style with soft brushstrokes and vibrant colors",    "samples": 1,    "cfg_scale": 8,    "steps": 50,    "seed": 42,    "clip_guidance_preset": "SIMPLE",    "image_strength": 0.4,    "step_schedule_start": 0.65,    "step_schedule_end": 0.01,    "sampler": "K_DPMPP_2M",    "style_preset": "digital-art"  }}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_EDITOR',  model: 'stable-diffusion-xl-1024-v1-0',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_42_40_711_human.jpg',    prompt: 'transform into a watercolor painting style with soft brushstrokes and vibrant colors',    samples: 1,    isMasked: false,    cfg_scale: 8,    clip_guidance_preset: 'SIMPLE',    image_strength: 0.4,    seed: 42,    step_schedule_start: 0.65,    steps: 50  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_EDITOR","model": "stable-diffusion-xl-1024-v1-0","promptObject": {  "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",  "prompt": "transform into a watercolor painting style with soft brushstrokes and vibrant colors",  "samples": 1,  "isMasked": False,  "cfg_scale": 8,  "clip_guidance_preset": "SIMPLE",  "image_strength": 0.4,  "seed": 42,  "step_schedule_start": 0.65,  "steps": 50}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image to be edited
Describe the transformation you want to apply
Configuration scale for prompt adherence (0-35)
Number of inference steps (10-50)
Random seed for reproducibility (0-4294967295)
CLIP guidance preset for style consistency
Original image influence (0-1, lower = more change)
Starting point in diffusion process (0.0-1.0)
Ending point in diffusion process (0.0-1.0)
Sampling algorithm to use
Predefined style to apply

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_EDITOR",  "model": "stable-diffusion-xl-1024-v1-0",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",    "prompt": "transform into a watercolor painting style with soft brushstrokes and vibrant colors",    "cfg_scale": 8,    "steps": 50,    "seed": 42,    "clip_guidance_preset": "SIMPLE",    "image_strength": 0.4,    "step_schedule_start": 0.65,    "step_schedule_end": 0.01,    "sampler": "K_DPMPP_2M",    "samples": 1,    "style_preset": "digital-art"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e8e3d645-d5a4-4c18-975b-95395d3b49e1",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "model": "stable-diffusion-xl-1024-v1-0",  "type": "IMAGE_EDITOR",  "status": "SUCCESS",  "createdAt": "2025-10-24T08:00:44.752Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_02_16_15_42_40_711_human.jpg",      "prompt": "transform into a watercolor painting style with soft brushstrokes and vibrant colors",      "cfg_scale": 8,      "steps": 50,      "seed": 42,      "clip_guidance_preset": "SIMPLE",      "image_strength": 0.4,      "step_schedule_start": 0.65,      "step_schedule_end": 0.01,      "sampler": "K_DPMPP_2M",      "samples": 1,      "style_preset": "digital-art"    },    "resultObject": [      "development/images/2025_10_24_15_00_52_401_480067.jpg"    ]  },  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_24_15_00_52_401_480067.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256..."}}
```

## Use Cases​

- **Style Transfer**: Transform photos into artistic styles (watercolor, oil painting, sketch)
- **Mood Enhancement**: Adjust lighting, atmosphere, and emotional tone
- **Creative Photography**: Season changes, genre switching, artistic effects
- **Commercial Content**: Product visualization, brand adaptation, marketing materials
- **Digital Art**: Concept development, character design, environment creation

## Tips for Best Results​

1. Image Strength Settings:
Use 0.2-0.4 for dramatic style changesUse 0.5-0.7 for moderate adjustmentsUse 0.8-1.0 for subtle enhancements
2. Quality Optimization:
Use 30-50 steps for high qualityHigher CFG scale for more prompt adherenceSLOW/SLOWER presets for professional work
3. Prompt Guidelines:
Be specific about style and techniqueInclude lighting and mood descriptionsUse artistic terminology for better results

Content Guidelines

All generated content is subject to safety filters and content policies.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-to-prompt/ideogram-image-to-prompt -->

Generate a descriptive text prompt from an image using Ideogram's Describe endpoint. Useful for reverse-engineering prompts, captioning, or feeding the output back into an image generator.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_TO_PROMPT |
| model | string | Yes | AI model identifier. Must beideogram-3 |
| promptObject | object | Yes | Configuration object containing the describe parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Asset path to the image to describe | - |

### Image Requirements​

- **Per-file maximum size**: 10 MB
- **Formats**: JPEG, PNG, WebP

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_PROMPT","model": "ideogram-3","promptObject": {  "imageUrl": "development/images/cat_on_couch.png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_TO_PROMPT',  model: 'ideogram-3',  promptObject: {    imageUrl: 'development/images/cat_on_couch.png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_TO_PROMPT","model": "ideogram-3","promptObject": {  "imageUrl": "development/images/cat_on_couch.png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Asset path to the image to describe

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_TO_PROMPT",  "model": "ideogram-3",  "promptObject": {    "imageUrl": "development/images/cat_on_couch.png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e40dd9ef-0944-4ce5-bc90-1edd2548619a",  "model": "ideogram-3",  "type": "IMAGE_TO_PROMPT",  "status": "SUCCESS",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/cat_on_couch.png"    },    "resultObject": [      "A cute orange cat sitting on a white couch."    ],    "responseObject": {      "descriptions": [        {          "text": "A cute orange cat sitting on a white couch."        }      ]    }  }}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-to-prompt/image-to-prompt-tag -->

Convert images into descriptive text prompts using various AI models through the 1min.AI API. This endpoint analyzes your images and generates detailed text descriptions that can be used for various purposes.

Image Upload Requirement

Before using this API, you must first upload your image using the **Asset API**. The `imageUrl` parameter should contain the file path returned from the Asset API upload response.

📖 **See Asset API documentation** for details on how to upload images.

## Available Models​

Loading available models...

## Request Parameters​

All models share the same request structure:

| Field Name | Type | Supported Value | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | IMAGE_TO_PROMPT | Feature name | ✔️ |
| model | text | See available models | Model identifier | ✔️ |
| promptObject.imageUrl | string | File path | Path to uploaded image file (from Asset API) | ✔️ |
| promptObject.mode | string | describe | Processing mode (for some models) | ❌* |
| promptObject.n | number | 1-10 | Number of descriptions to generate | ❌* |

*Required for specific models (e.g., Magic Art requires `mode` and `n`)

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
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_TO_PROMPT","model": "magic-art","promptObject": {  "imageUrl": "development/images/sample_image.jpeg",  "mode": "describe",  "n": 1}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_TO_PROMPT',  model: 'magic-art',  promptObject: {    imageUrl: 'development/images/sample_image.jpeg',    mode: 'describe',    n: 1  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_TO_PROMPT","model": "magic-art","promptObject": {  "imageUrl": "development/images/sample_image.jpeg",  "mode": "describe",  "n": 1}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

Try the API directly in your browser:

Loading interactive playground...

## Response Format​

```
{}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-upscaler/dzine-image-upscaler -->

AI-powered image upscaling that enhances image resolution and quality while preserving original content, details, and visual fidelity. Transform low-resolution images into high-quality outputs with intelligent enhancement.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_UPSCALER |
| model | string | Yes | AI model identifier. Must bedzine |
| promptObject | object | Yes | Configuration object containing upscaling parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Asset path to the source image to upscale. Example:development/images/2025_11_05_22_13_08_115_547133.webp | - |
| upscaling_resize | number | Yes | Upscale ratio: 1.5, 2, 3, or 4 | - |
| output_format | string | No | Output format: "jpg" or "png" | "jpg" |

### Upscaling Ratios​

| Ratio | Description | Use Case |
| --- | --- | --- |
| 1.5x | Subtle enhancement | Minor quality improvement, smaller file size |
| 2x | Standard upscaling | Most common use case, balanced quality and size |
| 3x | High enhancement | Significant resolution boost for print or display |
| 4x | Maximum upscaling | Maximum resolution for large-format printing |

### Image Requirements​

- **Maximum Size**: 10 MB
- **Formats**: JPG, PNG, WebP supported as input

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_UPSCALER","model": "dzine","promptObject": {  "imageUrl": "development/images/low_res_photo.jpg",  "upscaling_resize": 2,  "output_format": "png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_UPSCALER',  model: 'dzine',  promptObject: {    imageUrl: 'development/images/low_res_photo.jpg',    upscaling_resize: 2,    output_format: 'png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_UPSCALER","model": "dzine","promptObject": {  "imageUrl": "development/images/low_res_photo.jpg",  "upscaling_resize": 2,  "output_format": "png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Asset path to the image to upscale
Image upscaling factor
Output image format

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_UPSCALER",  "model": "dzine",  "promptObject": {    "imageUrl": "development/images/low_res_photo.jpg",    "upscaling_resize": 2,    "output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "94d23d16-d84a-4459-aed3-375d945e99ad",  "userId": "f944dd01-da40-405c-b698-708269eb9664",  "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",  "teamUser": {    "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",    "userId": "f944dd01-da40-405c-b698-708269eb9664",    "userName": "test",    "userAvatar": null,    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 7395000,    "createdAt": "2025-10-31T06:24:14.102Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-11-05T15:43:14.391Z",    "updatedBy": "SYSTEM"  },  "model": "dzine",  "type": "IMAGE_UPSCALER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-11-05T15:54:08.669Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/low_res_photo.jpg",      "output_format": "png",      "upscaling_resize": 2    },    "resultObject": [      "development/images/2025_11_05_22_54_11_012_208477.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_11_05_22_54_11_012_208477.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251105T155415Z&X-Amz-Expires=604800&X-Amz-Signature=75cb2277ae386f630d21b4de604f5411c2ed32ac4a4131cb06eede4240b358d0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Print Preparation**: Upscale images for high-quality printing and large formats
- **Photo Restoration**: Enhance old or low-resolution photographs
- **Web to Print**: Convert web-resolution images to print quality
- **Display Enhancement**: Improve images for high-resolution displays and presentations
- **E-commerce**: Enhance product photos for better detail and quality
- **Social Media**: Prepare images for platforms requiring higher resolutions

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-upscaler/ideogram-image-upscaler -->

Upscale an existing image with Ideogram's AI upscaler. Fine-tune the output with `resemblance` (how close to the original) and `detail` (how much fine detail to add). Optionally provide a guiding prompt.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_UPSCALER |
| model | string | Yes | AI model identifier. Must beideogram-3 |
| promptObject | object | Yes | Configuration object containing all upscale parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Asset path to the source image to upscale | - |
| prompt | string | No | Optional guiding prompt to steer the upscale | - |
| num_images | number | Yes | Number of variations to generate (1–8) | - |
| magic_prompt_option | string | No | Automatically enhance the guiding prompt. One ofAUTO,ON,OFF | AUTO |
| resemblance | number | No | How closely the upscaled image should match the original (0–100) | 50 |
| detail | number | No | Level of fine detail to add during upscaling (0–100) | 50 |
| seed | number | No | Random seed for reproducibility (0–2147483647) | - |

### Image Requirements​

- **Per-file maximum size**: 10 MB
- **Formats**: JPEG, PNG, WebP

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_UPSCALER","model": "ideogram-3","promptObject": {  "imageUrl": "development/images/low_res_photo.png",  "num_images": 1,  "magic_prompt_option": "AUTO",  "resemblance": 50,  "detail": 50}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_UPSCALER',  model: 'ideogram-3',  promptObject: {    imageUrl: 'development/images/low_res_photo.png',    num_images: 1,    magic_prompt_option: 'AUTO',    resemblance: 50,    detail: 50  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_UPSCALER","model": "ideogram-3","promptObject": {  "imageUrl": "development/images/low_res_photo.png",  "num_images": 1,  "magic_prompt_option": "AUTO",  "resemblance": 50,  "detail": 50}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Asset path to the image to upscale
1–8
How closely to match the original (0–100)
Level of fine detail to add (0–100)
0–2147483647

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_UPSCALER",  "model": "ideogram-3",  "promptObject": {    "imageUrl": "development/images/low_res_photo.png",    "num_images": 1,    "magic_prompt_option": "AUTO",    "resemblance": 50,    "detail": 50  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e40dd9ef-0944-4ce5-bc90-1edd2548619a",  "model": "ideogram-3",  "type": "IMAGE_UPSCALER",  "status": "SUCCESS",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/low_res_photo.png",      "num_images": 1,      "magic_prompt_option": "AUTO",      "resemblance": 50,      "detail": 50    },    "resultObject": [      "development/images/2026_04_15_upscale_result.png"    ],    "responseObject": {      "created": "2026-04-15T10:30:00Z",      "data": [        {          "url": "https://ideogram.ai/.../upscale.png",          "prompt": "",          "resolution": "1024x1024",          "upscaled_resolution": "2048x2048",          "is_image_safe": true,          "seed": 12345        }      ]    }  }}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-upscaler/image-upscaler-tag -->

Upscale and enhance image quality using AI models

[📄️DzineDzine AI Image Upscaling and Enhancement](https://docs.1min.ai/docs/api/ai-for-image/image-upscaler/dzine-image-upscaler)
[📄️IdeogramIdeogram AI image upscaling with resemblance and detail controls](https://docs.1min.ai/docs/api/ai-for-image/image-upscaler/ideogram-image-upscaler)
[📄️RecraftRecraft - Professional AI-powered image upscaling with creative and crisp modes](https://docs.1min.ai/docs/api/ai-for-image/image-upscaler/recraft-image-upscaler)
[📄️Stable ImageStable Image - Advanced AI-powered image upscaling with 4x resolution enhancement and quality preservation](https://docs.1min.ai/docs/api/ai-for-image/image-upscaler/stable-image-upscaler)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-upscaler/recraft-image-upscaler -->

Enhance your images with Recraft's professional upscaling technology. This tool allows you to increase image resolution while choosing between high-fidelity preservation and creative enhancement, making it ideal for both photos and illustrations.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_UPSCALER |
| model | string | Yes | AI model identifier. Must berecraft |
| promptObject | object | Yes | Configuration object containing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the image to be upscaled | - |
| upscale_type | string | No | The mode of upscaling (crisporcreative) | crisp |

### Upscale Modes​

| Mode | Description | Best For |
| --- | --- | --- |
| crisp | Focuses on maintaining original details and sharpness | Technical illustrations, logos, and high-fidelity photos |
| creative | Adds subtle creative enhancements while upscaling | Artistic illustrations and stylized photography |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_UPSCALER","model": "recraft","promptObject": {  "imageUrl": "images/2026_01_07_09_33_18_380_room.png",  "upscale_type": "crisp"}}'
```

```
const body = JSON.stringify({type: 'IMAGE_UPSCALER',model: 'recraft',promptObject: {  imageUrl: 'images/2026_01_07_09_33_18_380_room.png',  upscale_type: 'crisp'}});fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {'API-KEY': 'YOUR_API_KEY','Content-Type': 'application/json'},body: body})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"API-KEY": "YOUR_API_KEY","Content-Type": "application/json"}payload = {"type": "IMAGE_UPSCALER","model": "recraft","promptObject": {"imageUrl": "images/2026_01_07_09_33_18_380_room.png","upscale_type": "crisp"}}response = requests.post(url, headers=headers, json=payload)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the image file to be upscaled
Choose between crisp and creative upscaling

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_UPSCALER",  "model": "recraft",  "promptObject": {    "imageUrl": "images/2026_01_07_09_33_18_380_room.png",    "upscale_type": "crisp"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "r1e2c3r4-a5f6-7890-abcd-ef1234567895",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 50000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2026-01-02T13:13:31.000Z",    "updatedBy": "SYSTEM"  },  "model": "recraft",  "type": "IMAGE_UPSCALER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2026-01-02T13:13:31.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "images/2026_01_07_09_33_18_380_room.png",      "upscale_type": "crisp"    },    "resultObject": [      "images/2026_01_02_13_13_31_002_upscaled_image.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/images/2026_01_02_13_13_31_002_upscaled_image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20260102T131331Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-id=GetObject"}}
```

## Use Cases​

### Print Preparation​

- **High-Res Printing**: Upscale small assets for professional printing needs.
- **Large Format**: Prepare graphics for banners or billboards.

### Digital Enhancement​

- **Web Scaling**: Improve the quality of low-resolution web assets.
- **Illustration Cleanup**: Sharpen and enhance digital illustrations for high-definition displays.

## Notes​

- `crisp` mode is recommended for most technical and commercial applications.
- `creative` mode can add interesting artistic touches but might slightly deviate from the original details.
- Credit costs vary based on the selected mode.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-upscaler/stable-image-upscaler -->

Upscale and enhance image quality using Stability AI's advanced upscaling technology. Increase image resolution by 4x while preserving details and improving overall image quality using predictive and generative AI algorithms.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_UPSCALER |
| model | string | Yes | AI model identifier. Must bestable-image |
| promptObject | object | Yes | Configuration object containing all upscaling parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the image to be upscaled | - |
| output_format | string | No | Output format for the upscaled image | png |

### Supported Output Formats​

| Format | Description | Best For |
| --- | --- | --- |
| png | High quality, lossless compression | Detailed images, graphics with transparency |
| jpeg | Smaller file size, slight compression | Photographs, web images |
| webp | Modern format, excellent compression | Web applications, modern browsers |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_UPSCALER","model": "stable-image","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "output_format": "png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_UPSCALER',  model: 'stable-image',  promptObject: {    imageUrl: 'images/2025_10_26_05_43_42_184_cat.png',    output_format: 'png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_UPSCALER","model": "stable-image","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "output_format": "png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the image file to be upscaled
Format of the upscaled image

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_UPSCALER",  "model": "stable-image",  "promptObject": {    "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",    "output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "u1v2w3x4-y5z6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 30000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T12:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "stable-image",  "type": "IMAGE_UPSCALER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T12:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",      "output_format": "png"    },    "resultObject": [      "development/images/2025_01_15_12_00_30_001_cat_upscaled.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_12_00_30_001_cat_upscaled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T120000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Image Enhancement & Restoration​

- **Photo Enhancement**: Improve quality of old or low-resolution photographs
- **Digital Art Upscaling**: Enhance pixel art and digital illustrations
- **Document Scanning**: Improve clarity of scanned documents and images
- **Thumbnail Enhancement**: Create high-resolution versions from small images
- **Archive Restoration**: Restore and enhance historical images

### Professional Applications​

- **Print Preparation**: Upscale images for high-resolution printing
- **Web Optimization**: Create multiple resolution versions for responsive design
- **Marketing Materials**: Enhance images for professional presentations
- **E-commerce**: Improve product image quality for online stores
- **Gaming Assets**: Upscale textures and sprites for modern displays

### Creative & Artistic​

- **Digital Photography**: Enhance resolution while preserving artistic intent
- **Graphic Design**: Prepare low-res assets for high-resolution projects
- **Animation**: Upscale frame sequences for higher quality output
- **Social Media**: Create crisp, high-quality images for platforms
- **Portfolio Work**: Enhance artwork for professional presentation

## Tips for Best Results​

1. Input Quality: Start with the highest quality source image available
Higher quality inputs produce better upscaled resultsAvoid heavily compressed or artifacted source images
2. Format Selection: Choose output format based on use case
PNG: Best for images with sharp edges, text, or transparencyJPEG: Ideal for photographs and images with gradual color transitionsWebP: Modern format with excellent compression for web use
3. Image Types: Optimal performance on:
Photographs and realistic imagesDigital artwork and illustrationsScreenshots and UI elementsScanned documents and historical images
4. Pre-processing: Consider basic cleanup before upscaling
Remove obvious noise or artifacts if possibleEnsure proper image orientationCrop to remove unnecessary borders or elements
5. Post-processing: Fine-tune results if needed
Minor sharpening may enhance certain image typesColor correction can improve overall appearanceConsider format conversion for specific applications

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-variator/clipdrop-image-variator -->

Create variations of existing images using Clipdrop's AI model. This feature leverages Clipdrop's advanced AI technology to generate creative variations while maintaining the essence of your original image.

Image Upload Requirement

Before using this API, you must first upload your image using the **Asset API**. The `imageUrl` parameter should contain the file path returned from the Asset API upload response.

📖 **See Asset API documentation** for details on how to upload images.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_VARIATOR |
| model | string | Yes | AI model identifier. Must beclipdrop |
| imageUrl | string | Yes | Path to uploaded image file (from Asset API) |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_VARIATOR","model": "clipdrop","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_VARIATOR',  model: 'clipdrop',  promptObject: {    imageUrl: 'development/images/sample_image.jpeg'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_VARIATOR","model": "clipdrop","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the uploaded image file (obtained from Asset API)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_VARIATOR",  "model": "clipdrop",  "promptObject": {    "imageUrl": "development/images/sample_image.jpeg"  }}'
```

## Response Format​

```
{}
```

## Use Cases​

- **Creative Design**: Generate alternative versions of artwork and designs
- **Content Creation**: Create diverse visual content for marketing campaigns
- **Art Exploration**: Explore different artistic interpretations of your images
- **Prototyping**: Quickly generate visual alternatives for design concepts
- **Social Media**: Create varied content for different platforms and audiences

## Tips for Best Results​

1. **Image Quality**: Use clear, high-resolution input images for optimal results
2. **Subject Focus**: Images with clear, well-defined subjects work best
3. **Composition**: Well-composed images with good lighting produce better variations
4. **File Format**: Upload images in JPEG or PNG format through the Asset API
5. **Content Type**: Clipdrop works well with various content types including photos, illustrations, and artwork

## Notes​

- Clipdrop generates 1 high-quality variation per request
- The model excels at maintaining the original image's composition while adding creative variations
- Processing time is typically faster than other AI models
- All generated variations are unique and original interpretations
- Best results are achieved with clear, well-lit input images

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-variator/dalle2-image-variator -->

Create variations of existing images using OpenAI's DALL-E 2 model. This feature generates high-quality variations of your input image using advanced AI technology.

Image Upload Requirement

Before using this API, you must first upload your image using the **Asset API**. The `imageUrl` parameter should contain the file path returned from the Asset API upload response.

📖 **See Asset API documentation** for details on how to upload images.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_VARIATOR |
| model | string | Yes | AI model identifier. Must bedall-e-2 |
| imageUrl | string | Yes | Path to uploaded image file (from Asset API) |
| n | number | No | Number of variations to generate (1-10, default: 1) |
| size | string | No | Generated image size (default:1024x1024) |

### Supported Image Sizes​

| Size | Resolution | Best For |
| --- | --- | --- |
| 1024x1024 | 1024×1024 | High quality, detailed variations |
| 512x512 | 512×512 | Standard quality, faster generation |
| 256x256 | 256×256 | Quick previews, lower quality |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_VARIATOR","model": "dall-e-2","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "n": 2,  "size": "1024x1024"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_VARIATOR',  model: 'dall-e-2',  promptObject: {    imageUrl: 'development/images/sample_image.jpeg',    n: 2,    size: '1024x1024'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_VARIATOR","model": "dall-e-2","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "n": 2,  "size": "1024x1024"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the uploaded image file (obtained from Asset API)
Number of variations to generate (1-10)
Resolution of generated images

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_VARIATOR",  "model": "dall-e-2",  "promptObject": {    "imageUrl": "development/images/sample_image.jpeg",    "n": 2,    "size": "1024x1024"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "f69eff4d-0bb2-4ee0-b8ed-1bcd83edd839",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 243000,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-22T10:54:19.675Z",    "updatedBy": "SYSTEM"  },  "model": "dall-e-2",  "type": "IMAGE_VARIATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-22T11:00:49.338Z",  "aiRecordDetail": {    "promptObject": {      "n": 2,      "size": "1024x1024",      "imageUrl": "images/2025_10_22_10_02_16_603_cat.png"    },    "resultObject": [      "development/images/2025_10_22_18_01_12_252_494574.png",      "development/images/2025_10_22_18_01_12_254_728072.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_22_18_01_12_252_494574.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251022%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251022T110118Z&X-Amz-Expires=604800&X-Amz-Signature=39cfcca51a4198d18c3b1690bec5475beb3b388255e966846d08045ba492f4a7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Creative Exploration**: Generate multiple interpretations of your artwork
- **Design Iterations**: Create variations for logos, illustrations, or concept art
- **Content Creation**: Develop diverse visual content for marketing materials
- **Art Direction**: Explore different artistic styles and compositions
- **Prototyping**: Quickly generate visual alternatives for design decisions

## Tips for Best Results​

1. **Image Quality**: Use clear, high-resolution input images for better results
2. **Size Selection**: 
Use1024x1024for final high-quality outputsUse512x512for standard quality and faster generationUse256x256for quick previews and iteration
3. **Batch Processing**: Generate multiple variations at once to explore different creative directions
4. **Input Preparation**: Ensure uploaded images are well-cropped and focused on the main subject

## Notes​

- DALL-E 2 generates variations that maintain the core elements while introducing creative differences
- All generated images are original creations and not copies of existing artwork
- Processing time scales with image size and number of variations requested
- The model works best with clear, well-defined subjects in the input image

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-variator/dzine-image-variator -->

Transform and stylize existing images using Dzine's advanced image-to-image AI technology. Maintain core elements while applying new styles, adjusting structure, preserving colors, and matching faces for creative image variations.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_VARIATOR |
| model | string | Yes | AI model identifier. Must bedzine |
| promptObject | object | Yes | Configuration object containing all transformation parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description guiding the transformation | - |
| imageUrl | string | Yes | Asset path to the source image to transform. Example:development/images/2025_11_05_22_13_08_115_547133.webp | - |
| style_code | string | Yes | Style code from Dzine's style library | - |
| style_base_model | string | Yes | Base model from Dzine's style library: "S" only (Model X not supported for image variator) | - |
| quality | string | Yes | Image quality mode: "STANDARD" only | - |
| n | number | Yes | Number of variations to generate (1-4) | - |
| style_intensity | number | No | Strength of style applied (0.0-1.0 in 0.1 increments) | 0 |
| structure_match | number | No | Strength of maintaining input image structure (0.0-1.0 in 0.1 increments) | - |
| color_match | boolean | No | Preserve original color tones in generated image | false |
| face_match | boolean | No | Preserve facial identities from source image | false |
| seed | number | No | Random seed for reproducibility (1-2147483647) | Random |
| output_format | string | No | Output format: "webp" or "jpeg" | "jpeg" |

### Image Requirements​

- **Maximum Size**: 10 MB
- **Formats**: JPG, PNG, WebP supported as input

### Style Codes​

Dzine offers 200+ curated styles based on two foundational models:

- **Model S**: Standard quality generation
- **Model X**: Extended quality generation

Use the [Get Dzine Style List API](#get-dzine-style-list-api) to retrieve all available style codes.

## Get Dzine Style List API​

Before transforming images, you need to retrieve available style codes using this endpoint.

### Endpoint​

GET
`https://api.1min.ai/api/dzine/styles`

### Request Headers​

| Field | Value |
| --- | --- |
| API-KEY | <api-key> |

### Response Format​

```
{  "styleList": [    {      "name": "No Style v2",      "base_model": "S",      "style_code": "Style-7feccf2b-f2ad-43a6-89cb-354fb5d928d2",      "cover_url": "https://static.stylar.ai/stylar_admin/common/style_avatar/6ce8b5158b63c56d32cd8305a73ecab8/1721212364855681_11_312.jpg",      "style_intensity": {        "img2img": 0,        "txt2img": 0      }    },    {      "name": "Watercolor",      "base_model": "S",      "style_code": "Style-b2c3d4e5-f6g7-8901-bcde-fg2345678901",      "cover_url": "https://static.stylar.ai/.../watercolor_style.jpg",      "style_intensity": {        "img2img": 0.9,        "txt2img": 0.8      }    }  ],  "total": 208}
```

### Style List Response Fields​

| Field | Type | Description |
| --- | --- | --- |
| name | string | Human-readable style name |
| base_model | string | Model type: "S" (Standard) or "X" (Extended) |
| style_code | string | Unique style identifier to use in transformation requests |
| cover_url | string | Preview image URL showing the style |
| style_intensity.txt2img | number | Recommended intensity for text-to-image (0-1) |
| style_intensity.img2img | number | Recommended intensity for image-to-image (0-1) |

### Example Request​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/dzine/styles' \--header 'API-KEY: <api-key>'
```

```
fetch('https://api.1min.ai/api/dzine/styles', {method: 'GET',headers: {  'API-KEY': 'YOUR_API_KEY'}}).then(response => response.json()).then(data => console.log(data));
```

```
import requestsurl = "https://api.1min.ai/api/dzine/styles"headers = {"API-KEY": "YOUR_API_KEY"}response = requests.get(url, headers=headers)styles = response.json()
```

### Interactive Playground​

### API Playground

`https://api.1min.ai/api/dzine/styles`

#### Generated cURL Command:

```
curl -X GET "https://api.1min.ai/api/dzine/styles" \  -H "API-KEY: <your-api-key>"
```

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_VARIATOR","model": "dzine","promptObject": {  "prompt": "Transform into a vibrant watercolor painting style",  "imageUrl": "development/images/2025_11_05_22_13_08_115_547133.webp",  "style_code": "Style-7feccf2b-f2ad-43a6-89cb-354fb5d928d2",  "style_base_model": "S",  "n": 2,  "style_intensity": 0.9,  "structure_match": 0.7,  "quality": "STANDARD",  "output_format": "jpeg"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_VARIATOR',  model: 'dzine',  promptObject: {    prompt: 'Transform into a vibrant watercolor painting style',    imageUrl: 'development/images/2025_11_05_22_13_08_115_547133.webp',    style_code: 'Style-7feccf2b-f2ad-43a6-89cb-354fb5d928d2',    style_base_model: 'S',    n: 2,    style_intensity: 0.9,    structure_match: 0.7,    quality: 'STANDARD',    output_format: 'jpeg'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_VARIATOR","model": "dzine","promptObject": {  "prompt": "Transform into a vibrant watercolor painting style",  "imageUrl": "development/images/2025_11_05_22_13_08_115_547133.webp",  "style_code": "Style-7feccf2b-f2ad-43a6-89cb-354fb5d928d2",  "style_base_model": "S",  "n": 2,  "style_intensity": 0.9,  "structure_match": 0.7,  "quality": "STANDARD",  "output_format": "jpeg"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Describe the desired transformation
Asset path to the source image
Style code from Dzine style library
Base model from Dzine style library (only Model S supported)
Number of image variations to generate (1-4)
Strength of style applied (0.0-1.0)
Preserve input image structure (0.0-1.0)
Image generation quality mode (only STANDARD supported)
Preserve original color tones
Preserve facial identities
Output image format
Random seed for reproducibility (1-2147483647)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_VARIATOR",  "model": "dzine",  "promptObject": {    "prompt": "Transform into a vibrant watercolor painting style",    "imageUrl": "development/images/2025_11_05_22_13_08_115_547133.webp",    "style_code": "Style-7feccf2b-f2ad-43a6-89cb-354fb5d928d2",    "style_base_model": "S",    "n": 2,    "style_intensity": 0.9,    "structure_match": 0.7,    "quality": "STANDARD",    "output_format": "jpeg"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "d7eb5c5f-fe33-4f0e-b25b-901c90adabed",  "userId": "f944dd01-da40-405c-b698-708269eb9664",  "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",  "teamUser": {    "teamId": "7d530bad-357c-4f6e-b627-16f043c9a16b",    "userId": "f944dd01-da40-405c-b698-708269eb9664",    "userName": "test",    "userAvatar": null,    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 7620000,    "createdAt": "2025-10-31T06:24:14.102Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-11-05T15:54:15.506Z",    "updatedBy": "SYSTEM"  },  "model": "dzine",  "type": "IMAGE_VARIATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-11-05T15:54:51.602Z",  "aiRecordDetail": {    "promptObject": {      "n": 2,      "seed": 123,      "prompt": "Transform into a vibrant watercolor painting style",      "quality": "STANDARD",      "imageUrl": "development/images/2025_11_05_22_13_08_115_547133.webp",      "face_match": true,      "style_code": "Style-7feccf2b-f2ad-43a6-89cb-354fb5d928d2",      "color_match": true,      "output_format": "jpeg",      "structure_match": 0.7,      "style_intensity": 0.9,      "style_base_model": "S"    },    "resultObject": [      "development/images/2025_11_05_22_54_51_955_232962.jpeg"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_11_05_22_54_51_955_232962.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251105T155456Z&X-Amz-Expires=604800&X-Amz-Signature=720fc913370fb919c6f0dd8e4605eaf6f69cd6aa20256f5b4d2e5af80a696398&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Style Transfer**: Apply artistic styles to photographs and images
- **Photo Enhancement**: Transform photos with different aesthetic treatments
- **Design Exploration**: Generate multiple style variations from a single source
- **Brand Consistency**: Apply consistent visual styles across image collections
- **Creative Remixing**: Reimagine existing artwork in new styles while preserving structure

## Tips for Best Results​

1. Prompt Engineering:
Describe the desired transformation or aestheticInclude style keywords (watercolor, oil painting, anime, photorealistic)Mention lighting, mood, and atmosphere changes
2. Preservation Controls:
Enablecolor_matchto keep original color paletteEnableface_matchfor portraits to maintain identityCombine with high structure_match for minimal changesDisable both for maximum creative freedomGenerate multiple variations (n=2-4) to explore options

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-variator/flux-redux-dev-image-variator -->

Create variations of existing images using Black Forest Labs' Flux Redux Dev model. This advanced model offers high-quality image variations with extensive customization options and superior output quality.

Image Upload Requirement

Before using this API, you must first upload your image using the **Asset API**. The `imageUrl` parameter should contain the file path returned from the Asset API upload response.

📖 **See Asset API documentation** for details on how to upload images.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_VARIATOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-redux-dev |
| imageUrl | string | Yes | Path to uploaded image file (from Asset API) |
| format | string | No | Output format:webp,jpg,png(default:webp) |
| aspect_ratio | string | No | Aspect ratio for output image (default:4:3) |
| num_outputs | number | No | Number of variations to generate (1-4, default: 1) |
| num_inference_steps | number | No | Number of inference steps (1-50, default: 28) |
| seed | number | No | Random seed for reproducible results |
| output_quality | number | No | Output quality (1-100, default: 80) |
| disable_safety_checker | boolean | No | Disable safety checker (default: false) |
| megapixels | string | No | Output resolution:1,0.25(default:1) |

### Supported Aspect Ratios​

| Ratio | Description | Best For |
| --- | --- | --- |
| 1:1 | Square format | Social media posts, profile pictures |
| 16:9 | Widescreen | Landscape photography, banners |
| 21:9 | Ultra-wide | Cinematic content, panoramic views |
| 3:2 | Standard photo | Traditional photography |
| 2:3 | Portrait photo | Vertical content, mobile screens |
| 4:5 | Portrait social | Instagram posts, social media |
| 5:4 | Landscape photo | Print photography |
| 3:4 | Portrait format | Artistic portraits |
| 4:3 | Standard format | General purpose, presentations |
| 9:16 | Vertical video | Stories, mobile content |
| 9:21 | Ultra-tall | Mobile banners, vertical designs |

### Output Formats​

| Format | Description | Best For |
| --- | --- | --- |
| webp | Modern web format | Web optimization, smaller file sizes |
| jpg | JPEG format | General use, compatibility |
| png | PNG format | High quality, transparency support |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_VARIATOR","model": "black-forest-labs/flux-redux-dev","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "format": "webp",  "aspect_ratio": "4:3",  "num_outputs": 2,  "num_inference_steps": 28,  "output_quality": 80,  "megapixels": "1"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_VARIATOR',  model: 'black-forest-labs/flux-redux-dev',  promptObject: {    imageUrl: 'development/images/sample_image.jpeg',    format: 'webp',    aspect_ratio: '4:3',    num_outputs: 2,    num_inference_steps: 28,    output_quality: 80,    megapixels: '1'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_VARIATOR","model": "black-forest-labs/flux-redux-dev","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "format": "webp",  "aspect_ratio": "4:3",  "num_outputs": 2,  "num_inference_steps": 28,  "output_quality": 80,  "megapixels": "1"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the uploaded image file (obtained from Asset API)
Format of the generated image
Aspect ratio of the output image
Number of variations to generate (1-4)
Number of inference steps (1-50). Higher values = better quality, slower generation
Random seed for reproducible results
Quality of the output image (1-100)
Disable content safety checking
Output image resolution

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_VARIATOR",  "model": "black-forest-labs/flux-redux-dev",  "promptObject": {    "imageUrl": "development/images/sample_image.jpeg",    "format": "webp",    "aspect_ratio": "4:3",    "num_outputs": 2,    "num_inference_steps": 28,    "output_quality": 80,    "megapixels": "1"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "065487c6-0aa4-4f1a-a42f-fce931fcca8b",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 363000,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-22T11:01:18.098Z",    "updatedBy": "SYSTEM"  },  "model": "black-forest-labs/flux-redux-dev",  "type": "IMAGE_VARIATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-22T11:15:44.076Z",  "aiRecordDetail": {    "promptObject": {      "format": "webp",      "imageUrl": "images/2025_10_22_11_15_29_408_cat.png",      "megapixels": "1",      "num_outputs": 2,      "aspect_ratio": "4:3",      "output_quality": 80,      "num_inference_steps": 28    },    "resultObject": [      "development/images/2025_10_22_18_16_46_334_310279.undefined",      "development/images/2025_10_22_18_16_46_389_332671.undefined"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_22_18_16_46_334_310279.undefined?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251022%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251022T111649Z&X-Amz-Expires=604800&X-Amz-Signature=34b0cf8213382e4a705f856cc9211b17065f14b710131bea8edd70670f5b93b3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Professional Design**: High-quality variations for commercial projects
- **Creative Exploration**: Generate multiple artistic interpretations
- **Content Creation**: Diverse visual content for marketing campaigns
- **Art Direction**: Explore different styles and compositions
- **Brand Assets**: Create variations of logos and brand imagery
- **Social Media**: Generate content for different platform requirements
- **Print Design**: High-resolution outputs suitable for print media

## Tips for Best Results​

1. **Aspect Ratios**: Choose the right ratio for your intended use: 
1:1- Perfect for Instagram posts and profile pictures16:9- Ideal for YouTube thumbnails and landscape content9:16- Great for Instagram Stories and TikTok4:5- Optimal for Instagram feed posts
2. **Inference Steps**: 
Use28 stepsfor balanced quality and speedUse40-50 stepsfor maximum quality (slower)Use15-20 stepsfor faster generation (lower quality)
3. **Output Quality**: Set to 80-90 for most use cases, 100 for print quality
4. **Format Selection**: Use WebP for web, PNG for transparency, JPEG for compatibility
5. **Resolution**: Use 1MP for final outputs, 0.25MP for quick previews

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-variator/flux-redux-schnell-image-variator -->

Create variations of existing images using Black Forest Labs' Flux Redux Schnell model. This fast and efficient model provides quick image variations with good quality at a lower cost, perfect for rapid iteration and prototyping.

Image Upload Requirement

Before using this API, you must first upload your image using the **Asset API**. The `imageUrl` parameter should contain the file path returned from the Asset API upload response.

📖 **See Asset API documentation** for details on how to upload images.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_VARIATOR |
| model | string | Yes | AI model identifier. Must beblack-forest-labs/flux-redux-schnell |
| imageUrl | string | Yes | Path to uploaded image file (from Asset API) |
| format | string | No | Output format:webp,jpg,png(default:webp) |
| aspect_ratio | string | No | Aspect ratio for output image (default:4:3) |
| num_outputs | number | No | Number of variations to generate (1-4, default: 1) |
| num_inference_steps | number | No | Number of inference steps (1-50, default: 4) |
| seed | number | No | Random seed for reproducible results |
| output_quality | number | No | Output quality (1-100, default: 80) |
| disable_safety_checker | boolean | No | Disable safety checker (default: false) |
| megapixels | string | No | Output resolution:1,0.25(default:1) |

### Supported Aspect Ratios​

| Ratio | Description | Best For |
| --- | --- | --- |
| 1:1 | Square format | Social media posts, profile pictures |
| 16:9 | Widescreen | Landscape photography, banners |
| 21:9 | Ultra-wide | Cinematic content, panoramic views |
| 3:2 | Standard photo | Traditional photography |
| 2:3 | Portrait photo | Vertical content, mobile screens |
| 4:5 | Portrait social | Instagram posts, social media |
| 5:4 | Landscape photo | Print photography |
| 3:4 | Portrait format | Artistic portraits |
| 4:3 | Standard format | General purpose, presentations |
| 9:16 | Vertical video | Stories, mobile content |
| 9:21 | Ultra-tall | Mobile banners, vertical designs |

### Output Formats​

| Format | Description | Best For |
| --- | --- | --- |
| webp | Modern web format | Web optimization, smaller file sizes |
| jpg | JPEG format | General use, compatibility |
| png | PNG format | High quality, transparency support |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_VARIATOR","model": "black-forest-labs/flux-redux-schnell","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "format": "webp",  "aspect_ratio": "4:3",  "num_outputs": 2,  "num_inference_steps": 4,  "output_quality": 80,  "megapixels": "1"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_VARIATOR',  model: 'black-forest-labs/flux-redux-schnell',  promptObject: {    imageUrl: 'development/images/sample_image.jpeg',    format: 'webp',    aspect_ratio: '4:3',    num_outputs: 2,    num_inference_steps: 4,    output_quality: 80,    megapixels: '1'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_VARIATOR","model": "black-forest-labs/flux-redux-schnell","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "format": "webp",  "aspect_ratio": "4:3",  "num_outputs": 2,  "num_inference_steps": 4,  "output_quality": 80,  "megapixels": "1"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the uploaded image file (obtained from Asset API)
Format of the generated image
Aspect ratio of the output image
Number of variations to generate (1-4)
Number of inference steps (1-50). Schnell is optimized for 1-8 steps
Random seed for reproducible results
Quality of the output image (1-100)
Disable content safety checking
Output image resolution

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_VARIATOR",  "model": "black-forest-labs/flux-redux-schnell",  "promptObject": {    "imageUrl": "development/images/sample_image.jpeg",    "format": "webp",    "aspect_ratio": "4:3",    "num_outputs": 2,    "num_inference_steps": 4,    "output_quality": 80,    "megapixels": "1"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "4febe765-6340-4c5d-91af-1a5c44c42cfd",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 438000,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-22T11:16:49.654Z",    "updatedBy": "SYSTEM"  },  "model": "black-forest-labs/flux-redux-schnell",  "type": "IMAGE_VARIATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-22T11:17:30.345Z",  "aiRecordDetail": {    "promptObject": {      "format": "webp",      "imageUrl": "images/2025_10_22_11_15_29_408_cat.png",      "megapixels": "1",      "num_outputs": 2,      "aspect_ratio": "4:3",      "output_quality": 80,      "num_inference_steps": 4    },    "resultObject": [      "development/images/2025_10_22_18_18_02_887_111465.undefined",      "development/images/2025_10_22_18_18_02_899_198062.undefined"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_22_18_18_02_887_111465.undefined?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251022%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251022T111806Z&X-Amz-Expires=604800&X-Amz-Signature=e6d104d0536aa0eec6393c70af4a65f0bdeda218604d210b5af242cb9bdb80da&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Rapid Prototyping**: Quick iterations for design concepts
- **Social Media Content**: Fast generation for daily content needs
- **A/B Testing**: Generate multiple variations for testing
- **Content Exploration**: Explore different creative directions quickly
- **Budget Projects**: Cost-effective solution for smaller projects
- **Real-time Applications**: Fast generation for interactive applications
- **Workflow Integration**: Quick variations in automated workflows

## Tips for Best Results​

1. **Inference Steps**: 
Use4 stepsfor optimal speed-quality balanceUse1-2 stepsfor maximum speed (lower quality)Use6-8 stepsfor better quality (still fast)Avoid high step counts (diminishing returns)
2. **Aspect Ratios**: Choose the right ratio for your platform: 
1:1- Instagram posts, profile pictures16:9- YouTube thumbnails, landscape content9:16- Instagram Stories, TikTok videos4:5- Instagram feed optimization
3. **Format Selection**: WebP for web use, PNG for transparency, JPEG for compatibility
4. **Batch Generation**: Generate multiple outputs for variety and selection
5. **Quality Settings**: 70-80 quality is usually sufficient for web use

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-variator/ideogram-image-variator -->

Create a new image guided by both an existing image and a text prompt using Ideogram 3.0's Remix. Control how much influence the source image has via `image_weight`, and optionally apply style presets, style references, or a character reference.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_VARIATOR |
| model | string | Yes | AI model identifier. Must beideogram-3 |
| promptObject | object | Yes | Configuration object containing all remix parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| prompt | string | Yes | Text description guiding the variation | - |
| imageUrl | string | Yes | Asset path to the source image to remix | - |
| num_images | number | Yes | Number of variations to generate (1–8) | - |
| image_weight | number | No | How much the source image influences the result (0–100). 0 = ignore source, 100 = copy source | 50 |
| rendering_speed | string | No | Speed vs quality tradeoff. One ofFLASH,TURBO,DEFAULT,QUALITY | DEFAULT |
| aspect_ratio | string | No | Aspect ratio of the generated image. Mutually exclusive withresolution— providing both returns an error | 1x1 |
| resolution | string | No | Exact output resolution (width×height). Mutually exclusive withaspect_ratio | - |
| magic_prompt | string | No | Automatically enhance the prompt. One ofAUTO,ON,OFF | AUTO |
| style_type | string | No | Style to apply. One ofAUTO,GENERAL,REALISTIC,DESIGN,FICTION | AUTO |
| style_preset | string | No | Predefined artistic style. Mutually exclusive withstyle_reference_images. Ifstyle_typeis provided, must beAUTOorGENERAL. | - |
| style_reference_images | string[] | No | Up to 5 asset paths used as style references. Each image ≤ 10 MB; total across all references ≤ 10 MB. JPEG, PNG, or WebP. Mutually exclusive withstyle_preset. Ifstyle_typeis provided, must beAUTOorGENERAL. | - |
| character_reference_images | string[] | No | 1 asset path for a character reference. Image ≤ 10 MB; JPEG, PNG, or WebP. Incompatible withrendering_speed: FLASHandtransparent: true. Ifstyle_typeis provided, must beAUTO,REALISTIC, orFICTION. | - |
| negative_prompt | string | No | Elements to exclude from the image | - |
| seed | number | No | Random seed for reproducibility (0–2147483647) | - |

### Image Requirements​

- **Per-file maximum size**: 10 MB
- **Total size of style references**: ≤ 10 MB across all files
- **Formats**: JPEG, PNG, WebP

### aspect_ratiovalues​

`1x1`, `1x2`, `2x1`, `1x3`, `3x1`, `2x3`, `3x2`, `3x4`, `4x3`, `4x5`, `5x4`, `9x16`, `16x9`, `10x16`, `16x10`

### resolutionvalues​

`512x1536`, `576x1408`, `576x1472`, `576x1536`, `640x1344`, `640x1408`, `640x1472`, `640x1536`, `704x1152`, `704x1216`, `704x1280`, `704x1344`, `704x1408`, `704x1472`, `736x1312`, `768x1088`, `768x1216`, `768x1280`, `768x1344`, `800x1280`, `832x960`, `832x1024`, `832x1088`, `832x1152`, `832x1216`, `832x1248`, `864x1152`, `896x960`, `896x1024`, `896x1088`, `896x1120`, `896x1152`, `960x832`, `960x896`, `960x1024`, `960x1088`, `1024x832`, `1024x896`, `1024x960`, `1024x1024`, `1088x768`, `1088x832`, `1088x896`, `1088x960`, `1120x896`, `1152x704`, `1152x832`, `1152x864`, `1152x896`, `1216x704`, `1216x768`, `1216x832`, `1248x832`, `1280x704`, `1280x768`, `1280x800`, `1312x736`, `1344x640`, `1344x704`, `1344x768`, `1408x576`, `1408x640`, `1408x704`, `1472x576`, `1472x640`, `1472x704`, `1536x512`, `1536x576`, `1536x640`

### style_presetvalues​

`80S_ILLUSTRATION`, `90S_NOSTALGIA`, `ABSTRACT_ORGANIC`, `ANALOG_NOSTALGIA`, `ART_BRUT`, `ART_DECO`, `ART_POSTER`, `AURA`, `AVANT_GARDE`, `BAUHAUS`, `BLUEPRINT`, `BLURRY_MOTION`, `BRIGHT_ART`, `C4D_CARTOON`, `CHILDRENS_BOOK`, `COLLAGE`, `COLORING_BOOK_I`, `COLORING_BOOK_II`, `CUBISM`, `DARK_AURA`, `DOODLE`, `DOUBLE_EXPOSURE`, `DRAMATIC_CINEMA`, `EDITORIAL`, `EMOTIONAL_MINIMAL`, `ETHEREAL_PARTY`, `EXPIRED_FILM`, `FLAT_ART`, `FLAT_VECTOR`, `FOREST_REVERIE`, `GEO_MINIMALIST`, `GLASS_PRISM`, `GOLDEN_HOUR`, `GRAFFITI_I`, `GRAFFITI_II`, `HALFTONE_PRINT`, `HIGH_CONTRAST`, `HIPPIE_ERA`, `ICONIC`, `JAPANDI_FUSION`, `JAZZY`, `LONG_EXPOSURE`, `MAGAZINE_EDITORIAL`, `MINIMAL_ILLUSTRATION`, `MIXED_MEDIA`, `MONOCHROME`, `NIGHTLIFE`, `OIL_PAINTING`, `OLD_CARTOONS`, `PAINT_GESTURE`, `POP_ART`, `RETRO_ETCHING`, `RIVIERA_POP`, `SPOTLIGHT_80S`, `STYLIZED_RED`, `SURREAL_COLLAGE`, `TRAVEL_POSTER`, `VINTAGE_GEO`, `VINTAGE_POSTER`, `WATERCOLOR`, `WEIRD`, `WOODBLOCK_PRINT`

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_VARIATOR","model": "ideogram-3","promptObject": {  "prompt": "A photo of a dog sleeping on a couch",  "imageUrl": "development/images/cat_on_couch.png",  "num_images": 1,  "image_weight": 50,  "rendering_speed": "DEFAULT",  "aspect_ratio": "1x1",  "magic_prompt": "AUTO",  "style_type": "AUTO"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_VARIATOR',  model: 'ideogram-3',  promptObject: {    prompt: 'A photo of a dog sleeping on a couch',    imageUrl: 'development/images/cat_on_couch.png',    num_images: 1,    image_weight: 50,    rendering_speed: 'DEFAULT',    aspect_ratio: '1x1',    magic_prompt: 'AUTO',    style_type: 'AUTO'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_VARIATOR","model": "ideogram-3","promptObject": {  "prompt": "A photo of a dog sleeping on a couch",  "imageUrl": "development/images/cat_on_couch.png",  "num_images": 1,  "image_weight": 50,  "rendering_speed": "DEFAULT",  "aspect_ratio": "1x1",  "magic_prompt": "AUTO",  "style_type": "AUTO"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Asset path to the source image
1–8
0 = ignore source, 100 = copy source
Mutually exclusive with Resolution
Mutually exclusive with Aspect Ratio
Mutually exclusive with style_reference_images
Comma-separated asset paths for style references (up to 5, ≤10 MB each/total). Mutually exclusive with style_preset.
Single asset path for a character reference (≤10 MB, JPEG/PNG/WebP). Incompatible with rendering_speed: FLASH and transparent: true.
0–2147483647

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_VARIATOR",  "model": "ideogram-3",  "promptObject": {    "prompt": "A photo of a dog sleeping on a couch",    "imageUrl": "development/images/cat_on_couch.png",    "num_images": 1,    "image_weight": 50,    "rendering_speed": "DEFAULT",    "aspect_ratio": "1x1",    "magic_prompt": "AUTO",    "style_type": "AUTO"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "e40dd9ef-0944-4ce5-bc90-1edd2548619a",  "model": "ideogram-3",  "type": "IMAGE_VARIATOR",  "status": "SUCCESS",  "aiRecordDetail": {    "promptObject": {      "prompt": "A photo of a dog sleeping on a couch",      "imageUrl": "development/images/cat_on_couch.png",      "num_images": 1,      "image_weight": 50,      "rendering_speed": "DEFAULT",      "aspect_ratio": "1x1",      "style_type": "AUTO",      "magic_prompt": "AUTO"    },    "resultObject": [      "development/images/2026_04_15_remix_result.png"    ],    "responseObject": {      "created": "2026-04-15T10:30:00Z",      "data": [        {          "url": "https://ideogram.ai/.../remix.png",          "prompt": "A photo of a dog sleeping on a couch",          "resolution": "1024x1024",          "is_image_safe": true,          "seed": 12345,          "style_type": "AUTO"        }      ]    }  }}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-variator/image-variator-tag -->

Create variations of existing images using AI models

[📄️DALL-E 2DALL-E 2 - Image Variator](https://docs.1min.ai/docs/api/ai-for-image/image-variator/dalle2-image-variator)
[📄️ClipdropClipdrop - Image Variator](https://docs.1min.ai/docs/api/ai-for-image/image-variator/clipdrop-image-variator)
[📄️DzineDzine AI Image-to-Image Transformation](https://docs.1min.ai/docs/api/ai-for-image/image-variator/dzine-image-variator)
[📄️IdeogramIdeogram 3.0 Remix — image-to-image variation](https://docs.1min.ai/docs/api/ai-for-image/image-variator/ideogram-image-variator)
[📄️Magic Art 5.2Magic Art 5.2 - Image Variator](https://docs.1min.ai/docs/api/ai-for-image/image-variator/magic-art-5-2-image-variator)
[📄️Magic Art 6.1Magic Art 6.1 - Image Variator](https://docs.1min.ai/docs/api/ai-for-image/image-variator/magic-art-6-1-image-variator)
[📄️Magic Art 7.0Magic Art 7.0 - Image Variator](https://docs.1min.ai/docs/api/ai-for-image/image-variator/magic-art-7-image-variator)
[📄️Flux Redux DevFlux Redux Dev - Image Variator](https://docs.1min.ai/docs/api/ai-for-image/image-variator/flux-redux-dev-image-variator)
[📄️Flux Redux SchnellFlux Redux Schnell - Image Variator](https://docs.1min.ai/docs/api/ai-for-image/image-variator/flux-redux-schnell-image-variator)
[📄️RecraftRecraft - Professional image variations](https://docs.1min.ai/docs/api/ai-for-image/image-variator/recraft-image-variator)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-variator/magic-art-5-2-image-variator -->

Create variations of existing images using Magic Art's 5.2 model. This feature automatically describes your image and generates multiple variations based on the extracted description.

Image Upload Requirement

Before using this API, you must first upload your image using the **Asset API**. The `imageUrl` parameter should contain the file path returned from the Asset API upload response.

📖 **See Asset API documentation** for details on how to upload images.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_VARIATOR |
| imageUrl | string | Yes | Path to uploaded image file (from Asset API) |
| mode | string | No | Generation mode:fastorrelax(default:fast) |
| n | number | No | Number of variations to generate (default: 4) |
| isNiji6 | boolean | No | Enable Niji 6 anime style mode (default: false) |
| aspect_width | number | No | Width aspect ratio - use predefined ratios: 1, 2, 3, 4, 5, 7 |
| aspect_height | number | No | Height aspect ratio - use predefined ratios: 1, 2, 3, 4, 5, 7 |
| maintainModeration | boolean | No | Maintain content moderation (default: true) |

### Supported Aspect Ratios​

| Ratio | Width | Height | Best For |
| --- | --- | --- | --- |
| 4:5 | 4 | 5 | Portrait, social media posts |
| 2:3 | 2 | 3 | Portrait photography |
| 4:7 | 4 | 7 | Tall banners, mobile screens |
| 1:1 | 1 | 1 | Square images, social media |
| 5:4 | 5 | 4 | Landscape, traditional photos |
| 3:2 | 3 | 2 | Standard landscape photography |
| 7:4 | 7 | 4 | Wide banners, panoramic views |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_VARIATOR","model": "magic-art","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "mode": "fast",  "n": 4,  "isNiji6": false,  "aspect_width": 3,  "aspect_height": 2,  "maintainModeration": true,}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_VARIATOR',  model: 'magic-art',  promptObject: {    imageUrl: 'development/images/sample_image.jpeg',    mode: 'fast',    n: 4,    isNiji6: false,    aspect_width: 3,    aspect_height: 2,    maintainModeration: true,  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_VARIATOR","model": "magic-art","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "mode": "fast",  "n": 4,  "isNiji6": false,  "aspect_width": 3,  "aspect_height": 2,  "maintainModeration": true,}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the uploaded image file (obtained from Asset API)
Generation speed mode
Number of variations to generate
Enable Niji 6 anime style mode
Choose from supported aspect ratios
Maintain content moderation

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_VARIATOR",  "model": "magic-art",  "promptObject": {    "imageUrl": "development/images/sample_image.jpeg",    "mode": "fast",    "n": 4,    "isNiji6": false,    "aspect_width": 3,    "aspect_height": 2,    "maintainModeration": true  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "ff5c12ce-7c3e-43e8-8995-d6e6fc0bdea9",  "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",  "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",  "teamUser": {    "teamId": "a4e176b2-dabb-451e-9c58-62b451fa9630",    "userId": "c937fbcc-fa8f-4565-a440-c4d87f56fcb2",    "userName": "John Doe",    "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocLqgsNsHRfmWF9d-E1RvJetVsEzxNOsOg-NXWNTpMxLDPJbwELI=s96-c",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 27717459,    "createdAt": "2025-10-20T04:13:40.847Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-10-22T09:26:17.394Z",    "updatedBy": "SYSTEM"  },  "model": "magic-art",  "type": "IMAGE_VARIATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-10-22T10:04:01.104Z",  "aiRecordDetail": {    "promptObject": {      "n": 4,      "mode": "fast",      "isNiji6": false,      "imageUrl": "images/2025_10_22_10_02_16_603_cat.png",      "aspect_width": 1,      "aspect_height": 1,      "maintainModeration": true    },    "resultObject": [      "development/images/2025_10_22_17_05_21_866_858917.png",      "development/images/2025_10_22_17_05_21_865_577469.png",      "development/images/2025_10_22_17_05_21_867_114665.png",      "development/images/2025_10_22_17_05_21_867_140203.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_10_22_17_05_21_866_858917.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAVRUVQEFIHSKAXGE7%2F20251022%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20251022T100528Z&X-Amz-Expires=604800&X-Amz-Signature=523863193c0e2214a54505249b60430f75cb64f82c76c870a1928f6ed188adc1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

- **Creative Exploration**: Generate multiple artistic interpretations of your images
- **Content Creation**: Create variations for social media, marketing materials
- **Design Iteration**: Explore different visual directions for your projects

## Tips for Best Results​

1. **Aspect Ratios**: Use supported ratios from the list above: 
1:1- Perfect for Instagram posts and profile pictures4:5- Ideal for portrait-oriented social media content3:2- Standard landscape photography ratio7:4- Great for wide banners and headers
2. **Generation Mode**: Choose 'fast' for quick iterations or 'relax' for best quality
3. **Niji 6 Mode**: Enable for anime/manga style variations
4. **Variation Count**: Adjust 'n' parameter to generate 1-10 variations as needed

## Notes​

- Magic Art 5.2 automatically generates 4 variations per request
- The service first describes your image, then uses that description to create variations

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-variator/magic-art-6-1-image-variator -->

Create variations of existing images using Magic Art's 6.1 model. This improved version offers enhanced image understanding and generation capabilities with better quality compared to previous versions.

Image Upload Requirement

Before using this API, you must first upload your image using the **Asset API**. The `imageUrl` parameter should contain the file path returned from the Asset API upload response.

📖 **See Asset API documentation** for details on how to upload images.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_VARIATOR |
| model | string | Yes | AI model identifier. Must bemagic-art_6_1 |
| imageUrl | string | Yes | Path to uploaded image file (from Asset API) |
| mode | string | No | Generation mode:fastorrelax(default:fast) |
| n | number | No | Number of variations to generate (default: 4) |
| isNiji6 | boolean | No | Enable Niji 6 anime style mode (default: false) |
| aspect_width | number | No | Width aspect ratio - use predefined ratios: 1, 2, 3, 4, 5, 7 |
| aspect_height | number | No | Height aspect ratio - use predefined ratios: 1, 2, 3, 4, 5, 7 |
| maintainModeration | boolean | No | Maintain content moderation (default: true) |

### Supported Aspect Ratios​

| Ratio | Width | Height | Best For |
| --- | --- | --- | --- |
| 4:5 | 4 | 5 | Portrait, social media posts |
| 2:3 | 2 | 3 | Portrait photography |
| 4:7 | 4 | 7 | Tall banners, mobile screens |
| 1:1 | 1 | 1 | Square images, social media |
| 5:4 | 5 | 4 | Landscape, traditional photos |
| 3:2 | 3 | 2 | Standard landscape photography |
| 7:4 | 7 | 4 | Wide banners, panoramic views |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_VARIATOR","model": "magic-art_6_1","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "mode": "fast",  "n": 4,  "isNiji6": false,  "aspect_width": 3,  "aspect_height": 2,  "maintainModeration": true}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_VARIATOR',  model: 'magic-art_6_1',  promptObject: {    imageUrl: 'development/images/sample_image.jpeg',    mode: 'fast',    n: 4,    isNiji6: false,    aspect_width: 3,    aspect_height: 2,    maintainModeration: true  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_VARIATOR","model": "magic-art_6_1","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "mode": "fast",  "n": 4,  "isNiji6": false,  "aspect_width": 3,  "aspect_height": 2,  "maintainModeration": true}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the uploaded image file (obtained from Asset API)
Generation speed mode
Number of variations to generate
Enable Niji 6 anime style mode
Choose from supported aspect ratios
Maintain content moderation

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_VARIATOR",  "model": "magic-art_6_1",  "promptObject": {    "imageUrl": "development/images/sample_image.jpeg",    "mode": "fast",    "n": 4,    "isNiji6": false,    "aspect_width": 3,    "aspect_height": 2,    "maintainModeration": true  }}'
```

## Response Format​

```
{"success": true,"data": {  "resultObject": [    "path/to/variation1.png",    "path/to/variation2.png",    "path/to/variation3.png",    "path/to/variation4.png"  ]}}
```

## Use Cases​

- **Anime/Manga Style**: Use Niji 6 mode for specialized anime-style variations
- **Creative Exploration**: Generate variations with enhanced artistic control
- **Production Workflows**: Choose generation modes based on time constraints

## Tips for Best Results​

1. **Aspect Ratios**: Use supported ratios from the list above: 
1:1- Perfect for Instagram posts and profile pictures4:5- Ideal for portrait-oriented social media content3:2- Standard landscape photography ratio7:4- Great for wide banners and headers
2. **Mode Selection**: Use 'fast' for quick iterations, 'relax' for highest quality
3. **Niji 6 Mode**: Enable for anime/manga style content and characters
4. **Variation Count**: Adjust 'n' parameter to generate 1-10 variations as needed
5. **Moderation Settings**: Adjust based on your content requirements and guidelines

## Notes​

- Magic Art 6.1 generates up to 10 variations per request (configurable with `n` parameter)
- Niji 6 mode specializes in anime/manga aesthetic generation
- The model offers improved quality and control compared to v6.0
- Only the 7 specified aspect ratios are supported for optimal results

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-variator/magic-art-7-image-variator -->

Create variations of existing images using Magic Art's latest 7.0 model. This advanced model offers enhanced image understanding and generation capabilities with improved quality and new features.

Image Upload Requirement

Before using this API, you must first upload your image using the **Asset API**. The `imageUrl` parameter should contain the file path returned from the Asset API upload response.

📖 **See Asset API documentation** for details on how to upload images.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_VARIATOR |
| model | string | Yes | AI model identifier. Must bemagic-art_7_0 |
| imageUrl | string | Yes | Path to uploaded image file (from Asset API) |
| mode | string | No | Generation mode:fastorrelax(default:fast) |
| n | number | No | Number of variations to generate (default: 4) |
| isNiji6 | boolean | No | Enable Niji 6 anime style mode (default: false) |
| aspect_width | number | No | Width aspect ratio - use predefined ratios: 1, 2, 3, 4, 5, 7 |
| aspect_height | number | No | Height aspect ratio - use predefined ratios: 1, 2, 3, 4, 5, 7 |
| maintainModeration | boolean | No | Maintain content moderation (default: true) |

### Supported Aspect Ratios​

| Ratio | Width | Height | Best For |
| --- | --- | --- | --- |
| 4:5 | 4 | 5 | Portrait, social media posts |
| 2:3 | 2 | 3 | Portrait photography |
| 4:7 | 4 | 7 | Tall banners, mobile screens |
| 1:1 | 1 | 1 | Square images, social media |
| 5:4 | 5 | 4 | Landscape, traditional photos |
| 3:2 | 3 | 2 | Standard landscape photography |
| 7:4 | 7 | 4 | Wide banners, panoramic views |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_VARIATOR","model": "magic-art_7_0","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "mode": "fast",  "n": 4,  "isNiji6": false,  "aspect_width": 1,  "aspect_height": 1,  "maintainModeration": true}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_VARIATOR',  model: 'magic-art_7_0',  promptObject: {    imageUrl: 'development/images/sample_image.jpeg',    mode: 'fast',    n: 4,    isNiji6: false,    aspect_width: 1,    aspect_height: 1,    maintainModeration: true  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_VARIATOR","model": "magic-art_7_0","promptObject": {  "imageUrl": "images/2025_10_26_05_43_42_184_cat.png",  "mode": "fast",  "n": 4,  "isNiji6": false,  "aspect_width": 1,  "aspect_height": 1,  "maintainModeration": true}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the uploaded image file (obtained from Asset API)
Generation speed mode
Number of variations to generate
Enable Niji 6 anime style mode
Choose from supported aspect ratios
Maintain content moderation

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_VARIATOR",  "model": "magic-art_7_0",  "promptObject": {    "imageUrl": "development/images/sample_image.jpeg",    "mode": "fast",    "n": 4,    "isNiji6": false,    "aspect_width": 1,    "aspect_height": 1,    "maintainModeration": true  }}'
```

## Response Format​

```
{"success": true,"data": {  "resultObject": [    "path/to/variation1.png",    "path/to/variation2.png",    "path/to/variation3.png",    "path/to/variation4.png"  ]}}
```

## Use Cases​

- **Anime/Manga Style**: Use Niji 6 mode for specialized anime-style variations
- **Creative Exploration**: Generate variations with enhanced artistic control
- **Production Workflows**: Choose generation modes based on time constraints
- **Social Media Content**: Use optimized aspect ratios for different platforms

## Tips for Best Results​

1. **Aspect Ratios**: Use supported ratios from the list above: 
1:1- Perfect for Instagram posts and profile pictures4:5- Ideal for portrait-oriented social media content3:2- Standard landscape photography ratio7:4- Great for wide banners and headers
2. **Mode Selection**: Use 'fast' for quick iterations, 'relax' for highest quality
3. **Niji 6 Mode**: Enable for anime/manga style content and characters
4. **Variation Count**: Adjust 'n' parameter to generate 1-10 variations as needed

## Notes​

- Magic Art 7.0 generates up to 10 variations per request (configurable with `n` parameter)
- Niji 6 mode specializes in anime/manga aesthetic generation
- The model offers significantly improved quality and control compared to v6.1
- Only the 7 specified aspect ratios are supported for optimal results

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/image-variator/recraft-image-variator -->

Create professional-quality variations of your images using Recraft's advanced AI technology. This tool generates creative alternatives while maintaining the structure and essence of your original image.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_VARIATOR |
| model | string | Yes | AI model identifier. Must berecraft |
| promptObject | object | Yes | Configuration object containing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image | - |
| n | number | No | Number of variations to generate | 1 |
| size | string | Yes | Output image size | - |
| image_format | string | No | Format of the output image (png,webp) | png |
| random_seed | number | No | Seed for random generation (1-6) | - |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_VARIATOR","model": "recraft","promptObject": {  "imageUrl": "images/2026_01_07_09_33_18_380_room.png",  "n": 1,  "size": "1024x1024",  "random_seed": 3}}'
```

```
const body = JSON.stringify({type: 'IMAGE_VARIATOR',model: 'recraft',promptObject: {  imageUrl: 'images/2026_01_07_09_33_18_380_room.png',  n: 1,  size: '1024x1024',  random_seed: 3}});fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {'API-KEY': 'YOUR_API_KEY','Content-Type': 'application/json'},body: body})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"API-KEY": "YOUR_API_KEY","Content-Type": "application/json"}payload = {"type": "IMAGE_VARIATOR","model": "recraft","promptObject": {"imageUrl": "images/2026_01_07_09_33_18_380_room.png","n": 1,"size": "1024x1024","random_seed": 3}}response = requests.post(url, headers=headers, json=payload)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image
Number of variations to generate
Dimensions of the generated image
Format of the output image
Seed for random generation

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_VARIATOR",  "model": "recraft",  "promptObject": {    "imageUrl": "images/2026_01_07_09_33_18_380_room.png",    "n": 1,    "size": "1024x1024"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "r1e2c3r4-a5f6-7890-abcd-ef1234567893",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 50000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2026-01-02T13:13:31.000Z",    "updatedBy": "SYSTEM"  },  "model": "recraft",  "type": "IMAGE_VARIATOR",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2026-01-02T13:13:31.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "images/2026_01_07_09_33_18_380_room.png",      "n": 1,      "size": "1024x1024"    },    "resultObject": [      "images/2026_01_02_13_13_31_002_variation_1.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/images/2026_01_02_13_13_31_002_variation_1.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20260102T131331Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-id=GetObject"}}
```

## Use Cases​

### Creative Exploration​

- **Design variations**: Quickly explore different versions of a logo or design concept.
- **Style testing**: See how your image looks with slight artistic variations.

### Content Marketing​

- **Diverse visuals**: Generate multiple versions of an image for different social media platforms.
- **A/B testing**: Test different image variations to see which performs better.

## Notes​

- Recraft maintains the high quality and professional look of the original image while adding creative flair.
- The model is optimized for high fidelity and realistic variations.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/object-remover/bria-eraser -->

Bria Eraser is a specialized AI model designed for high-quality, professional object removal. It excels at cleanly removing unwanted elements from images while maintaining the integrity of the background structure and texture.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_OBJECT_REMOVER |
| model | string | Yes | AI model identifier. Must bebria/eraser |
| promptObject | object | Yes | Configuration object containing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image | - |
| maskUrl | string | Yes | Path to the mask image (white=remove, black=keep) | - |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_OBJECT_REMOVER","model": "bria/eraser","promptObject": {  "imageUrl": "development/images/2025_10_27_09_01_12_557_cat.png",  "maskUrl": "development/images/2025_10_27_09_01_51_306_mask.png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_OBJECT_REMOVER',  model: 'bria/eraser',  promptObject: {    imageUrl: 'development/images/2025_10_27_09_01_12_557_cat.png',    maskUrl: 'development/images/2025_10_27_09_01_51_306_mask.png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_OBJECT_REMOVER","model": "bria/eraser","promptObject": {"imageUrl": "development/images/2025_10_27_09_01_12_557_cat.png","maskUrl": "development/images/2025_10_27_09_01_51_306_mask.png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to source image
Path to mask image

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_OBJECT_REMOVER",  "model": "bria/eraser",  "promptObject": {    "imageUrl": "development/images/2025_10_27_09_01_12_557_cat.png",    "maskUrl": "development/images/2025_10_27_09_01_51_306_mask.png"  }}'
```

## Use Cases​

### Professional Photography​

- **Product Cleanups**: Removing undesired artifacts from product shots.
- **Real Estate**: Cleaning up interiors or exteriors by removing clutter.

### E-commerce​

- **Catalog Standards**: Ensuring clean, uniform backgrounds and product presentation.

### Creative Design​

- **Asset Preparation**: Removing objects to create clean base images for further design work.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/object-remover/object-remover-tag -->

Remove objects from images using AI-powered inpainting technology.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/object-remover/recraft-image-object-remover -->

Remove unwanted objects or areas from images using Recraft's advanced AI technology. This tool allows you to precisely define regions to be erased using a mask, and the AI intelligently fills the space to match the surrounding content.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_OBJECT_REMOVER |
| model | string | Yes | AI model identifier. Must berecraft |
| promptObject | object | Yes | Configuration object containing parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image | - |
| maskUrl | string | Yes | Path to the mask image (white areas will be erased) | - |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_OBJECT_REMOVER","model": "recraft","promptObject": {  "imageUrl": "images/2026_01_07_09_33_18_380_room.png",  "maskUrl": "images/2026_01_07_09_33_43_916_room_mask.png"}}'
```

```
const body = JSON.stringify({type: 'IMAGE_OBJECT_REMOVER',model: 'recraft',promptObject: {  imageUrl: 'images/2026_01_07_09_33_18_380_room.png',  maskUrl: 'images/2026_01_07_09_33_43_916_room_mask.png'}});fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {'API-KEY': 'YOUR_API_KEY','Content-Type': 'application/json'},body: body})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"API-KEY": "YOUR_API_KEY","Content-Type": "application/json"}payload = {"type": "IMAGE_OBJECT_REMOVER","model": "recraft","promptObject": {"imageUrl": "images/2026_01_07_09_33_18_380_room.png","maskUrl": "images/2026_01_07_09_33_43_916_room_mask.png"}}response = requests.post(url, headers=headers, json=payload)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image
Path to the mask image (white areas will be erased)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_OBJECT_REMOVER",  "model": "recraft",  "promptObject": {    "imageUrl": "images/2026_01_07_09_33_18_380_room.png",    "maskUrl": "images/2026_01_07_09_33_43_916_room_mask.png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "r1e2c3r4-a5f6-7890-abcd-ef1234567891",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 50000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2026-01-02T13:13:31.000Z",    "updatedBy": "SYSTEM"  },  "model": "recraft",  "type": "IMAGE_OBJECT_REMOVER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2026-01-02T13:13:31.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "images/2026_01_07_09_33_18_380_room.png",      "maskUrl": "images/2026_01_07_09_33_43_916_room_mask.png"    },    "resultObject": [      "images/2026_01_07_09_33_51_262_room_erased_object.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/images/2026_01_02_13_13_31_002_erased_object.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20260102T131331Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-id=GetObject"}}
```

## Use Cases​

### Photography Cleanup​

- **Photobomb removal**: Remove accidental people or objects from your shots.
- **Blemish removal**: Erase small imperfections or distractions in the scene.

### Real Estate​

- **Object removal**: Remove clutter, temporary signs, or unwanted furniture to showcase the property.

### E-commerce​

- **Product focus**: Erase price tags, fingerprints, or supporting structures from product photos.

## Notes​

- The mask image must have the same dimensions as the source image.
- White pixels in the mask indicate the area to be erased, while black pixels indicate areas to preserve.
- Recraft's AI will attempt to fill the erased region with realistic context from the surrounding image.

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/object-remover/stable-image-core-object-remover -->

Remove unwanted objects from images using mask-based selection with Stability AI's advanced inpainting technology. Precisely control object removal by providing a mask image that defines which areas to remove, while the AI intelligently fills the masked regions with contextually appropriate content.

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
| type | string | Yes | Feature type identifier. Must beIMAGE_OBJECT_REMOVER |
| model | string | Yes | AI model identifier. Must bestable-image |
| promptObject | object | Yes | Configuration object containing all object removal parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image containing objects to remove | - |
| maskUrl | string | Yes | Path to the mask image defining areas to remove (white=remove, black=keep) | - |
| output_format | string | No | Output format for the processed image | png |

### Supported Output Formats​

| Format | Description | Best For |
| --- | --- | --- |
| png | High quality lossless format with transparency support | Professional use, detailed images, archival quality |
| jpeg | Compressed format suitable for photographs | Web optimization, social media, smaller file sizes |
| webp | Modern format with superior compression | Web applications, modern browsers |

### Mask Image Requirements​

| Requirement | Description |
| --- | --- |
| Format | PNG, JPEG, or WebP formats supported |
| Dimensions | Must match the source image dimensions exactly |
| Color Scheme | White areas = objects to remove, Black areas = areas to preserve |
| Grayscale Support | Gray values for partial transparency/blending effects |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "IMAGE_OBJECT_REMOVER","model": "stable-image","promptObject": {  "imageUrl": "development/images/2025_10_27_09_01_12_557_cat.png",  "maskUrl": "development/images/2025_10_27_09_01_51_306_image.png",  "output_format": "png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'IMAGE_OBJECT_REMOVER',  model: 'stable-image',  promptObject: {    imageUrl: 'development/images/2025_10_27_09_01_12_557_cat.png',    maskUrl: 'development/images/2025_10_27_09_01_51_306_image.png',    output_format: 'png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "IMAGE_OBJECT_REMOVER","model": "stable-image","promptObject": {  "imageUrl": "development/images/2025_10_27_09_01_12_557_cat.png",  "maskUrl": "development/images/2025_10_27_09_01_51_306_image.png",  "output_format": "png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image containing objects to remove
Path to the mask image (white areas will be removed)
Format of the output image with objects removed

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "IMAGE_OBJECT_REMOVER",  "model": "stable-image",  "promptObject": {    "imageUrl": "development/images/2025_10_27_09_01_12_557_cat.png",    "maskUrl": "development/images/2025_10_27_09_01_51_306_image.png",    "output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "o1b2j3r4-v5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 30000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T15:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "stable-image",  "type": "IMAGE_OBJECT_REMOVER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T15:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_10_27_09_01_12_557_cat.png",      "maskUrl": "development/images/2025_10_27_09_01_51_306_image.png",      "output_format": "png"    },    "resultObject": [      "development/images/2025_01_15_15_00_30_001_object_removed.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_15_00_30_001_object_removed.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T150000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Photography & Image Restoration​

- **Tourist Photo Cleanup**: Remove unwanted people, objects, or signs from travel photos
- **Portrait Enhancement**: Eliminate distracting background elements or objects
- **Real Estate Photography**: Remove temporary objects, furniture, or clutter from property images
- **Event Photography**: Clean up event photos by removing unwanted items or people
- **Historical Photo Restoration**: Remove artifacts, stains, or unwanted elements from old photographs

### E-commerce & Product Photography​

- **Product Isolation**: Remove competing products or distracting elements from product shots
- **Catalog Preparation**: Clean product images by removing price tags, labels, or promotional materials
- **Inventory Photography**: Standardize product photos by removing background objects
- **Marketplace Listings**: Create clean, professional product images for online sales
- **Brand Consistency**: Remove competitor branding or logos from reference images

### Marketing & Advertising​

- **Campaign Assets**: Remove unwanted elements from marketing photography
- **Social Media Content**: Clean up images for professional social media presence
- **Website Graphics**: Prepare hero images and banners by removing distracting objects
- **Print Materials**: Create clean images for brochures, catalogs, and promotional materials
- **Brand Photography**: Remove temporary or seasonal elements for timeless brand assets

### Creative & Artistic Applications​

- **Digital Art Creation**: Remove objects to create base images for artistic compositions
- **Photo Manipulation**: Prepare source images for complex composite projects
- **Content Creation**: Clean reference images for creative projects and campaigns
- **Graphic Design**: Remove unwanted elements to create design-ready images
- **Stock Photography**: Enhance stock images by removing dated or specific elements

### Professional & Business Use​

- **Corporate Photography**: Remove distracting elements from office or facility photos
- **Documentation**: Clean technical or instructional images by removing unnecessary objects
- **Presentation Graphics**: Prepare clean, professional images for business presentations
- **Training Materials**: Create clear instructional images by removing distracting elements
- **Legal Documentation**: Clean evidence photos while maintaining authenticity

## Tips for Best Results​

1. Mask Creation Guidelines: Create effective masks for optimal results
High contrast: Use pure white (#FFFFFF) for areas to remove, pure black (#000000) for areas to keepClean edges: Ensure mask edges are clean and well-defined for precise object removalAccurate boundaries: Trace object boundaries carefully to avoid removing desired elementsMultiple objects: Use separate processing for complex scenes with multiple objects
2. Image Quality Considerations: Optimize source images for best results
High resolution: Higher resolution images provide better inpainting qualityGood lighting: Well-lit images help the AI understand context and texturesClear details: Sharp, detailed images produce more realistic inpainting resultsStable exposure: Consistent lighting across the image improves blending
3. Mask Design Best Practices: Design masks for optimal object removal
Precise selection: Include only the object to remove, avoid unnecessary areasEdge refinement: Use soft brushes for natural edges, hard brushes for defined objectsContext preservation: Leave enough surrounding context for realistic inpaintingFeathering: Use slight feathering on mask edges for seamless blending
4. Object Type Considerations: Different objects require different approaches
Simple objects: Clean, geometric objects with defined edges work bestComplex textures: Objects with intricate details may require careful mask creationOverlapping elements: Separate overlapping objects into multiple processing stepsBackground integration: Consider how removed objects integrate with background patterns
5. Format & Quality Optimization: Choose appropriate output settings
PNG: Best for images requiring transparency or high-quality archivalJPEG: Suitable for photographs and web use with smaller file sizesWebP: Modern format offering excellent compression for web applications
6. Advanced Techniques: Enhance results with advanced approaches
Iterative processing: Process complex removals in multiple stages for better resultsMask refinement: Adjust masks based on initial results for improved accuracyContext enhancement: Ensure sufficient background context around masked areasQuality validation: Review results and reprocess with adjusted parameters if needed

## Mask Creation Tools​

### Recommended Tools for Mask Creation​

- **Adobe Photoshop**: Professional mask creation with precise selection tools
- **GIMP**: Free alternative with comprehensive masking capabilities
- **Canva**: Simple online tool for basic mask creation
- **Paint.NET**: Windows-based tool with good selection and masking features
- **Online Tools**: Browser-based mask creation tools for quick editing

### Mask Quality Checklist​

- ✅ **Exact dimensions**: Mask matches source image dimensions perfectly
- ✅ **High contrast**: Clear white (remove) and black (keep) areas
- ✅ **Clean edges**: Smooth, well-defined boundaries around objects
- ✅ **Complete coverage**: All parts of target objects are marked for removal
- ✅ **Context preservation**: Sufficient background area left intact for inpainting

## Notes​

- Stable Image Core Object Remover uses advanced diffusion-based inpainting specifically optimized for object removal
- Results quality depends on mask accuracy, image complexity, and surrounding context availability
- The model excels at removing well-defined objects with clear boundaries and sufficient background context
- Processing times vary based on image resolution, mask complexity, and object size
- For best results, ensure masks are precisely created and source images have good resolution and lighting
- Multiple processing passes may be beneficial for complex scenes with overlapping or intricate objects
- The AI model intelligently analyzes surrounding context to generate realistic replacement content

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/search-and-replace/stable-image-core-search-and-replace -->

Intelligently search for specific objects in images and replace them with AI-generated alternatives using Stability AI's advanced object detection and inpainting technology. Simply describe what to find and what to replace it with, and the AI will automatically locate, mask, and replace the objects while maintaining natural image composition.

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
| type | string | Yes | Feature type identifier. Must beSEARCH_AND_REPLACE |
| model | string | Yes | AI model identifier. Must bestable-image |
| promptObject | object | Yes | Configuration object containing all search and replace parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the source image containing objects to replace | - |
| search_prompt | string | Yes | Description of the object(s) to search for and replace | - |
| prompt | string | Yes | Description of what to replace the found object(s) with | - |
| output_format | string | No | Output format for the processed image | png |

### Supported Output Formats​

| Format | Description | Best For |
| --- | --- | --- |
| png | High quality lossless format with transparency support | Professional use, detailed images, archival quality |
| jpeg | Compressed format suitable for photographs | Web optimization, social media, smaller file sizes |
| webp | Modern format with superior compression | Web applications, modern browsers |

### Search Prompt Guidelines​

| Guideline | Description | Example |
| --- | --- | --- |
| Be Specific | Use clear, descriptive terms for objects | "red apple"instead of"fruit" |
| Single Objects | Focus on one type of object per request | "banana"not"banana and orange" |
| Common Terms | Use everyday language the AI understands | "car"instead of"automobile" |
| Visual Properties | Include color, size, or distinctive features | "blue bicycle","large tree" |

### Replacement Prompt Best Practices​

| Practice | Description | Example |
| --- | --- | --- |
| Descriptive Language | Use vivid, clear descriptions | "a bright yellow sunflower" |
| Style Consistency | Match the original image style | "a realistic red rose"for photo,"a cartoon dog"for illustration |
| Contextual Fit | Ensure replacement fits the scene | Replace"banana"with"green apple"in kitchen scene |
| Natural Integration | Consider lighting and perspective | "a wooden chair facing the same direction" |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "SEARCH_AND_REPLACE","model": "stable-image","promptObject": {  "imageUrl": "development/images/2025_02_16_15_00_19_886_banana.jpg",  "search_prompt": "banana",  "prompt": "a purple eggplant",  "output_format": "png"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SEARCH_AND_REPLACE',  model: 'stable-image',  promptObject: {    imageUrl: 'development/images/2025_02_16_15_00_19_886_banana.jpg',    search_prompt: 'banana',    prompt: 'a purple eggplant',    output_format: 'png'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "SEARCH_AND_REPLACE","model": "stable-image","promptObject": {  "imageUrl": "development/images/2025_02_16_15_00_19_886_banana.jpg",  "search_prompt": "banana",  "prompt": "a purple eggplant",  "output_format": "png"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the source image containing objects to replace
Description of the object(s) to find and replace
Description of what to replace the found object(s) with
Format of the output image with objects replaced

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "SEARCH_AND_REPLACE",  "model": "stable-image",  "promptObject": {    "imageUrl": "development/images/2025_02_16_15_00_19_886_banana.jpg",    "search_prompt": "banana",    "prompt": "a purple eggplant",    "output_format": "png"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "s1r2p3l4-v5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 35000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T15:30:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "stable-image",  "type": "SEARCH_AND_REPLACE",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T15:30:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_02_16_15_00_19_886_banana.jpg",      "search_prompt": "banana",      "prompt": "a purple eggplant",      "output_format": "png"    },    "resultObject": [      "development/images/2025_01_15_15_30_45_001_search_replaced.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_15_30_45_001_search_replaced.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T153000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Content Creation & Digital Art​

- **Creative Variations**: Experiment with different objects in artistic compositions
- **Concept Development**: Quickly test various design elements in mockups
- **Artistic Exploration**: Transform everyday objects into fantastical alternatives
- **Style Experimentation**: Replace objects to match different artistic themes
- **Visual Storytelling**: Change objects to alter narrative elements in images

### E-commerce & Product Photography​

- **Product Variations**: Show different color variations or product alternatives
- **Seasonal Updates**: Replace seasonal items with year-round alternatives
- **A/B Testing**: Test different product presentations for marketing effectiveness
- **Inventory Visualization**: Show how different products look in same settings
- **Brand Consistency**: Replace competitor products with brand alternatives

### Marketing & Advertising​

- **Campaign Customization**: Adapt images for different markets or demographics
- **Localization**: Replace culture-specific objects for international campaigns
- **Seasonal Marketing**: Update promotional images with seasonal alternatives
- **Brand Integration**: Replace generic objects with branded alternatives
- **Target Audience Customization**: Tailor images for specific customer segments

### Education & Training Materials​

- **Learning Scenarios**: Create variations of educational content for different contexts
- **Visual Examples**: Replace objects to demonstrate concepts or principles
- **Accessibility**: Replace complex objects with simpler alternatives for learning
- **Cultural Adaptation**: Update educational materials for different cultural contexts
- **Subject Matter Exploration**: Show how changing objects affects outcomes

### Photography Enhancement & Restoration​

- **Creative Photography**: Experiment with alternative compositions after shooting
- **Historical Updates**: Replace outdated objects with modern alternatives
- **Fantasy Photography**: Transform realistic scenes into fantastical environments
- **Mood Enhancement**: Replace objects to change the emotional tone of images
- **Style Consistency**: Ensure visual coherence across photo series

### Social Media & Content Marketing​

- **Trend Adaptation**: Replace objects to match current social media trends
- **Engagement Boost**: Create multiple versions of content for better engagement
- **Hashtag Optimization**: Replace objects to match trending hashtags
- **Audience Targeting**: Customize content for different social media demographics
- **Viral Content Creation**: Transform images to increase shareability

## Tips for Best Results​

1. Object Detection Optimization: Ensure AI can accurately identify target objects
Clear Visibility: Objects should be clearly visible and well-lit in the imageDistinct Boundaries: Avoid objects that blend heavily with backgroundCommon Objects: Use search terms for objects the AI is trained to recognizeSingle Focus: Target one type of object per request for better accuracy
2. Search Prompt Effectiveness: Write clear, specific search descriptions
Precise Language: Use specific terms rather than generic categoriesVisual Descriptors: Include color, size, or distinctive features when relevantSingular Focus: Search for one object type at a time for best resultsCommon Terminology: Use everyday language the AI understands
3. Replacement Prompt Quality: Create compelling replacement descriptions
Detailed Descriptions: Provide rich, descriptive language for replacementsStyle Consistency: Match the artistic style and mood of the original imageContextual Fit: Ensure replacements make sense in the scene contextNatural Integration: Consider lighting, shadows, and perspective
4. Image Quality Considerations: Use high-quality source images
High Resolution: Better resolution provides more accurate object detectionGood Lighting: Well-lit images help AI distinguish objects and backgroundsClear Focus: Sharp images with distinct objects work bestMinimal Occlusion: Objects should be mostly visible, not heavily obscured
5. Creative Techniques: Maximize creative potential
Iterative Refinement: Try multiple replacement prompts to find the best resultStyle Matching: Consider the artistic style of the original when describing replacementsContext Awareness: Ensure replacements fit logically in the sceneExperimentation: Try unexpected combinations for creative results
6. Technical Optimization: Optimize for processing and output
Format Selection: Choose appropriate output format for intended useProcessing Time: Complex replacements may take longer to processQuality Assessment: Review results and adjust prompts if neededBatch Processing: Process similar replacements separately for consistency

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/sketch-to-image/sketch-to-image-controlnet-scribble -->

Convert simple sketches and line drawings into detailed, realistic images using ControlNet Scribble. This advanced AI model combines your sketch input with text descriptions to generate high-quality images that maintain your structural vision while adding realistic details, textures, and colors.

## Model Information​

- **Provider**: Replicate
- **Model ID**: `jagilley/controlnet-scribble:435061a1b5a4c1e26740464bf786efdfa9cb3a3ac488595a2de23e143fdb0117`
- **Input**: Sketch/line drawing + text prompt
- **Output**: High-quality generated image

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | SKETCH_TO_IMAGE | Feature identifier | ✔️ |
| model | text | jagilley/controlnet-scribble:435061a1b5a4c1e26740464bf786efdfa9cb3a3ac488595a2de23e143fdb0117 | AI model identifier | ✔️ |
| conversationId | text | SKETCH_TO_IMAGE | Conversation context | ✔️ |
| promptObject.imageUrl | string | https://example.com/sketch.jpg | URL of the sketch image to transform | ✔️ |
| promptObject.prompt | string | A beautiful landscape with mountains and trees | Text description of desired output | ✔️ |
| promptObject.image_resolution | string | 512 | resolution of image | ✖️ |
| promptObject.negative_prompt | string | blurry, low quality, distorted | What to avoid in the output | ✖️ |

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
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "SKETCH_TO_IMAGE","model": "jagilley/controlnet-scribble:435061a1b5a4c1e26740464bf786efdfa9cb3a3ac488595a2de23e143fdb0117","conversationId": "SKETCH_TO_IMAGE","promptObject": {  "imageUrl": "development/images/2025_10_27_16_46_46_383_dress.png",  "prompt": "A beautiful mountain landscape at sunset with vibrant colors and detailed textures",  "image_resolution": "512",  "negative_prompt": "blurry, low quality, distorted, ugly"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SKETCH_TO_IMAGE',  model: 'jagilley/controlnet-scribble:435061a1b5a4c1e26740464bf786efdfa9cb3a3ac488595a2de23e143fdb0117',  conversationId: 'SKETCH_TO_IMAGE',  promptObject: {    imageUrl: 'development/images/2025_10_27_16_46_46_383_dress.png',    prompt: 'A beautiful mountain landscape at sunset with vibrant colors and detailed textures',    image_resolution: '512',    negative_prompt: 'blurry, low quality, distorted, ugly'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "SKETCH_TO_IMAGE","model": "jagilley/controlnet-scribble:435061a1b5a4c1e26740464bf786efdfa9cb3a3ac488595a2de23e143fdb0117","conversationId": "SKETCH_TO_IMAGE","promptObject": {"imageUrl": "development/images/2025_10_27_16_46_46_383_dress.png","prompt": "A beautiful mountain landscape at sunset with vibrant colors and detailed textures","image_resolution": "512","negative_prompt": "blurry, low quality, distorted, ugly"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "SKETCH_TO_IMAGE",  "model": "jagilley/controlnet-scribble:435061a1b5a4c1e26740464bf786efdfa9cb3a3ac488595a2de23e143fdb0117",  "conversationId": "SKETCH_TO_IMAGE",  "promptObject": {    "imageUrl": "development/images/2025_10_27_16_46_46_383_dress.png",    "prompt": "A beautiful mountain landscape at sunset with vibrant colors and detailed textures",    "image_resolution": "512",    "negative_prompt": "blurry, low quality, distorted, ugly"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "s2i1m2a3g4-e5f6-7890-bcde-f123456789cd",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 35000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T15:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "jagilley/controlnet-scribble:435061a1b5a4c1e26740464bf786efdfa9cb3a3ac488595a2de23e143fdb0117",  "type": "SKETCH_TO_IMAGE",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": "SKETCH_TO_IMAGE",  "status": "SUCCESS",  "createdAt": "2025-01-15T15:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_10_27_16_46_46_383_dress.png",      "prompt": "A beautiful mountain landscape at sunset with vibrant colors and detailed textures",      "image_resolution": "512",      "negative_prompt": "blurry, low quality, distorted, ugly"    },    "resultObject": [      "development/images/2025_01_15_15_00_90_001_sketch_to_image.png"    ],    "responseObject": [      "https://replicate.delivery/pbxt/example/sketch.png",      "https://replicate.delivery/pbxt/example/result.png"    ]  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_15_00_90_001_sketch_to_image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T150000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/sketch-to-image/sketch-to-image-stable-image -->

Convert simple sketches and line drawings into detailed, realistic images using Stability AI's Stable Image Core model. This advanced AI model combines your sketch input with text descriptions to generate high-quality images that maintain your structural vision while adding realistic details, textures, and colors.

## Model Information​

- **Provider**: Stability AI
- **Model ID**: `stable-image`
- **Input**: Sketch/line drawing + text prompt
- **Output**: High-quality generated image
- **Formats**: PNG, JPEG, WebP

## Request Parameters​

| Field Name | Type | Example | Description | Required |
| --- | --- | --- | --- | --- |
| type | text | SKETCH_TO_IMAGE | Feature identifier | ✔️ |
| model | text | stable-image | AI model identifier | ✔️ |
| conversationId | text | SKETCH_TO_IMAGE | Conversation context | ✔️ |
| promptObject.imageUrl | string | https://example.com/sketch.jpg | URL of the sketch image to transform | ✔️ |
| promptObject.prompt | string | A beautiful landscape with mountains and trees | Text description of desired output | ✔️ |
| promptObject.control_strength | number | 0.7 | How closely to follow the sketch (0.0-1.0) | ✔️ |
| promptObject.output_format | string | png | Output image format | ✔️ |
| promptObject.negative_prompt | string | blurry, low quality, distorted | What to avoid in the output | ✖️ |
| promptObject.seed | number | 12345 | Seed for reproducible results (0 for random) | ✖️ |
| promptObject.style_preset | string | photographic | Visual style to apply | ✖️ |

### Parameter Details​

**Control Strength**:

- `0.0`: Minimal sketch influence, more creative freedom
- `0.5`: Balanced sketch guidance and AI creativity
- `1.0`: Maximum sketch adherence, strict structural following

**Output Format Options**:

- `png` - Lossless, supports transparency
- `jpeg` - Compressed, smaller file size
- `webp` - Modern format, good compression

**Style Preset Options**:

- `3d-model` - 3D rendered appearance
- `analog-film` - Vintage film aesthetic
- `anime` - Japanese animation style
- `cinematic` - Movie-like quality
- `comic-book` - Comic book illustration style
- `digital-art` - Digital artwork style
- `enhance` - Enhanced realism
- `fantasy-art` - Fantasy illustration style
- `isometric` - Isometric perspective
- `line-art` - Line art style
- `low-poly` - Low polygon 3D style
- `modeling-compound` - Clay-like appearance
- `neon-punk` - Cyberpunk neon style
- `origami` - Paper folding art style
- `photographic` - Realistic photographic style
- `pixel-art` - Pixel art style
- `tile-texture` - Tileable texture style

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
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "SKETCH_TO_IMAGE","model": "stable-image","conversationId": "SKETCH_TO_IMAGE","promptObject": {  "imageUrl": "development/images/2025_10_27_16_46_46_383_dress.png",  "prompt": "A beautiful mountain landscape at sunset with vibrant colors and detailed textures",  "control_strength": 0.7,  "output_format": "png",  "negative_prompt": "blurry, low quality, distorted, ugly",  "seed": 0,  "style_preset": "photographic"}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'SKETCH_TO_IMAGE',  model: 'stable-image',  conversationId: 'SKETCH_TO_IMAGE',  promptObject: {    imageUrl: 'development/images/2025_10_27_16_46_46_383_dress.png',    prompt: 'A beautiful mountain landscape at sunset with vibrant colors and detailed textures',    control_strength: 0.7,    output_format: 'png',    negative_prompt: 'blurry, low quality, distorted, ugly',    seed: 0,    style_preset: 'photographic'  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "SKETCH_TO_IMAGE","model": "stable-image","conversationId": "SKETCH_TO_IMAGE","promptObject": {  "imageUrl": "development/images/2025_10_27_16_46_46_383_dress.png",  "prompt": "A beautiful mountain landscape at sunset with vibrant colors and detailed textures",  "control_strength": 0.7,  "output_format": "png",  "negative_prompt": "blurry, low quality, distorted, ugly",  "seed": 0,  "style_preset": "photographic"}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "SKETCH_TO_IMAGE",  "model": "stable-image",  "conversationId": "SKETCH_TO_IMAGE",  "promptObject": {    "imageUrl": "development/images/2025_10_27_16_46_46_383_dress.png",    "prompt": "A beautiful mountain landscape at sunset with vibrant colors and detailed textures",    "control_strength": 0.7,    "output_format": "png",    "negative_prompt": "blurry, low quality, distorted, ugly",    "seed": 0,    "style_preset": "photographic"  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "s2i1m2a3g4-e5f6-7890-bcde-f123456789cd",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 35000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T15:00:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "stable-image",  "type": "SKETCH_TO_IMAGE",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": "SKETCH_TO_IMAGE",  "status": "SUCCESS",  "createdAt": "2025-01-15T15:00:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_10_27_16_46_46_383_dress.png",      "prompt": "A beautiful mountain landscape at sunset with vibrant colors and detailed textures",      "control_strength": 0.7,      "output_format": "png",      "negative_prompt": "blurry, low quality, distorted, ugly",      "seed": 12345,      "style_preset": "photographic"    },    "resultObject": [      "development/images/2025_01_15_15_00_90_001_sketch_to_image.png"    ],    "responseObject": {      "finish_reason": "SUCCESS",      "seed": 12345    }  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_15_00_90_001_sketch_to_image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T150000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Creative Arts & Design​

- **Concept Art Development**: Transform rough sketches into detailed concept art for games, films, and animations
- **Character Design**: Convert character sketches into fully realized character illustrations with various styles
- **Environment Design**: Turn architectural or landscape sketches into photorealistic or stylized environments
- **Storyboard Enhancement**: Upgrade storyboard sketches into detailed scene visualizations
- **Digital Art Creation**: Convert traditional pencil sketches into digital artwork with various artistic styles

### Product Design & Prototyping​

- **Product Visualization**: Transform product sketches into realistic product renders for presentations
- **Industrial Design**: Convert technical sketches into photorealistic product visualizations
- **UI/UX Mockups**: Turn wireframe sketches into detailed interface designs
- **Packaging Design**: Transform packaging sketches into realistic product packaging visualizations
- **Architectural Visualization**: Convert building sketches into detailed architectural renderings

### Education & Training​

- **Art Education**: Help students visualize how their sketches could look as finished artwork
- **Design Tutorials**: Create before/after examples showing sketch-to-image transformation
- **Creative Workshops**: Use as a tool for teaching digital art and design principles
- **Historical Recreation**: Transform historical sketches into realistic interpretations
- **Scientific Illustration**: Convert scientific diagrams into detailed educational illustrations

### Marketing & Advertising​

- **Campaign Concepts**: Transform marketing sketches into presentation-ready visuals
- **Brand Asset Creation**: Convert logo sketches and brand element drawings into polished assets
- **Social Media Content**: Create engaging content from simple sketch ideas
- **Product Photography**: Generate product images from sketches when photography isn't available
- **Event Marketing**: Transform event concept sketches into promotional materials

### Entertainment & Media​

- **Game Development**: Convert game asset sketches into textured, detailed game art
- **Animation Pre-production**: Transform storyboard sketches into detailed scene references
- **Comic Book Creation**: Convert comic sketches into fully colored and detailed panels
- **Film Pre-visualization**: Turn concept sketches into detailed scene visualizations
- **Virtual Production**: Create digital assets from sketches for virtual sets and environments

## Tips for Best Results​

### Sketch Preparation Guidelines​

1. Clear Line Work: Use clean, well-defined lines with good contrast against the background
Bold outlines: Strong, visible lines help the AI understand structureConsistent line weight: Maintain consistent thickness for main elementsAvoid overlapping lines: Clean, non-confusing line work produces better resultsHigh contrast: Ensure good contrast between sketch and background
2. Structural Clarity: Focus on clear structural elements
Define main shapes: Clearly outline primary objects and subjectsShow depth: Use perspective lines and overlapping elements to indicate depthDetail hierarchy: More detailed areas will receive more attention in the outputComposition balance: Well-composed sketches lead to better final images

### Prompt Optimization Strategies​

1. Descriptive Prompts: Write detailed, specific descriptions
Color specifications: Mention specific colors, lighting, and moodTexture details: Describe materials, surfaces, and texture qualitiesAtmospheric elements: Include lighting conditions, weather, and ambianceStyle references: Mention artistic styles or visual references when appropriate
2. Negative Prompt Usage: Effectively use negative prompts to avoid unwanted elements
Common artifacts: "blurry, low quality, distorted, pixelated, artifacts"Unwanted styles: Specify styles you want to avoid (e.g., "cartoon" for realistic images)Unwanted elements: List specific objects or features to excludeQuality descriptors: Use terms like "ugly, bad anatomy, malformed" to improve quality

### Technical Parameter Optimization​

1. Control Strength Tuning: Adjust control strength based on desired outcome
0.3-0.5: More creative freedom, loose interpretation of sketch0.6-0.8: Balanced approach, good detail while following structure0.8-1.0: Strict adherence to sketch, minimal creative interpretationIterative testing: Try different values to find the optimal balance
2. Style Preset Selection: Choose appropriate styles for your use case
Photographic: For realistic, photo-like resultsDigital-art: For polished digital artwork styleCinematic: For movie-like quality and dramatic lightingAnime: For Japanese animation style resultsFantasy-art: For magical or fantastical themed images

### Advanced Techniques​

1. Seed Management: Use seeds strategically for consistent results
Reproducibility: Use specific seeds to recreate similar resultsVariation exploration: Change only the seed to explore different interpretationsQuality comparison: Test multiple seeds to find the best resultBatch generation: Use different seeds for generating multiple variations
2. Iterative Refinement: Develop an iterative workflow
Initial generation: Start with basic parameters to test conceptParameter adjustment: Fine-tune based on initial resultsPrompt refinement: Adjust prompts based on output qualityMultiple attempts: Generate several versions to select the best result

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/sketch-to-image/sketch-to-image-tag -->

Transform simple sketches and line drawings into detailed, realistic images using AI models. The Sketch to Image API combines your input sketch with text descriptions to generate high-quality images that follow your artistic vision while adding realistic details, textures, and colors.

## Sketch to Image Models​

The Sketch to Image API leverages advanced AI models optimized for sketch-based image generation:

[📄️Stable Image CoreTransform sketches and line drawings into realistic images using Stability AI Stable Image Core model](https://docs.1min.ai/docs/api/ai-for-image/sketch-to-image/sketch-to-image-stable-image)
[📄️ControlNet ScribbleTransform sketches and line drawings into realistic images using ControlNet Scribble model](https://docs.1min.ai/docs/api/ai-for-image/sketch-to-image/sketch-to-image-controlnet-scribble)

---

<!-- Source: http://docs.1min.ai/docs/api/ai-for-image/text-remover/stable-diffusion-xl-text-remover -->

Remove text and unwanted text elements from images using Stable Diffusion XL's advanced inpainting technology. Automatically detect and intelligently replace text with contextually appropriate background content, maintaining natural image flow and preserving image quality.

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
| type | string | Yes | Feature type identifier. Must beTEXT_REMOVER |
| model | string | Yes | AI model identifier. Must bestable-diffusion-xl |
| promptObject | object | Yes | Configuration object containing all text removal parameters |

### Prompt Object Parameters​

| Parameter | Type | Required | Description | Default |
| --- | --- | --- | --- | --- |
| imageUrl | string | Yes | Path to the image for text removal | - |
| output_format | string | No | Output format for the processed image | png |
| quality | number | No | Output quality (1-100) for JPEG format | 95 |

### Supported Output Formats​

| Format | Description | Best For |
| --- | --- | --- |
| png | High quality lossless format | Professional use, detailed images, archival |
| jpeg | Compressed format with adjustable quality | Web optimization, social media, smaller files |
| webp | Modern format with better compression | Web applications, modern browsers |

## Code Examples​

- cURL
- JavaScript
- Python

```
curl --location 'https://api.1min.ai/api/features' \--header 'API-KEY: <api-key>' \--header 'Content-Type: application/json' \--data '{"type": "TEXT_REMOVER","model": "clipdrop","promptObject": {  "imageUrl": "development/images/2025_02_16_14_38_13_247_text-image.jpg",  "output_format": "png",  "quality": 95}}'
```

```
fetch('https://api.1min.ai/api/features', {method: 'POST',headers: {  'Content-Type': 'application/json',  'API-KEY': 'YOUR_API_KEY'},body: JSON.stringify({  type: 'TEXT_REMOVER',  model: 'clipdrop',  promptObject: {    imageUrl: 'development/images/2025_02_16_14_38_13_247_text-image.jpg',    output_format: 'png',    quality: 95  }})})
```

```
import requestsurl = "https://api.1min.ai/api/features"headers = {"Content-Type": "application/json","API-KEY": "YOUR_API_KEY"}data = {"type": "TEXT_REMOVER","model": "clipdrop","promptObject": {  "imageUrl": "development/images/2025_02_16_14_38_13_247_text-image.jpg",  "output_format": "png",  "quality": 95}}response = requests.post(url, headers=headers, json=data)
```

## Interactive Playground​

### API Playground

`https://api.1min.ai/api/features`
Path to the image file for text removal
Format of the output image with text removed
Output quality for JPEG format (1-100)

#### Generated cURL Command:

```
curl -X POST "https://api.1min.ai/api/features" \  -H "API-KEY: <your-api-key>" \  -H "Content-Type: application/json" \  -d '{  "type": "TEXT_REMOVER",  "model": "clipdrop",  "promptObject": {    "imageUrl": "development/images/2025_02_16_14_38_13_247_text-image.jpg",    "output_format": "png",    "quality": 95  }}'
```

## Response Format​

```
{"aiRecord": {  "uuid": "t1x2r3m4-v5e6-7890-abcd-ef1234567890",  "userId": "user-12345",  "teamId": "team-67890",  "teamUser": {    "teamId": "team-67890",    "userId": "user-12345",    "userName": "John Doe",    "userAvatar": "https://example.com/avatar.jpg",    "status": "ACTIVE",    "role": "ADMIN",    "creditLimit": 100000000,    "usedCredit": 25000,    "createdAt": "2025-01-01T00:00:00.000Z",    "createdBy": "SYSTEM",    "updatedAt": "2025-01-15T14:30:00.000Z",    "updatedBy": "SYSTEM"  },  "model": "clipdrop",  "type": "TEXT_REMOVER",  "metadata": null,  "rating": null,  "feedback": null,  "conversationId": null,  "status": "SUCCESS",  "createdAt": "2025-01-15T14:30:00.000Z",  "aiRecordDetail": {    "promptObject": {      "imageUrl": "development/images/2025_02_16_14_38_13_247_text-image.jpg",      "output_format": "png",      "quality": 95    },    "resultObject": [      "development/images/2025_01_15_14_30_45_001_text_removed.png"    ],    "responseObject": {}  },  "additionalData": null,  "temporaryUrl": "https://s3.us-east-1.amazonaws.com/asset.1min.ai/development/images/2025_01_15_14_30_45_001_text_removed.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=EXAMPLE_CREDENTIAL&X-Amz-Date=20250115T143000Z&X-Amz-Expires=604800&X-Amz-Signature=example_signature&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"}}
```

## Use Cases​

### Content Creation & Social Media​

- **Stock Photo Cleanup**: Remove watermarks and unwanted text from stock images
- **Social Media Posts**: Clean up screenshots and images for professional presentation
- **Meme Creation**: Remove existing text to add custom captions
- **Brand Content**: Clean product images from text overlays for consistent branding
- **Blog Graphics**: Prepare images for articles by removing distracting text elements

### E-commerce & Marketing​

- **Product Photography**: Remove price tags, labels, and promotional text from product images
- **Catalog Preparation**: Clean product images for professional catalogs and listings
- **Advertising Materials**: Remove competitor branding or unwanted text from reference images
- **Website Graphics**: Prepare hero images and banners by removing text for custom overlays
- **Print Materials**: Clean images for brochures, flyers, and marketing collateral

### Photography & Image Restoration​

- **Street Photography**: Remove distracting signage and text from urban scenes
- **Travel Photography**: Clean up tourist photos by removing signs and advertisements
- **Historical Image Restoration**: Remove text artifacts from scanned or old photographs
- **Architecture Photography**: Clean building photos by removing temporary signage
- **Event Photography**: Remove unwanted text from event backdrops and decorations

### Professional & Business Applications​

- **Presentation Graphics**: Clean images for professional presentations and reports
- **Corporate Materials**: Remove text from reference images for custom branding
- **Educational Content**: Prepare images for textbooks and learning materials
- **Legal Documentation**: Clean evidence photos by removing identifying text
- **Real Estate**: Remove "For Sale" signs and promotional text from property images

### Creative & Artistic Projects​

- **Digital Art**: Prepare base images for artistic compositions and manipulations
- **Photo Manipulation**: Clean source images for complex composite projects
- **Graphic Design**: Remove text from images to create custom design elements
- **Content Licensing**: Prepare images for licensing by removing branded text
- **Portfolio Work**: Clean personal work by removing client-specific text and branding

## Tips for Best Results​

1. Image Quality & Resolution: Use high-quality source images
Higher resolution inputs provide better text detection and inpainting resultsClear, well-lit images help the AI distinguish text from backgroundAvoid heavily compressed or pixelated images
2. Text Characteristics: Consider text properties for optimal results
High contrast text: Bold, well-defined text is easier to detect and removeSimple backgrounds: Text on uniform backgrounds produces cleaner resultsAvoid complex overlays: Text with shadows, outlines, or effects may be challengingSize matters: Both very small and very large text may require multiple passes
3. Background Context: Ensure sufficient background information
Surrounding context: Adequate background around text helps with intelligent inpaintingPattern consistency: Repetitive patterns and textures fill better than complex scenesAvoid edge text: Text touching image borders may be more difficult to remove cleanly
4. Format & Quality Settings: Choose appropriate output settings
PNG: Best for images requiring lossless quality and transparencyJPEG: Use quality 90-95 for professional results, 80-85 for web optimizationWebP: Modern format offering superior compression while maintaining quality
5. Multiple Processing: For complex text removal
Staged approach: Remove different text elements in separate operations for complex imagesQuality assessment: Review results and reprocess if needed with adjusted parametersCombine techniques: Use with other AI tools for comprehensive image cleanup
6. Content Considerations: Optimize for different content types
Photographs: Natural scenes with organic backgrounds work bestGraphics: Simple geometric backgrounds provide predictable resultsScreenshots: UI elements may require manual refinement after AI processingArtistic images: Complex artistic backgrounds may produce creative but unexpected results

---

