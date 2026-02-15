# Design Document: VidyAI

## Overview

VidyAI is a mobile-first educational platform consisting of a React Native frontend and FastAPI backend that leverages external LLM APIs to generate grade-appropriate, multilingual educational content. The architecture prioritizes simplicity, low-bandwidth operation, and rapid response times suitable for rural connectivity scenarios.

The system follows a stateless request-response pattern where the mobile app sends structured queries to the backend, which orchestrates LLM API calls and returns formatted educational content. No persistent storage is used in this MVP, keeping infrastructure minimal and deployment straightforward.

## Architecture

### System Architecture

```mermaid
graph TB
    Student[Student] --> MobileApp[VidyAI Mobile App<br/>Expo + React Native]
    MobileApp --> Backend[Backend Service<br/>FastAPI]
    Backend --> LLM[External LLM API<br/>OpenAI/Anthropic/etc]
    
    MobileApp -.Session State.-> SessionStore[In-Memory Session]
    Backend -.Logging.-> Logs[Error Logs]
    
    style MobileApp fill:#e1f5ff
    style Backend fill:#fff4e1
    style LLM fill:#f0f0f0
```

### Component Interaction Flow

```mermaid
sequenceDiagram
    participant S as Student
    participant M as Mobile App
    participant B as Backend
    participant L as LLM API
    
    S->>M: Select Language & Class
    M->>M: Store in Session State
    S->>M: Enter Question
    M->>M: Validate Input
    M->>B: POST /generate {question, language, class}
    B->>B: Validate Request
    B->>L: Generate Explanation (with prompt)
    L-->>B: Raw LLM Response
    B->>B: Parse & Structure JSON
    B-->>M: Explanation_Response JSON
    M->>M: Render Explanation
    M->>S: Display Content
    
    opt Text-to-Speech
        S->>M: Activate TTS
        M->>M: Read Aloud
    end
```

### Technology Stack

**Mobile Frontend:**
- Expo SDK (managed workflow for simplified deployment)
- React Native (cross-platform mobile development)
- React Navigation (screen navigation)
- Axios (HTTP client with timeout support)
- expo-speech (text-to-speech functionality)
- AsyncStorage (session state management)

**Backend:**
- FastAPI (async Python web framework)
- Pydantic (request/response validation)
- httpx (async HTTP client for LLM API calls)
- uvicorn (ASGI server)

**External Services:**
- LLM API (OpenAI GPT-4, Anthropic Claude, or similar)

## Components and Interfaces

### Mobile App Components

#### 1. LanguageSelector Component

**Purpose:** Allows students to select their preferred regional language.

**Interface:**
```typescript
interface LanguageSelectorProps {
  onLanguageSelect: (language: string) => void;
  currentLanguage: string;
}

interface Language {
  code: string;      // 'en', 'hi', 'te'
  name: string;      // 'English', 'Hindi', 'Telugu'
  nativeName: string; // Display name in native script
}
```

**Behavior:**
- Displays list of supported languages with native names
- Highlights currently selected language
- Persists selection to session state via SessionManager
- Emits selection event to parent component

#### 2. ClassSelector Component

**Purpose:** Allows students to select their academic class level (6-10).

**Interface:**
```typescript
interface ClassSelectorProps {
  onClassSelect: (classLevel: number) => void;
  currentClass: number;
}
```

**Behavior:**
- Displays buttons or picker for classes 6-10
- Highlights currently selected class
- Persists selection to session state
- Validates class is within range [6, 10]

#### 3. QuestionInput Component

**Purpose:** Provides text input interface for entering questions or topics.

**Interface:**
```typescript
interface QuestionInputProps {
  onSubmit: (question: string) => void;
  maxLength: number; // 500 characters
  disabled: boolean; // true when loading
}
```

**Behavior:**
- Accepts text input up to 500 characters
- Shows character count
- Validates non-empty input before submission
- Displays error message for empty submissions
- Disables input during API request processing

#### 4. ExplanationDisplay Component

**Purpose:** Renders structured explanation response from backend.

