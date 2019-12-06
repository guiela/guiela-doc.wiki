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
If you study the above code block you will observe how every value in it is separated with a `semicolon (;)`, the semicolon is the delimiter. Determining which delimiter is used in a CSV file is not automatic so Guiela requires that you inform it of the delimiter used in any CSV file you upload. If this is not set, the file input field fill remain disabled.

**Guiela supports only two delimiter for now which is the semicolon (;) and a comma (,) but if you wish we add more support for other characters please open up an issue.**

## Uploading Files

As soon as you select the first delimiter, the file input labeled "Domestic File" will be enabled and now you can upload a file. Click on the file input field to select a file to upload. When a file is selected, a quick trip is made to the back-end to convert an display a preview the file contents in the UI, if everything goes as planned, you should see the CSV content displayed in a tabular form below the input field. Repeat the same process for the other file input field labeled "Foreign File" and we should also see the contents.

## Constraints

The next step is to apply constraints, but the `identifier` and `matcher` constraints will be made available only when you have selected a file for both the Domestic file input and the Foreign file input. Now Guiela will go through the headers and return only the names of the headers that exist on both table.

### Identifier

Domestic File

| Identifiant | Date | Description | Montant | Address
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 8 | 16/11/2019 | paiement | 100007 | Accra, Ghana |
| 9 | 17/11/2019 | Transfer | 100008 | Lagos, Nigeria |
| 10 | 18/11/2019 | versement | 100019 | Ouagadougou, Burkina Faso |
| 11 | 19/11/2019 | versement facture 1 | 100010 | Accra, Ghana |

Guiela looks for records similar to the way you would write a database query statement, so if it wanted to fetch the first record on the above CSV file the query will look like this: 

```
select * domestic_files where identifiant = 8
```

For those with little developer knowledge, the above statement simply means that we would like to get the row(s) where the value in the `"Identifiant"` column is equal to `8`. 

Guiela needs to know how to identify each row and recorgnise it in the second CSV file as soon as it comes across it. This is the function of the `"identifier"` input field.

So if we had a second CSV like so:

Foreign File

| Identifiant | Date | Description | Montant | Name |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1 | 09/11/2019 | paiement facture | 100000 | John Doe |
| 8 | 10/11/2019 | versement | 100021 | Meryline Doe |
| 3 | 11/11/2019 | Retrait | 100002 | John Doe |
| 4 | 12/11/2019 | Transfer | 100003 | Meryline Doe |

Guiela will grab this from the first file:

| Identifiant | Date | Description | Montant | Address
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 8 | 16/11/2019 | paiement | 100007 | Accra, Ghana |

and from the second file this:

| Identifiant | Date | Description | Montant | Name |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 8 | 10/11/2019 | versement | 100021 | Meryline Doe |


### Matcher

When we identify the rows, the next is to check if the values in a specific column match. So using the above files, if we select `"Montant"` as the matcher, Guiela will compare the values on the montant column of both files and check if they are equal, if both values are not equal Guiela will highlight that column for clarity.

## Submit

Now hit the submit button, kick back and watch Guiela work.

**If multiple rows are identified at once, Guiela will fail because it is not yet capable to handle multiple matched rows.**