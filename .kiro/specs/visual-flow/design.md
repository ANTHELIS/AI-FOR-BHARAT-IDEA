# Design Document: VisualFlow - The Agentic Code Cartographer

## Overview

VisualFlow is a web-based application that transforms GitHub repositories into interactive architectural diagrams, addressing the "Reading Bottleneck" problem faced by junior developers and CS students. The system combines static code analysis, AI-powered insights, and interactive visualization to create an intuitive code exploration experience.

The architecture follows a modular design with clear separation between code analysis, visualization rendering, AI processing, and user interface components. The system leverages modern web technologies including Tree-sitter for parsing, D3.js/Cytoscape.js for visualization, and large language models for contextual Q&A.

## Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React UI Components]
        VIZ[Visualization Engine]
        AI_UI[AI Chat Interface]
    end
    
    subgraph "API Layer"
        API[REST API Gateway]
        AUTH[Authentication Service]
        RATE[Rate Limiting]
    end
    
    subgraph "Core Services"
        REPO[Repository Service]
        PARSER[Code Analysis Engine]
        GRAPH[Graph Generator]
        AI[AI Service]
        DOC[Documentation Generator]
    end
    
    subgraph "Data Layer"
        CACHE[Redis Cache]
        DB[PostgreSQL Database]
        FILES[File Storage]
    end
    
    subgraph "External Services"
        GITHUB[GitHub API]
        LLM[LLM Provider]
    end
    
    UI --> API
    VIZ --> API
    AI_UI --> API
    
    API --> AUTH
    API --> RATE
    API --> REPO
    API --> PARSER
    API --> GRAPH
    API --> AI
    API --> DOC
    
    REPO --> GITHUB
    REPO --> CACHE
    PARSER --> FILES
    GRAPH --> DB
    AI --> LLM
    AI --> CACHE
    DOC --> FILES
