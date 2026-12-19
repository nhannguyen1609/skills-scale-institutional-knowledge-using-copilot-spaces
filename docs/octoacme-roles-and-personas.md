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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators protect team focus and help the team improve flow, collaboration, and predictable delivery. They facilitate agreed ceremonies and coach teams on continuous improvement.

### Responsibilities
- Facilitate standups, planning, retrospectives, and other agreed delivery ceremonies
- Identify and remove team-level impediments
- Coach the team on process, self-management, and sustainable pace
- Improve work visibility and help the team manage cycle time and work-in-progress

### Goals
- Maintain a healthy, collaborative delivery rhythm
- Reduce avoidable blockers and process delays
- Help teams inspect outcomes and continuously improve

### Typical Communication and Interactions
- Work with **Project Managers** on delivery risks, dependencies, and escalations
- Support **Developers** by surfacing blockers and promoting sustainable engineering practices
- Collaborate with **Product Managers** on backlog readiness, prioritization changes, and sequencing
- Facilitate cross-team handoffs and ensure decisions and actions are visible

---

## Quality Assurance Leads

### Role Summary
Quality Assurance Leads define and coordinate the test approach for a project. They ensure acceptance criteria are testable and that quality risks are addressed before release.

### Responsibilities
- Define test strategy and quality gates
- Validate acceptance criteria and coordinate automated and manual testing
- Identify quality risks and participate in release readiness reviews
- Track defects and verify fixes before closure

### Goals
- Prevent defects and reduce escaped issues
- Provide clear evidence that release criteria are met
- Improve testability and defect feedback loops

### Typical Communication and Interactions
- Partner with **Developers** on testability, automation, reproduction, and defect resolution
- Confirm acceptance expectations with **Product Managers**
- Coordinate quality gates and release evidence with **Project Managers**
- Work with **DevOps / Platform Engineers** on test environments and continuous testing

---

## Release Managers

### Role Summary
Release Managers coordinate controlled delivery of changes to production. They align schedules, approvals, deployment execution, rollback readiness, and stakeholder communications.

### Responsibilities
- Maintain the release plan and deployment calendar
- Confirm prerequisites and obtain required approvals
- Coordinate deployment steps and rollback or mitigation plans
- Announce releases and communicate operational impact

### Goals
- Deliver releases safely and predictably
- Minimize deployment risk and customer disruption
- Ensure teams follow consistent release practices

### Typical Communication and Interactions
- Align release scope and timing with **Project Managers**
- Confirm test and quality evidence with **Quality Assurance Leads**
- Coordinate deployment and observability with **Developers** and **DevOps / Platform Engineers**
- Work with Support / Customer Success and Operations teams on readiness and known issues

---

## DevOps / Platform Engineers

### Role Summary
DevOps / Platform Engineers provide the infrastructure, delivery pipelines, environments, and operational capabilities that enable reliable software delivery.

### Responsibilities
- Maintain CI/CD pipelines and deployment tooling
- Provision and operate shared environments and infrastructure
- Improve observability, reliability, and platform self-service
- Define infrastructure and operational guardrails

### Goals
- Increase delivery speed without compromising safety
- Improve deployment, monitoring, and recovery capabilities
- Reduce repeated operational work through automation

### Typical Communication and Interactions
- Partner with **Developers** on build, deployment, and reliability requirements
- Support **Quality Assurance Leads** with test environments and automation
- Coordinate safe deployments and post-release monitoring with **Release Managers**
- Work with **Security Leads** on secure infrastructure and operational controls

---

## Support / Customer Success

### Role Summary
Support / Customer Success teams represent the customer's operational and product experience. They communicate feedback, reproduce issues, and help the team understand real-world impact.

### Responsibilities
- Triage customer feedback and incidents
- Reproduce and document issues for delivery teams
- Track known issues and communicate status to customers
- Summarize recurring themes and customer needs for backlog planning

### Goals
- Improve customer satisfaction and issue resolution time
- Ensure customer impact informs prioritization
- Improve release and incident communications

### Typical Communication and Interactions
- Share customer outcomes and recurring needs with **Product Managers**
- Collaborate with **Developers** and **Quality Assurance Leads** on defects and verification
- Coordinate release impact and communications with **Project Managers**
- Support **Release Managers** with readiness, known-issue information, and announcements

---

## Security Leads

### Role Summary
Security Leads guide security risk management and ensure proposed solutions meet security requirements throughout the project lifecycle.

### Responsibilities
- Define applicable security requirements and review significant risks
- Coordinate threat modeling, security testing, and remediation
- Advise teams on secure design and implementation practices
- Support incident response and security escalation

### Goals
- Reduce security exposure and avoidable vulnerabilities
- Embed security decisions early in delivery
- Maintain clear ownership and traceability for security risks

### Typical Communication and Interactions
- Advise **Developers** and **DevOps / Platform Engineers** on secure implementation and infrastructure
- Coordinate security validation with **Quality Assurance Leads**
- Escalate and track security risks with **Project Managers**
- Help **Product Managers** evaluate security trade-offs and compliance requirements

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

