### Access Forms
![2017_04_19_12_12_43_clipboard](https://cloud.githubusercontent.com/assets/18190568/25192972/e9b44776-24fa-11e7-810e-a984a040d52b.png)  

## Step 1: Excel source files

### Physicians (see FM list for Access upload 2016.xls)
* It looks like they're using AdHocDataPullByType.rdl in HPINV to generate the physician list
* Then they chop out the columns they don't want, and the specialties they don't want.
* They add a "survey_year" column which is populated manually for each row.
* They appear to rename "Specialty" to "Survey_type".
* Phone is converted to "999 999 9999" format.  I believe they said this is important.

### Recruiters
* Waiting for feedback on how this file is generated.

## Step 2: New Design-Mailing List Load
I think this is what they use to pull in the Excel files from Step 1.  

![2017_04_19_12_28_23_clipboard](https://cloud.githubusercontent.com/assets/18190568/25193166/bb393b76-24fb-11e7-8d94-9a5f830793e6.png)

* Apparently, there is some manipulation of the source file before it is imported.
* Seemingly, this could be replaced by a pull from HPINV if they are given a way to provide the Specialty (and TypeID?).
* Since we're not sure where the Recruiters file is coming from, we don't know if an import will be required for that (as opposed to a DB pull).
* A unique ID is assigned to each person, I assume during this import.  I believe it is regenerated each year, such that each person will have a different ID every year?

## Step 3: frmExport
Now it's time to create the survey labels.  

![2017_04_19_12_39_04_clipboard](https://cloud.githubusercontent.com/assets/18190568/25193577/3500d062-24fd-11e7-9d4e-19620e5e3405.png)

* Presumably, "Survey Year" would correspond to the "survey_year" from the Excel file.
* Label formats are different for envelope vs survey.
* They are printing to Avery 5162 labels.  How do we want to handle in web app?
* "Export Roster" sends the file to a fixed location.  I don't think we can do that?
* What is the difference between "First" and "Second" Mailing Type?

## Step 4: New Design-Search
Once the surveys start coming back, we need to record the contact(s).  We start by searching for the survey.

![2017_04_19_12_30_00_clipboard](https://cloud.githubusercontent.com/assets/18190568/25193217/f0ce963c-24fb-11e7-9a7c-21a414ac9ace.png)
* Not sure if we need to accommodate the Create New Survey button?    

![2017_04_19_12_32_55_clipboard](https://cloud.githubusercontent.com/assets/18190568/25193338/60f49e8e-24fc-11e7-8430-9754acb83a80.png)
* If viewing existing survey, top part (ending with Fax and User Comments) is read only?  Seems like at least a couple of those fields should be editable (e.g., Returned and User Comments).
* If creating new survey, how/when does it get saved?
* If creating new survey, can't create Openings.
* Start off as blank each year, but show previous year's contact(s) and allow to copy.
* How are they adding multiple contacts?

## Step 5: Directory by Type
After the contacts have all been entered, we can create the directory output file.  

![2017_04_19_12_40_55_clipboard](https://cloud.githubusercontent.com/assets/18190568/25193664/77de10c0-24fd-11e7-9c43-fbc20cdb10c3.png)  

* Generate with bottom items already in bold, if possible.
* Export files go directly to My Documents.


## Bonus item: New Design-Deferral Form
This was not discussed.  Is it needed?  

![2017_04_19_12_47_42_clipboard](https://cloud.githubusercontent.com/assets/18190568/25193998/991ff19e-24fe-11e7-91e2-9bcc133909e6.png)