**Interface:**
```typescript
interface ExplanationDisplayProps {
  explanation: ExplanationResponse;
  language: string;
}

interface ExplanationResponse {
  explanation: string;
  bulletPoints: string[];
  diagram?: string;
  practiceQuestions: string[];
}
```

**Behavior:**
- Displays explanation text with appropriate typography
- Renders bullet points as formatted list
- Shows optional text diagram in monospace font
- Displays practice questions in numbered list
- Provides TTS playback button if available

#### 5. TextToSpeech Component

**Purpose:** Provides audio playback of explanation text.

**Interface:**
```typescript
interface TextToSpeechProps {
  text: string;
  language: string;
  onPlaybackStart: () => void;
  onPlaybackEnd: () => void;
}
```

**Behavior:**
- Uses expo-speech API for text-to-speech
- Maps language codes to TTS voice locales
- Provides play/pause/stop controls
- Handles unavailable language gracefully (hides button)
- Manages playback state

#### 6. SessionManager Service

**Purpose:** Manages session state for language and class selections.

**Interface:**
```typescript
interface SessionManager {
  setLanguage(language: string): Promise<void>;
  getLanguage(): Promise<string | null>;
  setClass(classLevel: number): Promise<void>;
  getClass(): Promise<number | null>;
  clearSession(): Promise<void>;
}
```

**Behavior:**
- Uses AsyncStorage for in-session persistence
- Provides async get/set methods
- Clears all data on app termination
- Does not persist between app launches

#### 7. APIClient Service

**Purpose:** Handles HTTP communication with backend service.

**Interface:**
```typescript
interface APIClient {
  generateExplanation(request: GenerateRequest): Promise<ExplanationResponse>;
}

interface GenerateRequest {
  question: string;
  language: string;
  classLevel: number;
}
```

**Behavior:**
- Sends POST requests to /generate endpoint
- Sets 10-second timeout for requests
- Handles network errors and timeouts
- Parses JSON responses
- Throws typed errors for different failure modes

#### 8. ErrorHandler Component

**Purpose:** Displays user-friendly error messages with retry options.

**Interface:**
```typescript
interface ErrorHandlerProps {
  error: AppError;
  onRetry: () => void;
  language: string;
}

type AppError = 
  | { type: 'network'; message: string }
  | { type: 'timeout'; message: string }
  | { type: 'server'; message: string }
  | { type: 'validation'; message: string };
```

**Behavior:**
- Displays localized error messages
- Provides retry button
- Shows appropriate icons for error types
- Logs errors for debugging

### Backend Components

#### 1. GenerateEndpoint

**Purpose:** REST API endpoint that receives explanation requests and returns structured responses.

**Interface:**
```python
@app.post("/generate")
async def generate_explanation(request: GenerateRequest) -> ExplanationResponse:
    pass

class GenerateRequest(BaseModel):
    question: str = Field(..., min_length=1, max_length=500)
    language: str = Field(..., pattern="^(en|hi|te)$")
    classLevel: int = Field(..., ge=6, le=10, alias="class_level")

class ExplanationResponse(BaseModel):
    explanation: str
    bulletPoints: List[str] = Field(..., min_items=3, alias="bullet_points")
    diagram: Optional[str] = None
    practiceQuestions: List[str] = Field(..., min_items=3, alias="practice_questions")
```

**Behavior:**
- Validates request payload using Pydantic
- Returns 400 for validation errors
- Calls LLMService to generate content
- Returns 200 with ExplanationResponse on success
- Returns 500 for internal errors
- Implements 5-second target response time

#### 2. LLMService

**Purpose:** Orchestrates calls to external LLM API and structures responses.

**Interface:**
```python
class LLMService:
    async def generate_explanation(
        self,
        question: str,
        language: str,
        class_level: int
    ) -> ExplanationResponse:
        pass
    
    def _build_prompt(
        self,
        question: str,
        language: str,
        class_level: int
    ) -> str:
        pass
    
    def _parse_llm_response(self, raw_response: str) -> ExplanationResponse:
        pass
```