```

## Components and Interfaces

### Repository Service
**Purpose**: Handles GitHub repository access, cloning, and file management.

**Key Methods**:
- `fetchRepository(url: string): Promise<Repository>`
- `getFileTree(repoId: string): Promise<FileNode[]>`
- `getFileContent(repoId: string, path: string): Promise<string>`
- `validateRepositoryUrl(url: string): Promise<ValidationResult>`
- `authenticatePrivateAccess(token: string): Promise<AuthResult>`

**Dependencies**: GitHub API, File Storage, Cache

**Design Rationale**: The Repository Service acts as the primary gateway to GitHub, handling both public and private repository access. URL validation is performed upfront to provide immediate feedback to users, while authentication is handled seamlessly through GitHub OAuth for private repositories. Caching is implemented at this layer to avoid redundant API calls and improve performance for frequently accessed repositories.

### Code Analysis Engine
**Purpose**: Parses source code and extracts architectural relationships using Tree-sitter.

**Key Methods**:
- `analyzeRepository(repository: Repository): Promise<AnalysisResult>`
- `parseFile(content: string, language: string): Promise<AST>`
- `extractRelationships(ast: AST): Promise<Relationship[]>`
- `detectLanguages(fileTree: FileNode[]): Promise<string[]>`
- `validateLanguageSupport(languages: string[]): Promise<SupportStatus>`

**Technology Stack**: Tree-sitter for parsing, language-specific grammars for Python, JavaScript, TypeScript, Java, Go, Rust, C++.

**Analysis Capabilities**:
- Function/method definitions and calls
- Class hierarchies and inheritance
- Module imports and dependencies
- Data flow relationships
- Control flow structures

**Design Rationale**: The Code Analysis Engine uses Tree-sitter for robust, language-agnostic parsing that can handle malformed code gracefully. Language detection is performed automatically based on file extensions and content analysis, with explicit validation to inform users about unsupported languages. The engine supports graceful degradation, continuing analysis with available results even when some files fail to parse.

### Graph Generator
**Purpose**: Converts analysis results into interactive diagram data structures.

**Key Methods**:
- `generateSequenceDiagram(analysis: AnalysisResult): Promise<DiagramData>`
- `generateFlowchart(analysis: AnalysisResult): Promise<DiagramData>`
- `generateClassDiagram(analysis: AnalysisResult): Promise<DiagramData>`
- `generateDependencyGraph(analysis: AnalysisResult): Promise<DiagramData>`
- `applyLanguageSpecificSymbols(diagram: DiagramData, language: string): Promise<DiagramData>`

**Diagram Types**:
- **Sequence Diagrams**: Show interaction flows between components
- **Flowcharts**: Display control flow and decision points
- **Class Diagrams**: Represent object-oriented relationships
- **Dependency Graphs**: Show module and package dependencies

**Design Rationale**: The Graph Generator creates language-appropriate visual representations by applying specific symbols and conventions based on the detected programming languages. This ensures that diagrams are intuitive for developers familiar with each language's ecosystem and conventions.

### Visualization Engine
**Purpose**: Renders interactive diagrams with zoom, pan, and contextual navigation.

**Technology Stack**: 
- **D3.js**: For custom, highly interactive visualizations
- **Cytoscape.js**: For complex network graphs
- **Mermaid.js**: For standard diagram types with text-based definitions

**Key Features**:
- Multi-level zoom with contextual detail
- Smooth transitions between diagram levels
- Interactive node selection and highlighting
- Breadcrumb navigation for deep exploration
- Responsive layout for different screen sizes
- Context preservation during navigation
- Visual styling consistency across zoom levels

**Design Rationale**: The Visualization Engine prioritizes user experience by maintaining context during navigation operations. The breadcrumb system ensures users never lose their place in complex diagrams, while smooth transitions and consistent styling provide a polished, professional interface. Responsive design ensures accessibility across devices.

### AI Service
**Purpose**: Provides contextual Q&A about code architecture and generates explanations.

**Key Methods**:
- `answerQuestion(question: string, context: DiagramContext): Promise<AIResponse>`
- `generateExplanation(node: DiagramNode): Promise<string>`
- `highlightRelevantNodes(question: string, diagram: DiagramData): Promise<NodeHighlight[]>`
- `maintainConversationContext(history: ChatMessage[]): Promise<ContextState>`
- `handleUnanswerable(question: string, limitations: string[]): Promise<ErrorResponse>`

**AI Capabilities**:
- Context-aware question answering
- Visual highlighting of relevant diagram elements
- Code explanation generation
- Architecture pattern recognition
- Best practice recommendations
- Conversation context maintenance
- Clear limitation communication

**Design Rationale**: The AI Service is designed to provide both textual and visual responses, creating a dual-mode interaction that leverages the visual nature of the application. Conversation context is maintained to enable follow-up questions, while clear limitation communication ensures users understand when questions cannot be answered from available analysis data.

### Documentation Generator
**Purpose**: Creates comprehensive documentation from visual maps and analysis results.

**Key Methods**:
- `generateMarkdown(analysis: AnalysisResult, diagrams: DiagramData[]): Promise<string>`
- `generateHTML(analysis: AnalysisResult, diagrams: DiagramData[]): Promise<string>`
- `generatePDF(analysis: AnalysisResult, diagrams: DiagramData[]): Promise<Buffer>`
- `includeMetadata(document: Document, metadata: DocumentMetadata): Promise<Document>`
- `embedVisualElements(document: Document, diagrams: DiagramData[]): Promise<Document>`

**Output Formats**:
- **Markdown**: For GitHub README and wiki integration
- **HTML**: For web-based documentation sites
- **PDF**: For offline documentation and reports

**Design Rationale**: The Documentation Generator ensures that all generated documentation includes comprehensive metadata (generation timestamps, repository information, analysis details) and properly embedded visual elements. This creates self-contained documentation that maintains its value over time and provides complete context for future reference.

## Data Models

### Repository Model
```typescript
interface Repository {
  id: string;
  url: string;
  name: string;
  owner: string;
  branch: string;
  languages: string[];
  fileCount: number;
  analysisStatus: 'pending' | 'processing' | 'completed' | 'failed';
  createdAt: Date;
  updatedAt: Date;
}
```

### Analysis Result Model
```typescript
interface AnalysisResult {
  repositoryId: string;
  files: AnalyzedFile[];
  relationships: Relationship[];
  components: Component[];
  metrics: CodeMetrics;
  generatedAt: Date;
}

interface AnalyzedFile {
  path: string;
  language: string;
  functions: FunctionDefinition[];
  classes: ClassDefinition[];
  imports: ImportStatement[];
  exports: ExportStatement[];
}

interface Relationship {
  type: 'calls' | 'imports' | 'extends' | 'implements' | 'uses';
  source: ComponentReference;
  target: ComponentReference;
  strength: number;
}
```

### Diagram Data Model
```typescript
interface DiagramData {
  type: 'sequence' | 'flowchart' | 'class' | 'dependency';
  nodes: DiagramNode[];
  edges: DiagramEdge[];
  layout: LayoutConfig;
  metadata: DiagramMetadata;
}

