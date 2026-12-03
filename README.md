# Cyber shield project - Azal's Part:
<br>
Collaborated with Alishba Ali

## Project Overview
"API" cases are reported.
<br>
Cases related to security issues: <br>
from malware to unauthorized login attempts, or severe like fraud attempts and the exposure of users' confidential information. 
<br> It is a small-scale prototype to assist in categorising of cases and proposing solutions from old successful cases, or
<br> forwarding to relevant departments based on severity. <br> It logs cases with user information and description forming an audit history.

## My Individual Contributions:
Below is a breakdown of features and updates I built across our weekly updates:
<br>
1. **File: Week08startcode.c** - Implemented a very basic structure for user interface
   ```
   #include <stdio.h>
   int main (){
	int status, card_no, case_type, threat_type;
	printf("===========CYBER SHEILD===========\n");
	printf("Welcome to CYBERSHEILD! We are happy to assist you\n");
	printf("Enter 16-digit card number"); //CAN ADD EMAIL INPUT WITH STRINGS
	scanf("%d",&card_no);    //VALIDATION THAT 16 DIGITS put in loop but as a string with sizeof etc
		
	printf("Please enter status (1= Employee, 2= Client): ");
	scanf("%d", &status);
	
	switch(status){
		case 1: //employee 
		printf("Is the case type:(1=Our Company related , 2=Personal): ");
		scanf("%d",&case_type);
		break; //further specification remaining
		
		case 2: //client
		printf("Is the case type:(1=Our Company related , 2=Personal): ");
		scanf("%d",&case_type);
		printf("Please name the threat (1=Data Breach, 2=Fraud, 3=Credentials leak, 4=Malware): "); //using switch with numbers for now 
        scanf("%d",&threat_type);
              switch(threat_type){
              	case 1: //Data Breach
				    //Unidentified login of social media account. set low_severity=1;
				break;
              	case 2: //fraud
              	// Friendly fraud (when a consumer claims they didn't receive their online purchase or they didn't authorize the transaction)
              	//set low_severity=1;
				  break;
				case 3://credential leak
				//Forgot OR! Lost login credentials (2 different scene), incase of lost credentials, we have to change the passwords for the user but if they forgot it, we can opt for sending verification email.
				break;
				case 4:	//malware	
				//adware
				//set low_severity=1 
				//will understand more with filing to keep record of number of each severity case in history
				break;	  
				}
	    break;
		default: printf("Error! Enter valid status of employee or client.\n");	
		break;	 
	}
   return 0;
   }
2. **File : edit(code)** - Added loops for validation for case statements; prompting user to keep entering until valid choice selected
   ```
      // --- STEP 1: Identification ---
    do {
	    printf("Are you an employee or a client?\n");
        printf("1. Employee\n");
        printf("2. Client\n");
        printf("Select option (1 or 2): ");
        scanf("%d", &user_type);
        clear_input_buffer();
        if (user_type < 1 || user_type > 2) {
        printf("\nError! Invalid choice. Please pick  1 or 2.\n");
        }
     } while (user_type < 1 || user_type > 2);

   // --- STEP 2: Scope/Origin ---
     do{    
		printf("\nIs this case related to:\n");
        printf("1. Our own Company's tragedy/incident\n");
        printf("2. An external case\n");
        printf("Select option (1 or 2): ");
        scanf("%d", &case_origin);
        clear_input_buffer();
        if(case_origin < 1 || case_origin > 2) {
        	printf("\nError! Invalid choice. Please pick 1 or 2\n");
		}
	}while(case_origin < 1 || case_origin > 2);

   // --- STEP 3: Select Threat Type ---
     do {
       printf("\nSelect the type of security threat:\n");
       printf("1. Data Breach\n");
       printf("2. Fraud\n");
       printf("3. Credentials Leak\n");
       printf("4. Malware\n");
       printf("5. Ransom Threat\n");
       printf("Enter choice (1-5): ");
       scanf("%d", &threat_choice);
       clear_input_buffer();
       if (threat_choice < 1 || threat_choice > 5) {
        printf("\nError! Invalid choice. Please pick a number between 1 and 5.\n");
        }
     } while (threat_choice < 1 || threat_choice > 5);

   // --- STEP 5: Scale of Impact ---
     do{
	    printf("\nWhat is the scale of impact for this threat?\n");
        printf("1. Single user affected\n");
        printf("2. Handful of users affected\n");
        printf("3. Entire company / System-wide affected\n");
        printf("Select scale (1-3): ");
        scanf("%d", &impact_scale);
        clear_input_buffer();
        if (impact_scale < 1 || impact_scale > 3) {
        printf("\nError! Invalid choice. Please pick a number between 1 and 5.\n");
        }
     } while (impact_scale < 1 || impact_scale > 3);
