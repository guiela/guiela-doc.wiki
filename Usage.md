# How to use Guiela

This page describes how to use the Guiela application.

## Specifying a delimiter

As soon as you have the CSV files you wish to compare ready and Guiela running on your favourite browser, navigate to the dashboard where you will see a form to enable you upload your files. The first requirement is to specify the delimiter used in each of the CSV files. 

To better understand what a delimiter is let us take a look at the contents of a regular CSV file:

```
Identifiant;Date;Description;Montant;Address
8;16/11/2019;paiement;100007;Accra, Ghana
9;17/11/2019;Transfer ;100008;Lagos, Nigeria
10;18/11/2019;versement;100019;Ouagadougou, Burkina Faso
11;19/11/2019;versement facture 1;100010;Accra, Ghana
```
If you study the above code block you will observe how every value in it is separated with a `semicolon (;)`, the semicolon is the delimiter. Determining which delimiter is used in a CSV file is not automatic so Guiela requires that you inform it of the delimiter used in any CSV file you upload. If this is not set, the file input field fill remain disbled.

**Guiela supports only two delimiter for now which is the semicolon (;) and a comma (,) but if you wish we add more support for other characters please open up an issue.**

## Uploading Files

As soon as you select the first delimiter, the file input labeled "Domestic File" will be enabled and now you can upload a file. Click on the file input field to select a file to upload. When a file is selected, a quick trip is made to the back-end to convert an display a preview the file contents in the UI, if everything goes as planned, you should see the CSV content displayed in a tabular form below the input field. Repeat the same process for the other file input field labeled "Foreign File" and we should also see the contents.

## Constraints

The next step is to apply constraints. Now lets review our CSV files once more:

```
Identifiant;Date;Description;Montant;Address
8;16/11/2019;paiement;100007;Accra, Ghana
9;17/11/2019;Transfer ;100008;Lagos, Nigeria
10;18/11/2019;versement;100019;Ouagadougou, Burkina Faso
11;19/11/2019;versement facture 1;100010;Accra, Ghana
```