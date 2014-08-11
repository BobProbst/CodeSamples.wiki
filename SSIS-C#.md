# Variable Assignment

`string path = @"C:\mydir\";`

`string result;`

`result = path;`

***
# MessageBox
Used to show variable values:

`MessageBox.Show(Dts.Variables["YourVariableNameHere"].Value.ToString());`

Example:

`MessageBox.Show(Dts.Variables["User::FileName"].Value.ToString());`

***
