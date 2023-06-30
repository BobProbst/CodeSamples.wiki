    Color       Hex Code   RGB Code
    FFB Yellow  #ffe694    255 230 148
    FFB Blue    #0082c6    0 130 198

SMTP Connection:  smtp.hq.first.int

[Connecting to TFS from any version of Visual Studio](http://blog.jessehouwing.nl/2013/10/connecting-to-tfs-from-any-version-of.html)

SQL Indexing: https://use-the-index-luke.com/

    SELECT c.CustomerID,
           c.CIFID,
           c.MasterCustomerID,
           das.AccountID,
           dab.CurrentBalanceAmount,
           pt.Name,
           ph.ProductType,
           sg.Description,
           dab.InterestRate
    FROM FFBEDW.Customer.CustomerSnapshot cs
         INNER JOIN FFBEDW.MasterData.Customer c
             ON c.CustomerID = cs.CustomerID
         INNER JOIN FFBEDW.Customer.CustomerAccount ca
             ON ca.CustomerID = cs.CustomerID
                AND ca.IsLatest = 1
         INNER JOIN FFBEDW.Deposit.AccountSnapshot das
             ON das.AccountID = ca.AccountID
                AND das.IsLatest = 1
         INNER JOIN FFBEDW.Deposit.DailyAccountBalance dab
             ON dab.AccountID = ca.AccountID
                AND dab.EffectiveDate = (SELECT MAX(todate)
    			FROM tsource.dbo.ControlTable_new)
         INNER JOIN FFBEDW.Product.ProductType pt
             ON pt.ProductTypeID = das.ProductTypeID
         INNER JOIN FFBEDW.Product.ProductHierarchy ph
             ON ph.ProductHierarchyID = pt.ProductHierarchyID
         INNER JOIN FFBEDW.Account.Status sg
             ON das.StatusID = sg.StatusID
    WHERE cs.IsLatest = 1
          AND cs.CustomerShortName = 'PROBST ROBERT R';

