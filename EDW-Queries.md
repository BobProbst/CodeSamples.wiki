## Review Logging

    SELECT process,
           description,
           starttime,
           DATEDIFF (MINUTE, LAG (starttime, 1, 0) OVER (ORDER BY id), starttime) AS duration
    FROM Reports.testing.quicklog
    WHERE sys_insert_date > '5/20/2022'
    ORDER BY id;

## Customer Profile Checklist
    --views
    [Common].[CustomerProfile]
    [Common].[ProductCentricRolling36Months]
    [Common].[vw_CustomerProfile_Brokerage]
    [Common].[vw_CustomerProfile_Deposits]
    [Common].[vw_CustomerProfile_Loans]
    [Common].[vw_CustomerProfile_Wealth]
    [Working].[vw_CustomerProfile_CustomerAttributes]
    [Working].[vw_CustomerProfile_MasterCustomerAttributes]
    
    --procs
    [Common].[usp_CustomerProfile_Brokerage]
    [Common].[usp_CustomerProfile_Deposits]
    [Common].[usp_CustomerProfile_Deposits_DateRange]
    [Common].[usp_CustomerProfile_Loans]
    [Common].[usp_CustomerProfile_Wealth]
    [Common].[usp_CustomerProfile_Working]
    [Common].[usp_CustomerProfile_InsertIncremental]
    [Common].[usp_CustomerProfile_CalcUpdates]

## Loan Account Snapshot Checklist

    TSource
    --vw_LoadAccountSnapshotLoan
    
    FFBEDW
    --vw_SelectSICCodes  --push this before TSource
    --staging.Loan_AccountSnapshot
    --Loan.AccountSnapshot
    --CreditQualityAnalysis.AccountReportMonthEnd
    --CreditQualityAnalysis.AccountReportCurrentDay
    
    --[dbo].[usp_LoadAccountSnapshotLoan]
    --[staging].[usp_Hash_Loan_AccountSnapshot]
    
    --[dbo].[vw_LoadAccountReportMonthEnd]
    --[dbo].[usp_LoadReportTable_AccountReportMonthEnd]
    
    
    Reports
    --CreditQualityAnalysis.AccountReportMonthEnd
    --CreditQualityAnalysis.AccountReportCurrentDay
    
    SSIS
    $/FFB_Source_Code/EDM/SSIS/EDW_Staging to EDW-Deposits CVC Branch

## Reset Tip Records from Snapshots
    DROP TABLE IF EXISTS testing.Deposit_AccountSnapshot_deletes_20221017;
    
    SELECT *
    INTO testing.Deposit_AccountSnapshot_deletes_20221017
    FROM Deposit.AccountSnapshot
    WHERE FromDate = '10/17/2022';
    
    DELETE FROM Deposit.AccountSnapshot
    WHERE FromDate = '10/17/2022' --861,898
    
    ;WITH maxAcct
    AS (SELECT AccountID,
               MAX (FromDate) AS maxFromDate
        FROM Deposit.AccountSnapshot
        GROUP BY AccountID)
    UPDATE Deposit.AccountSnapshot
    SET IsLatest = 1
    FROM Deposit.AccountSnapshot s
         INNER JOIN maxAcct m
             ON m.AccountID = s.AccountID
                AND m.maxFromDate = s.FromDate;

