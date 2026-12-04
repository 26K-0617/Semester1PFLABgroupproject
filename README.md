# Cyber shield project 
<br>
Group members:
<br>
Azal Rahman 26K-0617
Alishba Ali 26K-0621
<br>

## Project Overview
"API" cases are reported.
<br>
Cases related to security issues: <br>
from malware to unauthorized login attempts, or severe like fraud attempts and the exposure of users' confidential information. 
<br> It is a small-scale prototype to assist in categorising of cases and proposing solutions from old successful cases, or
<br> forwarding to relevant departments based on severity. <br> It logs cases with user information and description forming an audit history.

## Individual Contributions:
<br>

## Azal Rahman:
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
6. **File: PFlabFINAL.c** - Integrated filing with 3 files using the appending mode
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
```
## Contributions - Alishba Ali:
1. **File: ProjectPrototype1.cpp** - Buffer concept, amended the whole skeleton of code (previously made by Azal: week08startcode.c)
   ```
   #include <stdio.h>
   #include <string.h>
   #include <ctype.h>

   void clear_input_buffer(void) {
    int c;
    while ((c = getchar()) != '\n' && c != EOF);
   }

   int main(void) {
    int n = 0; // Number of cases for this session

    printf("====================================================\n");
    printf("         SECURITY THREAT REPORTING SYSTEM            \n");
    printf("====================================================\n\n");

    printf("Number of cases to report for this session? ");
    if (scanf("%d", &n) != 1 || n <= 0) {
        printf("Invalid input or no cases to report. Exiting.\n");
        return 1;
    }
    clear_input_buffer(); // Clear leftover newline from scanf

    // Loop runs 'n' times for multiple case reporting
    for (int i = 0; i < n; i++) {
        int user_type = 0;     // 1 = Employee, 2 = Client
        int case_origin = 0;   // 1 = Company's internal tragedy, 2 = External case
        int threat_choice = 0; // 1 to 5 for threats
        int impact_scale = 0;  // Scale of impact: 1 = Single user, 2 = Handful, 3 = Company-wide
        
        char user_id[100];
        char description[500];

        printf("\n--- Reporting Case %d of %d ---\n", i + 1, n);

        // --- STEP 1: Identification ---
        printf("Are you an employee or a client?\n");
        printf("1. Employee\n");
        printf("2. Client\n");
        printf("Select option (1 or 2): ");
        scanf("%d", &user_type);
        clear_input_buffer();

        printf("Enter User Identification (Email or 16-digit Credit Card Number): ");
        fgets(user_id, sizeof(user_id), stdin);
        user_id[strcspn(user_id, "\n")] = 0; // Strip trailing newline

        // --- STEP 2: Scope/Origin ---
        printf("\nIs this case related to:\n");
        printf("1. Our own Company's tragedy/incident\n");
        printf("2. An external case\n");
        printf("Select option (1 or 2): ");
        scanf("%d", &case_origin);
        clear_input_buffer();

        // --- STEP 3: Select Threat Type ---
        printf("\nSelect the type of security threat:\n");
        printf("1. Data Breach\n");
        printf("2. Fraud\n");
        printf("3. Credentials Leak\n");
        printf("4. Malware\n");
        printf("5. Ransom Threat\n");
        printf("Enter choice (1-5): ");
        scanf("%d", &threat_choice);
        clear_input_buffer();

        // --- STEP 4: Description ---
        printf("\nPlease provide a brief description of the incident:\n> ");
        fgets(description, sizeof(description), stdin);
        description[strcspn(description, "\n")] = 0;

        // --- STEP 5: Scale of Impact ---
        printf("\nWhat is the scale of impact for this threat?\n");
        printf("1. Single user affected\n");
        printf("2. Handful of users affected\n");
        printf("3. Entire company / System-wide affected\n");
        printf("Select scale (1-3): ");
        scanf("%d", &impact_scale);
        clear_input_buffer();

        // --- STEP 6: Threat Processing & Severity Evaluation ---
        printf("\n=============================================================================================\n");
        printf("                 INCIDENT REPORT                    \n");
        printf("===============================================================================================\n");
        printf("Reporter Type : %s\n", (user_type == 1) ? "Employee" : "Client");
        printf("Identifier    : %s\n", user_id);
        printf("Scope         : %s\n", (case_origin == 1) ? "Company Internal Tragedy" : "External Case");
        printf("Description   : %s\n", description);
        printf("------------------------------------------------------------------------------------------------\n");

        switch (threat_choice) {
            case 1: // Data Breach
                printf("Threat Category: Data Breach\n");
                if (impact_scale == 1) {
                    printf("Severity Depth : LOW\n");
                    printf("Action Required: Logged as an unidentified login / routine social media alert.\n");
                } else if (impact_scale == 2) {
                    printf("Severity Depth : MEDIUM\n");
                    printf("Action Required: Investigate regional breach vectors and isolate affected accounts.\n");
                } else {
                    printf("Severity Depth : HIGH / CRITICAL\n");
                    printf("Action Required: Initiate full company data breach containment and security protocols.\n");
                }
                break;

            case 2: // Fraud
                printf("Threat Category: Fraud\n");
                if (impact_scale == 1) {
                    printf("Severity Depth : LOW (Friendly Fraud)\n");
                    printf("Action Required: Handle standard customer chargeback/dispute verification.\n");
                } else if (impact_scale == 2) {
                    printf("Severity Depth : MEDIUM\n");
                    printf("Action Required: Flag merchant IDs and audit transaction logs for patterns.\n");
                } else {
                    printf("Severity Depth : HIGH\n");
                    printf("Action Required: Freeze payment gateway services and start systematic audit.\n");
                }
                break;

            case 3: { // Credentials Leak
                int cred_type = 0;
                printf("Threat Category: Credentials Leak\n");
                printf("\nSpecify Credentials Situation:\n");
                printf("1. Forgot password\n");
                printf("2. Lost login credentials\n");
                printf("Select (1 or 2): ");
                scanf("%d", &cred_type);
                clear_input_buffer();

                if (cred_type == 1) {
                    printf("Severity Depth : LOW\n");
                    printf("Action Required: Send automated verification email for password reset.\n");
                } else if (cred_type == 2) {
                    if (impact_scale == 1) {
                        printf("Severity Depth : LOW / MODERATE\n");
                        printf("Action Required: Force-change password and invalidate active user sessions.\n");
                    } else {
                        printf("Severity Depth : HIGH\n");
                        printf("Action Required: Mass password reset and deploy 2FA enforcement.\n");
                    }
                } else {
                    printf("Invalid selection recorded.\n");
                }
                break;
            }

            case 4: // Malware
                printf("Threat Category: Malware\n");
                if (impact_scale == 1) {
                    printf("Severity Depth : LOW (Adware / Unauthorized Redirection)\n");
                    printf("Action Required: Run endpoint browser scan and clear malicious extensions/cookies.\n");
                } else if (impact_scale == 2) {
                    printf("Severity Depth : MEDIUM\n");
                    printf("Action Required: Quarantining endpoints and updating local antivirus rules.\n");
                } else {
                    printf("Severity Depth : HIGH\n");
                    printf("Action Required: Network isolation and full system malware removal.\n");
                }
                break;

            case 5: // Ransom Threat
                printf("Threat Category: Ransom Threat\n");
                if (impact_scale == 1) {
                    printf("Severity Depth : MODERATE\n");
                    printf("Action Required: Isolate host device, inspect ransom note, and check backups.\n");
                } else {
                    printf("Severity Depth : CRITICAL\n");
                    printf("Action Required: Immediate network air-gapping, notify IR team, and preserve log files.\n");
                }
                break;

            default:
                printf("Invalid threat choice selected.\n");
                break;
        }

        printf("===============================================================================================\n");
    }

    return 0;
    }

