# URL structure
https://[dev]air.copperhillair.com/login 
GET Request

## Query Params
t={base64 encoded login credentials JSON} 

**Example: (Login credentials JSON format)**

`{ "user": "cphair", "pass": "cph1500" } `

encoded as
`ewogICJ1c2VyIjogImNwaGFpciIsCiAgInBhc3MiOiAiY3BoMTUwMCIKfQ== `

redirect={URI encoded dashboard location (URL directory path + query string) } 

**Example:**

`/d/EONmdy6ik/secondary?orgId=1&kiosk=tv`

encoded as
`%2Fd%2FEONmdy6ik%2Fsecondary%3ForgId%3D1%26kiosk%3Dtv`
