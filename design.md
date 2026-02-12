# Design Document: Project Vidya

## Overview

Project Vidya is a serverless AI-powered Code-Context Navigator built on AWS infrastructure. The system uses a microservices architecture with AWS Lambda functions orchestrating interactions between Amazon Bedrock (Claude 3.5 Sonnet), vector databases for RAG, and the GitHub API. The design emphasizes scalability, cost-efficiency, and low-latency responses for developer productivity.

The architecture consists of four primary subsystems:
1. **RAG Documentation Engine** - Handles indexing and question-answering over documentation
2. **Architecture Visualizer** - Generates Mermaid.js diagrams from code structure
3. **Legacy Code Explainer** - Translates complex code into natural language
4. **IDE Integration Layer** - Connects with Amazon Q Developer for seamless IDE experience

All components leverage Amazon Bedrock for AI capabilities, ensuring consistent model performance and simplified infrastructure management.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[User/IDE] --> API[API Gateway]
    API --> Auth[Authentication Lambda]
    Auth --> Router[Request Router Lambda]
    
    Router --> RAG[RAG Engine Lambda]
    Router --> Viz[Visualizer Lambda]
    Router --> Explain[Explainer Lambda]
    Router --> Index[Indexer Lambda]
    
    RAG --> Bedrock[Amazon Bedrock Claude 3.5]
    Viz --> Bedrock
    Explain --> Bedrock
    
    RAG --> VectorDB[(Vector Database - OpenSearch)]
    Index --> VectorDB
    Index --> GitHub[GitHub API]
    
    Router --> AmazonQ[Amazon Q Developer]
    
    VectorDB --> S3[S3 - Code Storage]
    
    subgraph AWS Cloud
        API
        Auth
        Router
        RAG
        Viz
        Explain
        Index
        Bedrock
        VectorDB
        S3
    end
```


### Component Responsibilities

**API Gateway**
- Entry point for all HTTP requests
- Rate limiting and throttling
- Request validation and routing
- CORS handling for web clients

**Authentication Lambda**
- Validates GitHub OAuth tokens
- Manages user sessions
- Enforces repository access permissions
- Returns JWT tokens for subsequent requests

**Request Router Lambda**
- Routes requests to appropriate service lambdas
- Handles request/response transformation
- Implements circuit breaker patterns
- Manages service health checks

**RAG Engine Lambda**
- Processes natural language queries
- Retrieves relevant documentation chunks from vector database
- Constructs prompts with retrieved context
- Calls Bedrock API for answer generation
- Maintains conversation history for context

**Indexer Lambda**
- Fetches repository content from GitHub API
- Extracts documentation (markdown, docstrings, comments)
- Generates embeddings via Bedrock
- Stores embeddings in OpenSearch vector database
- Handles incremental updates

**Visualizer Lambda**
- Parses code files to extract structure
- Identifies classes, functions, imports, and relationships
- Generates Mermaid.js diagram syntax
- Supports multiple diagram types (class, sequence, flowchart)

**Explainer Lambda**
- Analyzes code snippets for complexity
- Constructs explanation prompts with user persona context
- Calls Bedrock for natural language generation
- Supports English and Hindi output
- Formats explanations with syntax highlighting


## Components and Interfaces

### RAG Engine Component

**Interface:**
```typescript
interface RAGEngine {
  query(request: QueryRequest): Promise<QueryResponse>
  indexDocumentation(repo: RepositoryInfo): Promise<IndexResult>
}

interface QueryRequest {
  query: string
  repositoryId: string
  userId: string
  conversationId?: string
  language: 'en' | 'hi'
}

interface QueryResponse {
  answer: string
  sources: DocumentSource[]
  conversationId: string
  confidence: number
}

