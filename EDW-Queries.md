## Review Logging

    SELECT process,
           description,
           starttime,
           DATEDIFF (MINUTE, LAG (starttime, 1, 0) OVER (ORDER BY id), starttime) AS duration
    FROM Reports.testing.quicklog
    WHERE sys_insert_date > '5/20/2022'
    ORDER BY id;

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