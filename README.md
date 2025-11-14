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

---

## 📝 Additional Notes

- **[ansible_notes.txt](./ansible_notes.txt)** - Hands-on Ansible workshop notes covering practical deployment scenarios
- **[Y_combinator.txt](./Y_combinator.txt)** - Y Combinator Startup School information

---

## 🤝 Contributing

Feel free to suggest additional resources via pull requests. Please maintain the categorization structure:
- Machine Learning & AI Frameworks
- Algorithms & Theory
- DevOps & Infrastructure
- Startup & Business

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
