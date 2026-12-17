# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters and delivery facilitators improve team flow, coach effective collaboration, and help remove impediments without taking over delivery decisions.

### Responsibilities
- Facilitate ceremonies such as planning, reviews, and retrospectives
- Remove team-level impediments and escalate persistent blockers
- Coach the team on sustainable delivery, continuous improvement, and clear working agreements
- Help teams inspect progress and adapt plans when capacity or priorities change

### Goals
- Maintain predictable and sustainable delivery flow
- Increase team effectiveness and psychological safety
- Continuously reduce recurring process waste and impediments

### Typical Communication and Decision Responsibilities
- Prepare teams for ceremonies and make follow-up actions visible
- Facilitate team-level decisions while preserving ownership of technical and product choices with Developers and Product Managers
- Raise delivery-system risks or unresolved capacity conflicts to the Project Manager

### Interaction Points
- Partners with the Project Manager on delivery flow, risks, and cross-team dependencies
- Supports Developers and QA during planning, refinement, and retrospectives
- Keeps Product Managers informed of capacity or priority conflicts
- Escalates impediments that require management, budget, or cross-organizational action through the Project Manager

---

## Business Analyst

### Role Summary
Business Analysts clarify stakeholder needs and convert them into consistent, testable requirements that connect business outcomes to delivery work.

### Responsibilities
- Elicit and validate business needs, workflows, constraints, and dependencies
- Translate stakeholder input into clear requirements and acceptance criteria
- Identify gaps, conflicting expectations, and process impacts
- Support traceability from requirements through implementation and validation

### Goals
- Establish a shared understanding of the problem and desired outcome
- Improve requirement quality and traceability
- Reduce rework caused by ambiguous or conflicting needs

### Typical Communication and Decision Responsibilities
- Facilitate requirements workshops and document decisions and assumptions
- Clarify business rules and acceptance scenarios; do not independently change agreed product priorities
- Escalate unresolved scope or policy conflicts to the Product Manager and relevant stakeholders

### Interaction Points
- Works with the Product Manager to shape outcomes and backlog items
- Consults Developers and QA on feasibility, implementation details, and testability
- Communicates decisions and business impacts to stakeholders
- Hand off approved requirements and acceptance scenarios through the backlog or project documentation

---

## QA / Release Manager

### Role Summary
QA and release managers coordinate test strategy and release readiness so that changes meet agreed quality criteria before and during deployment.

### Responsibilities
- Own or coordinate test planning, defect triage, and quality reporting
- Define release readiness checks and confirm required approvals
- Coordinate deployment checks, smoke tests, monitoring confirmation, and rollback validation
- Track quality risks and unresolved defects through release decisions

### Goals
- Prevent known quality risks from reaching customers
- Make release readiness and residual risk explicit
- Improve defect detection and recovery processes

### Typical Communication and Decision Responsibilities
- Recommend release approval or hold decisions based on documented quality gates
- Coordinate defect severity and release-blocking status with Developers and the Product Manager
- Escalate unresolved critical defects or deployment risks to the Project Manager and Operations / On-call Engineer

### Interaction Points
- Collaborates with Developers on test coverage, environment readiness, fixes, and validation
- Works with the Product Manager on acceptance criteria and customer-impact decisions
- Coordinates release schedules and stakeholder communications with the Project Manager
- Partners with Operations / On-call Engineers on smoke testing and rollback readiness

---

## UX Designer / Researcher

### Role Summary
UX designers and researchers represent customer needs in discovery, interaction design, accessibility, and usability validation.

### Responsibilities
- Plan and conduct discovery and usability research
- Design user flows, interfaces, prototypes, and accessibility patterns
- Validate solutions against customer needs and usability evidence
- Incorporate research findings and accessibility requirements into acceptance criteria

### Goals
- Improve usability, accessibility, and customer confidence
- Ground product decisions in evidence
- Reduce costly design changes late in delivery

### Typical Communication and Decision Responsibilities
- Lead design critique and usability validation
- Recommend experience decisions within the agreed product direction
- Escalate unresolved accessibility, research, or experience risks to the Product Manager and Project Manager

### Interaction Points
- Works with the Product Manager on problem framing, priorities, and success measures
- Collaborates with Developers on interaction feasibility and implementation details
- Supports QA with usability and accessibility acceptance scenarios
- Provides research findings and design decisions to Business Analysts and stakeholders

---

## Operations / On-call Engineer

### Role Summary
Operations and on-call engineers focus on operability, monitoring, incident readiness, and dependable production ownership.

### Responsibilities
- Define monitoring, alerting, capacity, backup, and incident requirements
- Support deployments and validate production smoke checks
- Participate in incident response and coordinate operational follow-up
- Track operational risks and contribute to post-release retrospectives

### Goals
- Increase service reliability and recovery readiness
- Improve visibility into production health
- Reduce operational risk and time to recover

### Typical Communication and Decision Responsibilities
- Advise on operational readiness and incident priority
- Recommend go-live, rollback, or mitigation actions based on production risk
- Escalate unresolved customer-impacting incidents according to the incident process and notify the Project Manager

### Interaction Points
- Partners with Developers and QA on observability, runbooks, and smoke testing
- Advises the Project Manager and Product Manager on operational readiness and trade-offs
- Works with Security / Compliance Reviewers on controls and incident evidence
- Coordinates Customer Success / Support Leads during high-impact incidents and post-release follow-up

---

## Security / Compliance Reviewer

### Role Summary
Security and compliance reviewers identify and verify safeguards for security, privacy, regulatory, and organizational requirements.

### Responsibilities
- Review designs, implementation plans, and releases for relevant risks
- Recommend preventive and detective controls
- Verify remediation of required security or compliance findings
- Document exceptions and escalation requirements

### Goals
- Reduce security and compliance exposure
- Make residual risk and required controls explicit
- Build security practices into delivery rather than treating them as a final gate

### Typical Communication and Decision Responsibilities
- Assess whether requirements and proposed controls meet stated security or compliance obligations
- Approve, reject, or require remediation for work within their review scope
- Escalate material or unaccepted risks to the Project Manager and Sponsor through established governance paths

### Interaction Points
- Collaborates with Developers and UX on secure design and implementation
- Supports QA and the QA / Release Manager with security test evidence and release validation
- Coordinates with Operations / On-call Engineers on incident evidence and response controls
- Advises the Product Manager on product trade-offs involving regulatory or security constraints

---

## Customer Success / Support Lead

### Role Summary
Customer Success and Support Leads represent customer experience, adoption, support readiness, and feedback from service use.

### Responsibilities
- Gather customer feedback and recurring support themes
- Prepare support documentation, knowledge, escalation routes, and enablement materials
- Track adoption issues and high-impact known problems
- Coordinate release communications and customer-facing troubleshooting

### Goals
- Improve adoption and customer satisfaction
- Reduce avoidable support demand
- Ensure customers receive timely, accurate release and incident guidance

### Typical Communication and Decision Responsibilities
- Advocate for customer and support-impact priorities
- Coordinate support readiness and customer communications
- Escalate widespread, severe, or sensitive customer issues to the Product Manager and Project Manager

### Interaction Points
- Provides customer insights and feedback to the Product Manager
- Works with Developers and QA on known issues, supportability, diagnostics, and validation
- Coordinates announcements and troubleshooting with the Project Manager
- Partners with Operations / On-call Engineers during incidents and follow-up

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

