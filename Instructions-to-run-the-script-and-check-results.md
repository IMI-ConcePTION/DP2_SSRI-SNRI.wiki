<br/>

To run the script this is the checklist of what to do:
* Download the binary file (.zip) included in this release, extract the folder, and copy it to your server
* Open the to_run file.
* Modify the parameter _dirinput_  with the path of the folder where your istance is stored 
* Modify the parameter _dirpregnancy_ with the path of the folder where the output of the pregnancy algorithm is
* Select all the lines in the to_run files and run it

If the script produces any error please contact Olga Paoletti by email or github.


***
<br/>

### Check the results produced
If the script runs smoothly, you will find the results tables in:
- **g_export** folder
- **g_export_masked** folder: same tables masked (with the lable "<5" masking small counts)


If masking is not enough, in v3.0 of the script the Cube function was implemented and in the **g_export_to_check** folder you will find all the summary tables with information on which aggregation level contains small counts. This will help to decide the level of aggregation for each result table.

<br/>
<br/>

The script will produce the following csv files :

1.  _Flowchart_exclusion_criteria

It contains the number of excluded people per each of the exclusion criteria below:

* A_sex_or_birth_date_is_not_defined : have no birth date and sex information 
* B_birth_date_absurd : have no valid date of birth
* C_not_children : to be aged 18 or over at the study start 
* D_not_linked_to_D3_mother_child_ids: child is not present in the dataset D3_mother_child_ids (the dataset produced by the pregnancy algorithm, containing all children born from a pregnancy from the pregnancy algorithm)
* E_child_in_multiple_pregnancies: to be listed as child born from more than one pregnancy 
* F_child_not_LB: to be not live birth
* G_less_than6months_atstudyend: exclude children aged less than 6 months at study end 
* H_born_before_ _first_year_of_ND_data_available_ : since we want to follow a child from birth, we have to exclude children born before data on neurodevelopmental outcomes were available (the information was taken from Table 1 of the protocol (https://drive.google.com/drive/folders/1MbIMrmcwoHXu9a8gpXoklJhbULqB88Lf)
* I_mother_notobservable_duringwholepregnancy: exclude a child if data on mother exposure 3 months before and during pregnancy are not available
* L_no_spells : not have at least one observability period
* M_all_spells_start_after_ending : not have at least one observability period in which the start is before the end
* N_no_spell_overlapping_the_study_period : not have at least one spell overlapping the study period
* O_no_spell_longer_than_x_days_or_not_at_birth : not have at least one spell longer than 28 days or that does not start at birth

### Note: _first_year_of_ND_data_available_ is 1997 for Finland because we need data on mother drug exposure from 3 months before until end of pregnancy (in the propocol is stated that data on drug exposure are available from 1996)

<br/>
<br/>

***
2. _D5_diagnostic_setting__**outcome**                      
 > with **outcome** that takeS values :"ADHD","ASD","ID"
<br/>

This 3 files contain the columns :

* Number_diagnostic_codes_detected : "0", "1", "2", "3+"
* sex_at_instance_creation : "M", "F", "Total"
* Number_of_diagnosis : "First", "Second", "Third"
* type_of_diagnostic_code : "specialist", "specialist"
* N : count per strata
* datasource:  name of the datasource as registered in the CDM_SOURCE


<br/>
<br/>

***
3. _D5_number_of_diagnosis__**outcome**                      
 > with **outcome** that takeS values :"ADHD","ASD","ID"
<br/>

This 3 files contain the columns :

* Number_diagnostic_codes_detected : "0", "1", "2", "3+"
* sex_at_instance_creation : "M", "F", "Total"
* Median_Time_in_study 
* IQR_Median_Time_in_study
* Mean_Time_in_study 
* SD_Mean_Time_in_study 
* Median_age_at_first_diagnosis 
* IQR_Median_age_at_first_diagnosis 
* Mean_age_at_first_diagnosis 
* SD_Mean_age_at_first_diagnosis 
* Median_time_btw_codes 
* IQR_time_btw_codes 
* Mean_time_btw_codes 
* SD_time_btw_codes 
* N : count per strata
* datasource:  name of the datasource as registered in the CDM_SOURCE


<br/>
<br/>

***
4. _D5_number_of_medication_bydiagnosis__**outcome**                      
 > with **outcome** that takeS values :"ADHD","ASD","ID"


##### This table is produced only if the DAP has data on medicines in the extraction.

<br/>

This 3 files contain the columns :

* Number_diagnostic_codes_detected : "0", "1", "2", "3+"
* sex_at_instance_creation : "M", "F", "Total"
* Median_Time_btw_diagnosis_medication 
* IQR_Time_btw_diagnosis_medication 
* Mean_Time_btw_diagnosis_medication 
* SD_Time_btw_diagnosis_medication 
* N : count per strata
* N_children_with_medication: number of children with medication
* datasource:  name of the datasource as registered in the CDM_SOURCE




<br/>
<br/>

***
5. _D5_algorithms_combinations__**outcome**                      
 > with **outcome** that takes values :"ADHD","ASD","ID"

<br/>

This 3 files contain the columns :

* ALGO_ _algorithm_number_: 0 , 1
*  Count : count per strata
*  datasource:  name of the datasource as registered in the CDM_SOURCE

> with **algorithm_number** that takes values : 1,2 or 4 (the latter is applicable only for outcome ADHD)

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-78377654-7fff-5ef5-9a57-8b97316000b9"><div dir="ltr" style="margin-left:0pt;" align="left">

DAP | algorithm number
-- | --
Finland | 1 and 2
France: EFEMERIS | None
France: POMME | 4
France: RHE 31 linked to EFEMERIS | 1
Italy: Emilia Romagna | 1 and 4
Norway | 1 and 4
UK: Wales | 4

</div></b><!--EndFragment-->
</body>
</html>
<br/>
<br/>

***
6. _D4_prevalence__**outcome**                      
 > with **outcome** that takes values :"ADHD","ASD","ID"

<br/>

This 3 files contain the columns :

* timeframe : period of time of the availability od data for the specific datasource (example "2003-01-01-2019-12-31")
* prev_ _outcome__ _algorithm_number_ :  Number of children per outcome matching algo 1,2 or 4 
* Birth_cohort : year in which cihldren were born
* in_population: Children in Source Cohort by ageband
* datasource:  name of the datasource as registered in the CDM_SOURCE

> with **algorithm_number** that takes values : 1,2 or 4 (the latter is applicable only for outcome ADHD)
 


#### Dimensions for aggregation: Birth_cohort

-Maximum aggregation (99):  “1996-2004” “2005-2019/2020”  
-Aggregation level 1:  “1996-1999” “2000-2004” “2005-2009”  “2010-2014”  “2015-2019/2020”  
-Aggregation level 2:  “1996-2003” “2004-2011”  “2012-2019/2020” 


<br/>
<br/>

***
7. _D4_prevalence__**outcome**_byage                     
 > with **outcome** that takes values :"ADHD","ASD","ID"

<br/>

This 3 files contain the columns :

* *  algorithm : string specifying the algorithm 
* *  numerator: Child years of follow-up per outcome matching algo 1,2,3 or 4 by ageband
* *  denominator: Child years identified with the specific outcome by ageband
* *  Ageband: "0-4", "0-6", "0-12", "0-17"
* *  datasource:  name of the datasource as registered in the CDM_SOURCE


#### Dimensions for aggregation: Ageand

-Maximum aggregation (99): “0-17”  
-Aggregation level 1:  “0-4”  
-Aggregation level 2:  “0-6”  
-Aggregation level 3:  “0-12”  

