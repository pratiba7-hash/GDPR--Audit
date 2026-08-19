Saturday 11:56 AM
Alex-Citeon_Autonomous_Agent_Project_Scope (2).pdf
PDF
Phase 1: Read and annotate

Read your teammate's data processing brief once without taking notes. Then read it again and annotate:

Mark every mention of personal data category and note whether special-category status applies or could be inferred
Circle anything unclear or that you would need to confirm before forming a view
Underline any data flow that crosses an EU border or involves a non-EU vendor
Flag any purpose that looks potentially incompatible with the original collection purpose

These annotations become the evidence base for your report.

Phase 2: Personal data and role map

Complete these two tables based only on what the brief tells you. Where the brief is silent, notice the gap.

Personal data summary:

Data categorySourcePurpose(s)Crosses EU border?Special category?				
				

Role map:

EntityRoleProcessing activityDPA needed?			
Client			
Builder (your teammate / their team)			
API / vendor (if any)			

For any international transfer you identify, note what transfer mechanism would be needed and whether the brief provides any evidence it is in place.

Phase 3: Clarifying questions log

Write down three to five questions you would need answered before finalizing your audit. For each:

What you need to know
Why it matters for the compliance assessment (which specific GDPR obligation it affects)
What you are provisionally assuming in the absence of an answer

This log is part of your deliverable.

Phase 4: Audit report

Write a structured audit report of no more than two pages.

Section 1: System summary Restate what the system does and what data it processes, in your own words. This confirms you understood the brief. (3–5 sentences)

Section 2: Data and role map Brief summary of the personal data categories identified, the controller/processor split, and any international transfer issues.

Section 3: Compliance findings

Use this structure for each finding:

Finding [number] — [Obligation or principle] Severity:* Blocking / Significant / Minor Description: What the requirement is and what the brief suggests about whether it is met. Recommended action: What the team should do. Escalation needed? Yes / No — and if yes, to whom.*

Severity guide:

Blocking — processing cannot begin or must stop without resolving this (eg, no legal basis for a processing activity; DPA missing for a processor that already handles personal data; DPIA required but not conducted)
Significant — processing can continue, but the risk is material and must be addressed (eg, unclear purpose limitation; international transfer mechanism undocumented; automated decision-making without an Article 22 safeguard)
Minor — good practice to address, does not block processing (eg, retention periods undefined for low-risk data; privacy notice missing one required element)

Section 4: Specific GDPR obligations checklist

Mark each as Appears met , Gap identified , or Cannot determine from brief :

ObligationAssessmentNote		
Lawful basis identified for each processing purpose		
Purpose limitation respected (not incompatible reuse)		
Data minimization (only necessary data collected)		
Controller/processor roles mapped and DPAs in place		
International transfer mechanism documented		
DPIA conducted if required		
Article 22 safeguard in place if automated decisions affect people		
Privacy notice covers AI processing		
Data subject rights can be operationalized within deadlines		

Section 5: Overall recommendation

One of three positions, with a one-paragraph rationale:

Clear to proceed — no blocking findings; minor issues noted for remediation
Proceed with conditions — significant findings must be resolved before or shortly after go-live; specify conditions
Do not proceed — one or more blocking findings; must be resolved before any personal data is processed

Section 6: What this report is not Standard disclaimer: this report is not a legal opinion, not a DPIA, and not a certification of compliance. The client should obtain legal review before relying on this assessment.

Phase 5: Debrief conversation

Run the debrief in this sequence:

Auditor presents — walk through your audit report without interruption. Your teammate listens.
Builder responds — your teammate has five minutes to provide context, clarify choices, or flag information not captured in the brief.
Compare legal basis selections — each person reveals what legal basis they chose for the primary processing purpose. If they differ, discuss which is stronger and why.
Compare DPIA conclusions — did both audits agree on whether a DPIA is required? If not, work through the EDPB criteria together until you reach agreement or identify the specific ambiguity.
Compare gap lists — what did the self-audit catch that the external audit missed? What did the external audit catch that the builder missed?
Joint closing note — together, write two to three sentences answering: What does this debrief reveal about GDPR self-assessment specifically — what kinds of gaps are difficult to catch in your own work?

The joint closing note is a required deliverable. Include it in your submission.

Reinforce

If you finish the core tasks early:

Review the clarifying questions your teammate logged about your own system. Which questions can you not answer from your current project documentation? What does that suggest about your documentation gaps?
Identify one finding from your teammate's report that you, as the builder, initially disagreed with. After the debrief, do you still disagree? Write a one-paragraph reflection.

Completed the full GDPR audit package based solely on Alex’s brief.