**Behavior:**
- Constructs prompts with class-level vocabulary guidance
- Specifies JSON output format in prompt
- Sets 8-second timeout for LLM API calls
- Parses LLM response into structured format
- Validates response contains all required fields
- Handles LLM API errors and timeouts

#### 3. PromptBuilder

**Purpose:** Constructs effective prompts for LLM API based on request parameters.

**Prompt Template:**
```
You are an educational assistant helping a Class {class_level} student understand academic concepts.

Student's Question: {question}

Please provide an explanation in {language} language using vocabulary appropriate for a Class {class_level} student (ages {age_range}).

Format your response as JSON with the following structure:
{
  "explanation": "A clear, simple explanation of the concept",
  "bullet_points": ["Key point 1", "Key point 2", "Key point 3"],
  "diagram": "Optional simple text diagram using ASCII characters",
  "practice_questions": ["Question 1", "Question 2", "Question 3"]
}

Guidelines:
- Use simple, age-appropriate vocabulary
- Avoid complex technical jargon
- Provide at least 3 bullet points
- Include at least 3 practice questions
- If helpful, include a simple text-based diagram
- Write everything in {language}
```

**Class-Level Vocabulary Mapping:**
- Class 6: Ages 11-12, elementary vocabulary
- Class 7: Ages 12-13, basic academic terms
- Class 8: Ages 13-14, intermediate concepts
- Class 9: Ages 14-15, more complex terminology
- Class 10: Ages 15-16, advanced academic vocabulary

#### 4. ResponseValidator

**Purpose:** Validates LLM responses meet structural requirements.

**Interface:**
```python
class ResponseValidator:
    def validate_explanation_response(
        self,
        response: dict,
        language: str
    ) -> ValidationResult:
        pass

class ValidationResult:
    is_valid: bool
    errors: List[str]
```

**Validation Rules:**
- Explanation field is non-empty string
- Bullet points array has minimum 3 items
- Practice questions array has minimum 3 items
- All text fields are non-empty
- Diagram field is optional but must be string if present

#### 5. ErrorLogger

**Purpose:** Logs errors for debugging and monitoring.

**Interface:**
```python
class ErrorLogger:
    def log_error(
        self,
        error_type: str,
        message: str,
        context: dict
    ) -> None:
        pass
```

**Behavior:**
- Logs to stdout/stderr for container environments
- Includes timestamp, error type, and context
- Does not expose sensitive information
- Structured logging format for parsing

## Data Models

### Request/Response Models

#### GenerateRequest
```python
{
  "question": str,           # 1-500 characters
  "language": str,           # 'en' | 'hi' | 'te'
  "class_level": int         # 6-10
}
```

#### ExplanationResponse
```python
{
  "explanation": str,        # Main explanation text
  "bullet_points": [str],    # Minimum 3 items
  "diagram": str | null,     # Optional text diagram
  "practice_questions": [str] # Minimum 3 items
}
```

#### ErrorResponse
```python
{
  "error": str,              # Error type
  "message": str,            # User-friendly message
  "details": str | null      # Optional technical details
}
```

### Session State Model

```typescript
{
  language: string | null,   # Selected language code
  classLevel: number | null  # Selected class (6-10)
}
```

### Language Configuration

```typescript
const SUPPORTED_LANGUAGES = [
  { code: 'en', name: 'English', nativeName: 'English', ttsLocale: 'en-US' },
  { code: 'hi', name: 'Hindi', nativeName: 'हिंदी', ttsLocale: 'hi-IN' },
  { code: 'te', name: 'Telugu', nativeName: 'తెలుగు', ttsLocale: 'te-IN' }
];
```

## 
Correctness Properties

### What are Correctness Properties?

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Properties

**Property 1: Session state persistence for language selection**
*For any* valid language selection, storing the language in session state and then retrieving it should return the same language value.
**Validates: Requirements 1.3, 1.4**

