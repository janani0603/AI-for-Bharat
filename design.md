# Design Document: Social Media Content Generator

## Overview

The Social Media Content Generator is a cloud-based AI platform that enables content creators to generate culturally relevant, multi-platform social media content. The system uses large language models (LLMs) via Amazon Bedrock or OpenAI API to generate content, AWS Translate for language conversion, and AWS cloud services for storage and management.

The platform follows a modular architecture with clear separation between content generation, translation, repurposing, cultural adaptation, and storage layers. Each component is designed to be independently scalable and maintainable.

### Key Design Principles

1. **Modularity**: Each major feature (generation, translation, repurposing) is a separate module
2. **Prompt Engineering**: Heavy reliance on well-crafted prompt templates for consistent output
3. **Cloud-Native**: Leverages AWS services for scalability and reliability
4. **API-First**: All functionality exposed through clean API interfaces
5. **Fail-Safe**: Graceful degradation when external services fail

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[User Interface] --> API[API Gateway]
    API --> ContentGen[Content Generation Service]
    API --> History[Content History Service]
    
    ContentGen --> LLM[LLM Service<br/>Bedrock/OpenAI]
    ContentGen --> Translate[Translation Service<br/>AWS Translate]
    ContentGen --> Repurpose[Repurpose Engine]
    ContentGen --> Cultural[Cultural Context Engine]
    ContentGen --> Audience[Audience Adapter]
    ContentGen --> PostTime[Posting Time Analyzer]
    
    ContentGen --> Storage[Storage Layer]
    History --> Storage
    
    Storage --> S3[AWS S3<br/>Content Storage]
    Storage --> DynamoDB[AWS DynamoDB<br/>Metadata]
    
    LLM --> PromptLib[Prompt Template Library]
    Repurpose --> PromptLib
    Cultural --> PromptLib
    Audience --> PromptLib
```

### Component Architecture

The system consists of the following major components:

1. **API Gateway**: Entry point for all client requests, handles authentication and routing
2. **Content Generation Service**: Orchestrates the content generation pipeline
3. **LLM Service**: Wrapper around Amazon Bedrock or OpenAI API
4. **Translation Service**: Handles language conversion using AWS Translate
5. **Repurpose Engine**: Creates platform-specific content versions
6. **Cultural Context Engine**: Adds cultural relevance to content
7. **Audience Adapter**: Tailors content for target demographics
8. **Posting Time Analyzer**: Provides optimal posting time recommendations
9. **Storage Layer**: Manages persistence to S3 and DynamoDB
10. **Content History Service**: Retrieves and filters saved content

## Components and Interfaces

### 1. Content Generation Service

**Responsibility**: Orchestrates the entire content generation pipeline from user input to final output.

**Interface**:
```typescript
interface ContentGenerationService {
  generateContent(request: ContentRequest): Promise<ContentResponse>
  regenerateContent(contentId: string, modifications: Partial<ContentRequest>): Promise<ContentResponse>
}

interface ContentRequest {
  topic: string
  tone: Tone
  platforms: Platform[]
  language?: Language
  festival?: Festival
  location?: Location
  audience?: AudienceType
}

interface ContentResponse {
  contentId: string
  originalContent: GeneratedContent
  platformVersions: Map<Platform, GeneratedContent>
  translatedVersions?: Map<Language, GeneratedContent>
  postingTimes: Map<Platform, PostingTimeSuggestion[]>
  metadata: ContentMetadata
}

type Tone = 'funny' | 'storytelling' | 'motivational' | 'professional' | 'casual'
type Platform = 'instagram' | 'youtube_shorts' | 'linkedin' | 'twitter' | 'whatsapp'
type Language = 'tamil' | 'hindi' | 'telugu' | 'english'
type AudienceType = 'children' | 'teens' | 'adults' | 'professionals'
```

**Implementation Notes**:
- Uses async/await pattern for all external service calls
- Implements circuit breaker pattern for LLM API calls
- Caches prompt templates in memory for performance
- Executes translation and repurposing in parallel when possible

### 2. LLM Service

**Responsibility**: Provides a unified interface to LLM providers (Amazon Bedrock or OpenAI).

**Interface**:
```typescript
interface LLMService {
  generateText(prompt: string, config: LLMConfig): Promise<string>
  validateResponse(response: string, criteria: ValidationCriteria): boolean
}

interface LLMConfig {
  maxTokens: number
  temperature: number
  topP?: number
  stopSequences?: string[]
}