It includes:

Annotation evidence register
Personal data and role maps
International-transfer assessment
Five clarifying questions with provisional assumptions
Two-page structured audit report
Seven severity-rated findings
GDPR obligations checklist
“Do not proceed” recommendation
Debrief worksheet
Draft joint closing note for confirmation with Alex
Official GDPR reference points

Download 
Citeon_GDPR_External_Audit.docx

Citeon_GDPR_External_Audit.docx
Document
Yesterday 7:22 PM
make it simpler 

Done — I simplified the language and reduced the document from eight pages to five while keeping all required sections.

Download the simplified GDPR audit

Citeon_GDPR_External_Audit.docx
Document
Yesterday 9:05 PM

add comments to the doc:. Builder responds — Context, corrections, design choices, and facts absent from the brief
Citeon is intended as a B2B AI visibility analysis and recommendation tool. Its primary purpose is to assess how a business appears across AI search platforms and provide the client with an AI Visibility Score and recommended improvements. The intended use is marketing and business visibility, not decisions about individuals. The system should prioritize publicly available business information and avoid collecting patient records, private client information, sensitive communications, or other unnecessary personal data. CRM, Gmail and Google Sheets integrations should not automatically mean that all content in those systems is ingested. Any future integrations should be limited to the minimum fields required for the specific client-requested function. The current product should therefore be designed around data minimization, restricted ingestion and business-level analysis rather than individual profiling.
This addresses an important uncertainty in the audit, which states that the brief did not define what fields or workflows the CRM, Gmail and Sheets integrations would actually use.
3. Compare legal bases
Builder choice:
 Contract for processing necessary to perform the visibility scan and deliver the requested client report. Legitimate interests should be assessed for limited analysis of publicly available business-web information.
Agreed choice/reason:
 We agree with the auditor’s provisional position. Contract is the appropriate starting basis where processing is necessary to provide the service requested by the client. A documented legitimate-interests assessment should be completed where Citeon relies on public-web information involving identifiable professionals. Broad Gmail or CRM ingestion and secondary use of client data for product improvement should not occur automatically. Each additional purpose needs its own lawful-basis and necessity assessment.
This follows the audit’s recommendation to document the data, purpose, necessity, Article 6 basis, recipients and retention for each processing purpose.
4. Compare DPIA conclusions
Builder:
 DPIA screening should be completed before Citeon processes live personal data. A full DPIA should be completed if the final implementation creates processing likely to result in high risk.
Agreement or exact ambiguity:
 We agree with the auditor. The current Citeon use case is intended to produce advisory business-marketing reports rather than automated decisions with legal or similarly significant effects on individuals. However, the final risk depends on the scale of scraping, whether information from multiple sources is combined, whether sensitive information can enter the system, and how future integrations operate. The DPIA decision should therefore be documented after the actual data flows and vendor configuration are confirmed.
The external audit similarly concludes that AI use alone does not automatically require a DPIA, but Citeon’s collection, matching, profiling, scale or possible sensitive-data processing may create a high-risk situation.
5. Compare gap lists
Self-audit caught / external missed:
 The builder has more context about Citeon’s actual intended use, including that the visibility score is designed to evaluate business/brand visibility and provide marketing recommendations rather than make significant decisions about individuals. The builder can also clarify which integrations are actually active, which are planned, and what information they need to access.
External caught / builder missed:
 The external audit identified several implementation-level GDPR risks that can easily be overlooked during product development: personal data reproduced in workflow logs, embeddings and vector databases, vendor hosting locations and international transfers, Article 28 processor agreements, deletion across vectors/caches/logs, tenant isolation, secondary reuse of CRM/email information, and the possibility that public website scraping could capture testimonials or sensitive information.
These issues are specifically identified throughout the external audit.
6. Joint closing note — required deliverable
The debrief showed that GDPR self-assessment is weakest where the builder treats technical components as neutral plumbing: logs, vectors, integrations, vendor locations and secondary reuse can disappear from view even though they determine legal roles and safeguards. External review more readily exposes missing evidence, while the builder is better placed to explain actual settings and necessity. A reliable assessment therefore needs both perspectives and documentation that makes hidden implementation choices auditable.
Confirmed jointly by: Asal / Citeon Builder and Prati / External Auditor
 Date: 18 August 2026
This preserves the required joint closing language contained in the assignment.
Optional reflection
Finding initially disputed:
 Whether Citeon’s website scraping and AI analysis necessarily create a high-risk GDPR processing activity requiring a full DPIA.
