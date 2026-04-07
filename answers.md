TASK 1:

Fields:
1. FullName :                     Drop it. Because it identifies the person.                                   => Direct PII
2. Email :                        Drop it. It identifies the person                                            => Direct PII
3. date_of_birth :         Masking it.On Combine with other field like zipcode.can be identify the person.
                                   (keep only year)                                                            => Indirect PII

4. zip_code :              Masking it (masking last few digits)                                                => Indirect PII
5. Job_title :             Generalize.                                                                          => Indirect PII
6. diagnosis_notes :       it contains Sensitive information. If any Direct PII is present. That should be
   replaced with generic id/remove the sensitive data. Pesudonymization .                                       => Sensitive

==========================================================================================================================================

TASK 2:

1. Using API key directly is a violation :  In this way, api key is exposed in the browser. It should be used in Header as Bearer token.
2. Storing all the records in the database:  Here , it is a medical data which might contain direct PII information and sensitive data. So this should be handled
   before storing it in database.Store only minimal data as needed.

   
   ''' 
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = "free_tier_key_abc123"
header = {
                   "Authoriation": f"BEARER {API_KEY} "
          }
records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page}, headers=header)
    data = response.json()
    records.extend(data["results"])

# Before saving , process the data: remove the direct pii and sensitive datas. From the records we can bring the statistical data or save only
# needed information instead of saving the whole record into database.
save_to_database(records)
'''
         