interface ValidationCriteria {
  minLength: number
  maxLength: number
  requiredElements?: string[]
  forbiddenPatterns?: RegExp[]
}
```

**Implementation Notes**:
- Supports both Amazon Bedrock (Claude, Titan) and OpenAI (GPT-3.5, GPT-4)
- Implements retry logic with exponential backoff
- Validates responses before returning to caller
- Logs all API calls for monitoring and debugging

### 3. Prompt Template Library

**Responsibility**: Manages and renders prompt templates for different content types and tones.

**Interface**:
```typescript
interface PromptTemplateLibrary {
  getTemplate(type: TemplateType, tone: Tone): PromptTemplate
  renderPrompt(template: PromptTemplate, variables: PromptVariables): string
}

interface PromptTemplate {
  id: string
  type: TemplateType
  tone: Tone
  systemPrompt: string
  userPromptTemplate: string
  examples?: Example[]
}

interface PromptVariables {
  topic: string
  audience?: AudienceType
  festival?: Festival
  location?: Location
  platform?: Platform
  additionalContext?: string
}

type TemplateType = 'post' | 'caption' | 'video_script' | 'repurpose' | 'cultural_adapt'
```

**Template Examples**:

```
// Funny Tone Template
System: You are a witty social media content creator who uses humor to engage audiences.
User: Create a funny social media post about {topic}. Use wordplay, relatable situations, 
and light humor. Keep it between 50-200 characters. Target audience: {audience}.

// Professional Tone Template
System: You are a professional content strategist creating business-focused social media content.
User: Create a professional post about {topic}. Use industry terminology, data-driven insights, 
and actionable takeaways. Keep it between 100-300 characters. Target audience: {audience}.

// Cultural Context Template
System: You are a culturally aware content creator familiar with Indian festivals and traditions.
User: Adapt this content for {festival} in {location}: "{content}". Include festival-specific 
greetings, cultural references, and local traditions while maintaining the core message.
```

### 4. Translation Service

**Responsibility**: Translates content into Indian languages while preserving formatting and intent.

**Interface**:
```typescript
interface TranslationService {
  translate(text: string, targetLanguage: Language): Promise<string>
  batchTranslate(texts: string[], targetLanguage: Language): Promise<string[]>
  preserveFormatting(text: string, translated: string): string
}
```

**Implementation Notes**:
- Uses AWS Translate API for language conversion
- Extracts and preserves hashtags, mentions, and URLs before translation
- Re-inserts preserved elements after translation
- Implements caching for frequently translated phrases
- Falls back to original text if translation fails

### 5. Repurpose Engine

**Responsibility**: Transforms content into platform-specific versions.

**Interface**:
```typescript
interface RepurposeEngine {
  repurposeForPlatform(content: string, platform: Platform, tone: Tone): Promise<string>
  repurposeForAllPlatforms(content: string, platforms: Platform[], tone: Tone): Promise<Map<Platform, string>>
}

interface PlatformConfig {
  platform: Platform
  maxLength: number
  hashtagStyle: 'inline' | 'end' | 'minimal'
  emojiUsage: 'heavy' | 'moderate' | 'minimal'
  formattingRules: FormattingRule[]
}
```

**Platform-Specific Rules**:

- **Instagram**: 
  - Max 2200 characters
  - Heavy emoji usage
  - Hashtags at end (5-10 hashtags)
  - Line breaks for readability
  
- **Twitter**:
  - Max 280 characters
  - Minimal emoji usage
  - 1-2 hashtags inline
  - Concise, punchy language
  
- **LinkedIn**:
  - Max 3000 characters
  - Professional tone
  - Industry hashtags (3-5)
  - Structured with paragraphs
  
- **YouTube Shorts**:
  - Script format: Hook (5s) → Body (20s) → CTA (5s)
  - Conversational language
  - Clear call-to-action
  
- **WhatsApp**:
  - Max 1000 characters
  - Forward-friendly format
  - Clear message structure
  - Minimal formatting

### 6. Cultural Context Engine

**Responsibility**: Adapts content based on festivals and locations.

**Interface**:
```typescript
interface CulturalContextEngine {
  adaptForCulture(content: string, context: CulturalContext): Promise<string>
  getFestivalContext(festival: Festival): FestivalContext
  getLocationContext(location: Location): LocationContext
}

interface CulturalContext {
  festival?: Festival
  location?: Location
}

interface FestivalContext {
  name: string
  greetings: string[]
  traditions: string[]
  colors: string[]
  symbols: string[]
  typicalActivities: string[]
}

