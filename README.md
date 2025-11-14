# AI-Machine-Learning-Links

A curated collection of AI/ML learning resources, algorithms, development tools, and infrastructure references for aspiring and practicing data scientists, machine learning engineers, and AI researchers.

## 📊 Repository Overview

```mermaid
mindmap
  root((AI/ML Resources))
    Machine Learning
      TensorFlow Dev Summit
      Deep Learning Videos
      Research Topics
    Algorithms & Theory
      Algorithm Design
      Classical AI Planning
      Optimization
    DevOps & Infrastructure
      Containerization
      Automation Tools
      Search Engines
    Startup Resources
      Y Combinator
      Startup School
```

## 🔀 Git Repository Structure

### Repository Development Workflow

```mermaid
gitGraph
    commit id: "Initial commit"
    commit id: "Create README.md"
    commit id: "Add ansible_notes.txt"
    commit id: "Add Y_combinator.txt"
    branch claude/add-mermaid-diagrams-readme-01UJ7sRrA51oEunvJ4KFqy2m
    checkout claude/add-mermaid-diagrams-readme-01UJ7sRrA51oEunvJ4KFqy2m
    commit id: "Update README.md (v1)"
    commit id: "Update README.md (v2)"
    commit id: "Add comprehensive mermaid diagrams"
    checkout main
    merge claude/add-mermaid-diagrams-readme-01UJ7sRrA51oEunvJ4KFqy2m tag: "PR #1"
    branch claude/add-git-mermaid-diagrams-01WSSoQDUh6N9DrP3LTdSGaz
    checkout claude/add-git-mermaid-diagrams-01WSSoQDUh6N9DrP3LTdSGaz
    commit id: "Add git workflow diagrams"
```

### Branch Strategy

```mermaid
graph TD
    A[Main Branch] -->|Feature Request| B[Create claude/* Branch]
    B --> C[Development Work]
    C --> D{Testing & Review}
    D -->|Changes Needed| C
    D -->|Approved| E[Create Pull Request]
    E --> F[Code Review]
    F -->|Merge| G[Main Branch Updated]
    G --> H[Delete Feature Branch]

    style A fill:#4CAF50
    style B fill:#2196F3
    style C fill:#FF9800
    style E fill:#9C27B0
    style G fill:#4CAF50
    style H fill:#607D8B
```

### Contribution Workflow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Local as Local Repo
    participant Remote as Remote Repo
    participant PR as Pull Request
    participant Main as Main Branch

    Dev->>Local: git checkout -b claude/feature-branch
    Dev->>Local: Make changes & commits
    Local->>Local: git add & git commit
    Dev->>Remote: git push -u origin claude/feature-branch
    Remote->>PR: Create Pull Request
    PR->>PR: Code Review & Discussion
    PR->>Main: Merge (if approved)
    Main->>Remote: Branch updated
    Remote-->>Local: git pull origin main
```

### Repository File Structure

```mermaid
graph LR
    subgraph Root["📁 Repository Root"]
        A[📄 README.md<br/>Main documentation]
        B[📄 LICENSE<br/>Repository license]
        C[📄 ansible_notes.txt<br/>DevOps notes]
        D[📄 Y_combinator.txt<br/>Startup resources]
        E[📁 .git<br/>Version control]
    end

    A -.->|References| C
    A -.->|References| D

    style A fill:#e3f2fd
    style C fill:#fff3e0
    style D fill:#fce4ec
    style E fill:#f5f5f5
```

## 🗺️ Learning Path

```mermaid
graph TD
    A[Start: AI/ML Journey] --> B{Choose Your Path}
    B --> C[Theoretical Foundation]
    B --> D[Practical Implementation]
    B --> E[Production Deployment]

    C --> C1[Algorithm Design<br/>Princeton Course]
    C --> C2[Classical AI Planning<br/>CMU 15-381]

    D --> D1[TensorFlow Dev Summit]
    D --> D2[Lex Fridman Videos<br/>Deep Learning & AI]

    E --> E1[Containerization<br/>Elastic Search]
    E --> E2[Automation<br/>Ansible]

    C1 --> F[Advanced Topics]
    C2 --> F
    D1 --> F
    D2 --> F

    F --> G[Build & Deploy]
    E1 --> G
    E2 --> G

    G --> H[Launch Startup?]
    H --> I[Y Combinator<br/>Startup School]

    style A fill:#e1f5ff
    style F fill:#fff4e1
    style G fill:#e8f5e9
    style I fill:#fce4ec
