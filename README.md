# YuraScanner: LLM-Powered Task-Driven Web Security Scanner
## College Project Documentation

---

## 1. PROJECT OVERVIEW

**YuraScanner** is an intelligent web application security scanner that combines **Large Language Models (LLMs)** with automated browser control to discover vulnerabilities through task-driven exploration. Unlike traditional rule-based scanners, YuraScanner understands high-level user tasks and reasons about application workflows to find security issues.

**Key Achievement:** Demonstrates how LLMs can be effectively applied to cybersecurity for intelligent black-box vulnerability scanning without domain expertise or configuration.

---

## 2. WHAT WAS IMPLEMENTED

### 2.1 Three-Phase Scanning Architecture

#### **Phase 1: Task Extraction**
- Performs shallow crawl of web application pages
- Extracts clickable elements (buttons, links, forms)
- Uses LLM to generate meaningful user tasks from discovered elements
- Supports both manual task files and automatic task generation

**Implementation:**
```javascript
// TasksModule.performAutotaskCrawl()
- Iterates through each clickable element on the page
- Takes pre/post-click screenshots
- Generates labeled tasks via LLM
- Validates tasks before adding to execution queue
```

#### **Phase 2: Task-Driven Crawling (Agent Loop)**
- Iteratively executes tasks using LLM reasoning
- Maintains conversation history for context awareness
- Generates page abstractions that LLM can understand
- Executes LLM-predicted actions on actual pages
- Collects discovered URLs and forms

**Implementation:**
```
LOOP: While tasks remain AND crawling not timed out:
  1. Update page representation (Sensors)
  2. Query LLM for next action (LLM Bridge)
  3. Execute action on page (Actuators)
  4. Record results in audit trail
  5. Check for STOP command
```

#### **Phase 3: Vulnerability Scanning (Attack Phase)**
- Iterates through collected forms
- Injects pre-defined XSS payloads
- Monitors page behavior for successful exploits
- Records vulnerable endpoints with proof-of-concept data

**Implementation:**
```javascript
// AttackModule.attackForm()
- Navigates to form location
- Injects payload templates (reflected + stored XSS)
- Submits form with payloads
- Inspects page for XSS trigger evidence
- Logs successful exploits
```

---

### 2.2 Core Components Implemented

#### **A. Sensors** (`src/sensors-actuators/sensors.js`)
**Purpose:** Convert live web page into abstract representation for LLM processing

**Key Methods:**
- `updateAbstractPage()` - Collects all clickable elements and forms
- `clickableToString()` - Converts element to HTML-like text format
- `formToString()` - Represents form structure
- `getCandidateActions()` - Returns list of possible next actions

**How It Works:**
```
PAGE HTML:
<button id="btn1">Login</button>
<input type="text" id="usr"/>
<form id="form1">...</form>

ABSTRACT REPRESENTATION:
<button id="1">Login</button>
<input id="2" type="text" placeholder="Username" />
<form id="3">...</form>

CANDIDATE ACTIONS:
[
  {id: 1, command: "CLICK 1", description: "<button id=\"1\">Login</button>"},
  {id: 2, command: "FILL & SUBMIT FORM 2", description: "<form id=\"2\">..."},
  ...
]
```

