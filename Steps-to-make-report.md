### 1. Run the sql query

```
SELECT id,
marketo_guid,
lead_id,
activity_date,
primary_attribute_value_id,
primary_attribute_value,
referrer_url,
utm_medium,
utm_campaign,
utm_content
FROM marketo.form_submissions
WHERE (primary_attribute_value like '%Referral%'
or primary_attribute_value like '%referral%'
or primary_attribute_value like '%applyfromfair%'
or primary_attribute_value like '%Application - Galleries%'
or primary_attribute_value like '%Galleries - Step 1%'
or primary_attribute_value like '%Application - General - Step%'
or primary_attribute_value like '%Application - Fairs - Step%'
or primary_attribute_value like '%Fairs - Step 1%')
and primary_attribute_value not like '%Dupes%' 
```

Open file and save as CSV as `all-gallery-application-forms-sql`.

### 2. Clean up the file

The extract will have a lot of whitespaces, making the file size much larger than it should be. Clean up those whitespaces by running it through this script. 

```import csv
import pdb

with open('all-gallery-application-forms-sql.csv', "rU") as base_file:
    with open('clean.csv','w') as output_file:

        base = csv.reader(base_file)
        output = csv.writer(output_file)

        header = True
        for row in base:
            if header == True:
                output.writerow(row)
                header = False
            else:
                new_row = []
                for entry in row:
                    new_row.append(entry.strip())
                output.writerow(new_row) 
```

### 3. Extract Salesforce and Lifecycle data
For now, we are using Marketo to get this. Why not get it straight from Salesforce? If someone submits an application with an invalid email, this will not sync over. We want to be able to account for all applications here. You may extract from [this smart list](https://app-ab14.marketo.com/#SL2345526B2LA1) (note: refresh report if cached). Include headers
* marketo id
* email
* opp count
* won count
* sfdc type
* lifecycle
* tier 
* tier (A)
* type
* type (A)
* application date

Save the file as a csv called `all_applicants_marketo_extract`

### 3. Join the data in one spreadsheet
Run script to merge files #1 and #2 on `lead_id`
```
import csv
import pdb

with open('all_applicants_marketo_extract.csv','rU') as toppings_file:
    with open('clean.csv', "rU") as base_file:
        with open('OUTPUT.csv','w') as output_file:

            toppings = csv.reader(toppings_file)
            base = csv.reader(base_file)
            output = csv.writer(output_file)

            lookup = {}
            num_matches = 0
            num_base_rows = 0
            # fill up the lookup dictionary
            for row in toppings:
                lookup[row[0]] = row[1:]


            header = True
            for row in base:
                num_base_rows += 1
                if header == True:
                    output.writerow(row+lookup['lead_id'])
                    header = False
                else: 
                    # select column in file with unique id 
                    if row[2] in lookup:
                        pdb.set_trace()
                        num_matches += 1
                        output.writerow(row+lookup[row[2]])
                    else:
                        output.writerow(row)

            print "%i matches have been found for %i rows in base file" % (num_matches, num_base_rows)

```
5. Fill in missing iDs (if necessary)
Look at your output spreadsheet. Sort by column K to see where there was a failure to match on marketo id. 
Copy and paste `lead_id`s from Column C and attempt to find them again [like so](https://app-ab14.marketo.com/#SL2394317C3LA1) (make sure you have the columns in the same order.) For some reason these leads were not included in your step 3 pull.

### 4. Exclude if `marketo_id` is missing. 
These leads may have been deleted from Marketo. Update column "Exclude reason" with value of 'deleted from marketo' for those rows. 

### 4. Exclude Tests
Filter on email using regex `perkuto|artsy|finsness` and separately (w/o regex) `test` and `+`. 
Update column "Exclude reason" with value of 'test' for those rows. 

### 5. Exclude Duplicates
Some people will submit the same application several times within a short period and we only want to count it once. 
1. Open file in refine. 
2. Facet on duplicates = True for the email column
3. Go through and flag the rows you want to exclude
4. Filter on flags and update "Exclude reason" to be 'duplicate'.

### 5. Create Funnel 

Create these columns with a value of 1 if they fit the criteria

| Stage        | Criteria                                                                                |
|--------------|-----------------------------------------------------------------------------------------|
| Disqualified | Lifecycle is `Disqualified` or `Not in Model` -or- `Gallery Tier` or `Partner Tier` is 5 |
| Qualified    | Disqualified column is empty Lifecycle Stage is `Sales Accepted`                       |
| Not Tiered   | Lifecycle is `Marketing Accepted` or `Marketing Qualified`                               |
| Opportunity*  | Filter by Opportunity Count is not empty                                               |
| Closed/Won*   | Filter by Won Count is not empty                                                       |
| Closed/Won Amount*   | Look up the account in Salesforce to see the value on the opportunity object                                                       |

(*) *WARNING: Our Salesforce instance is not totally clean and so you'll notice some cases where a contact is associated with the WRONG account. In those cases, if there's an opp on that account level, the contact will get credit for it. We must check these out and exclude manually.*

### 5. Create Final Report

Convert activity_date to a month to group by. 
`value.toDate('MM/yy','MMM-yy').toString('yyyy-MM')`

Group by month applications per month, for each channel. 