2. **File : ProjectPrototype3.cpp** - Records of cases reported in a dashboard form (with severity)
   ```
    printf("====================================================================================================\n");
    printf("+++++++++++++++++++++++++++++++++++++CASES DASHBOOARD+++++++++++++++++++++++++++++++++++++++++++++++\n");
    printf("====================================================================================================\n");
    
    printf("CASES REPORTED PER SEVERITY \t\n");
    
    printf("Low Severity         :                 %d   \n",low_sev);
    printf("Medium Severity      :                 %d   \n",med_sev);
    printf("Critical Severity    :                 %d   \n\n",crit_sev); 
    
    printf("---------------------------------------- \n");  //1 DB 2 F 3CL 4Mal 5Ran
    printf("1. BATA BREACH       :                 %d\n",threat[0]);
    printf("2. FRAUD             :                 %d\n",threat[1]);
    printf("3. CREDENTIALS LEAK  :                 %d\n",threat[2]);
    printf("4. MALWARE           :                 %d\n",threat[3]);
    printf("5. RANSOM            :                 %d\n\n",threat[4]);
    
    printf("--------------------------------------- \n");
    
    }
3. **File : Prototype6.cpp and W13PrototypeFinale1.cpp** - structures integrated(department related,external/internal):
   ```
   typedef struct {
    int soc_cases;          // Ransom threats (5) OR high/critical severity
    int sec_eng_cases;      // Data breach (1), credentials leak (3), malware (4)
    int grc_cases;          // Internal case (1) OR employee reporter (1)
    int internal_cases;     // Total internal cases in session
    int external_cases;     // Total external cases in session
    int total_deployments;  // Total incidents processed in session
   } DeptAuditReport;

   ```
   -Recursive function for score cascading:
   ```
   // Recursively sums risk across 'hops' of lateral spread (base case: hops <= 0)
   int calcCascadeScore(int base_weight, int hops) {
    if (hops <= 0) {
        return 0;
    }
    return (base_weight * hops) + calcCascadeScore(base_weight, hops - 1);
   }
   ```
   ```calling recursive function:
          if (impact_scale >= 2) {
            int hops = (impact_scale == 3) ? 3 : 2;
            cascade_score = calcCascadeScore(threat_choice, hops);
            printf("Cascade Risk Score (%d hops): %d\n", hops, cascade_score);
        }
   ```
   -amendments into loop to handle the new additions:
   ```
   // Loop runs 'n' times for multiple case reporting
    for (int i = 0; i < n; i++) {
        int user_type = 0;     // 1 = Employee, 2 = Client
        int case_origin = 0;   // 1 = Company's internal tragedy, 2 = External case
        int threat_choice = 0; // 1 to 5 for threats
        int impact_scale = 0;  // 1 = Single user, 2 = Handful, 3 = Company-wide
        int is_high_crit = 0;  // Tracks if this case is high/critical severity
        int cascade_score = 0; // Recursive multi-hop escalation score

        char user_id[100];
        char description[500];

        printf("\n--- Reporting Case %d of %d ---\n", i + 1, n);

        // --- STEP 1: Identification ---
   ```
   -included time and date stamps:
   ```
    time_t now = time(NULL);
    struct tm *local_tm = localtime(&now);
    char time_buf[64];

    if (local_tm != NULL && strftime(time_buf, sizeof(time_buf), "%Y-%m-%d %H:%M:%S", local_tm) > 0) {
        printf("Session Completed At : %s\n", time_buf);
    }
   ```
   -counter for severity:
   ```
   
    printf("                       CASES REPORTED PER SEVERITY\n\n");
    printf("                       Low Severity         : %d\n", low_sev);
    printf("                       Medium Severity      : %d\n", med_sev);
    printf("                       Critical Severity    : %d\n\n", crit_sev);
   ```
   -department deployment and audit report added to printf:
   ```
    printf("                  DEPARTMENT DEPLOYMENT & AUDIT REPORT\n");
    printf("           Total Cases Processed : %d (Internal: %d | External: %d)\n",
           audit.total_deployments, audit.internal_cases, audit.external_cases);
    printf("SOC                  : %d\n", audit.soc_cases);
    printf("SecEng               : %d\n", audit.sec_eng_cases);
    printf("GRC                  : %d\n", audit.grc_cases);
   ```
   
 
