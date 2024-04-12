# Contents:
* [Try/Catch Block](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#trycatch-block)
* [DTS Variables](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#dts-variables)
* [Message Box](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#messagebox)
* [Variable Assignment](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#variable-assignment)
* [Arrays](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#arrays)
* [DataType Conversion](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#datatype-conversion)
* [Execute SSRS Report from SSIS Package](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#execute-ssrs-report-from-ssis-package)
* [Extract File Properties](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#extract-file-properties)
* [Data Flow Script Component Variables](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#data-flow-script-component-variables)
* [Log Messages to Output](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#log-messages-to-output)
* [Access Sensitive Parameter Values](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23/#access-sensitive-parameter-values)
* [Enforce File Retention Policy](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#enforce-file-retention-policy)
* [Wait Function](https://github.com/BobProbst/CodeSamples/wiki/SSIS-C%23#wait-function)

***

# Try/Catch Block

    try
    {
    	//Some Code
    
    }
    catch (Exception ex)
    {
    	Dts.Events.FireError(0, "Error ", ex.Message, string.Empty, 0);
    	throw;
    }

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
https://sunilreddyenugala.wordpress.com/2011/12/27/execute-ssrs-report-from-ssis-package/

***
# Extract File Properties
	using System.IO;

	public void Main()
	{
            // Variable for file information
            FileInfo fileInfo;

            // Fill fileInfo variable with file information
            fileInfo = new FileInfo(Dts.Variables["User::InboundFullPath"].Value.ToString());

            // Get the rest of the file properties if the file exists
            if (fileInfo.Exists)
            {
                // Get file creation date
                Dts.Variables["User::InboundFileCreateDate"].Value = fileInfo.CreationTime;

            }

            Dts.TaskResult = (int)ScriptResults.Success;
	}

***
# Data Flow Script Component Variables
https://hernandezpaul.wordpress.com/2012/12/14/read-and-write-variables-in-a-script-component-in-ssis-sql-server-integration-services-using-c/ <br/>

	using Microsoft.SqlServer.Dts.Runtime;

    private void WriteVariable(String varName, Object varValue)
    {
      IDTSVariables100 vars = null;
      VariableDispenser.LockForWrite(varName);
      VariableDispenser.GetVariables(out vars);
      try
      {
        vars[varName].Value = varValue;
      }
      finally
      {
        vars.Unlock();
      }
    }

    public override void Input0_ProcessInputRow(Input0Buffer Row)
    {
        if (Row.CompanyRefId == Variables.GAAPHeaderKey)
            this.WriteVariable("User::Header_Row_Count", Variables.LocalRowCount);


    }

***
# Log Messages to Output 
Instead of MessageBox.Show()

     bool fireAgain = true;
     Dts.Events.FireInformation(0, "Download File", "Start downloading " + Dts.Variables["NAICS_File_URL"].Value.ToString(), string.Empty, 0, ref fireAgain);
     .... More Code ....
     Dts.Events.FireError(0, "Download File", "Download failed: " + ex.Message, string.Empty, 0);

***
# Access Sensitive Parameter Values
https://www.mattmasson.com/2012/01/retrieving-the-value-of-a-sensitive-parameter-in-a-script/

    try
    {
    	string value = Dts.Variables["$Package::tabcmd_password"].GetSensitiveValue().ToString();
    	MessageBox.Show("Password: " + value);    
    
    	Dts.TaskResult = (int)ScriptResults.Success;
    }
    catch (Exception e)
    {
    	Dts.Events.FireError(0, "Sensitive Data", "conversion failed: " + e.Message, string.Empty, 0);                
    	Dts.TaskResult = (int)ScriptResults.Failure;
    }

# Enforce File Retention Policy
            bool fireAgain = true;
            try
            {                
                Dts.Events.FireInformation(0, "Evaluate File for Retention", Dts.Variables["User::RetentionFilePath"].Value.ToString(), string.Empty, 0, ref fireAgain);
                                                                                 
                string filePath = Dts.Variables["User::RetentionFilePath"].Value.ToString(); // Replace with the actual file path
                Int32 RetentionDays = Convert.ToInt32(Dts.Variables["$Project::ArchiveFileRetentionInDays"].Value);                

                if (File.Exists(filePath))
                {
                    DateTime fileLastModifiedDate = File.GetLastWriteTime(filePath);
                    DateTime XDaysAgo = DateTime.Now.AddDays(RetentionDays * -1);

                    if (fileLastModifiedDate < XDaysAgo)
                    {
                        // The file is older than 6 months; you can delete it
                        try
                        {
                            File.Delete(filePath);
                            Dts.Events.FireInformation(0, "Current File", "Deleted", string.Empty, 0, ref fireAgain);
                        }
                        catch (Exception ex)
                        {
                            Dts.Events.FireError(0, "Error Deleting File", ex.Message, string.Empty, 0);
                            throw;

                        }
                    }

                }
            }
            catch (Exception ex)
            {
                Dts.Events.FireError(0, "Error ", ex.Message, string.Empty, 0);
                throw;
            
            }       

# Wait Function

    public void wait(int milliseconds)
    {
        var timer1 = new System.Windows.Forms.Timer();
        if (milliseconds == 0 || milliseconds < 0) return;
    
        // Console.WriteLine("start wait timer");
        timer1.Interval = milliseconds;
        timer1.Enabled = true;
        timer1.Start();
    
        timer1.Tick += (s, e) =>
        {
            timer1.Enabled = false;
            timer1.Stop();
            // Console.WriteLine("stop wait timer");
        };
    
        while (timer1.Enabled)
        {
            System.Windows.Forms.Application.DoEvents();
        }
    }
    /// <summary>
    /// This method is called when this script task executes in the control flow.
    /// Before returning from this method, set the value of Dts.TaskResult to indicate success or failure.
    /// To open Help, press F1.
    /// </summary>
    public void Main()
    {
        Random r = new Random();
        bool fireAgain = true;
        int MinuteParam = Convert.ToInt32(Dts.Variables["$Package::minuteparam"].Value.ToString());
    
        Dts.Events.FireInformation(0, "Timing", "MinuteParam" + MinuteParam.ToString(), string.Empty, 0, ref fireAgain);
    
        for (int i = 0; i < MinuteParam*60; i++)
        {                
            Dts.Events.FireInformation(0, "Timing", "Start downloading " + i.ToString(), string.Empty, 0, ref fireAgain);
            
            int rInt = r.Next(900, 1100);
            wait(rInt);
    
        }
    
        Dts.TaskResult = (int)ScriptResults.Success;
    }