interface LocationContext {
  region: string
  languages: Language[]
  culturalNuances: string[]
  popularReferences: string[]
}
```

**Festival Database**:
```typescript
const FESTIVALS = {
  diwali: {
    name: 'Diwali',
    greetings: ['Happy Diwali', 'Shubh Deepavali'],
    traditions: ['lighting diyas', 'rangoli', 'fireworks', 'sweets'],
    colors: ['gold', 'red', 'orange'],
    symbols: ['diya', 'lotus', 'lakshmi'],
    typicalActivities: ['family gatherings', 'gift exchanges', 'prayers']
  },
  holi: {
    name: 'Holi',
    greetings: ['Happy Holi', 'Holi Hai'],
    traditions: ['playing with colors', 'gujiya', 'thandai'],
    colors: ['vibrant', 'rainbow', 'colorful'],
    symbols: ['colors', 'water balloons', 'pichkari'],
    typicalActivities: ['color play', 'music', 'dancing']
  },
  pongal: {
    name: 'Pongal',
    greetings: ['Pongal Vazhthukkal', 'Happy Pongal'],
    traditions: ['cooking pongal', 'kolam', 'sugarcane'],
    colors: ['yellow', 'green', 'turmeric'],
    symbols: ['pot', 'sugarcane', 'sun'],
    typicalActivities: ['harvest celebration', 'cattle decoration']
  }
  // ... more festivals
}
```

### 7. Audience Adapter

**Responsibility**: Tailors content language and examples for target demographics.

**Interface**:
```typescript
interface AudienceAdapter {
  adaptForAudience(content: string, audience: AudienceType, tone: Tone): Promise<string>
  getAudienceProfile(audience: AudienceType): AudienceProfile
}

interface AudienceProfile {
  ageRange: string
  languageComplexity: 'simple' | 'moderate' | 'advanced'
  preferredExamples: string[]
  avoidTopics: string[]
  communicationStyle: string
}
```

**Audience Profiles**:
```typescript
const AUDIENCE_PROFILES = {
  children: {
    ageRange: '5-12',
    languageComplexity: 'simple',
    preferredExamples: ['cartoons', 'games', 'animals', 'school'],
    avoidTopics: ['complex concepts', 'adult themes'],
    communicationStyle: 'playful, encouraging, simple sentences'
  },
  teens: {
    ageRange: '13-19',
    languageComplexity: 'moderate',
    preferredExamples: ['social media', 'music', 'sports', 'trends'],
    avoidTopics: ['childish content', 'overly formal language'],
    communicationStyle: 'casual, trendy, relatable'
  },
  adults: {
    ageRange: '20-50',
    languageComplexity: 'advanced',
    preferredExamples: ['career', 'family', 'lifestyle', 'current events'],
    avoidTopics: ['slang', 'immature content'],
    communicationStyle: 'mature, practical, balanced'
  },
  professionals: {
    ageRange: '25-60',
    languageComplexity: 'advanced',
    preferredExamples: ['industry trends', 'business cases', 'leadership'],
    avoidTopics: ['casual slang', 'personal topics'],
    communicationStyle: 'formal, data-driven, strategic'
  }
}
```

### 8. Posting Time Analyzer

**Responsibility**: Suggests optimal posting times based on platform and audience.

**Interface**:
```typescript
interface PostingTimeAnalyzer {
  suggestPostingTimes(platform: Platform, audience: AudienceType, timezone: string): PostingTimeSuggestion[]
}

interface PostingTimeSuggestion {
  time: string // ISO 8601 format
  dayOfWeek: string
  reason: string
  engagementScore: number // 1-10
}
```

**Rule-Based Logic**:
```typescript
const POSTING_RULES = {
  instagram: {
    adults: [
      { time: '08:00', days: ['Mon-Fri'], reason: 'Morning commute browsing' },
      { time: '12:00', days: ['Mon-Fri'], reason: 'Lunch break engagement' },
      { time: '19:00', days: ['All'], reason: 'Evening relaxation time' }
    ],
    teens: [
      { time: '15:00', days: ['Mon-Fri'], reason: 'After school hours' },
      { time: '20:00', days: ['All'], reason: 'Prime evening time' },
      { time: '11:00', days: ['Sat-Sun'], reason: 'Weekend morning' }
    ]
  },
  linkedin: {
    professionals: [
      { time: '07:00', days: ['Tue-Thu'], reason: 'Pre-work browsing' },
      { time: '12:00', days: ['Tue-Thu'], reason: 'Lunch break networking' },
      { time: '17:00', days: ['Tue-Thu'], reason: 'End of workday' }
    ]
  }
  // ... more platform-audience combinations
}
```

### 9. Storage Layer

**Responsibility**: Persists content and metadata to AWS cloud services.

**Interface**:
```typescript
interface StorageLayer {
  saveContent(content: ContentResponse): Promise<string>
  getContent(contentId: string): Promise<ContentResponse>
  listContent(filters: ContentFilters, pagination: Pagination): Promise<ContentList>
  searchContent(query: string, filters: ContentFilters): Promise<ContentList>
}

interface ContentFilters {
  dateRange?: { start: Date, end: Date }
  platforms?: Platform[]
  tones?: Tone[]
  languages?: Language[]
  audience?: AudienceType
}

interface Pagination {
  page: number
  pageSize: number
}

