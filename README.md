# Bot Minds - Smart OD & Leave Request AI Agent

## Team Details
**Team Name:** Bot Minds  

**Team Members:**  
- Sowndharya G (Leader)  
- Srinagapriya A  
- Vanitha N  
- Vishwa J  

---

## Problem Understanding and Scope

### Problem Statement
In most colleges, OD, leave, and permission requests are still handled manually, causing delays, confusion, and lack of real-time tracking. Existing systems do not route requests smartly based on type (e.g., OD requires CC → HOD approval, hostel leave involves Warden).  

We propose a **smart AI agent built via Inya.ai** to automate request flows, verify rules like attendance eligibility, and route to the correct approver. This ensures faster, paperless, and transparent approvals, reducing human error and improving communication.

---

## Target Documents & Formats

### Types of Documents Handled
- **Medical Certificates:** Shared via cloud links (PDF/JPEG/PNG)  
- **Student ID Verification:** Text input matched against stored records  
- **Attendance Records:** Auto-validated from Google Sheets  
- **OD/Leave Request Details:** Reason, date, event via chat/voice  
- **Hostel Leave Information:** Dates, reason, guardian contact  

### Supported Input Formats
- Chat or Voice Input (voice transcribed to text using NLP)  
- Cloud Document Links (Google Drive, OneDrive)  
- Mail-based Communication (approvals via Mailchimp or SendGrid)  
- Google Sheet Integration (attendance & OD history tracking)  

### Types of Identifiable Data (PII) to Detect & Redact
- Student Names, Roll Numbers / IDs  
- Leave/OD Dates & Reason  
- Hostel Address/Room Info  
- Guardian Contact Numbers  
- Linked Documents (medical proofs)  



## User Personas / End Users
- **Primary Users:** Students, Class Counselors (CC), HODs  
- **System Admins:** Backend monitoring, DB & Sheet management  
- **Optional Stakeholders:** College Admins, Event Organizers, Parents/Guardians  



## Proposed Solution & Approach

### High-Level Architecture
1. **AI/ML Models:**  
   - SpaCy: Intent detection, key info extraction  
   - Transformers (GPT/BERT): Smart chat/voice understanding  
   - Inya.ai Rule Engine: Attendance %, OD count checks, routing  
   - Email API (SendGrid/Mailchimp): Approval notifications  

2. **Data Strategy:**  
   - Collection: Requests & attendance stored via Inya.ai & Google Sheets  
   - Simulation: Dummy student data for testing  
   - Annotation: Sample requests labeled for AI extraction  
   - Evaluation: Responses verified for accuracy  

### Innovation / Unique Selling Points (USP)
- **Voice + Chat-Based OD Automation** – first-of-its-kind in colleges  
- **No App, No Uploads** – cloud-based, fully paperless workflow  
- **Rule-Based AI + Real Data Check** – live attendance & OD tracking  
- **Real Workflow Simulation** – automated Student → CC → HOD approval flow  



## Intended UI/UX Design
- Students interact via chat or voice using Inya.ai  
- Staff receive structured email summaries for approval  
- Mobile-friendly, simple, and clean interface  



## Input & Output Format Expectations

### Input
- Text/voice input (OD reason, date, roll no)  
- Google Drive links for documents (PDF, JPEG)  
- Google Sheets for attendance data  

### Output
- Email summaries to approvers  
- Chat/email confirmation to student  
- Logs stored in Google Sheet or backend DB  



## Accessibility & Ease of Use
- Simple chat/voice interface, no technical skills required  
- Mobile-first, no app needed  
- Multilingual-friendly (Tamil, Hindi adaptable)  
- Low data usage, suitable for rural areas  



## Live Demo
Try the AI chat demo here: [Click to Open](https://app.inya.ai/chat-demo/ae706777-c8b4-4904-ac34-25da99b363d3)



## Contact
For any queries or collaboration, contact the team at: `vanithanallapan@gmail.com`