```

## 📚 Resource Categories

```mermaid
graph LR
    subgraph Theory["🎓 Theory & Algorithms"]
        A1[Algorithm Design<br/>Princeton]
        A2[Classical AI Planning<br/>CMU]
    end

    subgraph Practice["💻 Practical ML/AI"]
        B1[TensorFlow<br/>Dev Summit]
        B2[Lex Fridman<br/>AI Videos]
    end

    subgraph DevOps["⚙️ DevOps & Infrastructure"]
        C1[Elastic Search]
        C2[Ansible]
    end

    subgraph Business["🚀 Business & Startup"]
        D1[Y Combinator<br/>Startup School]
    end

    Theory --> Practice
    Practice --> DevOps
    DevOps -.-> Business

    style Theory fill:#e3f2fd
    style Practice fill:#f3e5f5
    style DevOps fill:#e8f5e9
    style Business fill:#fff3e0
```

## 🎯 Technology Stack Coverage

```mermaid
flowchart LR
    subgraph ML["Machine Learning Stack"]
        direction TB
        ML1[TensorFlow]
        ML2[Deep Learning]
        ML3[Neural Networks]
    end

    subgraph Algo["Algorithms"]
        direction TB
        A1[Graph Theory]
        A2[Planning]
        A3[Search]
    end

    subgraph Infra["Infrastructure"]
        direction TB
        I1[Containers]
        I2[Automation]
        I3[Search Engines]
    end

    ML <--> Algo
    ML --> Infra
    Algo --> Infra

    style ML fill:#bbdefb
    style Algo fill:#c5e1a5
    style Infra fill:#ffccbc
```

---

## 📖 Detailed Resources

### 🤖 Machine Learning & AI Frameworks

#### TensorFlow Dev Summit 2019
- **Link:** https://www.tensorflow.org/dev-summit
- **Description:** Official TensorFlow development summit with latest features, best practices, and real-world applications

#### Lex Fridman AI Lectures
- **Link:** https://www.youtube.com/channel/UCSHZKyawb77ixDdsGog4iWA
- **Description:** In-depth videos exploring research topics in artificial intelligence, deep learning, autonomous vehicles, and beyond
- **Topics Covered:**
  - Deep Learning fundamentals
  - Autonomous systems
  - AI research interviews
  - Cutting-edge AI applications

---

### 📐 Algorithms & Theory

#### Algorithm Design (Princeton)
- **Link:** https://www.cs.princeton.edu/~wayne/kleinberg-tardos/pearson/
- **Bulk Download:** `wget -r https://www.cs.princeton.edu/~wayne/kleinberg-tardos/pearson/`
- **Description:** Comprehensive algorithm design slides covering fundamental computer science algorithms
- **Topics:**
  - Graph algorithms
  - Dynamic programming
  - Greedy algorithms
  - Network flow
  - NP-completeness

#### Classical AI Planning (CMU 15-381)
- **Course:** 15-381: AI - Classical Deterministic Planning
- **Instructor:** Manuela Veloso
- **Semester:** Fall 2009
- **Link:** https://www.andrew.cmu.edu/course/15-381-f09/slides/Lecture8-Planning09.pdf
- **Topics:**
  - Representation methods
  - Search algorithms
  - Planning techniques
  - State-space exploration

---

### ⚙️ DevOps & Infrastructure

#### Elastic Search
- **Link:** https://www.elastic.co/
- **Description:** Distributed search and analytics engine
- **Use Cases:**
  - Log analytics
  - Full-text search
  - Application monitoring
  - Data visualization with Kibana

#### Ansible
- **Link:** https://www.ansible.com/
- **Documentation:** https://docs.ansible.com/ansible/latest/index.html
- **Description:** Agentless IT automation platform
- **Key Features:**
  - Simple YAML-based playbooks
  - No agent required
  - Extensive module library
  - Configuration management
  - Application deployment

