## Query All Loans

    SELECT c.CIFID,
           c.MasterCustomerID,
           ca.CustomerID,
           cs.CustomerShortName,
           od.Date AS CustOrig,
           r.Description AS relationshipDescr,
           ca.AccountID,
           t.Code accountType,
           a.AccountNumber,
           pt.Code,
           pt.Name,
           ph.ProductSegment,
           sg.StatusGroup,
           s.BookBalanceAmount
    INTO #allLoans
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
    WHERE GETDATE () BETWEEN ca.FromDate AND ca.ToDate