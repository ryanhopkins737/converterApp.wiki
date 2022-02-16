So basically, the test.py file is the main file im working in at the moment, the convert and upload functions of the button work well from a ktinker perspective. I'm having trouble now converting the xml to xlsx. Using the library element tree (in xmltoxlsx.py) line 46-49 is the most helpful part. It gets the name of every tag and text and can zip them together. Though when converting this to an excel form, will need to duplicate a lot of text values. https://conversiontools.io/convert/xml-to-excel refer to this to see how it should look in excels POV. Then the other part is creating the excel file and linking it to the download button and placing it in the directory the upload button pulled from.

Suggestions:
- I dont have a copy of your xml so its kind of confusing. can you give it or confidential
- If you want it in a csv type format (table format) probably dont use xlsx writer. Use pandas dataframe and df.to_excel()
- Can you give me an example of the table/format you want at the end. I cant really use that website link because it doesn't seem to have a specific example. Particularly because i dont know the structure of your xml
- classes are class ClassName: and functions are def func_name. Stop mixing up thy conventions it hurts my brain.


