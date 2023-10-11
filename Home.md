# What Woz Jamf LAPS does:

Check for Jamf Pro LAPS information on a machine via serial number, then proceeds to prompt LAPS information to the user. All done through Jamf API 'cleint' configured within 'Roles and Clients'. Prompts can be via 'IBM Notifier' or 'Swift Dialog'. IBM Notifier and Swift Dialog downloads are done through Jamf Pro Policies (for security) that can be set with a variable [for each].

## How to use Woz Jamf LAPS

Requirements: 
* Jamf Pro 10.48 or higher
* Jamf Pro API 'Clients and Roles' 

### + Must configure settings within the script:
apiAccount="PUTYOURCLIENTIDHERE"
apiPassword="PUTYOURCLIENTSECRETHERE"


