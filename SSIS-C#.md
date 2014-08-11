# Variable Assignment

    string path = @"C:\mydir\";
    string result;
    result = path;

***
# DTS Variables

Assignment:

    string AreaCode = "812";
    Dts.Variables["User::CurrentAreaCode"].Value.Equals(AreaCode);

Return:

    string AreaCode;
    AreaCode = Dts.Variables["User::CurrentAreaCode"].Value.ToString();

***
# MessageBox
Used to show variable values:

    MessageBox.Show("Hello World!");

***