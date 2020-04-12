# Detailed MetaboQC pipeline steps

This is a detailed log of the steps that the MetaboQC pipeline takes to process data from Nightingale, Metabolon or any other platform. 

## (1) data format

The data may be entered into the metaboQC pipeline in two forms:
	
	1) commercial supplied excel sheet
		a) Nightingale supplied excel sheet
			- sometimes accompanied by a [sample] "Metadata.xlsx" sheet
		b) Metabolon supplied excel sheet	
			- contains within...
				1) metabolite data
				2) sample metadata - in upper rows
				3) feature metadata - in first columns
	2) flat text file(s)
		a) metabolite data - features|metabolites in columns - & - samples in rows **[NOT optional]**
		b) sample metadata - sample batch variables in columns - & - samples in rows **[OPTIONAL]**
		c) feature metadata - feature batch variables in columns - & -features|metabolites in rows **[OPTIONAL]**
			++ NOTE: the MetaboQC packages holds within it a Nightingale metabolite annotation object (ng_anno). 


## (2) parameter file

To run the "run_MetaboQC_pipeline.R" pipeline script is must include a parameter file ("paramater_file.txt") argument must be passed to it. 

Running the script takes the form:

> Rscript run_MetaboQC_pipeline.R myfullpath/parameter_file.txt

The parameter file includes:

	1) a project name
	2) full path to the directory holding your data.
		- This directory must inlcude all files subsequently shared in the parameter file.
	3) the name of the commercially supplied excel sheet or the flat text file holding the metabolite data
		- flat text file should have samples in rows, features|metabolites in columns
	4) the name of flat text feature annotation file 
		- NA, if no such file is available
		- otherwise, the first column of data should match the feature (column) names in (4)
			+ NOTE: if you are process Metabolon data using a flat text file (NOT the commercial excel sheet)
				(i) then it would be advisable to have a feature annotation file that has a column called "SUPER_PATHWAY" that identifies which metabolites|features are "Xenobiotics".
					+ "Xenobiotics" are treated uniquely in the MetaboQC pipeline
	5) the name of the flat text sample annotation | batch file
		- NA, if no such file is available
		- otherwise, the first column of data should match the sample (row) names in (4)
	6) declaration of the platform used
		- Nightingale, Metabolon, or other
	7) the allowed level of feature missingness
	8) the allowed level of sample missingness
	9) the sample total peak area filtering level, in standard deviations deviations of the mean
	10) the sample principal component (PC1-PC2) filtering level, in standard deviations of the mean
	
## (3) run pipeline

	> Rscript run_MetaboQC_pipeline.R parameter_file.txt

## (4) pipeline steps - in detail

### (I) intiate

	1) check for parameter file
	2) record date
	3) process project name and data directory, as provided in parameter file
	4) make a new directory in provided data directory to place MetaboQC output
	5) start a log file - placed in the newly made MetaboQC data directory.
	6) process remaining arguments in the parameter file
	
### (II) read in the data

	1) evaluate if METABOLITE data file is a flat text file or excel file
		(a) if provided file is a flat text file
			(i) read in file
				- check if rownames are numeric. if yes, assign column 1 as row names.
			(ii) if platform was declared as Nightingale attempt to edit feature names to match data in MetaboQC's ng_anno (Nighthingale annotation) object.
	2) evaluate if a flat text FEATURE annotation|batch file name was provided
		(a) if a file name was provided read it in
			(i) read in file
				- check if rownames are numeric. if yes, assign column 1 as row names.
					- column 1 IDs should match the feature (columns) names in metabolite data file 
			(ii) if platform was declared as Nightingale attempt to edit feature names (rows) to match data in MetaboQC's ng_anno (Nighthingale annotation) object.
	3) evaluate if a flat text SAMPLE annotation|batch file name was provided
		(a) if a file name was provided read it in
			(i) read in file
				- check if rownames are numeric. if yes, assign column 1 as row names.
					- column 1 IDs should match the sample (rows) names in metabolite data file
	4) generate a working data set object - defined as a list.
		(a) if platform was declared as Nightingale 
			(i) the feature annotation data in the object ng_anno will be added to the feature annotation data sheet. 
	5) evaluate if METABOLITE data file is an excel sheet
		(a) if yes and platform is delcared as Nightingale
			(i) read in data with the function read.in.nightingale()
		(b) if yes and platform is declared as Metabolon
			(i) read in data with the function read.in.metabolon()
			
### (III) Estimate summary statistics
