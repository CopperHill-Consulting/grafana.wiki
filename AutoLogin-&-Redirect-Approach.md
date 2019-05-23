# URL structure
https://[dev]air.copperhillair.com/login
<br />GET Request

## Query Params
t={base64 encoded login credentials JSON} 

**Example: (Login credentials JSON format)**
<br />`{ "user": "cphair", "pass": "cph1500", "redirect_to": "[full URL here]" } `
<br />encoded as
<br />`eyAidXNlciI6ICJjcGhhaXIiLCAicGFzcyI6ICJjcGgxNTAwIiwgInJlZGlyZWN0X3RvIjogImh0dHA6Ly9sb2NhbGhvc3Q6MzAwMC9kL0pKbjVseWtaay9uZXctZGFzaGJvYXJkLWNvcHk/b3JnSWQ9MSIgfQ==`