After the debrief, do you still disagree and why?
Partially. I agree that Citeon should complete and document DPIA screening before processing live personal data. However, I do not think a full DPIA should automatically be required simply because Citeon uses AI and analyzes public business websites. Citeon is intended to evaluate business visibility and provide marketing recommendations, not make legal, employment, healthcare, credit or other significant decisions about individuals. I agree that a full DPIA should be completed if the final implementation involves large-scale personal-data processing, sensitive information, extensive profiling, combining multiple personal-data sources, or another factor that makes the processing likely to result in high risk.
That position matches the audit’s conclusion that screening should occur before go-live while the requirement for a full DPIA depends on the final risk profile.
One important point for your class discussion: Prati’s report currently says “DO NOT PROCEED” with live personal data until the blocking prerequisites are resolved. That does not mean Citeon itself cannot continue development. The audit explicitly says testing with synthetic or demonstrably anonymized data can continue while you resolve lawful bases, DPAs, vendor/transfer documentation, DPIA screening, minimization, transparency, deletion and security controls

Done — Alex’s comments, agreed conclusions, joint closing note, reflection, and class clarification have been added.

Download the updated GDPR audit

Citeon_GDPR_External_Audit.docx
Document
add final to the doc name 

Done — renamed with “Final.”

Download Citeon_GDPR_External_Audit_Final.docx

Citeon_GDPR_External_Audit_Final.docx
Document
Today 10:16 AM
can you audit my "supplier agent in same format " and give me report as i am doing gdpr self assessment

Completed the GDPR self-assessment for your Supplier Evaluation Agent in the same simplified format.

It includes the data and role maps, six clarifying questions, lawful-basis assessment, seven findings, two-page audit report, checklist, recommendation and debrief form.

Download 
Supplier_Agent_GDPR_Self_Assessment_Final.docx

Supplier_Agent_GDPR_Self_Assessment_Final.docx
Document
write a description in readme.md to add to github which includes gdpr self asssessment and citeon and other projects of alex

Created the GitHub-ready README with:

Supplier Agent overview and architecture
GDPR self-assessment
EU AI Act self-assessment
External GDPR and EU AI Act audits of Alex’s Citeon project
Related bootcamp projects
Peer-audit lessons and disclaimer

Download 
README.md

README.md
Document

Library
/
GDPR_audit
/
README.md
AI Governance and Compliance Portfolio

This repository documents practical AI governance work completed during the Ironhack AI Consulting & Integration Bootcamp. It combines the development of an autonomous supplier-risk agent with GDPR and EU AI Act assessments applied to both my own system and a teammate's AI project.

The aim is to show that AI development is not only about building a working technical solution. It also requires clear purposes, responsible data use, human oversight, transparency, risk assessment and documented controls.

1. Autonomous Supplier Evaluation & Risk Assessment Agent

The Autonomous Supplier Evaluation & Risk Assessment Agent is a decision-support prototype for initial supplier due diligence. A user submits a supplier name and optional stock ticker through Telegram. The agent researches the supplier, evaluates available evidence and produces a structured risk report and recommendation.

Main workflow
Telegram → n8n → FastAPI → LangGraph workflow → LangChain ReAct agent
         → MCP tools → external data sources → scoring/report generation
         → Telegram confirmation and Notion report
Technology stack
Python and FastAPI
LangGraph and LangChain ReAct
Model Context Protocol (MCP)
OpenAI gpt-4o-mini
Tavily, NewsAPI, OpenSanctions and Alpha Vantage
n8n, Telegram and Notion
Pinecone considered as an optional future evidence store
Main outputs
Supplier profile and market position
Recent news and risk signals
Financial overview
Sanctions and compliance findings
Evidence sources and limitations
Overall score, risk level and recommendation
Recommendations such as Approved, Manual Review or High Risk

The agent is designed to support a human reviewer. It should not independently make a final or legally binding procurement decision.

2. GDPR Self-Assessment — Supplier Agent

A GDPR self-assessment was completed to identify where a company-focused supplier tool may still process personal data. The main input is normally a company name, but research sources can include personal data relating to:

Telegram users and chat IDs
Directors and company representatives
Beneficial owners
Sole traders
Sanctioned or watchlisted individuals
People named in adverse news reports
Derived risk assessments linked to identifiable people
Main GDPR findings
Lawful basis: Legitimate interests is the strongest provisional basis for proportionate public-source supplier due diligence. A written Legitimate Interests Assessment is still required.
Criminal-offence data: News and sanctions sources may contain criminal allegations or conviction data. Article 10 GDPR authority must be confirmed before processing this information.
Human review: The system's risk label could strongly influence procurement. Meaningful human review must be mandatory and recorded before a supplier is approved or rejected.
Accuracy and fairness: Sanctions matching and adverse-news research can create false matches or outdated conclusions. The report must distinguish verified facts from allegations and provide correction or challenge procedures.
Processors and transfers: Vendor roles, Data Processing Agreements, hosting locations, sub-processors and international-transfer safeguards must be documented.
DPIA: DPIA screening is required before live use. A full DPIA is likely if personal information affects scoring, several datasets are combined or results have significant consequences.
Security and retention: Retention, deletion, authentication, access control, tenant isolation and incident-response procedures must be implemented and tested.
GDPR conclusion