interface ContentList {
  items: ContentResponse[]
  totalCount: number
  page: number
  hasMore: boolean
}
```

**Storage Strategy**:
- **S3**: Store full content text as JSON objects
  - Bucket structure: `{userId}/{year}/{month}/{contentId}.json`
  - Lifecycle policy: Archive to Glacier after 1 year
  
- **DynamoDB**: Store metadata for fast querying
  - Primary key: `contentId`
  - GSI 1: `userId-timestamp` for chronological listing
  - GSI 2: `userId-platform` for platform filtering
  - Attributes: userId, timestamp, platforms, tone, language, audience, festival, location

### 10. Content History Service

**Responsibility**: Retrieves and manages saved content.

**Interface**:
```typescript
interface ContentHistoryService {
  getUserHistory(userId: string, filters: ContentFilters, pagination: Pagination): Promise<ContentList>
  searchUserContent(userId: string, query: string): Promise<ContentList>
  deleteContent(contentId: string, userId: string): Promise<boolean>
  exportContent(userId: string, format: 'json' | 'csv'): Promise<string>
}
```

## Data Models

### Core Data Structures

```typescript
// Generated Content
interface GeneratedContent {
  text: string
  hashtags: string[]
  mentions: string[]
  characterCount: number
  wordCount: number
  estimatedReadTime?: number // for longer content
}

// Content Metadata
interface ContentMetadata {
  contentId: string
  userId: string
  timestamp: Date
  topic: string
  tone: Tone
  platforms: Platform[]
  language: Language
  festival?: Festival
  location?: Location
  audience?: AudienceType
  generationTimeMs: number
  llmProvider: 'bedrock' | 'openai'
  llmModel: string
}

// Festival and Location Types
type Festival = 
  | 'diwali' 
  | 'holi' 
  | 'pongal' 
  | 'eid' 
  | 'christmas' 
  | 'onam'
  | 'navratri'
  | 'ganesh_chaturthi'
  | 'durga_puja'

type Location = 
  | 'mumbai' 
  | 'delhi' 
  | 'bangalore' 
  | 'chennai' 
  | 'kolkata' 
  | 'hyderabad'
  | 'pune'
  | 'ahmedabad'
  | 'kerala'
  | 'tamil_nadu'
  | 'maharashtra'
  | 'karnataka'

// Error Types
interface ServiceError {
  code: string
  message: string
  service: string
  retryable: boolean
  timestamp: Date
}
```

### Database Schema (DynamoDB)

**Table: ContentMetadata**
```
Primary Key: contentId (String)
Sort Key: -

Attributes:
- userId (String)
- timestamp (Number) - Unix timestamp
- topic (String)
- tone (String)
- platforms (StringSet)
- language (String)
- festival (String, optional)
- location (String, optional)
- audience (String, optional)
- generationTimeMs (Number)
- llmProvider (String)
- llmModel (String)
- s3Key (String) - Reference to full content in S3

GSI 1: userId-timestamp-index
- Partition Key: userId
- Sort Key: timestamp
- Projection: ALL