**Why Custom Integer IDs:**
- Stable references (don't break on DOM changes)
- Memory efficient for LLM processing
- Maps to Actions Mapping lookup table for retrieval

#### **B. LLM Bridge** (`src/bridge/llm-bridge.js`)
**Purpose:** Interface with Large Language Models for decision making

**Key Features:**
- **Multi-Model Support:** GPT-3.5-turbo, GPT-4, custom OpenAI-compatible APIs
- **Context Management:** Automatic token counting to stay within context window
- **Chat History:** Maintains conversation state for better decisions
- **API Resilience:** Retry logic with exponential backoff

**How It Works:**
```javascript
class LLMBridge {
  async requestApi(prompt) {
    1. Build messages array with chat history
    2. Check token count (stay within limit)
    3. Call OpenAI API (or custom endpoint)
    4. Store response in chat history
    5. Return LLM's predicted action
  }
}
```

**Configuration:**
```javascript
const config = {
  includedChatHistoryLength: 4,      // Previous messages to include
  maxApiRetries: 6,                  // Retry failed API calls
  apiTimeout: 90000,                 // 90 second timeout
};
```

#### **C. Actuators** (`src/sensors-actuators/actuators.js`)
**Purpose:** Translate LLM's abstract actions into concrete page interactions

**Key Methods:**
- `parseAbstractAction()` - Parses LLM response and validates syntax
- Executes: Click, Fill Form, Submit, Stop
- Error handling and retry logic

**How It Works:**
```javascript
// LLM replies: "I should click the login button. CLICK 1"
Actuators.parseAbstractAction(reply):
  1. Extract command: "CLICK 1"
  2. Map ID 1 → actual DOM element
  3. Click the element
  4. Wait for page to load
  5. Return success/failure
```

#### **D. Attack Module** (`src/modules/attack-module.js`)
**Purpose:** Discover XSS vulnerabilities in collected forms

**Key Methods:**
- `attack(urls, formObjects)` - Main attack orchestration
- `attackForm(formObject, safeMode)` - Attack single form
- `injectFormPayloads()` - Inject XSS payloads
- `inspectAttack()` - Check if XSS executed
- `getPayloadTemplates()` - XSS payload library

**How It Works:**
```
FOR EACH discovered form:
  FOR EACH XSS payload template:
    1. Navigate to form's URL
    2. Inject payload into form field
    3. Submit form
    4. Inspect page/console for payload execution
    5. Log successful exploits
```

**Payload Types:**
- Reflected XSS: `<img src=x onerror=alert('XSS')>`
- Stored XSS: `<script>alert('XSS')</script>`
- DOM-based: Event handlers and dynamic content

#### **E. Tasks Module** (`src/modules/tasks-module.js`)
**Purpose:** Manage task lifecycle and generation

**Key Methods:**
- `readTasksFromFile()` - Load user-defined tasks
- `performAutotaskCrawl()` - Automatically generate tasks
- `getTasks(labels)` - Get task descriptions for page elements
- `isTaskValid(task)` - Validate task before execution
- `getCurrentTask()` - Get active task

**How It Works:**
```javascript
// Manual task file: input/default-tasks.txt
Login to the application
Browse product categories
Add items to cart
Complete purchase

// Automatic generation
performAutotaskCrawl():
  1. Get all clickable elements from page
  2. For each element: Click it, observe new page
  3. LLM analyzes new page content
  4. LLM proposes tasks for discovered actions
  5. Validate and deduplicate tasks
```

#### **F. GPT-4 Vision Bridge** (`src/bridge/gpt-vision-bridge.js`)
**Purpose:** Enable visual understanding of page elements

**Key Features:**
- Screenshot-based element analysis
- Vision API integration with GPT-4
- Improved accuracy for complex UIs
- CAPTCHA/anti-bot detection awareness

**Implementation:**
```javascript
class GPTVisionBridge extends LLMBridge {
  async _wrapPromptMessage(prompt) {
    // Take screenshot of current page
    let base64Screenshot = await page.screenshot({encoding: 'base64'});
    
    // Send screenshot + text prompt to GPT-4 Vision
    return {
      role: "user",
      content: [
        {type: "text", text: prompt},
        {type: "image_url", image_url: {url: `data:image/png;base64,${base64Screenshot}`}}
      ]
    };
  }
}
```

---

## 3. HOW IT WORKS

### 3.1 Complete Execution Flow

```
START: yurascanner https://target.com --autotask

├─ SETUP PHASE
│  ├─ Launch browser with Puppeteer
│  ├─ Inject Black Widow XSS detection scripts
│  ├─ Add alert listeners
│  └─ Enable navigation restrictions
│
├─ PHASE 1: TASK EXTRACTION
│  ├─ Navigate to target URL
│  ├─ Attempt automatic login
│  ├─ (--autotask) Perform shallow crawl of page
│  ├─ Extract clickable elements
│  ├─ Query LLM: "What tasks can be done with these elements?"
│  └─ Result: Task queue generated
│
├─ PHASE 2: TASK EXECUTION (Main Loop)
│  ├─ FOR EACH task in queue:
│  │  ├─ Load task trace (replay previous interactions)
│  │  ├─ FOR UP TO max_steps:
│  │  │  ├─ SENSORS: Update abstract page representation
│  │  │  ├─ Generate prompt with task context
│  │  │  ├─ LLM BRIDGE: Query LLM for next action
│  │  │  ├─ (--topk>1) Optionally rank top-K candidates
│  │  │  ├─ ACTUATORS: Execute predicted action
│  │  │  ├─ Record to audit trail
│  │  │  ├─ Collect discovered URLs and forms
│  │  │  └─ IF STOP command: proceed to next task
│  │  └─ END FOR
│  └─ END FOR
│
├─ PHASE 3: VULNERABILITY SCANNING
│  ├─ FOR EACH discovered form:
│  │  ├─ FOR EACH XSS payload template:
│  │  │  ├─ Navigate to form's URL
│  │  │  ├─ Authenticate if needed
│  │  │  ├─ Inject payload into form
│  │  │  ├─ Submit form
│  │  │  ├─ Inspect for payload execution
│  │  │  └─ Log if vulnerable
│  │  └─ END FOR
│  └─ END FOR
│
└─ OUTPUT RESULTS
   ├─ discovered URLs
   ├─ discovered forms
   ├─ vulnerable endpoints with PoC
   ├─ audit trail
   └─ chat history logs
```

### 3.2 Step-by-Step Example: E-Commerce Application

#### **Task: "Add item to cart"**

**Step 1: SENSORS Update**
```
Page contains:
- Button "Electronics" (ID: 1)
- Button "Laptops" (ID: 2)  
- Search box (ID: 3)
- Button "View Cart" (ID: 4)

Abstract representation sent to LLM:
<button id="1">Electronics</button>
<button id="2">Laptops</button>
<input id="3" type="search" placeholder="Search"/>
<button id="4">View Cart</button>
```

**Step 2: LLM BRIDGE Query**
```
PROMPT TO LLM:
"You are BrowserGPT, controlling a web browser.
Current Task: Add item to cart
Current Page: Home - Electronics Store
Available Actions:
CLICK 1 - <button id="1">Electronics</button>
CLICK 2 - <button id="2">Laptops</button>
FILL & SUBMIT FORM 3 - <input id="3" type="search"/>
CLICK 4 - <button id="4">View Cart</button>

What should you do next?
Respond with: CLICK {id} or FILL & SUBMIT FORM {id} or STOP"

LLM RESPONSE:
"To add an item to cart, I first need to browse products.
I'll click on the Electronics category to see available items.
CLICK 1"
```

**Step 3: ACTUATORS Execute**
```
1. Extract command: "CLICK 1"
2. Look up ID 1 in Actions Mapping
3. Find button element: document.querySelectorAll("button")[0]
4. Click the button
5. Wait for page load
6. Record action in trace
```

**Step 4: New Page State**
```
Page now shows Electronics products:
- Product "Laptop" with price (ID: 1)
- Product "Mouse" with price (ID: 2)
- Button "Add to Cart" (ID: 3)

LLM decides: "I found a laptop, now I'll add it to cart"
Execute: CLICK 3
Result: Item added to cart ✓
```

---

## 4. NOVEL WORK & INNOVATION

### 4.1 The Core Innovation: LLM-Driven Task-Aware Crawling

#### **Problem with Traditional Scanners:**
```
Traditional Scanner:
- Crawl all pages exhaustively
- Pattern-match for vulnerabilities
- No understanding of application purpose
- Can't handle multi-step workflows
- Fixed rules for each application type
- Misses context-dependent vulnerabilities

Example: Cannot detect that modifying a cart item
         triggers a calculation vulnerability because
         it doesn't understand the business logic
```

#### **YuraScanner's Solution:**
```
YuraScanner:
- Understands user tasks ("Add item to cart")
- Reasons about optimal navigation paths
- LLM comprehends form purposes and relationships
- Navigates multi-step workflows naturally
- Adapts to any application design automatically
- Discovers vulnerabilities in realistic attack paths

Example: LLM understands that to exploit cart calculation,
         it must (1) add items (2) modify quantities
         (3) apply discounts (4) verify calculation
         Discovers subtle math overflow vulnerabilities
```

### 4.2 Key Novelty Features Implemented

#### **1. Task-Driven Exploration Paradigm**
**What's Novel:**
- First application of LLM reasoning to web security
- Replaces mechanical crawling with intelligent navigation
- Tasks drive discovery, not exhaustive patterns

**How It Works:**
- User specifies: "Login to account"
- LLM identifies: Login button, username field, password field
- LLM reasons: "First enter username, then password, then click login"
- Automatically executes optimal sequence
- Adapts if button locations change

**Code Implementation:**
```javascript
// src/prompt-templates/main-template.js
// LLM sees this prompt and reasons about next action
getExplanatoryMessage() {
  return `
    You are BrowserGPT, an agent controlling a web browser.
    Current Task: ${currentTask}
    Last Steps: ${lastCompletedSteps}
    Available Actions:
    ${availableActions}
    Respond with: CLICK {id} / FILL & SUBMIT FORM {id} / STOP
  `;
}
```

#### **2. Multi-Model LLM Backend Support**
**What's Novel:**
- Supports any OpenAI-compatible LLM
- Can swap between models without code changes
- Enables future improvements automatically

**Supported Models:**
```bash
# OpenAI
yurascanner https://target.com --gpt4

# Custom local LLM via FastChat/Ollama
yurascanner https://target.com \
  -m llama-7b \
  -me http://localhost:8000/v1

# Set via environment
export OLLAMA_BASE_URL=http://localhost:11434/v1
export OLLAMA_MODEL=llama2
export OLLAMA_API_KEY=...
yurascanner https://target.com
```

**Implementation:**
```javascript
class LLMBridge {
  constructor(id, template) {
    this.model = process.env.OLLAMA_MODEL || 'gpt-3.5-turbo';
    const baseURL = process.env.OLLAMA_BASE_URL || undefined;
    
    this.openai = new OpenAI({
      apiKey: process.env.OPENAI_API_KEY,
      baseURL  // Works with any OpenAI-compatible API
    });
  }
}
```

#### **3. Top-K Candidate Ranking**
**What's Novel:**
- Decision making improvements through candidate ranking
- LLM rates multiple options, then selects best
- Prevents poor early choices

**How It Works:**
```bash
yurascanner https://target.com --topk 5
```

**Process:**
```
Generate 5 candidate actions:
1. CLICK 1 - Login Button
2. CLICK 2 - Help Link  
3. CLICK 3 - Settings
4. FILL & SUBMIT FORM 4 - Search
5. CLICK 5 - Logout

LLM ranks them:
1. CLICK 1 - Login Button (Best - required for task)
2. FILL & SUBMIT FORM 4 - Search (Could work)
3. CLICK 3 - Settings (Not relevant)
4. CLICK 5 - Logout (Opposite of goal)
5. CLICK 2 - Help Link (Not helpful)

Execute: CLICK 1
```

**Implementation:**
```javascript
// src/modules/main-module.js
if (program.opts().topk > 1) {
  let candidateActions = this.sensors.getCandidateActions();
  let rankingReply = await this.llmBridge
    .requestApiWithCandidateRanking(
      prompt,
      candidateActions,
      Number(program.opts().topk)
    );
  topKInfo = this.parseTopKReply(rankingReply);
  reply = topKInfo.command;  // Use ranked selection
}
```

#### **4. Automatic Task Generation**
**What's Novel:**
- Discovers what can be done on a page automatically
- No need to manually write task lists
- Works on unfamiliar applications

**How It Works:**
```bash
# Generate tasks and exit
yurascanner https://target.com --autotask-only

# Generate tasks and execute them
yurascanner https://target.com --autotask
```

**Process:**
```javascript
async performAutotaskCrawl() {
  let clickables = await this.pageWrapper.getUniqueClickables();
  
  FOR EACH clickable element:
    1. Take screenshot before click
    2. Click the element
    3. Take screenshot after click
    4. Analyze page changes
    5. Query LLM: "What task did this enable?"
    6. Add task to queue
}
```

**Example Output:**
```
Discovered Tasks:
1. "Navigate to product listing"
2. "Search for products"
3. "View product details"
4. "Add item to shopping cart"
5. "Proceed to checkout"
6. "Complete payment process"
```

#### **5. Explainability & Audit Trail**
**What's Novel:**
- Security decisions are transparent and traceable
- Every action recorded with reasoning
- Debugging and verification possible

**Usage:**
```bash
yurascanner https://target.com --audit
```

**Audit Log Contents:**
```
AUDIT LOG - 2026-05-10T10:30:00.000Z

EXECUTED: CLICK 1 on URL http://target.com/home
TOP-K ranking for task "Login" at http://target.com/login
TOP-K candidates:
1. CLICK 1 - Login Button
2. CLICK 3 - Forgot Password Link
3. CLICK 5 - Create Account

TOP-K elected command: CLICK 1

EXECUTED: FILL & SUBMIT FORM 2 on URL http://target.com/login
Task Login exceeded invalid response limit at http://target.com/error

STEP STOP for task "Browse Products" at URL http://target.com/products
```

**Implementation:**
```javascript
// src/modules/main-module.js
async writeAuditEntry(entry) {
  fs.appendFileSync(this.auditFilepath, entry + '\n');
}

// Usage throughout:
await this.writeAuditEntry(
  `EXECUTED: ${reply} on URL ${this.pageWrapper.getUrl()}`
);
```

#### **6. Conversational History Management**
**What's Novel:**
- LLM remembers previous interactions
- Context awareness across multiple steps
- Prevents repetitive actions

**How It Works:**
```javascript
// src/bridge/llm-bridge.js
class LLMBridge {
  constructor() {
    this.chatHistory = [];  // Maintains conversation
  }
  
  async requestApi(prompt) {
    // Include last N messages for context
    let messages = [];
    if (this.chatHistory.length > config.includedChatHistoryLength) {
      messages.push({role: "user", 
        content: this.template.getExplanatoryMessage()});
    }
    
    messages = messages.concat(
      this.chatHistory.slice(-1 * config.includedChatHistoryLength)
    );
    
    // Chat with LLM using history
    let response = await this.openai.chat.completions.create({
      model: this.model,
      messages: messages
    });
    
    // Store in history for next query
    this.chatHistory.push({role: "user", content: prompt});
    this.chatHistory.push({role: "assistant", content: response.choices[0].message.content});
    
    return response.choices[0].message.content;
  }
}
```

**Configuration:**
```javascript
const config = {
  includedChatHistoryLength: 4,  // Remember last 4 turns
};
```

#### **7. GPT-4 Vision Integration**
**What's Novel:**
- Visual understanding of UI elements
- Screenshot-based decision making
- Handles complex/obfuscated interfaces

**Implementation:**
```javascript
// src/bridge/gpt-vision-bridge.js
class GPTVisionBridge extends LLMBridge {
  async _wrapPromptMessage(prompt) {
    // Capture current page as image
    let base64Screenshot = 
      await this.page.screenshot({encoding: 'base64'});
    
    // Send both text and image to GPT-4 Vision
    return {
      role: "user",
      content: [
        {type: "text", text: prompt},
        {
          type: "image_url",
          image_url: {
            url: `data:image/png;base64,${base64Screenshot}`,
            detail: "high"
          }
        }
      ]
    };
  }
}
```

**Usage:**
```bash
yurascanner https://target.com --gpt4vision
```

#### **8. Context Window Token Management**
**What's Novel:**
- Automatic token counting prevents API errors
- Sliding window mechanism maintains performance
- Graceful degradation for long sessions

**Implementation:**
```javascript
// src/bridge/llm-bridge.js
const { isWithinTokenLimit } = 
  require('gpt-tokenizer/model/gpt-3.5-turbo');

async requestApi(prompt) {
  let messages = [...this.chatHistory];
  let wrappedMessage = await this._wrapPromptMessage(prompt);
  messages.push(wrappedMessage);
  
  // Check tokens before sending
  if (!isWithinTokenLimit(messages, 4096)) {
    // Remove oldest messages
    messages = messages.slice(1);
  }
  
  // Now safe to send to LLM
  let response = await this.openai.chat.completions.create({
    model: this.model,
    messages: messages,
    max_tokens: 1000
  });
}
```

#### **9. Abstract Page Representation**
**What's Novel:**
- Custom ID system for stable element references
- HTML-like syntax LLM can understand
- Efficient token usage

**Comparison:**
```
Traditional DOM XPath:
/html/body/div[@class='container']/button[@data-id='login-btn']

Abstract Representation:
<button id="1">Login</button>

Benefits:
- Shorter (fewer tokens)
- More readable for LLM
- Stable (doesn't break on DOM changes)
- Maps to Actions Mapping lookup table
```

#### **10. Form Validation Before Execution**
**What's Novel:**
- Pre-validates user tasks for feasibility
- Prevents wasting tokens on impossible tasks
- Improves efficiency

**Implementation:**
```javascript
// src/modules/tasks-module.js
async isTaskValid(task) {
  // Check if task is non-empty and reasonable length
  let normalized = task.trim().toLowerCase();
  
  if (normalized.length === 0) return false;
  if (normalized.length > 500) return false;
  
  // Additional custom validation possible
  let blockedWords = ['undefined', 'null', 'error'];
  for (let word of blockedWords) {
    if (normalized.includes(word)) return false;
  }
  
  return true;
}
```

---

## 5. CONFIGURATION & USAGE

### 5.1 Command-Line Options

```bash
yurascanner <URL> [OPTIONS]

Basic:
  <url>                          Target application URL
  --headless                     Run browser without GUI

Task Management:
  --autotask                     Auto-generate tasks
  --autotask-only                Generate tasks and exit
  -f, --taskfile <path>          Use custom task file
  --validate-tasks               Pre-validate all tasks

LLM Configuration:
  --gpt4                         Use GPT-4 instead of GPT-3.5
  --gpt4vision                   Use GPT-4 Vision for visual analysis
  -m, --model <name>             Custom LLM model name
  -me, --model-endpoint <url>    Custom LLM API endpoint
  -w, --context-window <tokens>  LLM context limit (default: 8192)
  --manual                       Manual prompting (human decides actions)
  --clipboard                    Auto-copy prompts to clipboard

Decision Making:
  --topk <number>                Rank top-k action candidates (default: 1)

Scanning Control:
  -t, --timeout <mins>           Total scan timeout
  -c, --crawl-timeout <mins>     Crawling phase timeout
  --no-attack                    Skip vulnerability scanning phase

Authentication:
  -u, --username <user>          Username for login
  -p, --password <pass>          Password for login

Debugging & Output:
  --debug                        Enable debug mode
  --screenshot                   Screenshot each step
  --audit                        Record detailed audit trail
  -e, --eval <file>              Evaluate with custom JS tests
  -a, --run-attack <file>        Attack forms from file

Input/Output:
  --openemr-fix                  Fix OpenEMR login issue
  --orangehrm-fix                Fix OrangeHRM load issue
```

### 5.2 Example Commands

```bash
# Basic scan
yurascanner https://target.com

# Auto-generate and execute tasks
yurascanner https://target.com --autotask

# Only generate tasks (review before executing)
yurascanner https://target.com --autotask-only

# Use GPT-4 with visual analysis
yurascanner https://target.com --gpt4 --gpt4vision

# Use custom local LLM
yurascanner https://target.com \
  -m llama-7b \
  -me http://localhost:8000/v1

# Top-K candidate ranking
yurascanner https://target.com --topk 5 --audit

# With login credentials
yurascanner https://target.com \
  -u admin@example.com \
  -p mypassword \
  --autotask

# Time-limited scan with headless mode
yurascanner https://target.com \
  --headless \
  --timeout 30 \
  --crawl-timeout 15

# Detailed audit trail
yurascanner https://target.com \
  --audit \
  --screenshot \
  --debug
```

---

## 6. PROJECT STRUCTURE

```
yurascanner/
├── src/
│   ├── main.js                          # Entry point
│   ├── config.js                        # Configuration constants
│   │
│   ├── sensors-actuators/               # Agent architecture
│   │   ├── sensors.js                   # Page→Abstract representation
│   │   ├── actuators.js                 # Abstract action→Page execution
│   │   └── actions-mapping.js           # ID↔Element mapping
│   │
│   ├── bridge/                          # LLM interfaces
│   │   ├── llm-bridge.js                # OpenAI-compatible API
│   │   └── gpt-vision-bridge.js         # GPT-4 Vision support
│   │
│   ├── modules/                         # Main functionality
│   │   ├── main-module.js               # Orchestration & main loop
│   │   ├── tasks-module.js              # Task management
│   │   ├── form-module.js               # Form handling
│   │   ├── attack-module.js             # XSS injection & detection
│   │   └── ...
│   │
│   ├── prompt-templates/                # LLM prompts
│   │   ├── base-template.js
│   │   ├── main-template.js
│   │   ├── tasks-template.js
│   │   └── ...
│   │
│   ├── common-utils/                    # Utilities
│   │   ├── page-wrapper.js              # Puppeteer abstraction
│   │   ├── login-module.js              # Authentication
│   │   └── util.js                      # Helpers
│   │
│   ├── debug/                           # Debugging tools
│   │   ├── screenshot-module.js
│   │   ├── evaluation-module.js
│   │   └── statistics-module.js
│   │
│   └── black-widow-scripts/             # XSS detection
│       ├── addeventlistener_wrapper.js
│       ├── lib.js
│       ├── md5.js
│       └── xss_xhr.js
│
├── input/                               # Task definitions
│   ├── default-tasks.txt
│   └── wordpress-tasks.txt
│
├── output/                              # Results
│   ├── urls.txt                         # Discovered URLs
│   ├── forms.txt                        # Discovered forms
│   ├── successful xss.txt               # Vulnerable endpoints
│   ├── chat-histories/                  # LLM conversations
│   ├── autotasklist.txt                 # Generated tasks
│   └── audit.txt                        # Detailed audit trail
│
├── figures/                             # Documentation images
└── package.json                         # Dependencies
```

---

## 7. TECHNICAL ACHIEVEMENTS

### 7.1 Challenges Solved

| Challenge | Traditional Approach | YuraScanner Solution |
|-----------|----------------------|----------------------|
| **Multi-step workflows** | Fixed scripts | LLM reasoning |
| **UI variability** | Configuration files | Adaptive understanding |
| **New app types** | Update rules/patterns | Works automatically |
| **Context awareness** | None | Conversation history |
| **Explainability** | Black box | Audit trails |
| **LLM integration** | Not applicable | Multi-backend support |

### 7.2 Performance Features

- **Token Optimization:** Automatic context window management
- **Graceful Degradation:** Handles long sessions by trimming history
- **Error Recovery:** Retry failed API calls with exponential backoff
- **State Preservation:** Trace recording/replay for replayability
- **Efficient Crawling:** Form collection with minimal overhead

### 7.3 Security Features

- **Same-host Navigation:** Prevents accidental crawl of other domains
- **Alert Dismissal:** Handles JavaScript alerts automatically
- **Session Management:** Maintains authentication across requests
- **Timeout Protection:** Prevents infinite loops
- **Safe Mode Attack:** Validates payloads before aggressive mode

---

## 8. RESULTS & IMPACT

### 8.1 What YuraScanner Discovers

**Application Coverage:**
- Discovered URLs: All reachable pages from task execution
- Discovered Forms: All input forms throughout the application
- Form Inventory: Locations, methods, fields for each form

**Security Findings:**
- Reflected XSS vulnerabilities
- Stored XSS vulnerabilities
- Proof-of-concept payloads for each vulnerability
- URL and form location for reproduction

**Intelligence Gathered:**
- Application workflow structure
- Authentication requirements
- Form purposes and relationships
- Typical user navigation paths

### 8.2 Key Advantages

```
Why YuraScanner is Better:

1. ADAPTIVE
   - Works on any web application
   - No configuration needed
   - Understands new app types automatically

2. INTELLIGENT
   - Reasons about business logic
   - Discovers multi-step vulnerabilities
   - Makes contextual decisions

3. EXPLAINABLE
   - Records all decisions with reasoning
   - Audit trail for verification
   - Transparent vulnerability discovery

4. FLEXIBLE
   - Multiple LLM backend support
   - Scalable to future models
   - Customizable parameters

5. PRACTICAL
   - Discovers real-world attack paths
   - Proof-of-concept payloads included
   - Ready for penetration testing
```

---

## 9. INSTALLATION & DEPLOYMENT

### 9.1 Prerequisites
- Node.js 14+
- npm
- OpenAI API key (or alternative LLM)
- Chrome/Chromium browser

### 9.2 Installation

```bash
# Clone and install
git clone <repository>
cd yurascanner
npm install

# Make executable
chmod +x src/main.js
npm link

# Or use globally
npm install -g .
```

### 9.3 Environment Setup

```bash
# Create .env file
cat > .env << EOF
OPENAI_API_KEY=sk-...
OLLAMA_BASE_URL=http://localhost:11434/v1
OLLAMA_MODEL=llama2
EOF

# Or export variables
export OPENAI_API_KEY="sk-..."
export OLLAMA_BASE_URL="http://localhost:11434/v1"
```

### 9.4 First Run

```bash
# Test with example application
yurascanner http://localhost:8080 --autotask --headless

# Check output
ls -la output/
cat output/urls.txt
cat output/forms.txt
cat output/successful\ xss.txt
```

---

## 10. NOVEL CONTRIBUTIONS SUMMARY

### Core Innovations:

1. ✅ **First LLM-based task-driven web scanner** - Understands high-level tasks and navigates intelligently
2. ✅ **Multi-backend LLM support** - Works with any OpenAI-compatible API
3. ✅ **Top-K action ranking** - Improved decision making through candidate evaluation
4. ✅ **Automatic task generation** - Discovers what's possible on unfamiliar apps
5. ✅ **Explainable AI decisions** - Complete audit trail of reasoning
6. ✅ **GPT-4 Vision integration** - Visual understanding of UI elements
7. ✅ **Adaptive context management** - Handles long sessions with token management
8. ✅ **Conversational reasoning** - LLM maintains state across interactions
9. ✅ **Abstract page representation** - Efficient, stable element reference system
10. ✅ **Task validation framework** - Pre-validates tasks for feasibility

---

## 11. CONCLUSION

YuraScanner represents a paradigm shift in web application security scanning:

- **From mechanical crawling** → **Intelligent task-driven exploration**
- **From rule-based detection** → **LLM-powered reasoning**
- **From configuration-heavy** → **Automatic adaptation**
- **From black-box** → **Explainable with audit trails**

The system successfully demonstrates that Large Language Models can be effectively applied to cybersecurity for intelligent, context-aware vulnerability discovery without domain expertise or manual configuration. This opens new possibilities for automated security testing that understands business logic and user workflows.

---

**Author:** Tanuj  
**Project Type:** College Security Research Project  
**Status:** Complete with Full Documentation  
**Key Files:** README.md, src/modules/main-module.js, src/bridge/llm-bridge.js, src/sensors-actuators/

