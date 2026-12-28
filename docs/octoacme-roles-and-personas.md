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

## UX/UI Designers

### Role Summary
UX/UI Designers represent users in product decisions and translate customer and business needs into clear, accessible, and usable experiences.

### Responsibilities
- Research user needs and usability expectations
- Create interaction flows, wireframes, prototypes, and interface specifications
- Define usability requirements and contribute to acceptance criteria
- Review implementations for fidelity and accessibility
- Propose design improvements based on user feedback and metrics

### Interactions with Existing Roles
- Partner with Product Managers to clarify customer problems and validate proposed solutions
- Collaborate with Developers on feasibility, implementation details, and design trade-offs
- Work with QA/Testing to define usability checks and confirm acceptance criteria
- Provide Project Managers with design dependencies, estimates, and review milestones

### Goals
- Improve task success and customer satisfaction
- Create consistent, accessible experiences
- Reduce design rework through early collaboration

---

## Release Managers

### Role Summary
Release Managers coordinate the activities required to deliver validated changes safely and communicate release status and outcomes.

### Responsibilities
- Maintain release schedules and readiness checklists
- Coordinate approvals, deployment windows, and rollback plans
- Verify that release evidence, notes, and support information are available
- Coordinate production verification and stakeholder announcements
- Track release dependencies and escalate blocked releases

### Interactions with Existing Roles
- Align release scope and timing with Product Managers
- Work with Project Managers on milestones, dependencies, and stakeholder communication
- Coordinate build and deployment readiness with Developers
- Confirm test completion and production smoke-test coverage with QA/Testing
- Involve Security Leads and Customer/Support Representatives when their review or operational readiness is required

### Goals
- Deliver releases with minimal risk and disruption
- Make go/no-go decisions based on clear evidence
- Ensure teams and stakeholders know when and how changes are released

---

## Security Leads

### Role Summary
Security Leads set security expectations and guide teams in identifying, reducing, and responding to security risks.

### Responsibilities
- Define applicable security and compliance requirements
- Review threat models and security-sensitive designs
- Advise on vulnerability remediation and risk acceptance
- Guide security testing and incident response coordination
- Monitor critical security risks and escalation needs

### Interactions with Existing Roles
- Help Product Managers understand security constraints and risk trade-offs
- Collaborate with Developers on secure design and remediation
- Work with QA/Testing to ensure security checks are included in validation
- Support Project Managers with risk tracking, remediation plans, and escalations
- Coordinate release approval and rollback decisions with Release Managers for security-sensitive releases

### Goals
- Reduce security exposure across the project lifecycle
- Make security risks and mitigations visible and actionable
- Integrate security guidance early enough to avoid costly rework

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads turn project outcomes into measurable signals and help teams understand whether delivered work is achieving its goals.

### Responsibilities
- Define metrics, data requirements, and measurement plans
- Specify and validate telemetry and analytics events
- Analyze adoption, quality, and business outcomes
- Report findings and recommend data-informed adjustments
- Protect metric quality and consistency

### Interactions with Existing Roles
- Partner with Product Managers to define success metrics and evaluate outcomes
- Work with Developers to implement reliable telemetry and instrumentation
- Help QA/Testing validate tracking and reporting behavior
- Provide Project Managers with delivery evidence and outcome updates
- Share customer and usage findings with UX/UI Designers and Customer/Support Representatives

### Goals
- Provide trustworthy evidence for prioritization and delivery decisions
- Detect implementation gaps and unexpected outcomes
- Keep success measures aligned with the project goal

---

## Customer and Support Representatives

### Role Summary
Customer and Support Representatives bring user and operational experience into planning, validation, and release communication.

### Responsibilities
- Collect and summarize customer feedback and recurring support issues
- Represent customer readiness and support constraints
- Help validate real-world scenarios and support documentation
- Coordinate customer-facing communications and issue escalation
- Feed usage observations back into the product backlog

### Interactions with Existing Roles
- Inform Product Managers and UX/UI Designers about customer pain points and priorities
- Help Developers and QA/Testing evaluate representative scenarios and reproduction steps
- Work with Project Managers to surface operational risks and stakeholder concerns
- Support Release Managers with announcements, support enablement, and incident escalation
- Share findings with Data and Analytics Leads to identify patterns that metrics can validate

### Goals
- Improve real-world usability and supportability
- Reduce the gap between delivered features and customer expectations
- Improve readiness for adoption and issue response

---

## Scrum Masters or Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators improve team flow by facilitating agreed ceremonies, removing impediments, and reinforcing continuous improvement.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and other agreed ceremonies
- Identify and escalate process or dependency impediments
- Help teams limit work in progress and improve delivery flow
- Promote psychological safety and evidence-based improvement
- Track and follow up on agreed team actions

### Interactions with Existing Roles
- Coordinate with Project Managers on risks, capacity, and cross-team dependencies
- Work with Developers and QA/Testing to address delivery impediments and process barriers
- Partner with Product Managers to improve backlog readiness and expectation alignment
- Coordinate with UX/UI Designers, Release Managers, Security Leads, and Data and Analytics Leads when their participation is required
- Connect Customer and Support Representatives to feedback and improvement discussions

### Goals
- Reduce avoidable delivery friction
- Improve predictable and sustainable team flow
- Turn retrospective findings into measurable improvements

---

## Shared Accountability

No single role should be assumed to own work outside its scope. Use this lightweight responsibility model for cross-functional work:

- **Accountable:** the role that owns the decision or final outcome
- **Responsible:** the role that performs the work
- **Consulted:** roles whose expertise is required before or during work
- **Informed:** roles that need updates after decisions or outcomes

Teams should assign named owners for decisions in project plans, acceptance criteria, risk records, and release checklists. The Project Manager maintains transparency of dependencies and escalations, the Product Manager owns outcome and priority decisions, and each specialist role owns domain-specific guidance and evidence. Escalate unresolved ownership or cross-team dependencies through the project-level escalation path: Team-level triage, Project Manager, Product Lead, and Sponsor, with the Security incident runbook used for security incidents.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

