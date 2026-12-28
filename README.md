# Prompt Builder Templates

Salesforce Prompt Builder assets and supporting flow/field configuration for the Prompt Builder Templates superbadge.

## Included Items

- Translate_Survey_Input (Flex): Translates Fitness__c.Survey_Input__c to English under 255 characters using Account, Contact, and Fitness.
- Summarize_Client_Goals (Field Generation): Summarizes related Fitness__c records into Contact.Interest_Summary__c.
- Program_Recommendation_Email (Sales Email): Drafts outreach emails for a Contact using client goals and Prompt_Program_Recommendation_Invocable.
- Translate_Fitness_Survey_Input (Record-Triggered Flow): Runs on Fitness__c creation, fetches related Account and Contact records, calls Translate_Survey_Input, and updates Translated_Survey_Input__c.
- Contact.Interest_Summary__c: Custom field storing the client summary.

## Flow Behavior

On Fitness__c creation, Translate_Fitness_Survey_Input retrieves the related Account and Contact records, invokes Translate_Survey_Input, and writes the result to Translated_Survey_Input__c.
