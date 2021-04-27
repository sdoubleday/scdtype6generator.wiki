Welcome to the scdtype6generator wiki!

# Broad sketch of intended usage
(as of when I just closed issued 36 and created issues 39 and 40) (no, we are not there yet)# 

Create a table (or view? Since right now we don't really care what data type you used? Side Note DACFx does not seem to handle View data types well... does it have column names? I don't remember.) in your SQL Project that is the source for your dimension (before each load, you will need to ensure that it has up-to-date data in it). That object must have natural keys tagged with NK_ as their first 3 characters of the column name, some dimensional attribute columns, and a column named Ctl_EffectiveDate. That should be whenever the data is AS-Of. The object name should be "yourDimensionName_dimSrc_stg"

Build your project.

Use the (insert utility name here) and pass it the name and schema (V1 - that schema is the same as the one where the output objects will go) of your object and a file path for the output project. Take the project the utility produces, add it as a new project to your solution, copy all of its contents into your project through the Solution Explorer in Visual Studio, and drop the new project. You have all the plumbing you need for a Type 6 dimension! Run yourSchema.yourDimensionName_orchestration_usp to load it.

If you add columns to your staging table, repeat this process and overwrite the objects. Running
```
git diff
```
should allow you to confirm that your project has the appropriate new columns.

# BEHIND THE SCENES
The SCDType6Template project is a buildable, usable, tSQLt-tested SQL Database project of a Kimball-style Type 6 Dimension for a star-schema data warehouse. 
The SCDType6Template_tSQLt project is the unit tests. If you publish the SCDType6Template_tSQLt SQL Database project, the unit tests will run. The stored procedure [templateSchema__templateDimCoreName_orchestration_usp].[test Dim Load] is an end-to-end integration test of the Type 6 upsert capability of this dimension and its support objects.
The SCDType6Generator project is the C# library for turning column lists into c# objects that we then use to replace key parts of the SCDType6Template project to turn that project into YOUR dimension.
The LoadColumnsFromDacpac project is one way of getting column lists into the SCDType6Generator.
## C Sharp project current status
As of closing issue 45, LineParser class is UGLY but getting to the point where we can:
- Get a list of Natural Key column names (do the NKs need data types?)
- Get a list of Dimension Attribute column names (for V1.0, we definitely do NOT care about their data types)
- Get a schema name
- Get a dimension core name (i.e. without prefix or suffix of "Dim_" or similar)
And then use a StreamReader to read SQL files a line at a time, pass them to LineParser with the above lists and names, and have it return the line with simple replacements of schema and dimension core name and also find sql comments that identify lines as templates for substituting in either the NK list or the Dim attribute list, and then do that. Then write the output out with StreamWriter to a (renamed) copy of that SQL file, probably in a single folder for ease of selecting multiple items in one "Right Click > Add > Existing Items" operation.

Oh, and then I have so much refactoring, testing, and cleanup of defunct code to do.  