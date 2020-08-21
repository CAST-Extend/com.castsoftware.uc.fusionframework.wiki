Welcome to the com.castsoftware.uc.fusionframework wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License.
Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.
# Table of Content
  [Introduction](#Introduction)

  [In what situation should you install this extension?](#Inwhat)

  [AIP Console compatibility](#AIPConsole)

  [Supported DBMS servers](#Supported)

  [Configuration instructions](#Configuration)

  [Analysis processing](#Analysis)

  [Checks to be performed upon analysis](#Checks)

  [What results can you expect?](#What)

  [Known issues](#Known)

  [Limitations and potential enhancements](#Limitations)

  [Release Notes](#Release)



## Introduction
The Fusion Framework extension generates links between JSPs to Java Method of the Controller Class which are referred through the Tiles 1.0 and Spring Bean 2.0 related XML files which are referred in the web.xml of the Application.

## In what situation should you install this extension?
Use this extension to cover the transactions of an application using CAST Management Studio or AIP Console. Used for Application where Tiles and Spring Bean are used with Fusion Framework.

## AIP Console compatibility
This extension has been tested with AIP Console 1.15.x and above, and AIP 8.3.22 and above.

## Supported DBMS servers
This extension is compatible with CSS 2.0/3.0

## Download, installation and configuration instructions
Follow the instructions available at https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP to download and install the extension. No configuration is required. The analysis automatically executes the extension when the Java analyzer is invoked.

## Analysis processing
The analysis automatically executes the extension during the Java analysis and after the Application scan completes (Application_end).

## Checks to be performed upon analysis
The output can be validated using Enlighten and Transaction coverage between JSP to Controller's method - formBackingObject . 

## What results can you expect?
The link between the JSP and the Controller method is achieved via the Tiles and Spring Bean:
![](https://user-images.githubusercontent.com/66819822/84792812-f8017880-b011-11ea-9044-f20fac3116b1.PNG)

Here the link is achieved through the Tiles and Spring Bean file :

![](https://user-images.githubusercontent.com/66819822/86319080-370a0d80-bc51-11ea-956d-135774d8d1c7.PNG)

![](https://user-images.githubusercontent.com/66819822/86319075-35404a00-bc51-11ea-926a-5e48c389e5ec.PNG)

The link between the JSP and the Controller method is achieved via the Spring Bean:

![](https://user-images.githubusercontent.com/66819822/84792871-094a8500-b012-11ea-8a19-083a595e6009.PNG)

Here the link is achieved through Spring Bean file :

![](https://user-images.githubusercontent.com/66819822/86319079-36717700-bc51-11ea-92fe-0a93b1d60c3d.PNG)

Pre-processing of the Spring Bean file without the Xpath is also handled through the extension

## Known issues
None

## Limitations and potential enhancements
None

## Release Notes
Version 1.0.0

 Initial publication

Version 1.0.1

Changes made to parse more Spring Bean files(*.servlet.xml,*-etof-config.xml,*-web-tier-config.xml like Fusion-web-tier-config.xml) to support another Application.
Changes made to support the different tagging of Value from *-servlet.xml kind of files
![](https://user-images.githubusercontent.com/66819822/90886422-f7011480-e3cf-11ea-92f3-2fa1f822f913.PNG)
Bean ID is mandatory but Bean Class can be optional like the below :
![](https://user-images.githubusercontent.com/66819822/90896295-00df4380-e3e1-11ea-83bc-4e74e673e483.PNG)
