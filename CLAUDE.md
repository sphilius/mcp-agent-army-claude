# CLAUDE.md - AI Assistant Guide for MCP Agent Army Claude

**Version:** 1.0.0
**Last Updated:** 2025-11-17
**Purpose:** Guide for AI assistants (Claude and others) working on this codebase

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflow](#development-workflow)
4. [Key Conventions](#key-conventions)
5. [Common Tasks](#common-tasks)
6. [Troubleshooting](#troubleshooting)
7. [Best Practices](#best-practices)

---

## Project Overview

### What is MCP Agent Army Claude?

This project creates a **multi-agent orchestration system** that enables multiple Claude AI agents to work together on complex tasks using the Model Context Protocol (MCP) for tool integration.

### Core Concepts

- **Agent**: An individual Claude instance with specific tools and capabilities
- **Army**: A coordinated group of agents working on related tasks
- **MCP**: Model Context Protocol - enables agents to access external tools and data
- **Orchestrator**: The system that coordinates agent activities
- **Task**: A unit of work assigned to one or more agents

### Project Status

**Current State**: Empty repository, initial setup phase
**See**: [UPDATES.md](./UPDATES.md) for detailed status report

---

## Codebase Structure

### Planned Directory Layout

```
mcp-agent-army-claude/
├── src/                          # Source code
│   ├── agents/                   # Agent implementations
│   │   ├── base-agent.ts        # Base agent class/interface
│   │   ├── specialized-agents/  # Domain-specific agents
│   │   └── agent-factory.ts     # Agent creation logic
│   │
│   ├── orchestrator/            # Agent coordination
│   │   ├── army-controller.ts   # Main orchestration logic
│   │   ├── task-queue.ts        # Task distribution
│   │   ├── result-aggregator.ts # Collect and combine results
│   │   └── scheduler.ts         # Agent scheduling
│   │
│   ├── mcp/                     # MCP integration
│   │   ├── client.ts            # MCP client implementation
│   │   ├── server-manager.ts    # MCP server lifecycle
│   │   ├── tool-registry.ts     # Available tools catalog
│   │   └── protocols/           # MCP protocol implementations
│   │
│   ├── tools/                   # Tool wrappers and utilities
│   │   ├── filesystem/          # File operations
│   │   ├── network/             # HTTP, APIs
│   │   ├── database/            # Data access
│   │   └── custom/              # Custom tool implementations
│   │
│   ├── types/                   # TypeScript type definitions
│   │   ├── agent.types.ts       # Agent interfaces
│   │   ├── task.types.ts        # Task definitions
│   │   ├── mcp.types.ts         # MCP-related types
│   │   └── index.ts             # Type exports
│   │
│   ├── utils/                   # Helper functions
│   │   ├── logger.ts            # Logging utilities
│   │   ├── config.ts            # Configuration management
│   │   ├── errors.ts            # Error handling
│   │   └── validation.ts        # Input validation
│   │
│   ├── cli/                     # Command-line interface
│   │   ├── commands/            # CLI commands
│   │   └── index.ts             # CLI entry point
│   │
│   └── index.ts                 # Main entry point
│
├── tests/                       # Test files
│   ├── unit/                    # Unit tests
│   │   ├── agents/
│   │   ├── orchestrator/
│   │   └── tools/
│   ├── integration/             # Integration tests
│   │   ├── agent-coordination/
│   │   └── mcp-integration/
│   └── e2e/                     # End-to-end tests
│       └── scenarios/
│
├── examples/                    # Example usage
│   ├── basic-agent/             # Single agent example
│   ├── multi-agent-research/    # Research use case
│   ├── parallel-processing/     # Parallel tasks
│   └── specialized-army/        # Domain-specific agents
│
├── docs/                        # Documentation
│   ├── architecture/            # Architecture decisions
│   ├── api/                     # API documentation
│   ├── guides/                  # How-to guides
│   └── tutorials/               # Step-by-step tutorials
│
├── scripts/                     # Build and utility scripts
│   ├── build.sh
│   ├── test.sh
│   ├── dev.sh
│   └── deploy.sh
│
├── .github/                     # GitHub configuration
│   ├── workflows/               # CI/CD pipelines
│   │   ├── test.yml
│   │   ├── build.yml
│   │   └── release.yml
│   └── ISSUE_TEMPLATE/
│
├── config/                      # Configuration files
│   ├── default.json
│   ├── development.json
│   ├── production.json
│   └── test.json
│
├── .vscode/                     # VS Code settings
│   ├── settings.json
│   ├── launch.json
│   └── extensions.json
│
├── package.json                 # Node.js dependencies
├── tsconfig.json                # TypeScript configuration
├── .eslintrc.js                 # ESLint rules
├── .prettierrc                  # Prettier formatting
├── .gitignore                   # Git ignore rules
├── .env.example                 # Environment variables template
├── README.md                    # Project readme
├── CLAUDE.md                    # This file
├── UPDATES.md                   # Status report
├── LICENSE                      # License file
└── CHANGELOG.md                 # Version history
```

### File Naming Conventions

- **TypeScript/JavaScript**: `kebab-case.ts` (e.g., `agent-factory.ts`)
- **Classes**: `PascalCase` (e.g., `class AgentFactory`)
- **Interfaces**: `PascalCase` with `I` prefix optional (e.g., `interface Agent` or `IAgent`)
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `const MAX_AGENTS = 10`)
- **Functions**: `camelCase` (e.g., `function createAgent()`)
- **Test files**: `*.test.ts` or `*.spec.ts`

---

## Development Workflow

### Setting Up Development Environment

```bash
# Clone repository
git clone <repository-url>
cd mcp-agent-army-claude

# Install dependencies
npm install

# Copy environment template
cp .env.example .env

# Edit .env with your API keys
# ANTHROPIC_API_KEY=your_key_here

# Run tests
npm test

# Start development mode
npm run dev
```

### Branch Strategy

- **main**: Production-ready code
- **develop**: Integration branch for features
- **claude/***: AI assistant working branches (auto-created)
- **feature/***: New feature development
- **bugfix/***: Bug fixes
- **hotfix/***: Critical production fixes

### Git Workflow for AI Assistants

1. **Always work on designated branch**: Use the branch specified in task instructions
2. **Commit frequently**: Small, focused commits with clear messages
3. **Push when complete**: Use `git push -u origin <branch-name>`
4. **Follow commit conventions**: See [Commit Message Format](#commit-message-format)

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Examples:**
```
feat(orchestrator): add task priority queue

Implements priority-based task scheduling for agents.
Tasks with higher priority are processed first.

Closes #123
```

```
fix(mcp): handle connection timeout gracefully

Added retry logic with exponential backoff when MCP
server connection times out.
```

---

## Key Conventions

### TypeScript Conventions

#### Type Definitions

```typescript
// Define interfaces for data structures
interface Agent {
  id: string;
  name: string;
  capabilities: string[];
  status: AgentStatus;
}

// Use enums for fixed sets of values
enum AgentStatus {
  IDLE = 'idle',
  BUSY = 'busy',
  ERROR = 'error',
  OFFLINE = 'offline'
}

// Use type aliases for unions and complex types
type TaskResult = SuccessResult | ErrorResult | PendingResult;

// Generic types for reusable code
interface TaskQueue<T> {
  enqueue(item: T): void;
  dequeue(): T | undefined;
  size(): number;
}
```

#### Error Handling

```typescript
// Use custom error classes
class AgentError extends Error {
  constructor(
    message: string,
    public agentId: string,
    public code: string
  ) {
    super(message);
    this.name = 'AgentError';
  }
}

// Always handle async errors
async function executeTask(task: Task): Promise<TaskResult> {
  try {
    const result = await agent.execute(task);
    return result;
  } catch (error) {
    logger.error('Task execution failed', { task, error });
    throw new AgentError(
      'Task execution failed',
      agent.id,
      'EXECUTION_ERROR'
    );
  }
}

// Use Result type for operations that may fail
type Result<T, E = Error> =
  | { success: true; value: T }
  | { success: false; error: E };
```

#### Async/Await Best Practices

```typescript
// Use Promise.all for parallel operations
const results = await Promise.all([
  agent1.execute(task1),
  agent2.execute(task2),
  agent3.execute(task3)
]);

// Use Promise.allSettled when some may fail
const results = await Promise.allSettled([
  agent1.execute(task1),
  agent2.execute(task2)
]);

// Handle timeouts
const result = await Promise.race([
  agent.execute(task),
  timeout(5000) // 5 second timeout
]);
```

### Logging Standards

```typescript
// Use structured logging
logger.info('Agent started', {
  agentId: agent.id,
  capabilities: agent.capabilities,
  timestamp: Date.now()
});

// Log levels
logger.debug('Detailed debug information');
logger.info('General information');
logger.warn('Warning messages');
logger.error('Error messages', { error, context });

// Avoid logging sensitive data
// ❌ Bad
logger.info('API Key:', apiKey);

// ✅ Good
logger.info('API Key configured', {
  keyPrefix: apiKey.substring(0, 4) + '...'
});
```

### Configuration Management

```typescript
// Use environment variables for secrets
const config = {
  anthropicApiKey: process.env.ANTHROPIC_API_KEY!,
  maxAgents: parseInt(process.env.MAX_AGENTS || '5'),
  logLevel: process.env.LOG_LEVEL || 'info'
};

// Validate configuration on startup
function validateConfig(config: Config): void {
  if (!config.anthropicApiKey) {
    throw new Error('ANTHROPIC_API_KEY is required');
  }
  if (config.maxAgents < 1 || config.maxAgents > 100) {
    throw new Error('MAX_AGENTS must be between 1 and 100');
  }
}
```

### Testing Conventions

```typescript
// Unit test structure
describe('AgentFactory', () => {
  describe('createAgent', () => {
    it('should create an agent with specified capabilities', () => {
      const agent = factory.createAgent({
        capabilities: ['search', 'analyze']
      });

      expect(agent).toBeDefined();
      expect(agent.capabilities).toEqual(['search', 'analyze']);
    });

    it('should throw error for invalid capabilities', () => {
      expect(() => {
        factory.createAgent({ capabilities: [] });
      }).toThrow('At least one capability required');
    });
  });
});

// Integration test example
describe('Agent Coordination', () => {
  it('should distribute tasks across multiple agents', async () => {
    const orchestrator = new Orchestrator();
    const tasks = createTestTasks(10);

    const results = await orchestrator.executeAll(tasks);

    expect(results).toHaveLength(10);
    expect(results.every(r => r.success)).toBe(true);
  });
});
```

---

## Common Tasks

### Adding a New Agent Type

1. Create agent class in `src/agents/specialized-agents/`
2. Extend `BaseAgent` class
3. Implement required methods
4. Register in agent factory
5. Add tests in `tests/unit/agents/`
6. Update documentation

Example:
```typescript
// src/agents/specialized-agents/research-agent.ts
import { BaseAgent } from '../base-agent';

export class ResearchAgent extends BaseAgent {
  constructor(config: AgentConfig) {
    super({
      ...config,
      capabilities: ['search', 'analyze', 'summarize']
    });
  }

  async executeTask(task: Task): Promise<TaskResult> {
    // Implementation
  }
}
```

### Integrating a New MCP Tool

1. Create tool wrapper in `src/tools/`
2. Define tool interface
3. Implement MCP protocol handlers
4. Register in tool registry
5. Add error handling and validation
6. Write tests
7. Add usage examples

### Running Tests

```bash
# All tests
npm test

# Unit tests only
npm run test:unit

# Integration tests
npm run test:integration

# E2E tests
npm run test:e2e

# With coverage
npm run test:coverage

# Watch mode
npm run test:watch
```

### Building the Project

```bash
# Development build
npm run build:dev

# Production build
npm run build

# Clean and rebuild
npm run clean && npm run build
```

### Debugging

```typescript
// Use debug module
import debug from 'debug';
const log = debug('army:orchestrator');

log('Task assigned to agent %s', agentId);

// VS Code debugging
// Set breakpoints and use F5 to start debugging
// See .vscode/launch.json for configurations
```

---

## Troubleshooting

### Common Issues

#### Agent Creation Fails

**Problem**: `AgentError: Failed to initialize agent`

**Solutions**:
1. Check ANTHROPIC_API_KEY is set correctly
2. Verify network connectivity
3. Check API rate limits
4. Review agent configuration

#### MCP Connection Timeout

**Problem**: `MCPError: Connection timeout`

**Solutions**:
1. Verify MCP server is running
2. Check firewall settings
3. Increase timeout value
4. Review MCP server logs

#### Task Queue Overflow

**Problem**: `QueueError: Task queue full`

**Solutions**:
1. Increase MAX_QUEUE_SIZE
2. Add more agents
3. Implement task priority
4. Check for stuck agents

### Debugging Checklist

- [ ] Check environment variables (.env file)
- [ ] Verify API keys are valid
- [ ] Review logs for error messages
- [ ] Check agent status
- [ ] Verify network connectivity
- [ ] Check resource limits (memory, CPU)
- [ ] Review recent code changes
- [ ] Check dependencies are up to date

---

## Best Practices

### For AI Assistants Working on This Codebase

#### 1. Always Read Context First

Before making changes:
- Read UPDATES.md for current status
- Review related files
- Check existing tests
- Look for similar implementations

#### 2. Maintain Code Quality

- Follow TypeScript best practices
- Write tests for new code
- Update documentation
- Run linter before committing
- Keep functions small and focused

#### 3. Communication

- Write clear commit messages
- Comment complex logic
- Update UPDATES.md when making significant changes
- Document breaking changes

#### 4. Error Handling

- Always handle errors gracefully
- Provide helpful error messages
- Log errors with context
- Never swallow errors silently

#### 5. Performance Considerations

- Avoid blocking operations
- Use parallel processing when possible
- Implement caching where appropriate
- Monitor resource usage
- Set reasonable timeouts

#### 6. Security

- Never commit secrets or API keys
- Validate all external inputs
- Sanitize user-provided data
- Use secure communication protocols
- Follow principle of least privilege

### Code Review Checklist

Before submitting changes:

- [ ] Code follows project conventions
- [ ] All tests pass
- [ ] New tests added for new features
- [ ] Documentation updated
- [ ] No console.log() statements
- [ ] Error handling implemented
- [ ] TypeScript types defined
- [ ] No linting errors
- [ ] Commit messages follow convention
- [ ] UPDATES.md updated if needed

---

## Advanced Topics

### Scaling Agent Armies

When scaling beyond 10 agents:
- Implement agent pooling
- Add load balancing
- Consider distributed architecture
- Monitor resource usage carefully
- Implement circuit breakers

### Custom MCP Servers

To create custom MCP servers:
1. Follow MCP specification
2. Implement required endpoints
3. Add authentication
4. Handle errors properly
5. Write comprehensive tests

### Agent Specialization

Create specialized agents for:
- Code analysis
- Research and summarization
- Data processing
- API integration
- Testing and validation

---

## Resources

### Essential Documentation

- [MCP Specification](https://modelcontextprotocol.io/)
- [Claude API Docs](https://docs.anthropic.com/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

### Useful Tools

- **VS Code**: Recommended IDE
- **Postman**: API testing
- **Docker**: Containerization
- **GitHub Actions**: CI/CD
- **Sentry**: Error tracking

### Community

- Project Issues: GitHub Issues
- Discussions: GitHub Discussions
- Discord: [Anthropic Discord]

---

## Glossary

- **Agent**: Individual Claude instance
- **Army**: Group of coordinated agents
- **MCP**: Model Context Protocol
- **Orchestrator**: System coordinating agents
- **Task**: Unit of work for agents
- **Tool**: External capability accessible via MCP
- **Queue**: Task distribution mechanism

---

## Version History

### 1.0.0 (2025-11-17)
- Initial CLAUDE.md creation
- Basic project structure defined
- Development workflow established
- Key conventions documented

---

## Questions?

If you're an AI assistant working on this codebase and encounter issues:

1. Check this file for guidance
2. Review UPDATES.md for current status
3. Search existing issues
4. Review similar code in the codebase
5. Ask the human developer for clarification

---

*This document is a living guide. Update it as the project evolves and new patterns emerge.*
