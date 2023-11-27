# Hardening Script Generator

## Description
The hardening script generator takes in a `file` and the `type` of hardening file. Based on the type of hardening file selected, the script will be processed. A total of `SIX` files will be output - CheckScript, FixScript, Manual Check, Manual Fix, Updated XML, a zip of all files. 

The hardening file is required to be an `XML` file and the file size is to be below `50 MegaBytes`. The current guide types supported are :penguin:`Linux` and :window:`Windows`. 

## Features

1. [Customization of STIG rules](#Customization-of-STIG-rules)
2. [Generation of Scripts](Generation-of-Scripts)
3. [Offline Access](Offline-Access)
4. [Scalability](Scalability)

### Customization of STIG rules

Users are able to customize the STIG rules and modify the file based on the regulations imposed for the various industries. 

### Generation of Scripts



### Offline Access



### Scalability



## Usage

1. Select Hardening Script Creation

![AdminGuard - Select Tool](https://github.com/C4RR0T02/CSIT_AdminGuard_Website/blob/main/wiki/images/select_tool.jpg)


2. Upload the STIG XML file that can be downloaded from this [link](https://public.cyber.mil/stigs/downloads/) and select the type of STIG file

![STIG Script Generator - Upload STIG File](https://github.com/C4RR0T02/CSIT_AdminGuard_Website/blob/main/wiki/images/upload_stig_file.png)

1. Once the file has been successfully uploaded, the rules can be customised [Customization Notes](#Customization-Notes)

![STIG Script Generator - Customize STIG File](https://github.com/C4RR0T02/CSIT_AdminGuard_Website/blob/main/wiki/images/customize_stig_file.png)

1. Once all rules have be reviewed, the Generate Script button, once clicked will redirect to the script download page

![STIG Script Generator - Download Files](https://github.com/C4RR0T02/CSIT_AdminGuard_Website/blob/main/wiki/images/download_files.png)

## Customization Notes

- 

## Limitations

1. [Limited Support](#limited-support)
2. [Commmands cannot be generated automatically](#commmands-cannot-be-generated-automatically)
3. [Files are not cached](#files-not-cached)

### Limited Support

### Commmands cannot be generated automatically

### Files not Cached

## Possible Improvements

- Caching of files
- File Scanning
- Allow addition of rules
- Allow creation of custom STIG file
- File storage for previously generated files
- Making use of Generative AI to aid in creation and modification of rules
- Modification of multiple STIG files
