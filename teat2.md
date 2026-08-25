deployments table:

deployments
------------------------------------------------
id
agent_id
deployment_type
package_id
status_code
status_message
requested_at
started_at
completed_at

Example:

id    agent_id       type    package    status
------------------------------------------------
101   AGENT-10001    A       RAMCOSW    0
102   AGENT-10002    B       ZeroCipher 4
103   AGENT-10003    C       FileUpload 5
Type ko DB mein
A = RAMCOSW
B = ZeroCipher
C = FileUploader

Ya aur better:

deployment_types
-------------------------
code
name
package_id
active

Then:

A → RAMCOSW
B → ZeroCipher
C → FileUploader

Isse future mein D/E add karna easy hoga.

Client-side flow

Suppose Admin UI mein:

Deployment Type = A
Agent ID = AGENT-10001

Server:

A
↓
RAMCOSW package
↓
RAMCOSW.zip

Client:

Server
   ↓
AGENT-10001
   ↓
Deployment = A
   ↓
Download RAMCOSW.zip
   ↓
Extract
   ↓
Find RAMCOSW EXE
   ↓
Run
   ↓
Report status = 0

For B:

B
↓
ZeroCipher.zip
↓
Download
↓
Extract
↓
Find EXE
↓
Run
↓
status = 0

For C:

C
↓
FileUploader.zip
↓
Download
↓
Extract
↓
Find EXE
↓
Run
↓
status = 0
UI header mein status

Agar tum specifically Deploy header ke andar overall result dikhana chahte ho, to:

┌─────────────────────────────────────────────────────┐
│ DEPLOY                         ● SUCCESS: 12         │
│                                ● RUNNING: 3         │
│                                ● FAILED: 1          │
└─────────────────────────────────────────────────────┘

Aur individual deployment ke saamne:

RAMCOSW       AGENT-001     0 - SUCCESS
ZeroCipher    AGENT-002     4 - RUNNING
FileUploader  AGENT-003     5 - FAILED

Best design: UI sirf deployment request create karegi. Actual ZIP selection, download, extraction, execution aur result server + agent handle karenge. 0 tabhi set hoga jab agent actual deployment complete hone ke baad server ko success report kare—sirf ZIP download hone par nahi.