**Property 2: Session state persistence for class selection**
*For any* valid class level (6-10), storing the class in session state and then retrieving it should return the same class value.
**Validates: Requirements 2.3, 2.4**

**Property 3: Input length validation**
*For any* string with length ≤ 500 characters, the input component should accept it; for any string with length > 500 characters, the input should truncate or reject it.
**Validates: Requirements 3.2**

**Property 4: Empty input rejection**
*For any* string composed entirely of whitespace characters (including empty string), submitting it should be rejected and display an error message.
**Validates: Requirements 3.3**

**Property 5: Backend API parameter passing**
*For any* valid question, language, and class level, the backend should invoke the LLM API with exactly those parameters included in the prompt.
**Validates: Requirements 4.2, 14.2**

**Property 6: JSON response format**
*For any* successful backend response, parsing it as JSON should succeed without errors.
**Validates: Requirements 4.4**

**Property 7: Response structure completeness**
*For any* valid Explanation_Response, it should contain non-empty explanation text, at least 3 bullet points, and at least 3 practice questions.
**Validates: Requirements 5.1, 5.2, 5.4, 6.1**

**Property 8: Optional diagram field validity**
*For any* Explanation_Response, if the diagram field is present, it should be a non-empty string; if absent, it should be null or undefined.
**Validates: Requirements 5.3**

**Property 9: Response validation before return**
*For any* LLM API response, if it fails validation (missing required fields or incorrect structure), the backend should reject it and return an error instead of forwarding it to the client.
**Validates: Requirements 5.5**

**Property 10: TTS parameter correctness**
*For any* text-to-speech activation with a selected language, the TTS API should be called with the correct language locale mapping.
**Validates: Requirements 7.2**

**Property 11: Request payload validation**
*For any* POST request to /generate, if required fields (question, language, class_level) are missing or invalid, the backend should return a 400 status code.
**Validates: Requirements 9.3, 9.4**

**Property 12: Successful response format**
*For any* valid request that processes successfully, the backend should return a 200 status code with a properly structured Explanation_Response JSON.
**Validates: Requirements 9.5**

**Property 13: Error message localization**
*For any* error that occurs with a selected language, the error message displayed should be in that language (where translations are available).
**Validates: Requirements 10.4**

**Property 14: Error logging**
*For any* error that occurs in the backend, an error log entry should be created with timestamp, error type, and context.
**Validates: Requirements 10.5**

**Property 15: Session state reuse**
*For any* stored language and class level, when submitting a new question, the request should automatically include those stored values without requiring re-selection.
**Validates: Requirements 11.1, 11.2**

**Property 16: JSON schema validation**
*For any* Explanation_Response returned by the backend, it should conform to the defined schema with correct field names and types.
**Validates: Requirements 13.1, 13.3**

**Property 17: UTF-8 encoding**
*For any* Explanation_Response containing non-ASCII characters (Hindi, Telugu, etc.), all text fields should be properly UTF-8 encoded and decodable.
**Validates: Requirements 13.2**

## Error Handling

### Mobile App Error Handling

**Network Errors:**
- Detect connection failures using Axios error types
- Display localized "No internet connection" message
- Provide retry button that re-attempts the request
- Log error details for debugging

**Timeout Errors:**
- Configure 10-second timeout on all API requests
- Display "Request timed out" message with retry option
- Suggest checking internet connection
- Log timeout occurrence

**Server Errors (5xx):**
- Parse error response from backend if available
- Display user-friendly message: "Something went wrong, please try again"
- Provide retry button
- Log full error response

**Validation Errors (4xx):**
- Parse validation error details from backend
- Display specific error message (e.g., "Question is too long")
- Allow user to correct input
- Log validation failure

**LLM API Errors:**
- Backend returns structured error response
- Display: "Unable to generate explanation right now"
- Provide retry button
- Log error type and message

**TTS Unavailable:**
- Detect when expo-speech doesn't support selected language
- Hide TTS button gracefully
- No error message needed (feature simply unavailable)

### Backend Error Handling