Do not use the agent for live personal-data supplier decisions yet.

Development can continue using synthetic data or data limited to legal entities. Live use should begin only after lawful bases, Article 10 authority, DPAs, transfers, human review, DPIA screening, accuracy controls, rights handling, deletion and security measures are addressed.

3. EU AI Act Self-Assessment — Supplier Agent

The Supplier Agent was also assessed under the EU AI Act. Its intended use is initial supplier due diligence and decision support, not autonomous final procurement decision-making.

The current prototype is provisionally treated as a non-high-risk decision-support system, provided that:

It is not used for a prohibited purpose.
It does not make final procurement decisions without meaningful human review.
Users know that the report and recommendation are AI-generated.
Sources, limitations and uncertainty are presented clearly.
Logs and documentation support traceability.
The system is monitored for hallucinations, false matches and unreliable risk signals.

The classification must be reviewed if the system's purpose, users or decision authority changes.

4. External Peer Audit — Citeon AI Visibility Agent

I also completed an external governance review of Alex's Citeon AI Visibility Agent.

Citeon is a B2B tool that evaluates how visible a business is across AI search platforms such as ChatGPT, Claude, Gemini and Perplexity. It compares competitors, calculates an AI Visibility Score and produces a PDF report with prioritized recommendations.

Citeon technology described in the project scope
OpenAI GPT-5
Pinecone and OpenAI embeddings
LangGraph and n8n
Website scraping
CRM, Gmail and Google Sheets integrations
Vector database and PDF reporting
External GDPR audit of Citeon

The external GDPR audit examined possible personal data in websites, CRM records, emails, logs, embeddings and AI-generated scores. Key concerns included:

Undefined lawful bases for each processing purpose
Possible secondary use of CRM or Gmail information
Collection of testimonials or sensitive information through website scraping
Controller, processor and sub-processor responsibilities
Article 28 Data Processing Agreements
International transfers and vendor hosting locations
Personal data retained in workflow logs, caches and vector databases
Privacy notices and data-subject rights
DPIA screening, deletion, tenant isolation and security controls

The audit concluded that Citeon should not process live personal data until the blocking requirements are resolved. Development and testing may continue with synthetic or demonstrably anonymized data.

External EU AI Act audit of Citeon

Citeon received a provisional minimal-risk / non-high-risk classification because its intended purpose is business visibility and marketing advice rather than decisions that produce legal or similarly significant effects on individuals.

The review nevertheless identified the need to assess Article 50 transparency duties, clearly disclose AI-generated analysis, document system limitations and review the classification if the tool is later used for higher-impact decisions.

5. What the Peer-Audit Process Demonstrated

The self-assessment and peer-audit exercise highlighted an important difference between the builder's and the auditor's perspectives:

The builder understands the intended workflow, active integrations and technical design choices.
The external reviewer is more likely to notice missing evidence, unclear legal roles, hidden data in logs and embeddings, vendor transfers, secondary reuse and weak challenge procedures.

Reliable AI governance requires both perspectives. Technical components such as APIs, logs, vector stores and workflow integrations are not neutral plumbing; they affect legal responsibilities, data flows and safeguards.

6. Related AI Projects

This governance work builds on other projects completed during the bootcamp:

AI Recruitment Candidate Qualification Agent — Telegram CV intake, job-description retrieval, structured candidate scoring and Airtable storage.
RAG with Relevance Scoring and Reranking — vector retrieval, cosine similarity and LLM-based reranking.
MCP Daily Digest — market/news tools connected through MCP with automated email delivery.
Complaint Processing with LangGraph — a state-based workflow covering intake, validation, investigation, resolution and closure.
Telegram-to-Airtable Talent Acquisition Bot — automated extraction, model processing and structured database storage.
7. Important Disclaimer

The assessments in this repository are educational governance reviews. They are not legal opinions, formal DPIAs or certifications of compliance. A production deployment should be reviewed by qualified legal, privacy, security and procurement specialists.

Author

Prathibha Srinivas
AI Consulting & Integration — Ironhack
Background in Global Talent Acquisition, HR operations and AI-enabled workflow design
