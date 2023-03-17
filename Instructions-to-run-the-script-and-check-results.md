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
If the script runs smoothly, you will find the results tables in the **g_export** folder and the same tables masked (with the lable "<5" masking small counts) in the **g_export_smallcountsremoved** folder. **You can decide which one upload on the DRE **
<br/>
<br/>
<br/>
The script will produce the following csv files :

1.  _Flowchart_exclusion_criteria

It contains the number of excluded people per each of the exclusion criteria below:

* A_sex_or_birth_date_is_not_defined : have no birth date and sex information 
* B_birth_date_absurd : have no valid date of birth
* C_not_children : to be aged 18 or over at the study start 
* D_not_linked_to_person_relationship ; have no link with the mother id (in person_relationship istance table)
* E_pregnancy_not_in_D3_cohort : to be born from a pregnancy not in the pregnancy algorithm output 
* F_no_spells : not have at least one observability period
* G_all_spells_start_after_ending : not have at least one observability period in which the start is before the end
* H_no_spell_overlapping_the_study_period : not have at least one spell overlapping the study period
* I_no_spell_longer_than_x_days_or_not_at_birth : not have at least one spell longer than 28 days or that does not start at birth


> The last row of the flowchart (N) contains the number of children included in the study population 