**Request Validation Errors:**
```python
try:
    request = GenerateRequest(**request_data)
except ValidationError as e:
    return JSONResponse(
        status_code=400,
        content={
            "error": "validation_error",
            "message": "Invalid request parameters",
            "details": str(e)
        }
    )
```

**LLM API Timeout:**
```python
try:
    async with httpx.AsyncClient(timeout=8.0) as client:
        response = await client.post(llm_api_url, json=prompt_data)
except httpx.TimeoutException:
    logger.error("LLM API timeout", extra={"question": question})
    return JSONResponse(
        status_code=500,
        content={
            "error": "llm_timeout",
            "message": "The AI service took too long to respond",
            "details": None
        }
    )
```

**LLM API Failure:**
```python
try:
    response = await llm_client.generate(prompt)
except LLMAPIError as e:
    logger.error(f"LLM API error: {e}", extra={"question": question})
    return JSONResponse(
        status_code=500,
        content={
            "error": "llm_error",
            "message": "Unable to generate explanation",
            "details": str(e) if debug_mode else None
        }
    )
```

**Response Parsing Errors:**
```python
try:
    parsed_response = json.loads(llm_raw_response)
    validated_response = ExplanationResponse(**parsed_response)
except (json.JSONDecodeError, ValidationError) as e:
    logger.error("Failed to parse LLM response", extra={"raw": llm_raw_response})
    return JSONResponse(
        status_code=500,
        content={
            "error": "parse_error",
            "message": "Received invalid response from AI service",
            "details": None
        }
    )
```

**Unexpected Errors:**
```python
@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    logger.error(f"Unexpected error: {exc}", exc_info=True)
    return JSONResponse(
        status_code=500,
        content={
            "error": "internal_error",
            "message": "An unexpected error occurred",
            "details": None
        }
    )
```

### Error Response Format

All error responses follow this structure:
```json
{
  "error": "error_type",
  "message": "User-friendly message",
  "details": "Technical details (optional, only in debug mode)"
}
```

Error types:
- `validation_error`: Invalid request parameters
- `llm_timeout`: LLM API took too long
- `llm_error`: LLM API returned an error
- `parse_error`: Could not parse LLM response
- `internal_error`: Unexpected server error
- `network_error`: Client-side network failure

## Testing Strategy

### Dual Testing Approach

VidyAI will use both unit tests and property-based tests to ensure comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of correct behavior
- Edge cases (empty inputs, boundary values)
- Error conditions (network failures, invalid responses)
- Integration points between components
- UI component rendering

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Session state round-trip consistency
- API request/response structure validation
- Input validation across wide range of values
- Error handling across various failure scenarios

Both approaches are complementary and necessary for production-ready code.

### Mobile App Testing

**Framework:** Jest + React Native Testing Library

**Unit Tests:**
- Language selector renders all supported languages
- Class selector displays classes 6-10
- Question input shows character count
- Empty input submission shows error
- Loading indicator appears during API calls
- Error messages display correctly
- TTS button hidden when unavailable
- Session state cleared on app close

**Property-Based Tests:**
- For any valid language, session storage round-trip returns same value (Property 1)
- For any valid class (6-10), session storage round-trip returns same value (Property 2)
- For any string ≤ 500 chars, input accepts it; > 500 chars rejected (Property 3)
- For any whitespace-only string, submission is rejected (Property 4)
- For any stored language/class, new requests use those values (Property 15)

**Integration Tests:**
- Full flow: select language → select class → enter question → receive response
- Error flow: network failure → retry → success
- TTS flow: activate TTS → pause → resume → stop

### Backend Testing

**Framework:** pytest + pytest-asyncio + Hypothesis (for property-based testing)

**Unit Tests:**
- /generate endpoint exists and accepts POST
- Valid request returns 200 with correct structure
- Missing required fields return 400
- LLM API timeout returns 500 with timeout error
- LLM API failure returns 500 with error message
- Invalid LLM response triggers parse error
- Errors are logged with correct format
- Prompt includes class level and language
- Response validation rejects incomplete responses

