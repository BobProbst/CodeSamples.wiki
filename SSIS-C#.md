# Contents:
1. [Message Box](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#messagebox)
1. [DTS Variables](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#dts-variables)
1. [Variable Assignment](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#variable-assignment)

***

# Variable Assignment

    string path = @"C:\mydir\";
    string result;
    result = path;

***
# DTS Variables

Assignment:

    string AreaCode = "812";
    Dts.Variables["User::CurrentAreaCode"].Value = AreaCode;

Return:

    string AreaCode;
    AreaCode = Dts.Variables["User::CurrentAreaCode"].Value.ToString();

***
# MessageBox
Used to show variable values:

    MessageBox.Show("Hello World!");

***