interface DocumentSource {
  filePath: string
  lineNumbers: [number, number]
  snippet: string
  relevanceScore: number
}
```

**Implementation Details:**
- Uses Amazon Bedrock's Claude 3.5 Sonnet model for generation
- Embedding model: Amazon Titan Embeddings G1 - Text
- Vector database: Amazon OpenSearch Service with k-NN plugin
- Retrieval strategy: Hybrid search (semantic + keyword)
- Top-k retrieval: 5 most relevant chunks
- Chunk size: 512 tokens with 50 token overlap
- Conversation context: Last 5 turns stored in DynamoDB

**RAG Pipeline:**
1. Embed user query using Titan Embeddings
2. Perform k-NN search in OpenSearch (k=5)
3. Re-rank results using keyword matching
4. Construct prompt with retrieved context
5. Call Bedrock with prompt and conversation history
6. Parse response and extract source citations
7. Store conversation turn in DynamoDB


### Architecture Visualizer Component

**Interface:**
```typescript
interface ArchitectureVisualizer {
  generateDiagram(request: VisualizationRequest): Promise<DiagramResponse>
}

interface VisualizationRequest {
  code: string
  language: string
  diagramType: 'class' | 'sequence' | 'flowchart' | 'dependency'
  filePath?: string
}

interface DiagramResponse {
  mermaidSyntax: string
  diagramType: string
  entities: Entity[]
  relationships: Relationship[]
}

interface Entity {
  name: string
  type: 'class' | 'function' | 'module'
  properties?: string[]
  methods?: string[]
}

interface Relationship {
  from: string
  to: string
  type: 'inherits' | 'calls' | 'imports' | 'uses'
}
```

**Implementation Details:**
- Uses language-specific parsers (tree-sitter) for code analysis
- Supported languages: Python, JavaScript, TypeScript, Java, Go
- Diagram generation: Two-phase approach
  1. Parse code into AST and extract entities/relationships
  2. Use Bedrock to generate optimal Mermaid syntax from structured data
- Maximum code size: 10,000 lines (enforced at API Gateway)
- Caching: Generated diagrams cached in S3 with code hash as key

**Visualization Algorithm:**
1. Detect programming language from file extension or content
2. Parse code using tree-sitter to build AST
3. Extract entities (classes, functions, modules)
4. Identify relationships (inheritance, calls, imports)
5. Construct structured representation
6. Generate Mermaid syntax using template or Bedrock
7. Validate Mermaid syntax
8. Return diagram with metadata


### Legacy Code Explainer Component

**Interface:**
```typescript
interface LegacyExplainer {
  explainCode(request: ExplanationRequest): Promise<ExplanationResponse>
}

interface ExplanationRequest {
  code: string
  language: string
  userPersona: 'student' | 'professional'
  outputLanguage: 'en' | 'hi'
  context?: string
}

interface ExplanationResponse {
  explanation: string
  keyPoints: string[]
  complexity: 'low' | 'medium' | 'high'
  suggestedImprovements?: string[]
}
```

**Implementation Details:**
- Uses Amazon Bedrock Claude 3.5 with persona-specific prompts
- Maximum code length: 500 lines
- Prompt engineering:
  - Student persona: Detailed explanations with analogies and examples
  - Professional persona: Concise summaries focusing on business logic
- Language support: English and Hindi output
- Complexity analysis: Based on cyclomatic complexity and nesting depth

**Explanation Generation Process:**
1. Analyze code complexity (cyclomatic complexity, nesting depth)
2. Extract key components (variables, control flow, side effects)
3. Construct persona-specific prompt with code and context
4. Call Bedrock API with appropriate temperature (0.3 for consistency)
5. Parse response into structured explanation
6. Highlight key points and potential improvements
7. Format output with syntax highlighting

**Prompt Template (Student Persona, English):**
```
You are an expert programming tutor explaining code to a student learning to program.

Code to explain:
```{language}
{code}
```

Please provide:
1. A high-level summary of what this code does
2. A step-by-step breakdown of the logic
3. Explanation of key variables and their purposes
4. Any important concepts or patterns used
5. Potential areas of confusion and clarifications

Use simple language and provide analogies where helpful.
```


### GitHub Indexer Component

**Interface:**
```typescript
interface GitHubIndexer {
  indexRepository(request: IndexRequest): Promise<IndexResult>
  updateIndex(repositoryId: string): Promise<IndexResult>
}

interface IndexRequest {
  repositoryUrl: string
  userId: string
  accessToken: string
  includePatterns?: string[]
  excludePatterns?: string[]
}

