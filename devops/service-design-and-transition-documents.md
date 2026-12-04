# The documents a service needs, by time and by stakeholder

Third entry in the DevSecOps for Linux, applied series. The [previous entry](pdca-deming-wheel-applied-to-devsecops-work.md) follows chapter 2 of Marco Antonio Carcano's *[DevSecOps and DevOps for Linux: The Foundations](https://link.springer.com/book/9798868820762)* through service design, up to the go or no-go decision. The same chapter then lists the documents that design produces (its Table 2-3) and the steps of the next process, *service transition* (its Table 2-4). This entry gathers the documents from both, then puts them in order twice: by when they are written, and by who they are for.

A few terms first:

- A *service instance* is one deployment of the service in one environment, such as test or production. The *promotion flow* is the order in which a release moves through the environments, one environment at a time.
- *Go-live* is the delivery to production, when the service is advertised and becomes officially available and supported. A *smoke test* is a short check that the main functions work, run just before.
- A *CMDB* (configuration management database) is the inventory of an organisation's IT components and how they depend on each other.
- An *SLA* (service level agreement) sets the availability and the support team's response time for a service. An *OLA* (organisational level agreement, in the book's words) does the same for a service used only inside the organisation.
- A *RACI matrix* names, for a piece of work, who is **R**esponsible (does it), **A**ccountable (answers for it), **C**onsulted and **I**nformed. The book takes it from *ITIL*, a widely used framework of IT service management practices.
- A *WBS* (work breakdown structure) is introduced in the previous entry; the section below gives the book's full definition.

## The design documents

Table 2-3 lists the four documents of the service design process:

| Document | What it holds | When |
|---|---|---|
| Project Data Sheet (PDS) | A short business document, often under three pages: the project's aim and scope, the business value, the milestones, a rough cost, and just enough technical detail for business people to understand the outcome | Started at the very beginning, usually completed just before the go or no-go |
| High-Level Design Document | The architecture: the components and their dependencies, the platforms they need (operating systems, databases), and a high-level description of backup and restore | Initial design |
| Solution Design Document | Each component of the high-level design, its purpose and expected outcome in a few words, and in full detail the interfaces to build: endpoints, input and output formats, authentication and authorisation | Initial design |
| WBS Document | For project management: every step to deliver the project to production. For each step, the kind of professionals involved, the expected elapsed time and cost, and the steps that must come first | After the live demo is approved |

The WBS is more than a list of steps. The book insists on the dependencies, because they show which steps can run at the same time, and parallel steps shorten the delivery. As an option, it adds a timeline without dates that shows, period by period, which steps run in parallel. With people, durations and costs on every step, the next step, the estimate, is mostly a sum.

The book's design steps add two records of their own (see the [previous entry](pdca-deming-wheel-applied-to-devsecops-work.md#the-books-service-design-steps)): the *risk assessment and treatment* every service must go through before it goes live, and the exceptions to the company-wide design standards, each one accepted by the enterprise architect and the security team.

When a service comes back through design from continuous improvement, these documents are amended to describe the improvements, not written again.

Carcano's article [SDD Template – Software Design Document For A Kubernetes Service](https://grimoire.carcano.ch/blog/sdd-template-software-design-document-for-a-kubernetes-service/) uses other names for close documents. Its *High Level Design Document* is the business one, with costs and benefits, like the book's PDS. Its *Software Design Document* is the one the implementers work from, like the book's Solution Design Document, and it follows a company-wide Software Design Document that sets the standards every project complies with. The article also gives each deployment its own document: for a small deployment, a diagram with a few details and a testing report; for a large one, a Deployment Plan Document.

## The service transition steps

Service transition designs and delivers the service instances, one environment at a time, following the promotion flow. Table 2-4 lists its steps; the right column is what each one leaves behind.

| Step | What the book asks for | What it produces |
|---|---|---|
| Define the SLA or OLA | Pick the most relevant one from a short list of agreements used across the company, rather than one per service | The SLA or OLA of the instance |
| Define the RACI matrix | Responsible, accountable, consulted and informed teams and people, usually the same in every environment | The RACI matrix |
| Design the delivered instance | Instance names consistent across environments, designed from the High-Level Design Document | CMDB entries, or a Solution Delivery Document when the CMDB can't show the dependencies |
| Capacity check | Enough capacity and budget to deliver and maintain each instance. Governance's job rather than DevOps', but worth making sure it was done | A check, not a document |
| Work Organizational Structure (WOS) | From the WBS, the people and teams responsible for each task | The WOS |
| Design the processes | How users ask for a feature or a service (a service request) and report a bug or an incident. For a service used inside the company, the cost centre is a mandatory field of a service request. Ask the security team to review these processes, so they don't block the service just before or after it goes live | The service request and incident processes |
| Develop the automation tools and deliver | Ansible or Helm to deliver the service, update it, suspend it, back it up and restore it, and decommission it | The automation, and the documentation of the configuration management it relies on |
| Implement monitoring probes and metrics collecting | Probes check that a new version works before it gets live traffic; metrics find performance problems and drive automatic scaling in Kubernetes | Probes and metrics, not a document |
| Training | Mandatory before the handover: how to operate the service, how to use the support tools, where the official written documentation is | Training, and the operating documentation it points to |
| Publishing | Deliver the instance. In production this is the go-live, usually after a few smoke tests | The service, and the smoke test results |