GSI 2: userId-platform-index
- Partition Key: userId
- Sort Key: platforms (using begins_with for filtering)
- Projection: ALL
```

## Data Models


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, I've identified the following testable properties. Some criteria were combined to avoid redundancy:

- Length constraints for different content types (1.4, 1.5, 3.5, 10.4) can be combined into platform-specific length validation
- Preservation properties (2.3, hashtag formatting 10.5) are related invariants
- Storage round-trip properties (5.1, 5.2, 5.3) can be combined into comprehensive storage correctness
- Multiple "support X options" criteria (1.2, 2.2, 3.2, 4.3, 4.4, 7.2) are configuration examples, not properties
- Platform-specific formatting rules (3.3, 3.4, 3.6) share similar validation patterns

### Core Properties

#### Property 1: Content Generation Produces Valid Output

*For any* valid topic and tone combination, the Content_Generator should return non-empty content that falls within the appropriate length constraints for the requested content type.

**Validates: Requirements 1.1, 1.4, 1.5**

#### Property 2: Tone-Specific Templates Are Used

*For any* tone selection, the Content_Generator should use the corresponding tone-specific prompt template, and the generated content should reflect characteristics of that tone.

**Validates: Requirements 1.3, 1.6**

#### Property 3: Translation Preserves Formatting Elements

*For any* content containing hashtags, mentions, or URLs, translating to any supported language should preserve these elements in their original form (untranslated).

**Validates: Requirements 2.1, 2.3**

#### Property 4: Storage Round-Trip Consistency

*For any* generated content, saving it to storage and then retrieving it should return an equivalent content object with all metadata intact (content text, tone, platforms, language, timestamp, and generation parameters).

**Validates: Requirements 5.1, 5.2**

#### Property 5: Content History Completeness

*For any* user who has generated N content items, retrieving their content history should return all N items (subject to pagination).

**Validates: Requirements 5.3**

#### Property 6: Storage Filtering Correctness

*For any* filter criteria (date range, platform, tone, language), all returned content items should match the specified criteria, and no matching items should be excluded.

**Validates: Requirements 5.4, 5.6**

#### Property 7: Multi-Platform Repurposing Completeness

*For any* content and list of selected platforms, the Repurpose_Engine should generate versions for all requested platforms, with each version present in the output map.

**Validates: Requirements 3.1**

#### Property 8: Platform-Specific Length Constraints

*For any* content repurposed for a specific platform, the character count should not exceed the platform's maximum length (Twitter: 280, Instagram: 2200, LinkedIn: 3000, WhatsApp: 1000).

**Validates: Requirements 3.5, 10.4**

#### Property 9: Instagram Content Contains Hashtags

*For any* content repurposed for Instagram, the output should contain at least one hashtag formatted correctly (starting with #).

**Validates: Requirements 3.3**

#### Property 10: LinkedIn Content Has Professional Formatting

*For any* content repurposed for LinkedIn, the output should contain industry-relevant hashtags and use paragraph formatting (line breaks).

**Validates: Requirements 3.4**

#### Property 11: YouTube Shorts Script Structure

*For any* content repurposed for YouTube Shorts, the script should contain three distinct sections identifiable as hook, body, and call-to-action.

**Validates: Requirements 3.6**

#### Property 12: Festival Context Inclusion

*For any* content adapted with a festival context, the output should contain at least one festival-specific term from the festival's greeting, tradition, or symbol list.

**Validates: Requirements 4.1, 4.5**

#### Property 13: Location Context Inclusion

*For any* content adapted with a location context, the output should contain at least one location-specific cultural reference.

**Validates: Requirements 4.2**

#### Property 14: Combined Cultural Context

*For any* content adapted with both festival and location contexts, the output should contain elements from both the festival database and location database.

**Validates: Requirements 4.6**

#### Property 15: Posting Time Suggestions Completeness

*For any* platform and audience combination, the Posting_Time_Analyzer should return at least three posting time suggestions.

**Validates: Requirements 6.1, 6.3**

#### Property 16: Platform-Specific Posting Times

*For any* two different platforms with the same audience, the suggested posting times should differ, reflecting platform-specific engagement patterns.

**Validates: Requirements 6.2**

#### Property 17: Audience-Specific Posting Times

*For any* platform with two different audience types, the suggested posting times should differ, reflecting audience-specific behavior patterns.

**Validates: Requirements 6.4**

#### Property 18: Timezone Conversion Correctness

*For any* timezone input, all returned posting time suggestions should be formatted in that timezone (verifiable by timezone offset).

**Validates: Requirements 6.5**

#### Property 19: Posting Time Explanations Present

*For any* posting time suggestion, the explanation field should be non-empty and contain at least 10 characters.

**Validates: Requirements 6.6**

#### Property 20: Audience Adaptation Changes Content

*For any* content and two different audience types, the adapted versions should differ in language complexity or example types.

**Validates: Requirements 7.1**

#### Property 21: Children's Content Simplicity

*For any* content adapted for children, the average word length should be lower than the same content adapted for adults, indicating simpler vocabulary.

**Validates: Requirements 7.3**

#### Property 22: Professional Content Formality

*For any* content adapted for professionals, the output should contain at least one business or industry term from a predefined professional vocabulary list.

**Validates: Requirements 7.6**

#### Property 23: API Retry Logic

*For any* simulated API failure, the system should attempt exactly 3 retries with increasing delays (exponential backoff pattern).

**Validates: Requirements 8.4**

#### Property 24: Rate Limiting Enforcement

*For any* sequence of requests exceeding the rate limit threshold, subsequent requests should be throttled or rejected until the time window resets.

**Validates: Requirements 8.6**

#### Property 25: Content Regeneration with Modified Parameters

*For any* existing content, calling regenerate with different parameters (tone, audience, or platform) should produce new content that differs from the original.

**Validates: Requirements 9.6**

#### Property 26: Pagination Activation

*For any* content history list with more than 20 items, the pagination metadata should indicate hasMore=true and provide page navigation.

**Validates: Requirements 9.7**

#### Property 27: Content Quality Validation

*For any* generated content, it should pass basic quality checks: non-empty, minimum length threshold, no excessive repetition, and proper sentence structure.

**Validates: Requirements 10.1**

#### Property 28: Inappropriate Content Filtering

*For any* content containing known inappropriate terms from a blocklist, the filter should reject it and trigger regeneration.

**Validates: Requirements 10.2**

#### Property 29: Hashtag Format Validation

*For any* generated content containing hashtags, each hashtag should start with # and contain no spaces or special characters except underscores.

**Validates: Requirements 10.5**

## Error Handling

### Error Categories

The system handles four categories of errors:

1. **External Service Errors**: LLM API failures, AWS Translate failures, S3/DynamoDB errors
2. **Validation Errors**: Invalid input parameters, content quality failures
3. **Rate Limiting Errors**: API quota exceeded, too many requests
4. **System Errors**: Unexpected exceptions, timeout errors

### Error Handling Strategy

```typescript
interface ErrorHandler {
  handleError(error: ServiceError): ErrorResponse
  shouldRetry(error: ServiceError): boolean
  getRetryDelay(attemptNumber: number): number
}