**Property-Based Tests (minimum 100 iterations each):**
- **Property 5**: For any valid question/language/class, LLM API called with those parameters
  - Tag: `Feature: vidyai, Property 5: Backend API parameter passing`
- **Property 6**: For any successful response, JSON parsing succeeds
  - Tag: `Feature: vidyai, Property 6: JSON response format`
- **Property 7**: For any valid response, contains explanation + ≥3 bullets + ≥3 questions
  - Tag: `Feature: vidyai, Property 7: Response structure completeness`
- **Property 8**: For any response, diagram is string or null
  - Tag: `Feature: vidyai, Property 8: Optional diagram field validity`
- **Property 9**: For any invalid LLM response, backend rejects and returns error
  - Tag: `Feature: vidyai, Property 9: Response validation before return`
- **Property 11**: For any request missing required fields, returns 400
  - Tag: `Feature: vidyai, Property 11: Request payload validation`
- **Property 12**: For any valid request, returns 200 with correct structure
  - Tag: `Feature: vidyai, Property 12: Successful response format`
- **Property 14**: For any error, log entry created
  - Tag: `Feature: vidyai, Property 14: Error logging`
- **Property 16**: For any response, conforms to JSON schema
  - Tag: `Feature: vidyai, Property 16: JSON schema validation`
- **Property 17**: For any response with non-ASCII chars, properly UTF-8 encoded
  - Tag: `Feature: vidyai, Property 17: UTF-8 encoding`

**Property-Based Testing Library:** Hypothesis (Python)
- Configure each test to run minimum 100 iterations
- Use Hypothesis strategies to generate random inputs
- Test with various question lengths, languages, class levels
- Generate edge cases automatically (empty strings, special characters, etc.)

### Test Data Generators

**For Property-Based Tests:**

```python
from hypothesis import strategies as st

# Generate valid questions (1-500 chars)
questions = st.text(min_size=1, max_size=500)

# Generate valid languages
languages = st.sampled_from(['en', 'hi', 'te'])

# Generate valid class levels
class_levels = st.integers(min_value=6, max_value=10)

# Generate whitespace strings
whitespace_strings = st.text(alphabet=' \t\n\r', min_size=0, max_size=100)

# Generate valid explanation responses
explanation_responses = st.fixed_dictionaries({
    'explanation': st.text(min_size=1),
    'bullet_points': st.lists(st.text(min_size=1), min_size=3, max_size=10),
    'diagram': st.one_of(st.none(), st.text(min_size=1)),
    'practice_questions': st.lists(st.text(min_size=1), min_size=3, max_size=10)
})
```

### Testing Configuration

**Mobile App (package.json):**
```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  },
  "jest": {
    "preset": "jest-expo",
    "transformIgnorePatterns": [
      "node_modules/(?!((jest-)?react-native|@react-native(-community)?)|expo(nent)?|@expo(nent)?/.*|@expo-google-fonts/.*|react-navigation|@react-navigation/.*|@unimodules/.*|unimodules|sentry-expo|native-base|react-native-svg)"
    ]
  }
}
```

**Backend (pytest.ini):**
```ini
[pytest]
asyncio_mode = auto
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts = 
    --verbose
    --strict-markers
    --hypothesis-show-statistics

[hypothesis]
max_examples = 100
deadline = 5000
```

### Continuous Integration

For hackathon submission, include GitHub Actions workflow:

```yaml
name: Tests

on: [push, pull_request]

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-python@v2
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt
      - run: pytest tests/ --hypothesis-show-statistics
  
  mobile-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '18'
      - run: npm install
      - run: npm test
```

## Deployment Considerations

### Backend Deployment

**Recommended Platform:** Railway, Render, or Fly.io (free tiers available)

**Environment Variables:**
```
LLM_API_KEY=<your-api-key>
LLM_API_URL=<api-endpoint>
DEBUG_MODE=false
LOG_LEVEL=INFO
```

**Dockerfile:**
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Requirements.txt:**
```
fastapi==0.104.1
uvicorn[standard]==0.24.0
pydantic==2.5.0
httpx==0.25.1
python-multipart==0.0.6
```