**See also:** [ansible_notes.txt](./ansible_notes.txt) for hands-on introduction notes

**Common Ansible Tasks:**
- View recent logs from servers
- Restart servers and services
- Install cron jobs
- Install Python modules
- Deploy applications

---

### 🚀 Startup & Business

#### Y Combinator Startup School
- **Link:** https://www.startupschool.org/
- **Description:** Free online program for founders covering startup fundamentals
- **See also:** [Y_combinator.txt](./Y_combinator.txt)

---

## 🎓 Suggested Learning Paths

### Path 1: Academic → Industry
1. Start with **Algorithm Design** (Princeton) for fundamentals
2. Study **Classical AI Planning** (CMU) for AI theory
3. Watch **Lex Fridman** videos for current research
4. Hands-on with **TensorFlow Dev Summit** materials
5. Learn deployment with **Ansible** and **Elastic Search**

### Path 2: Practitioner → Researcher
1. Begin with **TensorFlow Dev Summit** for practical skills
2. Deep dive with **Lex Fridman** videos
3. Strengthen theory with **Algorithm Design**
4. Study **Classical AI Planning** for advanced concepts

### Path 3: Full-Stack AI Engineer
1. Core ML: **TensorFlow** + **Lex Fridman**
2. Algorithms: **Princeton Algorithm Design**
3. Infrastructure: **Elastic Search** + **Ansible**
4. Optional: **Y Combinator** if building a startup

---

## 🛠️ How to Use This Repository

1. **Browse by Category:** Use the sections above to find resources in your area of interest
2. **Follow a Learning Path:** Choose one of the suggested paths based on your background
3. **Visual Navigation:** Use the mermaid diagrams to understand relationships between topics
4. **Deep Dive:** Click through to external resources for comprehensive learning

## 📂 Repository Organization

### Current Structure

```mermaid
mindmap
  root((Repository))
    Documentation
      README.md
        Content Categories
        Mermaid Diagrams
        Learning Paths
        Git Workflows
      LICENSE
    Resource Files
      ansible_notes.txt
        Hands-on Notes
        Practical Examples
      Y_combinator.txt
        Startup Resources
        Quick Reference
    Version Control
      .git
        Commit History
        Branch Management
        Collaboration
```

### Suggested Improvements

The repository could be enhanced with the following structure:

```
AI-Machine-Learning-Links/
├── README.md                      # Main documentation (current)
├── LICENSE                        # Repository license (current)
├── CONTRIBUTING.md               # Contribution guidelines (suggested)
│
├── docs/                         # Detailed documentation (suggested)
│   ├── learning-paths.md        # Expanded learning path guides
│   ├── resource-reviews.md      # Community reviews of resources
│   └── git-workflow.md          # Git workflow documentation
│
├── resources/                    # Organized resource files (suggested)
│   ├── devops/
│   │   └── ansible_notes.txt
│   ├── startup/
│   │   └── Y_combinator.txt
│   └── ml-frameworks/
│
└── examples/                     # Code examples (suggested)
    ├── tensorflow/
    ├── algorithms/
    └── ansible-playbooks/
```

### Resource Organization by Skill Level

```mermaid
graph TB
    subgraph Beginner["🌱 Beginner Level"]
        B1[TensorFlow Dev Summit<br/>Getting Started]
        B2[Lex Fridman Intro Videos]
        B3[Ansible Basics]
    end

    subgraph Intermediate["🌿 Intermediate Level"]
        I1[Algorithm Design<br/>Princeton Course]
        I2[Classical AI Planning]
        I3[Elastic Search Setup]
    end

    subgraph Advanced["🌳 Advanced Level"]
        A1[Research Papers<br/>From Lex Fridman]
        A2[Advanced Algorithms<br/>NP-Completeness]
        A3[Production ML<br/>Infrastructure]
    end

    subgraph Expert["🚀 Expert/Entrepreneurial"]
        E1[Y Combinator<br/>Startup School]
        E2[Building AI Products]
        E3[Scaling ML Systems]
    end

    Beginner --> Intermediate
    Intermediate --> Advanced
    Advanced --> Expert

    style Beginner fill:#c8e6c9
    style Intermediate fill:#fff9c4
    style Advanced fill:#ffccbc
    style Expert fill:#e1bee7
```