interface ErrorResponse {
  success: false
  error: {
    code: string
    message: string
    userMessage: string
    retryable: boolean
    timestamp: Date
  }
}
```

### Retry Logic

```typescript
async function withRetry<T>(
  operation: () => Promise<T>,
  maxRetries: number = 3,
  baseDelay: number = 1000
): Promise<T> {
  let lastError: Error
  
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await operation()
    } catch (error) {
      lastError = error
      
      if (attempt < maxRetries && isRetryable(error)) {
        const delay = baseDelay * Math.pow(2, attempt) // Exponential backoff
        await sleep(delay)
        continue
      }
      
      throw error
    }
  }
  
  throw lastError
}

function isRetryable(error: Error): boolean {
  // Retry on network errors, timeouts, and 5xx server errors
  return (
    error.name === 'NetworkError' ||
    error.name === 'TimeoutError' ||
    (error instanceof HTTPError && error.status >= 500)
  )
}
```

### Circuit Breaker Pattern

```typescript
class CircuitBreaker {
  private failureCount: number = 0
  private lastFailureTime: Date | null = null
  private state: 'CLOSED' | 'OPEN' | 'HALF_OPEN' = 'CLOSED'
  
  constructor(
    private threshold: number = 5,
    private timeout: number = 60000 // 1 minute
  ) {}
  
  async execute<T>(operation: () => Promise<T>): Promise<T> {
    if (this.state === 'OPEN') {
      if (Date.now() - this.lastFailureTime!.getTime() > this.timeout) {
        this.state = 'HALF_OPEN'
      } else {
        throw new Error('Circuit breaker is OPEN')
      }
    }
    
    try {
      const result = await operation()
      this.onSuccess()
      return result
    } catch (error) {
      this.onFailure()
      throw error
    }
  }
  
  private onSuccess(): void {
    this.failureCount = 0
    this.state = 'CLOSED'
  }
  
  private onFailure(): void {
    this.failureCount++
    this.lastFailureTime = new Date()
    
    if (this.failureCount >= this.threshold) {
      this.state = 'OPEN'
    }
  }
}
```

### Error Messages

User-friendly error messages for common scenarios:

```typescript
const ERROR_MESSAGES = {
  LLM_API_FAILURE: 'Unable to generate content at this time. Please try again in a moment.',
  TRANSLATION_FAILURE: 'Translation service is temporarily unavailable. Showing original content.',
  STORAGE_FAILURE: 'Unable to save content. Your content has been copied to clipboard.',
  RATE_LIMIT_EXCEEDED: 'You\'ve reached the generation limit. Please wait a moment before trying again.',
  INVALID_INPUT: 'Please check your input and try again.',
  CONTENT_QUALITY_FAILURE: 'Generated content didn\'t meet quality standards. Regenerating...',
  NETWORK_ERROR: 'Network connection issue. Please check your internet and try again.',
  TIMEOUT_ERROR: 'Request took too long. Please try again with a simpler topic.'
}
```

## Testing Strategy

### Dual Testing Approach

The system requires both unit tests and property-based tests for comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, error conditions, and integration points
- **Property tests**: Verify universal properties across all inputs through randomization

### Property-Based Testing Configuration

**Library Selection**: 
- TypeScript/JavaScript: `fast-check`
- Python: `hypothesis`

**Configuration**:
- Minimum 100 iterations per property test
- Each test tagged with feature name and property number
- Tag format: `Feature: social-media-content-generator, Property {N}: {property_text}`

### Test Organization

```
tests/
├── unit/
│   ├── content-generation.test.ts
│   ├── translation.test.ts
│   ├── repurpose-engine.test.ts
│   ├── cultural-context.test.ts
│   ├── storage.test.ts
│   └── posting-time.test.ts
├── property/
│   ├── content-generation.property.test.ts
│   ├── translation.property.test.ts
│   ├── repurpose-engine.property.test.ts
│   ├── cultural-context.property.test.ts
│   ├── storage.property.test.ts
│   └── audience-adapter.property.test.ts
├── integration/
│   ├── end-to-end-generation.test.ts
│   └── storage-integration.test.ts
└── fixtures/
    ├── sample-content.ts
    ├── mock-llm-responses.ts
    └── test-data.ts
```

### Property Test Examples

```typescript
// Example: Property 3 - Translation Preserves Formatting Elements
import * as fc from 'fast-check'

