# Contents:
* [DTS Variables](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#dts-variables)
* [Message Box](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#messagebox)
* [Variable Assignment](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#variable-assignment)
* [Arrays](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#arrays)
* [DataType Conversion](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#datatype-conversion)
* [Execute SSRS Report from SSIS Package](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#execute-ssrs-report-from-ssis-package)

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
# Arrays

    //declare a new string array and assign its elements
    string[] delimiter = new string[] { "," };

    //declare a new array var and populate it from a delimited source
    string[] IndianaFiles = 
        Dts.Variables["User::IN_DNC_Filename"].Value.ToString().
            Split(delimiter, StringSplitOptions.RemoveEmptyEntries);
    
    //Determine if the value in var Filename exists in the IndianaFiles array
    Array.Exists(IndianaFiles, element => element.Equals(Filename.ToUpper()))

***
# DataType Conversion

Reference:  http://msdn.microsoft.com/en-us/library/bb397679.aspx

    //Convert class is case sensitive?? convert doesn't work
    Dts.Variables["User::file_year"].Value = Convert.ToInt16(FileBits[3]);

***
# Execute SSRS Report from SSIS Package
https://msbimentalist.wordpress.com/2011/12/27/execute-ssrs-report-from-ssis-package/