interface IndexResult {
  repositoryId: string
  status: 'success' | 'partial' | 'failed'
  documentsIndexed: number
  errors?: string[]
  indexedAt: string
}
```

**Implementation Details:**
- Uses GitHub REST API v3 for repository access
- Supports both public and private repositories
- Incremental indexing: Tracks last commit SHA to detect changes
- Document extraction:
  - Markdown files (*.md)
  - Python docstrings (using ast module)
  - JavaScript/TypeScript JSDoc comments
  - Java Javadoc comments
  - Inline comments (filtered for meaningful content)
- Chunking strategy: Semantic chunking based on document structure
- Rate limiting: Respects GitHub API rate limits (5000 req/hour for authenticated)

**Indexing Pipeline:**
1. Authenticate with GitHub using user's access token
2. Fetch repository metadata and file tree
3. Filter files based on include/exclude patterns
4. Download relevant files in batches
5. Extract documentation content based on file type
6. Chunk documents semantically (headers, functions, classes)
7. Generate embeddings for each chunk using Bedrock Titan
8. Store embeddings in OpenSearch with metadata
9. Store raw files in S3 for reference
10. Update index metadata in DynamoDB


### Amazon Q Developer Integration

**Interface:**
```typescript
interface AmazonQIntegration {
  registerCommands(): void
  handleCommand(command: QCommand): Promise<QResponse>
}

interface QCommand {
  commandId: string
  parameters: Record<string, any>
  context: IDEContext
}

interface IDEContext {
  selectedCode?: string
  currentFile?: string
  language?: string
  cursorPosition?: Position
}

interface QResponse {
  content: string
  displayType: 'text' | 'markdown' | 'diagram'
  actions?: Action[]
}
```

**Implementation Details:**
- Integrates with Amazon Q Developer Agent SDK
- Registered commands:
  - `/vidya-explain`: Explain selected code
  - `/vidya-diagram`: Generate architecture diagram
  - `/vidya-ask`: Ask question about documentation
  - `/vidya-index`: Index current repository
- Context awareness: Uses IDE context (file, selection, language)
- Response formatting: Markdown with syntax highlighting
- Authentication: Uses AWS credentials from IDE configuration

**Command Flow:**
1. User invokes command in IDE (e.g., `/vidya-explain`)
2. Amazon Q captures command and context
3. Request sent to API Gateway with authentication
4. Router Lambda directs to appropriate service
5. Service processes request and returns response
6. Amazon Q formats and displays response in IDE
7. User can interact with response (copy, refine, etc.)


## Data Models

### Repository Index

```typescript
interface RepositoryIndex {
  repositoryId: string          // Primary key
  userId: string                 // Owner of the index
  repositoryUrl: string
  lastCommitSha: string
  indexedAt: string
  documentCount: number
  status: 'indexing' | 'ready' | 'error'
  metadata: {
    name: string
    description: string
    language: string
    stars: number
  }
}
```

**Storage:** DynamoDB table with GSI on userId

### Document Chunk

```typescript
interface DocumentChunk {
  chunkId: string               // Primary key
  repositoryId: string          // GSI partition key
  filePath: string
  startLine: number
  endLine: number
  content: string
  embedding: number[]           // 1536-dimensional vector
  chunkType: 'markdown' | 'docstring' | 'comment' | 'code'
  metadata: {
    language?: string
    functionName?: string
    className?: string
  }
}
```

**Storage:** Amazon OpenSearch Service with k-NN index

### Conversation History

```typescript
interface Conversation {
  conversationId: string        // Primary key
  userId: string                // GSI partition key
  repositoryId: string
  turns: ConversationTurn[]
  createdAt: string
  updatedAt: string
}