describe('Translation Service Properties', () => {
  test('Property 3: Translation preserves hashtags and mentions', () => {
    // Feature: social-media-content-generator, Property 3: Translation preserves formatting elements
    
    fc.assert(
      fc.asyncProperty(
        fc.string({ minLength: 10, maxLength: 200 }),
        fc.array(fc.string({ minLength: 3, maxLength: 15 }), { minLength: 1, maxLength: 5 }),
        fc.array(fc.string({ minLength: 3, maxLength: 15 }), { minLength: 0, maxLength: 3 }),
        fc.constantFrom('tamil', 'hindi', 'telugu'),
        async (baseText, hashtags, mentions, language) => {
          // Construct content with hashtags and mentions
          const hashtagStr = hashtags.map(h => `#${h}`).join(' ')
          const mentionStr = mentions.map(m => `@${m}`).join(' ')
          const content = `${baseText} ${hashtagStr} ${mentionStr}`
          
          // Translate
          const translated = await translationService.translate(content, language)
          
          // Verify all hashtags preserved
          for (const hashtag of hashtags) {
            expect(translated).toContain(`#${hashtag}`)
          }
          
          // Verify all mentions preserved
          for (const mention of mentions) {
            expect(translated).toContain(`@${mention}`)
          }
        }
      ),
      { numRuns: 100 }
    )
  })
})

// Example: Property 8 - Platform-Specific Length Constraints
describe('Repurpose Engine Properties', () => {
  test('Property 8: Platform-specific length constraints', () => {
    // Feature: social-media-content-generator, Property 8: Platform-specific length constraints
    
    const platformLimits = {
      twitter: 280,
      instagram: 2200,
      linkedin: 3000,
      whatsapp: 1000
    }
    
    fc.assert(
      fc.asyncProperty(
        fc.string({ minLength: 50, maxLength: 500 }),
        fc.constantFrom('funny', 'professional', 'motivational'),
        fc.constantFrom(...Object.keys(platformLimits)),
        async (content, tone, platform) => {
          const repurposed = await repurposeEngine.repurposeForPlatform(
            content,
            platform,
            tone
          )
          
          expect(repurposed.length).toBeLessThanOrEqual(platformLimits[platform])
        }
      ),
      { numRuns: 100 }
    )
  })
})

// Example: Property 4 - Storage Round-Trip Consistency
describe('Storage Service Properties', () => {
  test('Property 4: Storage round-trip consistency', () => {
    // Feature: social-media-content-generator, Property 4: Storage round-trip consistency
    
    fc.assert(
      fc.asyncProperty(
        fc.record({
          topic: fc.string({ minLength: 5, maxLength: 100 }),
          tone: fc.constantFrom('funny', 'professional', 'motivational', 'storytelling', 'casual'),
          platforms: fc.array(
            fc.constantFrom('instagram', 'twitter', 'linkedin', 'youtube_shorts', 'whatsapp'),
            { minLength: 1, maxLength: 5 }
          ),
          language: fc.constantFrom('english', 'tamil', 'hindi', 'telugu'),
          audience: fc.constantFrom('children', 'teens', 'adults', 'professionals')
        }),
        async (contentData) => {
          // Generate content
          const generated = await contentGenerator.generateContent(contentData)
          
          // Save to storage
          const contentId = await storageService.saveContent(generated)
          
          // Retrieve from storage
          const retrieved = await storageService.getContent(contentId)
          
          // Verify all fields match
          expect(retrieved.originalContent.text).toBe(generated.originalContent.text)
          expect(retrieved.metadata.topic).toBe(contentData.topic)
          expect(retrieved.metadata.tone).toBe(contentData.tone)
          expect(retrieved.metadata.platforms).toEqual(contentData.platforms)
          expect(retrieved.metadata.language).toBe(contentData.language)
          expect(retrieved.metadata.audience).toBe(contentData.audience)
        }
      ),
      { numRuns: 100 }
    )
  })
})
```

### Unit Test Examples

```typescript
// Example: Testing specific error handling
describe('Content Generator Error Handling', () => {
  test('Returns error message when LLM API fails', async () => {
    // Mock LLM API to fail
    mockLLMService.generateText.mockRejectedValue(new Error('API Error'))
    
    const result = await contentGenerator.generateContent({
      topic: 'test topic',
      tone: 'funny',
      platforms: ['twitter']
    })
    
    expect(result.success).toBe(false)
    expect(result.error.userMessage).toBe(ERROR_MESSAGES.LLM_API_FAILURE)
  })
  
  test('Retries exactly 3 times on retryable errors', async () => {
    let callCount = 0
    mockLLMService.generateText.mockImplementation(() => {
      callCount++
      throw new Error('Network Error')
    })
    
    await expect(
      contentGenerator.generateContent({
        topic: 'test',
        tone: 'funny',
        platforms: ['twitter']
      })
    ).rejects.toThrow()
    
    expect(callCount).toBe(4) // Initial call + 3 retries
  })
})