---

## 📝 Additional Notes

- **[ansible_notes.txt](./ansible_notes.txt)** - Hands-on Ansible workshop notes covering practical deployment scenarios
- **[Y_combinator.txt](./Y_combinator.txt)** - Y Combinator Startup School information

---

## 🤝 Contributing

### How to Contribute

We welcome contributions! Here's how you can help improve this repository:

```mermaid
flowchart TD
    A[Want to Contribute?] --> B{Type of Contribution}
    B -->|New Resource| C[Add Resource Link]
    B -->|Fix/Improvement| D[Fix Documentation]
    B -->|Structure Change| E[Propose Enhancement]

    C --> F[Fork Repository]
    D --> F
    E --> F

    F --> G[Create Feature Branch<br/>claude/your-feature-name-xxxxx]
    G --> H[Make Changes]
    H --> I[Test & Verify]
    I --> J[Commit Changes]
    J --> K[Push to Your Fork]
    K --> L[Create Pull Request]
    L --> M{Review}
    M -->|Approved| N[Merged!]
    M -->|Changes Requested| H

    style A fill:#e3f2fd
    style F fill:#fff3e0
    style L fill:#f3e5f5
    style N fill:#c8e6c9
```

### Git Workflow Best Practices

```mermaid
graph LR
    subgraph Local["💻 Local Development"]
        L1[Create Branch]
        L2[Make Changes]
        L3[Commit Often]
    end

    subgraph Remote["☁️ Remote Repository"]
        R1[Push Branch]
        R2[Create PR]
        R3[Code Review]
    end

    subgraph Integration["🔄 Integration"]
        I1[Merge PR]
        I2[Update Main]
        I3[Pull Latest]
    end

    L1 --> L2 --> L3
    L3 --> R1 --> R2 --> R3
    R3 --> I1 --> I2
    I2 --> I3
    I3 -.->|Start New Feature| L1

    style Local fill:#e3f2fd
    style Remote fill:#fff3e0
    style Integration fill:#c8e6c9
```

### Contribution Guidelines

Feel free to suggest additional resources via pull requests. Please maintain the categorization structure:

**Resource Categories:**
- Machine Learning & AI Frameworks
- Algorithms & Theory
- DevOps & Infrastructure
- Startup & Business

**Submission Requirements:**
1. Include a clear description of the resource
2. Provide the official link/URL
3. Add relevant tags or categories
4. Ensure the resource is freely accessible (or note if paid)
5. Follow the existing markdown formatting style

**Git Commit Guidelines:**
```mermaid
stateDiagram-v2
    [*] --> Planning: Identify Change
    Planning --> Development: Create Feature Branch
    Development --> Testing: Implement Changes
    Testing --> Committing: Verify Changes
    Committing --> Review: Push & Create PR
    Review --> Integration: Approved
    Review --> Development: Changes Requested
    Integration --> [*]: Merged

    note right of Development
        Branch naming:
        claude/feature-name-id
    end note

    note right of Committing
        Clear, descriptive
        commit messages
    end note
```

**Branch Naming Convention:**
- Feature branches: `claude/feature-name-sessionid`
- Bug fixes: `claude/fix-issue-name-sessionid`
- Documentation: `claude/docs-topic-sessionid`

---

## 📄 License

See [LICENSE](./LICENSE) file for details.

---

## 🔗 Quick Links Summary

| Category | Resource | Link |
|----------|----------|------|
| ML Framework | TensorFlow Dev Summit | https://www.tensorflow.org/dev-summit |
| AI Education | Lex Fridman AI Videos | https://www.youtube.com/channel/UCSHZKyawb77ixDdsGog4iWA |
| Algorithms | Princeton Algorithm Design | https://www.cs.princeton.edu/~wayne/kleinberg-tardos/pearson/ |
| AI Theory | CMU Classical Planning | https://www.andrew.cmu.edu/course/15-381-f09/slides/Lecture8-Planning09.pdf |
| Search Engine | Elastic Search | https://www.elastic.co/ |
| Automation | Ansible | https://www.ansible.com/ |
| Startup | Y Combinator | https://www.startupschool.org/ |

---

*Last Updated: 2025-11-14*
