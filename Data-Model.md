
## 🛠 Salesforce Customizations

### **Opportunity Fields**
| Field | Type | Notes |
|-------|------|-------|
| `Project_Type__c` | Picklist | Values: `New Project`, `Existing Project`, `Maintenance` (default: `New Project`) |
| `Project_80_Complete__c` | Checkbox | Default: `false` |
| `Project_80_Complete_Date__c` | Date/Time | Set once when threshold met |
| `Project_Completion_History__c` | Long Text Area | For log entries |

### **OpportunityLineItem Fields**
| Field | Type | Notes |
|-------|------|-------|
| `Total_Phase_Value__c` | Formula (Currency) | `UnitPrice * Quantity` |
| `Completed_Phase_Value__c` | Currency(16, 2) | Sum of `Task.Contributed_Value__c` where `Status = 'Completed'` and `Is_Internal_Task__c = false` |

### **Task Fields**
| Field | Type | Notes |
|-------|------|-------|
| `Contributed_Value__c` | Currency(16, 2) | Value added toward OLI completion |
| `Is_Internal_Task__c` | Checkbox | Default: `false` |
| `Opportunity_Product__c` | Lookup | Link to **OpportunityLineItem** |


### **Platform Event - Task_Change_Notification__e**
| Field | Type | Notes |
|-------|------|-------|
| `OpportunityId__c` | Text(18) | It will capture the opportunity id after task insertion to reload the lwc tracker component. |