3. **File: ProjectPrototype2.cpp** - Added validation for user input for credit card
   ``` <br> line 4-17
   //declaring and defining credit card func
   int ifValidCreditCard(char cardNum[]) {
    // Check if input length is 16
    if (strlen(cardNum) != 16) {
        return 0; 
    }
   // Check if every character is a digit
    for (int i = 0; i < 16; i++) {
        if (cardNum[i] < '0' || cardNum[i] > '9') {
            return 0; 
        }
    }
    return 1; // Valid 16-digit string
   }
  <br> further down code:
  ```
//loop till gets valid id
        do {
            printf("Enter User Identification (16-digit Credit Card Number): ");
            fgets(user_id, sizeof(user_id), stdin);
            user_id[strcspn(user_id, "\n")] = 0; // Strip trailing newline
            
//calling credit card validation function inside if condition
            if (ifValidCreditCard(user_id) == 0) {//0 means false
                printf("Error! Invalid card format. Try again.\n");
            }
        } while (ifValidCreditCard(user_id) == 0);

```
4. **File: ProjectPrototype4.cpp** - Fixed order of code
5. **File: ProjectPrototype5.cpp** - Added credit card first 12 digits masking function
   ```
   //function to mask credit card digits only first 12 digits
   void maskCardNumber(char cardNum[]) {
    for (int i = 0; i < 12; i++) {
        cardNum[i] = '*';
    }
   }
   //call
      maskCardNumber(user_id);
6. **File: prototype7.c** - Integrated filing with 3 files using the appending mode
``` FILE *caseAuditPtr = fopen("case_audit.txt","a");
//FILING 1:
        if (caseAuditPtr == NULL){
            printf("File opening failed\n");
            return 1;
        }{
             fprintf(caseAuditPtr,"---------------------------------------------------\n");
             fprintf(caseAuditPtr, " Reporter type: %s\n",(user_type==1)?"Employee":"Client");
             fprintf(caseAuditPtr, " Identifier: %s\n",(user_id));
             fprintf(caseAuditPtr,"Scope             : %s\n", (case_origin == 1) ? "Company Internal Tragedy" : "External Case");
             fprintf(caseAuditPtr,"Description  : %s\n", description);
             fprintf(caseAuditPtr,"---------------------------------------------------\n");
             fclose(caseAuditPtr);
        }
       
        printf("-----------------------------------------------------------------------------\n");
        //FILING 2:
        if(is_high_crit==1){
            FILE *riskyPtr= fopen("to_authorities.txt", "a");
            if(riskyPtr ==NULL){
                printf("File opening failed\n");
                return 1;
            }else{
                fprintf(riskyPtr, "---------------------------------------------------\n");
                fprintf(riskyPtr,"HIGH/CRITICAL CASES: FORWARD TO AUTHORITIES\n");
                fprintf(riskyPtr, "---------------------------------------------------\n");
                fprintf(riskyPtr, " Reporter type: %s\n",(user_type==1)?"Employee":"Client");
                fprintf(riskyPtr, " Identifier: %s\n",(user_id));
                fprintf(riskyPtr,"Scope             : %s\n", (case_origin == 1) ? "Company Internal Tragedy" : "External Case");
                fprintf(riskyPtr,"Threat Category: %s\n",(threat_choice==1)?"Breach":(threat_choice==2)?"Fraud":(threat_choice==3)?"Creds":(threat_choice==4)? "Malware":"Ransom");
                fprintf(riskyPtr,"Cascade Score  : %d\n",cascade_score);
                fprintf(riskyPtr,"Description  : %s\n", description);
                fprintf(riskyPtr, "---------------------------------------------------\n");
                 fclose(riskyPtr); 
            }
            printf("\nDue to it being a high risk case, the details have been forwarded to 'to_authorities.txt'\n");
        }
//FILING 3:
FILE *compAuditPtr =fopen("company_audit.txt","a");
if (compAuditPtr == NULL){
            printf("File opening failed\n");
            return 1;
        }{
             fprintf(compAuditPtr,"-----------------------Company Audit (%s)----------------------------\n",time_buf);
             fprintf(compAuditPtr,"Internal: %d\n",audit.internal_cases);
             fprintf(compAuditPtr,"Externall: %d\n",audit.external_cases);
             fprintf(compAuditPtr,"Total: %d\n",audit.total_deployments);
             fprintf(compAuditPtr,"SOC: %d\n",audit.soc_cases);
             fprintf(compAuditPtr,"SecEng: %d\n",audit.sec_eng_cases);
             fprintf(compAuditPtr,"GRC: %d\n",audit.grc_cases);
             fprintf(compAuditPtr,"---------------------------------------------------\n");
             fclose(compAuditPtr);
        }