The smoke test results become a *testing report* in the article's deployment document. When a change comes from continuous improvement, the book goes through most of these steps again, focused on the improvement, either on a new instance or as an online upgrade of the current one.

## By time

<figure>
<img src="service-documents-by-time.svg" alt="A time line in two stages. Service design: requirements, products and initial design, lab and live demo, WBS and estimate, then the go or no-go gate. Service transition, repeated for each environment: SLA or OLA and RACI, instance design and capacity, WOS and processes, automation and monitoring, training, then the go-live gate. Under it, each document sits where it is written: the Project Data Sheet from the start to the go or no-go; the High-Level Design Document, the Solution Design Document and the exceptions to company standards with the initial design; the WBS Document after the demo; risk assessment and treatment from the initial design to the go-live; then the transition documents, ending with a smoke test report before go-live. An arrow back to the start says that continuous improvement amends these documents." width="1000" height="500" loading="lazy">
<figcaption>The documents of a service along the design and transition steps. The grouping of steps on the line is this site's; the documents and their timing come from the book and Carcano's SDD article.</figcaption>
</figure>

Reading it from left to right:

- Only the PDS covers the whole design stage. It is the document the go or no-go is decided on, so it is completed last.
- The design documents come in two waves. The High-Level Design and Solution Design Documents come with the initial design; the WBS waits for the demo to be approved, so that nobody plans the delivery of a design the stakeholders haven't seen work.
- Risk assessment and treatment is the only record that spans both stages: planned in the initial design, it has to be finished before the go-live.
- Everything in transition is written again for each environment, except what the book says is usually the same everywhere, such as the RACI matrix.

## By stakeholder

<figure>
<img src="service-documents-by-stakeholder.svg" alt="Six columns, one per stakeholder, each listing the documents mainly written for it. Business: the Project Data Sheet. Project management: the WBS Document, the Work Organizational Structure and the RACI matrix. Architect and security team: the High-Level Design Document, risk assessment and treatment, and the exceptions to company standards. Engineering: the Solution Design Document, the Solution Delivery Document or CMDB entries, and the delivery automation with its documentation. Operations and support: the operating documentation and training, and the smoke test report. Users: the SLA or OLA, and the service request and incident processes." width="1000" height="420" loading="lazy">
<figcaption>The same documents, grouped by the stakeholder each one is mainly for, in the same colours.</figcaption>
</figure>

Where the book names a document's reader, the document is in that column: the PDS is for business people, the WBS for project management, the WOS for the people and teams it names, the exceptions for the enterprise architect and the security team, the training for the operational teams, and the SLA or OLA and the processes for the users and the support team. The other placements are this entry's reading:

- The High-Level Design Document goes to the architect and the security team, because it describes the components, the platforms and backup and restore, which is what they review.
- The Solution Design Document goes to engineering: the article writes its equivalent so that the people implementing the project can work as independently as possible.
- The Solution Delivery Document and the automation go to engineering too, since they deliver the instances.
- The smoke test report goes to operations, who take the service over after the go-live.

Most documents have more than one reader. The column says who a document is written for; the security team, for instance, also reviews the service request and incident processes.

## In a Git-based workflow

The same documents map onto the tools of the [previous entry](pdca-deming-wheel-applied-to-devsecops-work.md#the-same-loop-in-a-merge-request-workflow):

| Document | Where it can live |
|---|---|
| High-Level Design and Solution Design Documents | Markdown files in the service's repository, changed through merge requests, with an architecture decision record for each choice |
| WBS and WOS | An issue split into tasks, each with an estimate, the tasks it waits for and an assignee |
| Solution Delivery Document | The inventory of each environment, plus the CMDB entries |
| Delivery automation and its documentation | Ansible roles and Helm charts, with their README files |
| Operating documentation | Runbooks, linked from the alerts they answer |
| Smoke test report | The output of the pipeline job that runs the smoke tests before go-live |

## In short

- Design produces four documents: the PDS for the business decision, the High-Level Design Document for the architecture, the Solution Design Document for the implementers, and the WBS Document for project management, which lists each step with who does it, how long it takes, what it costs and what it waits for.
- Transition, run once per environment, adds the SLA or OLA, the RACI matrix, the instance design in the CMDB or a Solution Delivery Document, the WOS, the service request and incident processes, the automation and its documentation, the operating documentation and training, and the smoke test results.
- Risk assessment and treatment starts in design and has to be done before the go-live.
- Continuous improvement amends these documents; it doesn't start them over.
