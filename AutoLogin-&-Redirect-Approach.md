# URL structure
https://[dev]air.copperhillair.com/login
<br />GET Request

## Query Params
t={base64 encoded login credentials JSON} 

**Example: (Login credentials JSON format)**
<br />`{ "user": "cphair", "pass": "cph1500" } `
<br />encoded as
<br />`ewogICJ1c2VyIjogImNwaGFpciIsCiAgInBhc3MiOiAiY3BoMTUwMCIKfQ== `
<br /><br /><br />
redirect={URI encoded dashboard location (URL directory path + query string) } 

**Example:**
<br />`/d/EONmdy6ik/secondary?orgId=1&kiosk=tv`
<br />encoded as
<br />`%2Fd%2FEONmdy6ik%2Fsecondary%3ForgId%3D1%26kiosk%3Dtv`