### Mobile App Deployment

**Development:**
- Use Expo Go app for testing on physical devices
- Run `npx expo start` for development server
- Scan QR code to load app

**Production (for hackathon demo):**
- Build APK: `eas build --platform android --profile preview`
- Or use Expo Go with published update: `npx expo publish`
- Share APK or Expo link with judges

### Configuration

**Mobile App (app.json):**
```json
{
  "expo": {
    "name": "VidyAI",
    "slug": "vidyai",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    "extra": {
      "apiUrl": "https://your-backend-url.com"
    }
  }
}
```

**Backend API URL Configuration:**
```typescript
import Constants from 'expo-constants';

const API_URL = Constants.expoConfig?.extra?.apiUrl || 'http://localhost:8000';
```

## Performance Optimization

### Backend Optimizations

1. **Response Compression:**
   - Enable gzip compression in FastAPI
   - Reduces bandwidth by 60-80% for text responses

```python
from fastapi.middleware.gzip import GZipMiddleware
app.add_middleware(GZipMiddleware, minimum_size=1000)
```

2. **LLM API Optimization:**
   - Use streaming responses if supported
   - Set appropriate max_tokens limit
   - Use faster models for MVP (GPT-3.5-turbo vs GPT-4)

3. **Timeout Configuration:**
   - LLM API: 8 seconds
   - Total request: 10 seconds
   - Fail fast to improve user experience

### Mobile App Optimizations

1. **Asset Optimization:**
   - Use vector icons (expo-vector-icons)
   - Minimize image assets
   - Lazy load components

2. **Network Optimization:**
   - Cache language/class selections locally
   - Debounce input to avoid unnecessary requests
   - Show immediate feedback for user actions

3. **UI Performance:**
   - Use FlatList for long lists
   - Memoize expensive components
   - Avoid unnecessary re-renders

## Security Considerations

### API Security

1. **Rate Limiting:**
   - Implement rate limiting to prevent abuse
   - Use slowapi or similar middleware

```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.post("/generate")
@limiter.limit("10/minute")
async def generate_explanation(request: Request, ...):
    pass
```

2. **Input Validation:**
   - Validate all inputs using Pydantic
   - Sanitize user input before sending to LLM
   - Limit question length to 500 characters

3. **API Key Protection:**
   - Store LLM API key in environment variables
   - Never expose in client code
   - Use backend as proxy to LLM API

4. **CORS Configuration:**
   - Configure CORS for mobile app origin
   - Restrict to specific domains in production

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Restrict in production
    allow_methods=["POST"],
    allow_headers=["*"],
)
```

### Mobile App Security

1. **API URL Configuration:**
   - Store backend URL in environment config
   - Use HTTPS in production
   - Validate SSL certificates

2. **Data Privacy:**
   - No persistent storage of questions or responses
   - Clear session state on app close
   - No analytics or tracking in MVP

3. **Input Sanitization:**
   - Validate input length client-side
   - Prevent injection attacks
   - Sanitize before display

## Future Enhancements

While not part of the MVP, these enhancements are planned for future iterations:

1. **Offline Support:**
   - Cache frequently accessed explanations
   - Download on-device LLM model
   - Queue requests when offline

2. **Progress Tracking:**
   - Add user authentication
   - Track topics studied
   - Show learning progress

3. **Teacher Dashboard:**
   - Monitor student usage
   - Assign topics
   - View progress reports

4. **Syllabus Integration:**
   - Pre-structured lessons by subject
   - Curriculum-aligned content
   - Chapter-wise organization

5. **Enhanced Multimedia:**
   - Image diagrams
   - Video explanations
   - Interactive visualizations

6. **Gamification:**
   - Points for practice questions
   - Badges for milestones
   - Leaderboards

7. **Additional Languages:**
   - Support for more regional languages
   - Automatic language detection
   - Mixed-language support

8. **Advanced Features:**
   - Voice input for questions
   - Handwriting recognition
   - Collaborative learning