// Example: Testing specific platform formatting
describe('Repurpose Engine Platform Formatting', () => {
  test('Instagram content includes hashtags at end', async () => {
    const content = 'Great product launch today'
    const result = await repurposeEngine.repurposeForPlatform(
      content,
      'instagram',
      'professional'
    )
    
    expect(result).toMatch(/#\w+/)
    expect(result.lastIndexOf('#')).toBeGreaterThan(result.length - 100)
  })
  
  test('YouTube Shorts script has three sections', async () => {
    const content = 'Tips for productivity'
    const result = await repurposeEngine.repurposeForPlatform(
      content,
      'youtube_shorts',
      'motivational'
    )
    
    expect(result).toContain('Hook:')
    expect(result).toContain('Body:')
    expect(result).toContain('Call-to-Action:')
  })
})

// Example: Testing cultural context
describe('Cultural Context Engine', () => {
  test('Diwali context includes festival greetings', async () => {
    const content = 'Celebrate with joy'
    const result = await culturalContextEngine.adaptForCulture(content, {
      festival: 'diwali'
    })
    
    const diwaliGreetings = ['Happy Diwali', 'Shubh Deepavali']
    const hasGreeting = diwaliGreetings.some(greeting => 
      result.includes(greeting)
    )
    
    expect(hasGreeting).toBe(true)
  })
})
```

### Integration Tests

```typescript
describe('End-to-End Content Generation', () => {
  test('Complete workflow: generate, translate, store, retrieve', async () => {
    // Generate content
    const response = await contentGenerator.generateContent({
      topic: 'AI in healthcare',
      tone: 'professional',
      platforms: ['linkedin', 'twitter'],
      language: 'hindi',
      audience: 'professionals'
    })
    
    expect(response.contentId).toBeDefined()
    expect(response.platformVersions.size).toBe(2)
    expect(response.translatedVersions?.has('hindi')).toBe(true)
    
    // Verify storage
    const retrieved = await storageService.getContent(response.contentId)
    expect(retrieved.contentId).toBe(response.contentId)
    
    // Verify in history
    const history = await contentHistoryService.getUserHistory(
      'test-user',
      {},
      { page: 1, pageSize: 10 }
    )
    
    expect(history.items.some(item => item.contentId === response.contentId)).toBe(true)
  })
})
```

### Test Data Generators

```typescript
// Generators for property-based testing
export const arbitraries = {
  topic: fc.string({ minLength: 5, maxLength: 100 }),
  
  tone: fc.constantFrom('funny', 'storytelling', 'motivational', 'professional', 'casual'),
  
  platform: fc.constantFrom('instagram', 'youtube_shorts', 'linkedin', 'twitter', 'whatsapp'),
  
  language: fc.constantFrom('english', 'tamil', 'hindi', 'telugu'),
  
  audience: fc.constantFrom('children', 'teens', 'adults', 'professionals'),
  
  festival: fc.constantFrom('diwali', 'holi', 'pongal', 'eid', 'christmas', 'onam'),
  
  location: fc.constantFrom('mumbai', 'delhi', 'bangalore', 'chennai', 'kolkata', 'hyderabad'),
  
  contentRequest: fc.record({
    topic: fc.string({ minLength: 5, maxLength: 100 }),
    tone: fc.constantFrom('funny', 'storytelling', 'motivational', 'professional', 'casual'),
    platforms: fc.array(
      fc.constantFrom('instagram', 'youtube_shorts', 'linkedin', 'twitter', 'whatsapp'),
      { minLength: 1, maxLength: 5 }
    ),
    language: fc.option(fc.constantFrom('tamil', 'hindi', 'telugu'), { nil: undefined }),
    festival: fc.option(
      fc.constantFrom('diwali', 'holi', 'pongal', 'eid', 'christmas', 'onam'),
      { nil: undefined }
    ),
    location: fc.option(
      fc.constantFrom('mumbai', 'delhi', 'bangalore', 'chennai', 'kolkata', 'hyderabad'),
      { nil: undefined }
    ),
    audience: fc.option(
      fc.constantFrom('children', 'teens', 'adults', 'professionals'),
      { nil: undefined }
    )
  })
}
```

### Coverage Goals

- **Unit Test Coverage**: Minimum 80% code coverage
- **Property Test Coverage**: All 29 correctness properties implemented
- **Integration Test Coverage**: All major workflows (generate, translate, store, retrieve)
- **Edge Case Coverage**: Empty inputs, maximum lengths, special characters, API failures

### Continuous Testing

- Run unit tests on every commit
- Run property tests on every pull request
- Run integration tests before deployment
- Monitor test execution time and optimize slow tests
- Track flaky tests and fix root causes
