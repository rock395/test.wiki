                 JAVA SERVER
                     │
                     │
              Client requests
                     │
                     ▼
             Agent ID identify
                     │
                     ▼
          DB se deployment info
          ┌───────────────────┐
          │ File: A.zip       │
          │ Password: ******  │
          │ Version: ...      │
          └───────────────────┘
                     │
                     ▼
          Response to client
             filename + password
                     │
                     ▼
              CLIENT MACHINE
                     │
              Download ZIP
                     │
                     ▼
             Decrypt/Unzip ZIP
                     │
                     ▼
              Delete ZIP
                     │
                     ▼
            Find required EXE
                     │
                     ▼
                Run EXE
                     │
                     ▼
             Deployment done