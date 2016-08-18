## Recursively search a directory for in-file text and output results to file.

    C:\Users\rprobst>powershell
    Windows PowerShell
    Copyright (C) 2013 Microsoft Corporation. All rights reserved.
    
    PS C:\Users\rprobst> cd C:\LocalDevelopment
    PS C:\LocalDevelopment> get-childitem -include *.dtsx -rec | select-string -pattern "SR1JHA01" | 
    Out-File sr1jha01.txt -append -width 1000

## Query AD group membership -Recursively | format table
`Get-ADGroupMember G_SSRS_EDM -Recursive | ft`