interface ConversationTurn {
  role: 'user' | 'assistant'
  content: string
  sources?: DocumentSource[]
  timestamp: string
}
```

**Storage:** DynamoDB table with TTL (30 days)

### User Profile

```typescript
interface UserProfile {
  userId: string                // Primary key
  githubUsername: string
  persona: 'student' | 'professional'
  languagePreference: 'en' | 'hi'
  repositories: string[]        // List of indexed repository IDs
  createdAt: string
  lastActiveAt: string
}
```

**Storage:** DynamoDB table


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### RAG Engine Properties

**Property 1: Query retrieval relevance**
*For any* user query and documentation index, retrieved chunks should be semantically relevant to the query based on embedding similarity scores above a threshold (0.7).
**Validates: Requirements 1.1**

**Property 2: Answer generation completeness**
*For any* query with retrieved documentation, the RAG engine should generate a non-empty answer that references the retrieved context.
**Validates: Requirements 1.2**

**Property 3: Conversation context persistence**
*For any* conversation, adding a turn and then querying the conversation history should include that turn in the returned context.
**Validates: Requirements 1.5**

**Property 4: Source citation presence**
*For any* generated answer, the response should include at least one source citation with file path and line numbers when documentation was retrieved.
**Validates: Requirements 1.6**


### Indexing Properties

**Property 5: Repository fetching**
*For any* valid GitHub repository URL with proper authentication, the indexer should successfully fetch repository contents via the GitHub API.
**Validates: Requirements 2.1**

**Property 6: Indexing round-trip**
*For any* repository, the complete indexing pipeline (extract docs → create embeddings → store) should result in retrievable embeddings with intact metadata from the vector database.
**Validates: Requirements 2.2, 2.3, 2.4**

**Property 7: Indexing success notification**
*For any* successfully completed indexing operation, the system should return a success status with the count of documents indexed.
**Validates: Requirements 2.5**

**Property 8: Indexing error reporting**
*For any* failed indexing operation, the system should return a descriptive error message indicating the specific failure reason.
**Validates: Requirements 2.6**

**Property 9: Incremental update efficiency**
*For any* repository that is re-indexed after a single file change, only the changed file should be re-processed (verified by comparing processing counts).
**Validates: Requirements 2.7**

### Visualization Properties

**Property 10: Visualization pipeline validity**
*For any* code file in a supported language, the visualization pipeline should analyze structure, identify entities and relationships, and generate syntactically valid Mermaid.js code.
**Validates: Requirements 3.1, 3.2, 3.3**

**Property 11: Mermaid syntax validity**
*For any* generated Mermaid diagram syntax, parsing it with a Mermaid validator should succeed without syntax errors.
**Validates: Requirements 3.3**

**Property 12: Diagram type support**
*For any* code containing classes, functions, or imports, the visualizer should successfully generate the requested diagram type (class, sequence, or dependency).
**Validates: Requirements 3.5**

**Property 13: Visualization error handling**
*For any* invalid or unparseable code input, the visualizer should return a descriptive error message rather than crashing or returning invalid syntax.
**Validates: Requirements 3.6**


### Code Explanation Properties

**Property 14: Explanation generation**
*For any* code snippet up to 500 lines, the explainer should generate a non-empty explanation using the Bedrock service.
**Validates: Requirements 4.1, 4.2**

**Property 15: Language preference adherence**
*For any* user with a language preference (English or Hindi), all generated explanations should be in the specified language (verified by language detection).
**Validates: Requirements 4.3, 6.1, 6.2**

**Property 16: Explanation structure**
*For any* code with cyclomatic complexity > 5, the generated explanation should contain multiple distinct steps or sections (at least 3).
**Validates: Requirements 4.4**

**Property 17: Key element identification**
*For any* code containing variables, control flow statements (if/while/for), or function calls, the explanation should mention at least one of each type present.
**Validates: Requirements 4.5**

**Property 18: Dependency explanation**
*For any* code with import statements, the explanation should reference at least one imported module and its purpose.
**Validates: Requirements 4.7**

**Property 19: Persona-based detail adaptation**
*For any* code snippet, explanations generated for student persona should be longer (by at least 30%) than explanations for professional persona.
**Validates: Requirements 8.2, 8.3, 8.4**

### Integration Properties

**Property 20: Command execution routing**
*For any* valid Amazon Q command invocation, the system should route to the correct handler and return a response of the expected type.
**Validates: Requirements 5.2**

**Property 21: Context-aware suggestions**
*For any* highlighted code in the IDE, the system should generate suggestions that reference elements from the highlighted code.
**Validates: Requirements 5.5**

**Property 22: Session persistence**
*For any* authenticated user, authentication state should persist across IDE restarts (verified by successful API calls without re-authentication).
**Validates: Requirements 5.6**


### Multi-Language Properties

**Property 23: Cross-language query processing**
*For any* query in Hindi, the RAG engine should retrieve relevant documentation chunks regardless of the documentation's language.
**Validates: Requirements 6.4**

**Property 24: Query language acceptance**
*For any* query in English or Hindi, the system should process it successfully and return results.
**Validates: Requirements 6.3**

**Property 25: Language preference persistence**
*For any* authenticated user, language preference should persist across sessions (verified by logout/login cycle).
**Validates: Requirements 6.5**

### User Management Properties

**Property 26: Persona update flexibility**
*For any* user, updating persona preference should succeed and immediately affect subsequent explanation requests.
**Validates: Requirements 8.5**

### Security Properties

**Property 27: Authentication and authorization enforcement**
*For any* attempt to access a private repository, the system should require valid authentication and verify the user has read permissions before allowing access.
**Validates: Requirements 9.1, 9.2, 9.3**

**Property 28: Data encryption at rest**
*For any* stored embedding or document chunk, the data should be encrypted in the storage layer (verified by direct storage inspection).
**Validates: Requirements 9.4**

**Property 29: Repository access isolation**
*For any* user query, search results should only include documents from repositories the user has explicitly indexed and has permissions to access.
**Validates: Requirements 9.6**


### Resilience and Error Handling Properties

**Property 30: Retry with exponential backoff**
*For any* Bedrock service failure, the system should attempt exactly 3 retries with exponentially increasing delays (verified by timing and call counts).
**Validates: Requirements 10.1**

**Property 31: Error reporting completeness**
*For any* system error (failed retries, timeouts, invalid input), the system should both log the error to audit logs and return a user-friendly error message.
**Validates: Requirements 10.2, 10.5, 10.6**

**Property 32: Rate limit handling**
*For any* GitHub API rate limit error, the system should queue the request and return a notification indicating the delay.
**Validates: Requirements 10.3**

**Property 33: Invalid input error handling**
*For any* invalid code input to the visualizer, the system should return a descriptive error without throwing exceptions.
**Validates: Requirements 10.4**

**Property 34: Lambda execution logging**
*For any* Lambda function execution, metrics (duration, memory, status) should be logged to CloudWatch.
**Validates: Requirements 7.5**


## Error Handling

### Error Categories

**1. External Service Failures**
- **Bedrock API errors**: Retry with exponential backoff (3 attempts), then return user-friendly error
- **GitHub API errors**: Handle rate limits with queueing, authentication errors with clear messages
- **OpenSearch failures**: Retry transient errors, fallback to degraded mode for search

**2. Input Validation Errors**
- **Invalid repository URLs**: Return immediate error with format guidance
- **Malformed code**: Return descriptive parsing error with line number
- **Oversized inputs**: Return error indicating size limits (10K lines for visualization, 500 lines for explanation)

**3. Authentication and Authorization Errors**
- **Missing credentials**: Return 401 with authentication instructions
- **Insufficient permissions**: Return 403 with specific permission requirements
- **Expired tokens**: Return 401 with token refresh instructions

**4. Resource Exhaustion**
- **Lambda timeouts**: Log error, return timeout message, suggest breaking into smaller requests
- **Memory limits**: Log error, return resource limit message
- **Storage limits**: Return quota exceeded error with cleanup suggestions

### Error Response Format

All errors follow a consistent structure:

```typescript
interface ErrorResponse {
  error: {
    code: string              // Machine-readable error code
    message: string           // User-friendly error message
    details?: string          // Technical details for debugging
    retryable: boolean        // Whether the client should retry
    suggestedAction?: string  // What the user should do
  }
  requestId: string           // For support and debugging
  timestamp: string
}
```

### Logging Strategy

- **Error logs**: All errors logged to CloudWatch with full context
- **Audit logs**: Security events (auth failures, permission denials) logged to dedicated audit stream
- **Performance logs**: Latency metrics for each service call
- **Correlation IDs**: All logs include request ID for tracing across services


## Testing Strategy

### Dual Testing Approach

Project Vidya employs both unit testing and property-based testing to ensure comprehensive correctness:

- **Unit tests**: Verify specific examples, edge cases, and integration points
- **Property tests**: Verify universal properties across randomized inputs

Both approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide input space.

### Property-Based Testing

**Framework**: We will use **fast-check** for TypeScript/JavaScript Lambda functions.

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test references its design document property
- Tag format: `// Feature: project-vidya, Property {number}: {property_text}`

