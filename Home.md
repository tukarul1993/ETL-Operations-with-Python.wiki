ETL
1. read data from CSV file into single Pandas data frame
2. Read data from Multiple CSV files of same column structures into single Pandas data frame
3. read data from Multiple CSV files of same column structures  into separate Pandas data frame
4. read data from Multiple CSV files of different column structures  into single Pandas data frame (Columns will be distinct/ union)
5. read data from Excel file- one worksheet into single Pandas data frame
6. read data from Excel file- multiple worksheets of same column structure, into separate Pandas data frame
7. read data from Excel file- multiple worksheets of same column structure, same Pandas data frame
8. read data from Excel file- multiple worksheets of different column structure, same Pandas data frame
9. read data from multiple excel-workbooks into same or different Pandas data frames, depending on requirements.
-->https://github.com/tukarul1993/ETL-Operations-with-Python/tree/master/readMultipleExcelFiles
-->https://github.com/tukarul1993/ETL-Operations-with-Python/tree/master/ReadMultipleTextFilesFromFolder


Validation
1. read data from CSV/Txt/Excel and load it in pandas data frame and show it on TkInter window.
	Validate it accourding to provided 'Column-DataType' criteria. If validation is having error then highlight that cell in 'red' color.
	If validated successfully then load it in another pandas Data frame / MSSQL server table.
	-->https://github.com/tukarul1993/TkinterProjects/tree/master/TkInter2
	readAndValidateData_3.py
	insertUpdateDataOnGrid.py

Other:
1. There will be a button on UI "Browse". After click on it, fileDialog will open to select a CSV file. After
	selecting file it will be loaded in pandas data frame.
	-->https://github.com/tukarul1993/TkinterProjects/tree/master/TkInter2
	selectFileFromFolder.py

2. In a folder there are multiple files (csv, txt, excel). Destination table name is in file Name (ex."Tbl_Employee_20220202.csv")
	Load them in respective tables.
	-->https://github.com/tukarul1993/ETL-Dynamic