interface DiagramNode {
  id: string;
  label: string;
  type: string;
  position: { x: number; y: number };
  size: { width: number; height: number };
  data: any;
  children?: DiagramNode[];
}
```

### AI Context Model
```typescript
interface DiagramContext {
  currentDiagram: DiagramData;
  selectedNodes: string[];
  analysisResult: AnalysisResult;
  conversationHistory: ChatMessage[];
}

interface AIResponse {
  answer: string;
  highlightedNodes: string[];
  suggestedActions: string[];
  confidence: number;
}
```

### Performance and Progress Models
```typescript
interface ProgressIndicator {
  repositoryId: string;
  currentStep: 'fetching' | 'parsing' | 'analyzing' | 'generating' | 'complete';
  progress: number; // 0-100
  estimatedTimeRemaining: number; // milliseconds
  filesProcessed: number;
  totalFiles: number;
  startTime: Date;
}

interface CacheEntry {
  key: string;
  data: any;
  createdAt: Date;
  accessCount: number;
  lastAccessed: Date;
  expiresAt: Date;
}

interface PerformanceMetrics {
  analysisTime: number;
  renderTime: number;
  cacheHitRate: number;
  memoryUsage: number;
  repositorySize: number;
}
```

**Design Rationale**: Performance models enable real-time progress tracking and intelligent caching decisions. The progress indicator provides users with clear feedback during long-running operations, while cache entries include metadata for intelligent eviction policies. Performance metrics support system monitoring and optimization decisions.

## Security and Privacy Design

### Authentication and Authorization
**Design Approach**: The system implements OAuth 2.0 integration with GitHub for secure access to private repositories. Authentication tokens are stored using secure, encrypted storage with automatic expiration and refresh mechanisms.

**Key Components**:
- **GitHub OAuth Integration**: Seamless authentication flow for private repository access
- **Token Management**: Secure storage and automatic refresh of authentication tokens
- **Session Management**: Stateless JWT-based sessions with appropriate expiration policies
- **Role-Based Access**: Different access levels for different user types and repository permissions

### Data Processing and Storage
**Design Approach**: Repository data is processed in secure, isolated environments with strict data retention policies. Analysis results are cached with user consent and can be completely deleted upon request.

**Key Components**:
- **Isolated Processing**: Code analysis occurs in sandboxed environments
- **Data Retention Policies**: Configurable retention periods with automatic cleanup
- **User Data Control**: Complete data deletion capabilities upon user request
- **Audit Logging**: Comprehensive logging for security compliance and monitoring

**Design Rationale**: Security and privacy are built into the system architecture from the ground up, ensuring that sensitive code remains protected while enabling the collaborative benefits of shared analysis results for public repositories.

## Performance and Scalability Design

### Intelligent Caching Strategy
**Design Approach**: Multi-layered caching system that optimizes for both individual user experience and system-wide efficiency.

**Key Components**:
- **Repository-Level Caching**: Complete analysis results cached and shared across users for public repositories
- **Component-Level Caching**: Individual diagram components cached for faster rendering
- **User Session Caching**: Temporary caching of user-specific navigation state and preferences
- **Intelligent Eviction**: LRU-based eviction with popularity weighting for optimal cache utilization

### Progress Tracking and Feedback
**Design Approach**: Real-time progress indicators with intelligent time estimation based on repository characteristics and historical performance data.

**Key Components**:
- **Multi-Stage Progress**: Granular progress tracking across fetching, parsing, analysis, and rendering stages
- **Adaptive Time Estimation**: Machine learning-based time estimation that improves with usage
- **Selective Analysis Options**: Fallback options for oversized repositories (directory-based, language-based filtering)
- **Performance Monitoring**: Real-time system health monitoring with automatic scaling triggers

**Design Rationale**: Performance design prioritizes user experience through transparent progress communication while maintaining system efficiency through intelligent resource management and caching strategies.

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Repository-to-Diagram Pipeline Completeness
*For any* valid GitHub repository URL, the complete pipeline from repository fetching through code analysis to diagram generation should produce interactive diagrams without data loss, where each step preserves the architectural information from the previous step.
**Validates: Requirements 1.1, 1.2, 1.3, 1.4**

### Property 2: Error Handling Consistency  
*For any* invalid or inaccessible input (repository URLs, malformed questions, unsupported languages), the system should return descriptive error messages that clearly indicate the limitation and provide actionable guidance.
**Validates: Requirements 1.5, 3.4, 5.4**

### Property 3: Navigation State Preservation
*For any* sequence of diagram navigation operations (zoom in, zoom out, node selection), the system should maintain consistent state where users can always return to previous views and breadcrumb trails accurately reflect the navigation path.
**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5**

### Property 4: AI Response Completeness
*For any* architecture-related question asked within a diagram context, the AI assistant should provide both textual explanations and visual highlighting of relevant diagram elements, maintaining conversation context across related questions.
**Validates: Requirements 3.1, 3.2, 3.3, 3.5**

### Property 5: Documentation Generation Consistency
*For any* architectural analysis result, the documentation generator should produce structured output in all supported formats (Markdown, HTML, PDF) that includes both visual diagrams and textual descriptions with complete metadata.
**Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5**

### Property 6: Multi-Language Analysis Completeness
*For any* repository containing multiple programming languages, the code parser should detect all languages, apply appropriate analysis techniques for each, and generate diagrams using language-appropriate symbols and conventions.
**Validates: Requirements 5.1, 5.2, 5.3, 5.5**

### Property 7: Performance and Scalability Compliance
*For any* repository analysis operation, the system should complete analysis within specified time limits (2 minutes for repositories under 1000 files), provide accurate progress indicators with time estimates, and implement intelligent caching that prevents redundant analysis across users and sessions.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4, 6.5**

### Property 8: User Interface Completeness and Responsiveness
*For any* user interaction with the interface (URL input, diagram navigation, feature access), the system should provide immediate visual feedback, maintain responsive performance across different screen sizes and device types, and display user-friendly error messages with actionable guidance.
**Validates: Requirements 7.1, 7.2, 7.3, 7.4, 7.5**

### Property 9: Security and Privacy Compliance
*For any* repository processing operation, the system should enforce appropriate authentication for private repositories, process data in secure isolated environments, implement configurable data retention policies, provide complete data deletion capabilities, and use secure storage and transmission for authentication tokens.
**Validates: Requirements 8.1, 8.2, 8.3, 8.4, 8.5**

## Error Handling

### Repository Access Errors
- **Invalid URLs**: Return structured error with URL validation feedback
- **Private Repository Access**: Redirect to GitHub OAuth flow
- **Repository Not Found**: Provide clear 404 message with suggestions
- **Rate Limiting**: Implement exponential backoff with user notification

### Analysis Errors  
- **Unsupported Languages**: Graceful degradation with partial analysis
- **Large Repository Timeout**: Offer selective analysis options (directory-based, language-based filtering)
- **Memory Constraints**: Implement streaming analysis for large codebases
- **Parsing Failures**: Continue with available results, log specific failures
- **Performance Threshold Exceeded**: Provide options for selective analysis when 2-minute limit is approached

### Visualization Errors
- **Rendering Failures**: Fallback to simplified diagram representations
- **Browser Compatibility**: Progressive enhancement with feature detection
- **Performance Issues**: Implement level-of-detail rendering for large diagrams

### AI Service Errors
- **LLM Unavailable**: Provide cached responses or graceful degradation
- **Context Too Large**: Implement intelligent context truncation
- **Rate Limiting**: Queue requests with user notification

## Testing Strategy

### Dual Testing Approach
The testing strategy combines unit testing for specific examples and edge cases with property-based testing for universal correctness guarantees. This dual approach ensures both concrete functionality validation and comprehensive input coverage.

**Unit Testing Focus**:
- Specific repository examples (popular open-source projects)
- Edge cases (empty repositories, single-file projects, massive codebases)
- Integration points between services
- Error conditions and recovery scenarios
- UI component behavior and accessibility

**Property-Based Testing Focus**:
- Universal properties across all repository types and sizes
- Comprehensive input coverage through randomization
- State consistency across navigation sequences
- Data integrity through the analysis pipeline
- Performance characteristics under varying loads

### Property-Based Testing Configuration
- **Framework**: Use Hypothesis (Python) or fast-check (TypeScript) for property-based testing
- **Test Iterations**: Minimum 100 iterations per property test to ensure statistical confidence
- **Test Tagging**: Each property test must reference its design document property using the format:
  - **Feature: visual-flow, Property 1: Repository-to-Diagram Pipeline Completeness**
- **Data Generation**: Custom generators for:
  - Repository structures with varying languages and sizes
  - Code patterns and architectural relationships  
  - User interaction sequences
  - Question types and diagram contexts

### Integration Testing
- **End-to-End Workflows**: Complete user journeys from URL input to documentation export
- **Service Integration**: API contract testing between all service boundaries
- **Performance Testing**: Load testing with realistic repository sizes and user concurrency
- **Security Testing**: Authentication flows, data isolation, and privacy compliance

### Continuous Testing
- **Pre-commit Hooks**: Run fast unit tests and linting
- **CI Pipeline**: Full test suite including property tests on pull requests
- **Staging Environment**: Integration tests with real GitHub repositories
- **Production Monitoring**: Health checks and performance metrics