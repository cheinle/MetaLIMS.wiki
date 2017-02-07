# WARNING: 
### MetaLIMS is currently under major re-construction. Suggestion by developers is to not pull current version at this time. A formal release will be created when changes have been finalized. Thank you for your understanding. Please email myself if you have any questions (cheinle@ntu.edu.sg) Apologies for any inconvenience. CHEINLE - Oct 15, 2016 



# Welcome to the MetaLIMS wiki!

# MetaLIMS, A Simple Open-Source Laboratory Information Management System for Small Metagenomic Labs

## What is a LIMS?    
A Laboratory Information Management Systems (LIMS) is a tool to manage many types of sample information which a lab would like to store. LIMS come in many types, ranging from simple sample meta-data storage (like MetaLIMS) to those which record and track NGS sequencing pipelines and perform and store sample analysis (even some electronic lab notebooks overlap into what may be called a LIMS). Because science is so diverse, there are further division of LIMS from function to specificity for research and medical. 

A comprehensive list of LIMS can be found at:   
https://omictools.com/lims-category   


## What is MetaLIMS and what makes it unique?    

MetaLIMS is capable of storing sample meta-data for sample collection and downstream processing. It is unique in that it is not specific to NGS sequencing pipelines or analysis, but rather is a LIMS to be used for small labs that collect data prior to sending it out to other labs for sequencing. Users can store and retrieve data for sample collection, DNA/RNA extraction, and custom fields specific to your own lab (this latter accomplish by an admin creating these fields). MetaLIMS can also record information for read submission to public databases as well as recording and creating a sample sheet for downstream processing in sequencing pipeline*.

*at this time, is specific to Clarity LIMS run manager 

## How do I get started?    

1) To start, please use the following documentation to decide which installation manual to use [Installation Decision Tree](https://github.com/cheinle/MetaLIMS/wiki/installation-decision-tree)  
<img src="https://docs.google.com/drawings/d/18nvQsv37nzHn4TGkGvZKSUTyw7hyXd4cNDNpgQ-VW2M/pub?w=480&amp;h=360">   

If you are wanting to quickly view a MetaLIMS demo, please consider [MetaLIMS v2.0 Hosted Installation (via AWS Lightsail)](https://github.com/cheinle/MetaLIMS/wiki/MetaLIMS--v2.0-Hosted-Installation-(via-AWS-Lightsail)) and choose to install MetaLIMS demo when prompted.    

2) Follow the [MetaLIMS v2.0 Manual For Admin](https://github.com/cheinle/MetaLIMS/wiki/MetaLIMS-v2.0-Manual-For-Admin) to start setting up the LIMS.  
<img src="https://docs.google.com/drawings/d/1WwasRf3Yfj3APM7EBW5_voRznVcte9m7gJxjC0cHMGU/pub?w=480&amp;h=360">

3) Follow the [MetaLIMS v2.0 Manual For Basic Usage](https://github.com/cheinle/MetaLIMS/wiki/MetaLIMS-v2.0-Manual-For-Basic-Usage) to begin recording samples  
<img src="https://docs.google.com/drawings/d/12nQWAHobKy-6Py4l5jCRXbl00fMX-FjLzsTXseRlcKU/pub?w=480&amp;h=360">


**Originally Developed and Deployed:**    
Development: XAMPP v3.2.1 - Apache 2.4.10, MySQL 5.6.20 (no STRICT_TRANS_TABLES mode), PHP 5.5.15 (with mysqli module), phpmyadmin 4.2.7.1  
Production: LAMPP - Apache 2.2.15 , MySQL 5.5.43 (no STRICT_TRANS_TABLES mode), PHP 5.5.25 (with mysqli module), phpmyadmin 4.4.9  


##Authors/Contact Info

Cassie Heinle

cheinle@ntu.edu.sg

Singapore Center For Environmental Life Sciences and Engineering

Nanyang Technological University

www.scelse.sg

Email bugs and feature requests to: cheinle@ntu.edu.sg


##License
[Read LICENSE] (https://github.com/cheinle/MetaLIMS/blob/master/license.md)


