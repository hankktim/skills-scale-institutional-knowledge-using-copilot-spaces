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

## Project Sponsor / Steering Committee

### Role Summary
The Project Sponsor (or Steering Committee) provides senior-level direction, sponsorship, and governance, ensuring the project remains aligned with organizational priorities and has the support needed to succeed.

### Responsibilities
- Own the business case and confirm the project's strategic objectives
- Secure or coordinate funding, staffing, and organizational support
- Make or escalate decisions on major scope, priority, and resource trade-offs
- Review progress against intended outcomes and approve significant changes
- Remove organizational blockers that are outside the delivery team's authority

### Goals
- Realize the intended business outcomes and benefits
- Ensure project investment and decisions remain strategically aligned
- Resolve escalations promptly and provide clear governance

### Typical Communication
- Stage-gate or steering reviews and executive status summaries
- Escalation briefs and decision requests from the Project Manager
- Outcome and priority discussions with the Product Manager

### Interactions with Existing Roles
- Partners with the Project Manager on governance, resource constraints, major risks, and escalations; the Project Manager coordinates delivery but does not replace sponsor-level approvals.
- Aligns with the Product Manager on strategic outcomes and priority changes; the Product Manager continues to own product direction and backlog ordering.
- Supports Developers by resolving organizational blockers without directing day-to-day technical implementation.

---

## Business Analyst

### Role Summary
Business Analysts connect stakeholder needs and business processes to clear, actionable requirements that the project team can validate and deliver.

### Responsibilities
- Elicit, analyze, and document stakeholder needs and current or desired workflows
- Clarify functional and non-functional requirements, assumptions, and constraints
- Help define acceptance criteria and trace requirements to project outcomes
- Identify requirement gaps, conflicts, and changes, and communicate their impact

### Goals
- Give stakeholders and delivery teams a shared understanding of the problem and expected results
- Reduce ambiguity, rework, and missed requirements
- Keep requirements traceable as scope and priorities evolve

### Typical Communication
- Stakeholder interviews and requirements workshops
- Process maps, user stories, and acceptance criteria
- Requirements reviews and change discussions with the delivery team

### Interactions with Existing Roles
- Works with the Product Manager to translate product goals and user needs into requirements; the Product Manager retains ownership of product priorities and roadmap decisions.
- Coordinates with the Project Manager to capture dependencies, plan analysis work, and assess the delivery impact of requirement changes.
- Clarifies requirements and edge cases with Developers, who advise on feasibility and implementation options.

---

## Technical Lead / Architect

### Role Summary
The Technical Lead (or Architect) guides the technical approach and helps ensure the solution is secure, maintainable, and consistent with relevant architecture and engineering standards.

### Responsibilities
- Lead technical design and document significant architecture decisions
- Coordinate technical estimates, interfaces, and integration dependencies
- Identify technical risks and propose mitigations or alternatives
- Support code and design reviews and promote engineering standards
- Communicate technical constraints and operational considerations early

### Goals
- Deliver a coherent, reliable technical solution
- Make technical decisions transparent and appropriately reviewed
- Balance delivery needs with maintainability, reliability, and quality

### Typical Communication
- Technical design documents and architecture decision records
- Design and code reviews, engineering planning, and integration discussions
- Technical risk updates with the Project Manager and Product Manager

### Interactions with Existing Roles
- Guides and supports Developers in implementation while leaving day-to-day task ownership with the team.
- Shares estimates, dependencies, and technical risks with the Project Manager, who incorporates them into delivery plans and status reporting.
- Explains feasibility, constraints, and trade-offs to the Product Manager, who makes product scope and priority decisions in collaboration with stakeholders.

---

## QA / Test Lead

### Role Summary
The QA (Quality Assurance) / Test Lead coordinates quality planning and validation so that the team can assess whether the solution meets requirements and is ready for release.

### Responsibilities
- Define a risk-based test approach, coverage, and quality checkpoints
- Coordinate test execution across appropriate levels and environments
- Track defects, clarify severity and impact, and verify fixes
- Report quality risks and evidence of readiness against agreed criteria
- Promote prevention practices and continuous improvement in quality

### Goals
- Detect important issues early and reduce escaped defects
- Provide transparent evidence for acceptance and release decisions
- Make quality ownership collaborative across the delivery team

### Typical Communication
- Test plans, test results, and defect reports
- Quality reviews and acceptance discussions
- Readiness updates with Developers, Product Manager, and Project Manager

### Interactions with Existing Roles
- Partners with Developers on testability, automated coverage, and defect resolution; quality is a shared responsibility, not limited to QA.
- Collaborates with the Product Manager to align validation with requirements and acceptance criteria; the Product Manager determines product acceptance.
- Reports quality risks and checkpoint status to the Project Manager, who coordinates schedule, dependencies, and escalation.

---

## Release / Change Manager

### Role Summary
The Release / Change Manager coordinates the planning, approvals, and communications needed to introduce a change or release safely and predictably.

### Responsibilities
- Maintain release scope, schedule, dependencies, and change records
- Coordinate required change approvals and release readiness reviews
- Align deployment and rollback planning with technical and quality owners
- Communicate release timing, impacts, and stakeholder actions
- Track release issues and ensure follow-up actions have owners

### Goals
- Make releases predictable, controlled, and well communicated
- Reduce avoidable deployment and change-related disruption
- Ensure readiness gaps and approvals are visible before release

### Typical Communication
- Release calendars, change records, and readiness checklists
- Go/no-go coordination and deployment communications
- Post-release updates with delivery and operations teams

### Interactions with Existing Roles
- Coordinates timelines and dependencies with the Project Manager, who owns the overall project plan and delivery reporting.
- Works with Developers and the QA / Test Lead to confirm technical, test, and rollback readiness.
- Aligns release scope and user-facing impacts with the Product Manager, who owns product priorities and acceptance decisions.
- Coordinates operational handoff and support readiness with the Operations / Service Owner.

---

## Operations / Service Owner

### Role Summary
The Operations / Service Owner is accountable for the operational health and ongoing support of the service, including readiness to receive project outputs into production or ongoing service.

### Responsibilities
- Define monitoring, alerting, support, and service-level needs
- Review operational, reliability, security, and support readiness
- Confirm ownership, documentation, access, and runbooks for handoff
- Participate in incident preparation and capture operational feedback after release

### Goals
- Ensure services remain supportable, observable, and reliable after delivery
- Avoid unclear ownership or preventable operational gaps at handoff
- Feed operational learning back into product and engineering improvements

### Typical Communication
- Operational readiness reviews and service documentation
- Runbooks, monitoring plans, and support handoff notes
- Incident and post-release reviews with the delivery team

### Interactions with Existing Roles
- Collaborates with Developers and the Technical Lead on reliability, observability, and supportability requirements; engineering owners implement the agreed solution.
- Coordinates with the Project Manager on operational dependencies, risks, and handoff timing.
- Works with the Release / Change Manager to confirm release, rollback, and support readiness before transition.
- Shares service health and user-impact information with the Product Manager to inform product improvements and priorities.

---

## Applying these roles

These personas describe responsibilities, not mandatory separate positions. On smaller projects, one person may cover multiple roles, or a role may be shared across a team. Make the owner for each decision and responsibility explicit, and involve the relevant roles when their expertise or approval is needed. A role's responsibilities do not transfer decision authority implicitly: for example, the Product Manager owns product priorities, the Project Manager coordinates delivery, and the Sponsor or Steering Committee provides executive direction and major approvals.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
