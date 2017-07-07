## TL;DR lessons for automated report
1. SFDC contacts under accounts need to be cleaned to make sure applicants are not incorrectly associated with account level information (such as opportunities). 
2. Lifecycle stages should be used going forward to group report on qualification metrics. This requires backdating and extensive clean up (if we want historical data) and ensuring Lifecycle updates are happening properly on an individual lead level.
3. We need to be mindful to exclude duplicates, test emails, and leads that were deleted from Marketo. 

## How to run the report manually 

### 1. Run the sql query

```
select 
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
WHERE activity_date > '2017-06-01'
and (primary_attribute_value_id=1059
or primary_attribute_value_id=1110
or primary_attribute_value_id=1211
or primary_attribute_value_id=1238
or primary_attribute_value_id=1449
or primary_attribute_value_id=1450
or primary_attribute_value_id=1539
or primary_attribute_value_id=1741
or primary_attribute_value_id=1957
or primary_attribute_value_id=1964
or primary_attribute_value_id=2014
or primary_attribute_value_id=2001
or (primary_attribute_value like '%Application - Galleries%' and primary_attribute_value like '%1%'));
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
For now, we are using Marketo to get this info. We are not extracting straight from SFDC because leads that submit an application with an invalid email don't get synced to SFDC. We want to be able to account for all applications here. You may extract from [this smart list](https://app-ab14.marketo.com/#SL2345526B2LA1) (note: refresh report if cached). Include headers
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

### 3. Join the data into one spreadsheet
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
Check - 
Look at your output spreadsheet. Sort by column `marketo_id` to see if there was a failure to match on marketo id. 
You can double check they actually exist in marketo by copying and paste `lead_id`s from Column C and pasting them into [this smart list](https://app-ab14.marketo.com/#SL2394317C3LA1) 

### 4. Exclude deleted leads
Facet by blank on `marketo_id` (use the second column matched from the marketo extract). Update column "Exclude reason" with value of 'deleted from marketo' for those rows. 

### 5. Exclude tests
Filter on email using regex `perkuto|artsy|finsness|dupe2` and separately (w/o regex) `test` and `+`. 
Update column "Exclude reason" with value of 'test' for those rows. 

### 6. Exclude duplicates
Some people will submit the same application several times within a short period and we only want to count it once. 
1. Facet on duplicates = True for the email column
2. Copy email column with values (you can call it `email_dup`)
3. Sort by `activity_date` (latest first)
4. Blank down on `email_dup` column - so that only the email with the _first_ `activity_date` remains
5. Facet by blank and exclude those rows with reason "duplicate form submission". (For simplicity, we excluded every duplicate. In the future we can only exclude if submission is on the same day). 

### 7. Create Qualification Funnel 

Create a lifecycle column and update the stages in this order

| Stage        | Criteria                                                                                |
|--------------|-----------------------------------------------------------------------------------------|
| Not a Gallery | (sfdc_type IS lead AND l.type_c NOT IN ('Gallery','Design Gallery')) OR a.partner_type_c NOT IN ('Gallery','Design Gallery') OR lifecycle = Not in Model |
| Not Qualified Gallery  | (l.gallery_tier_c = '5' AND l.type_c IN ('Gallery','Design Gallery')) OR (a.gallery_tier_c = '5' AND a.partner_type_c IN ('Gallery','Design Gallery')) OR lifecycle = disqualified |
| Qualified Gallery   | (a.gallery_tier_c IN ('1','2','3','4') AND a.partner_type_c IN ('Gallery','Design Gallery')) AND (l.gallery_tier_c IN ('1','2','3','4') AND l.type_c IN ('Gallery','Design Gallery')) AND a.gallery_tier_c != '5'                            |
| Not Yet Tiered  | ((l.gallery_tier_c IS NULL AND l.type_c IN ('Gallery','Design Gallery') AND sfdc_type = lead AND l.lifecycle_c NOT IN ('Disqualified','Recycled', 'Sales Accepted')) OR (a.gallery_tier_c IS NULL AND a.partner_type_c IN ('Gallery','Design Gallery')))  |

If you still have some blank funnel stages, update the rest by Lifecycle alone (note this is how it should be in the future if we clean up): 

| Lifecycle       | Grouping     
|--------------|-----------------------------------------------------------------------------------------|                                             
 Marketing Qualified | Not Yet Tiered                                               |
| Marketing Accepted  | Not Yet Tiered                                                                                                  |
| Sales Accepted  | Qualified Gallery                                            
| Recycled  | Qualified Gallery                                            
| Disqualified  | Not a Qualified Gallery                                            
| Not in Model  | Not a Gallery                                            |
| No lifecycle stage  | Not Yet Tiered                                            |

### 8. Create Opportunity Columns 

1. Extract opportunity data from [this SFDC report](https://artsy.my.salesforce.com/00OC0000006bhbM). Only include Activations.
2. Add `created_date`, `closed date` and `amount` to your master spreadsheet by doing a vlookup on `marketo_id`
3. Compare `created_date` to `activity_date` so you only count opps created _after_ form submission (you can use the formula like `=IF(opp_create_date>=activity_date,1,0)` )
4. Create three columns `has opportunity` and `Closed/Won` and `Closed/Won Amount` - 

| Column       | Criteria       
|--------------|-----------------------------------------------------------------------------------------|                                             
 Has Opportunity  | Mark true if `Opportunity Count` is not empty and if created date happened AFTER activity_date                                              |
| Closed/Won   | Filter by Won Count is not empty and if closed/date happened AFTER activity_date                                             |
| Closed/Won Amount   | Only count if closed/date happened AFTER activity_date                                                                                                     |

_WARNINGS:_ 
- Our Salesforce instance is not totally clean and so you'll notice some cases where a contact is associated with the WRONG account. In those cases, if there's an opp on that account level, the contact will get credit for it. We must check these out and exclude manually.
- Spot check to see if Lifecycle stages is consistent with opportunity level

### 9. Create Final Report

Pivot by applications per month. Ask Cat for a link to the final report / and the raw file it's worked from. 