**Example Property Test**:
```typescript
// Feature: project-vidya, Property 11: Mermaid syntax validity
test('generated Mermaid syntax is always valid', () => {
  fc.assert(
    fc.asyncProperty(
      arbitraryCodeFile(),
      async (codeFile) => {
        const result = await visualizer.generateDiagram({
          code: codeFile.content,
          language: codeFile.language,
          diagramType: 'class'
        });
        
        // Validate Mermaid syntax
        const isValid = await mermaidValidator.validate(result.mermaidSyntax);
        expect(isValid).toBe(true);
      }
    ),
    { numRuns: 100 }
  );
});
```

**Generators**:
- `arbitraryCodeFile()`: Generates random valid code in supported languages
- `arbitraryQuery()`: Generates random natural language queries
- `arbitraryRepository()`: Generates random repository structures
- `arbitraryUser()`: Generates random user profiles with personas

### Unit Testing

**Framework**: Jest for TypeScript/JavaScript

**Focus Areas**:
- Edge cases: Empty inputs, maximum size inputs, special characters
- Integration points: API Gateway → Lambda, Lambda → Bedrock, Lambda → OpenSearch
- Error conditions: Service failures, invalid inputs, authentication failures
- Specific examples: Known complex code patterns, specific query types

**Example Unit Test**:
```typescript
describe('RAG Engine', () => {
  test('returns empty results message when no documentation matches', async () => {
    const query = 'nonexistent feature xyz';
    const result = await ragEngine.query({
      query,
      repositoryId: 'test-repo',
      userId: 'test-user',
      language: 'en'
    });
    
    expect(result.answer).toContain('no matching information');
    expect(result.sources).toHaveLength(0);
  });
  
  test('handles Hindi queries correctly', async () => {
    const query = 'यह कोड क्या करता है?';
    const result = await ragEngine.query({
      query,
      repositoryId: 'test-repo',
      userId: 'test-user',
      language: 'hi'
    });
    
    expect(result.answer).toBeTruthy();
    expect(detectLanguage(result.answer)).toBe('hi');
  });
});
```

