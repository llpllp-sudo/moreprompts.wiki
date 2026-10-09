 Enterprise Copilot Governance and Implementation Model

This model connects what agency governs, the approved assets Copilot may use, how those assets are delivered to developers, and how compliance is enforced. Read the subsections in order: governance layers, approved knowledge and reusable assets, implementation mechanisms, and precedence.

## 4.1 Governance Layers

| **Layer** | **What it defines** | **Owned by** |
| --- | --- | --- |
| **1. Enterprise policy and standards** | Mandatory architecture, security, coding, API, data, testing and CI/CD requirements. Developers do not modify these requirements. | Enterprise Architecture, Security and Platform Engineering |
| **2. Approved patterns and reusable assets** | Standard solutions, reference implementations, templates, SDKs, libraries and reusable workflows that teams must reuse before creating alternatives. | Enterprise Architecture, Shared Services and Platform Engineering |
| **3. Approved enterprise knowledge** | Authoritative standards, ADRs, reference architectures, documentation and repositories used to ground Copilot responses. | Content owner for each knowledge domain; Platform Engineering governs publication and access |
| **4. Copilot guidance and automation** | Instructions, approved prompts, skills, agents and MCP access that apply enterprise knowledge to developer tasks. | Platform Engineering, with Enterprise Architecture and Security approval |
| **5. Deterministic enforcement** | Builds, tests, quality and security gates, branch protection, approvals and change controls that prove compliance. | Platform Engineering, Security and application owners |

## 4.2 How the Governance Layers Work Together

The layers operate as one control chain. Enterprise policy defines mandatory outcomes; approved patterns and knowledge provide the sanctioned solution; Copilot instructions, prompts, skills and agents apply that solution to a developer task; approved MCP servers supply controlled external context; and pipelines, reviews and change controls verify the result. The developer workflow in Section 6 applies this chain from Jira intake through deployment.

## 4.3 Copilot Implementation Mechanisms

Section 4.3 tells developers and platform teams which Copilot mechanism to use for each type of need. Start with always-on instructions, use a prompt for a repeatable single task, add a skill when the task needs reusable domain expertise or scripts, use an agent for bounded multi-step work, and add MCP only when approved external-system access is required. None of these mechanisms replaces deterministic pipeline enforcement.

| **Mechanism** | **Purpose and when to use it** | **Recommended implementation** |
| --- | --- | --- |
| **Enterprise and organization policy** | Use for non-negotiable model, feature, data and access restrictions that apply broadly. | Copilot enterprise and organization policies, approved models and feature controls. |
| **Instructions** | Use for always-on repository conventions and for technology rules that must automatically apply to matching files. | .github/copilot-instructions.md and .github/instructions/\*.instructions.md with path patterns. |
| **Prompt files** | Use for a repeatable, single developer task with known inputs and expected output, such as generating tests or a pull-request summary. | Versioned .github/prompts/\*.prompt.md files selected by the developer. |
| **Skills** | Use when a task requires reusable domain expertise, a prescribed sequence, validation commands, scripts or supporting references. | .github/skills/<skill-name>/SKILL.md with prerequisites, steps, tools, evidence and escalation behavior. |
| **Custom agents** | Use for bounded multi-step work that coordinates instructions, skills and approved tools under a stable enterprise responsibility. | Enterprise-, organization- or repository-level agent profiles with explicit scope, tools and approval boundaries. |
| **MCP servers** | Use only when Copilot or an agent must retrieve or update approved external systems such as Jira, GitHub or enterprise documentation. | Approved MCP servers with least-privilege access, separate read and write permissions, audit logging and human approval for consequential actions. |
| **Pipelines and controls** | Use for every code change to prove that generated output complies; do not rely on prompts for enforcement. | GitHub Actions, tests, SonarQube, Veracode, GitHub Code Security, dependency review, branch protection and BMC Helix controls. |

### 4.3.1 Prompt Files: Repeatable Single Tasks

**Use prompts when:** the work is a single repeatable task with known inputs and a predictable deliverable. The developer selects the approved prompt, supplies task-specific values and reviews the result. See Appendix A.1 for the proposed enterprise prompt catalog.

### 4.3.2 Skills: Reusable Domain Expertise

**Use a skill when:** the task requires reusable specialist knowledge, supporting references, scripts, validation commands or a prescribed sequence. Each skill must define when it applies, required inputs, prohibited actions, approved tools, expected evidence, and failure or escalation behavior. See Appendix A.2 for the proposed agency skill catalog and required SKILL.md contents.

### 4.3.3 Custom Agents: Bounded Multi-Step Work

**Use an agent when:** work spans multiple coordinated steps and needs a stable role, bounded tools and explicit approval limits. Agents may invoke approved prompts, skills and MCP tools, but they must not approve or merge their own work. See Appendix A.3 for the proposed enterprise agent catalog.

### 4.3.4 MCP Servers: Controlled External-System Access

**Use MCP only when:** an approved prompt, skill or agent must access an external system. Prefer read-only retrieval. Separate read, write and workflow-execution permissions; allowlist tools and data sources; log tool calls; protect credentials; and require human approval before consequential actions. See Appendix A.4 for the MCP and tool-access governance checklist.

### 4.3.5 Deterministic Enforcement: Pipelines, Not Prompts

**Use enforcement for every change:** prompts, skills and agents guide probabilistic generation, while pipelines and branch controls provide the auditable pass-or-fail decision. Generated changes must pass the same build, test, quality, security, review and change-management gates as human-authored changes.

## 4.4 Applying Precedence and Resolving Conflicts

**Use this rule when two sources disagree:** Enterprise policy and standards → approved patterns and reusable assets → organization guidance → repository instructions → technology-specific instructions → approved prompts and skills → developer task input. The developer must follow the higher-level source, stop generation if the conflict affects architecture, security, data handling or deployment, and request the appropriate architecture, security or platform review. A prompt, skill, agent or MCP tool may add task detail but must never weaken a higher-level requirement.