## Query All Accounts

    ;WITH allLoans
    AS (SELECT c.CIFID,
               c.MasterCustomerID,
               ca.CustomerID,
               cs.CustomerShortName,
               od.Date AS CustOrig,
               r.Description AS relationshipDescr,
               ca.AccountID,
               t.Code AS accountType,
               a.AccountNumber,
               pt.Code,
               pt.Name,
               ph.ProductSegment,
               sg.StatusGroup,
               s.BookBalanceAmount AS balance
        FROM Customer.CustomerAccount ca
             INNER JOIN Loan.AccountSnapshot s
                 ON s.AccountID = ca.AccountID
                    AND GETDATE () BETWEEN s.FromDate AND s.ToDate
             INNER JOIN MasterData.Customer c
                 ON c.CustomerID = ca.CustomerID
             INNER JOIN Customer.CustomerSnapshot cs
                 ON cs.CustomerID = ca.CustomerID
                    AND GETDATE () BETWEEN cs.FromDate AND cs.ToDate
             INNER JOIN Internal.DateDimension od
                 ON od.DateKey = cs.OriginationDateKey
             INNER JOIN Customer.Relationship r
                 ON r.RelationshipID = ca.RelationshipID
             INNER JOIN MasterData.Account a
                 ON a.AccountID = ca.AccountID
             INNER JOIN Product.AccountType t
                 ON t.AccountTypeID = a.AccountTypeID
             INNER JOIN Product.ProductType pt
                 ON pt.ProductTypeID = s.ProductTypeID
             INNER JOIN Product.ProductHierarchy ph
                 ON ph.ProductHierarchyID = pt.ProductHierarchyID
             INNER JOIN Loan.StatusGroup sg
                 ON sg.StatusGroupID = s.StatusGroupID
        WHERE GETDATE () BETWEEN ca.FromDate AND ca.ToDate),
         depositdate
    AS (SELECT MAX (EffectiveDate) AS MaxEffectiveDate
        FROM FFBEDW.Deposit.DailyAccountBalance),
         allDeposits
    AS (SELECT c.CIFID,
               c.MasterCustomerID,
               ca.CustomerID,
               cs.CustomerShortName,
               od.Date AS CustOrig,
               r.Description AS relationshipDescr,
               ca.AccountID,
               t.Code AS accountType,
               a.AccountNumber,
               pt.Code,
               pt.Name,
               ph.ProductSegment,
               sg.StatusGroup,
               dab.CurrentBalanceAmount AS balance
        FROM Customer.CustomerAccount ca
             INNER JOIN Deposit.AccountSnapshot s
                 ON s.AccountID = ca.AccountID
                    AND GETDATE () BETWEEN s.FromDate AND s.ToDate
             INNER JOIN MasterData.Customer c
                 ON c.CustomerID = ca.CustomerID
             INNER JOIN Customer.CustomerSnapshot cs
                 ON cs.CustomerID = ca.CustomerID
                    AND GETDATE () BETWEEN cs.FromDate AND cs.ToDate
             INNER JOIN Internal.DateDimension od
                 ON od.DateKey = cs.OriginationDateKey
             INNER JOIN Customer.Relationship r
                 ON r.RelationshipID = ca.RelationshipID
             INNER JOIN MasterData.Account a
                 ON a.AccountID = ca.AccountID
             INNER JOIN Product.AccountType t
                 ON t.AccountTypeID = a.AccountTypeID
             INNER JOIN Product.ProductType pt
                 ON pt.ProductTypeID = s.ProductTypeID
             INNER JOIN Product.ProductHierarchy ph
                 ON ph.ProductHierarchyID = pt.ProductHierarchyID
             INNER JOIN Account.Status sg
                 ON sg.StatusID = s.StatusID
             INNER JOIN Deposit.DailyAccountBalance dab
                 ON dab.AccountID = s.AccountID
                    AND dab.EffectiveDate =
                    (
                        SELECT MaxEffectiveDate FROM depositdate
                    )
        WHERE GETDATE () BETWEEN ca.FromDate AND ca.ToDate),
         allWealth
    AS (SELECT c.CIFID,
               c.MasterCustomerID,
               ca.CustomerID,
               cs.CustomerShortName,
               od.Date AS CustOrig,
               r.Description AS relationshipDescr,
               ca.AccountID,
               t.Code AS accountType,
               a.AccountNumber,
               pt.Code,
               pt.Name,
               ph.ProductSegment,
               sg.StatusGroup,
               s.TotalMarketValueAmount AS balance
        FROM Customer.CustomerAccount ca
             INNER JOIN wealth.AccountSnapshot s
                 ON s.AccountId = ca.AccountID
                    AND GETDATE () BETWEEN s.FromDate AND s.ToDate
             INNER JOIN MasterData.Customer c
                 ON c.CustomerID = ca.CustomerID
             INNER JOIN Customer.CustomerSnapshot cs
                 ON cs.CustomerID = ca.CustomerID
                    AND GETDATE () BETWEEN cs.FromDate AND cs.ToDate
             INNER JOIN Internal.DateDimension od
                 ON od.DateKey = cs.OriginationDateKey
             INNER JOIN Customer.Relationship r
                 ON r.RelationshipID = ca.RelationshipID
             INNER JOIN MasterData.Account a
                 ON a.AccountID = ca.AccountID
             INNER JOIN Product.AccountType t
                 ON t.AccountTypeID = a.AccountTypeID
             INNER JOIN Product.ProductType pt
                 ON pt.ProductTypeID = s.ProductTypeId
             INNER JOIN Product.ProductHierarchy ph
                 ON ph.ProductHierarchyID = pt.ProductHierarchyID
             INNER JOIN Account.Status sg
                 ON sg.StatusID = s.StatusId
        WHERE GETDATE () BETWEEN ca.FromDate AND ca.ToDate),
         allBrokerage
    AS (SELECT c.CIFID,
               c.MasterCustomerID,
               ca.CustomerID,
               cs.CustomerShortName,
               od.Date AS CustOrig,
               r.Description AS relationshipDescr,
               ca.AccountID,
               t.Code AS accountType,
               a.AccountNumber,
               pt.Code,
               pt.Name,
               ph.ProductSegment,
               sg.StatusGroup,
               s.TotalMarketValueAmount AS balance
        FROM Customer.CustomerAccount ca
             INNER JOIN Brokerage.AccountSnapshot s
                 ON s.AccountId = ca.AccountID
                    AND GETDATE () BETWEEN s.FromDate AND s.ToDate
             INNER JOIN MasterData.Customer c
                 ON c.CustomerID = ca.CustomerID
             INNER JOIN Customer.CustomerSnapshot cs
                 ON cs.CustomerID = ca.CustomerID
                    AND GETDATE () BETWEEN cs.FromDate AND cs.ToDate
             INNER JOIN Internal.DateDimension od
                 ON od.DateKey = cs.OriginationDateKey
             INNER JOIN Customer.Relationship r
                 ON r.RelationshipID = ca.RelationshipID
             INNER JOIN MasterData.Account a
                 ON a.AccountID = ca.AccountID
             INNER JOIN Product.AccountType t
                 ON t.AccountTypeID = a.AccountTypeID
             INNER JOIN Product.ProductType pt
                 ON pt.ProductTypeID = s.ProductTypeId
             INNER JOIN Product.ProductHierarchy ph
                 ON ph.ProductHierarchyID = pt.ProductHierarchyID
             INNER JOIN Account.Status sg
                 ON sg.StatusID = s.StatusId
        WHERE GETDATE () BETWEEN ca.FromDate AND ca.ToDate),
         AllTogether
    AS (SELECT *
        FROM allLoans
        UNION
        SELECT *
        FROM allDeposits
        UNION
        SELECT *
        FROM allWealth
        UNION
        SELECT *
        FROM allBrokerage)
    SELECT *
    FROM AllTogether
    WHERE AllTogether.StatusGroup = 'Active';