### Integration Testing

**Approach**: End-to-end tests using AWS SAM Local or LocalStack

**Test Scenarios**:
1. Complete indexing flow: GitHub → Lambda → OpenSearch → S3
2. Complete query flow: API Gateway → Auth → RAG Engine → Bedrock → Response
3. Complete visualization flow: Code input → Parser → Bedrock → Mermaid output
4. Amazon Q integration: Command → API → Lambda → Response → IDE display

### Performance Testing

**Load Testing**: Use Artillery or k6 to simulate concurrent users
- Target: 100 concurrent users
- Success criteria: 95th percentile latency < 5 seconds
- Test scenarios: Query, indexing, visualization

**Stress Testing**: Gradually increase load to find breaking points
- Identify Lambda scaling limits
- Identify OpenSearch query throughput limits
- Identify Bedrock API rate limits

### Security Testing

**Authentication Testing**:
- Test with invalid tokens
- Test with expired tokens
- Test with tokens lacking required permissions

**Authorization Testing**:
- Test cross-user data access attempts
- Test private repository access without permissions
- Test data isolation between users

**Input Validation Testing**:
- Test with malicious code inputs (code injection attempts)
- Test with oversized inputs
- Test with special characters and encoding issues

### Continuous Testing

**CI/CD Integration**:
- All tests run on every pull request
- Property tests run with 100 iterations in CI
- Integration tests run against staging environment
- Performance tests run nightly

**Test Coverage Goals**:
- Unit test coverage: > 80% for business logic
- Property test coverage: All 34 correctness properties implemented
- Integration test coverage: All critical user flows
