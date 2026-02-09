### Reflected XSS

`https://google-gruyere.appspot.com/573456395147067080131788132664349298953/%3Cscript%3Ealert(%22Hi%22)%3C/script%3E`

Injects alert("Hi") 

<img width="946" height="88" alt="{9E4CBCCC-CE69-4228-8298-04AD76CF75BB}" src="https://github.com/user-attachments/assets/5c031685-c5ce-444d-ac86-73eec5afdb3f" />

Added script tag with javascript inside within link as it is reflected in the error message.


Result: 
<img width="602" height="228" alt="{F68BBBAF-DBD0-4D28-A5C8-CF322A4A4371}" src="https://github.com/user-attachments/assets/a4296414-50ff-453d-b2df-5bf2c01b321c" />


OWASP: Injection

This vulnerability could allow an attacker to execute javascript by sending a victim a URL that has a trusted domain.

Better handling of errors on the website.


***

### Elevation of privilege

Create account to trick cookie parsing: 
<img width="781" height="383" alt="{AE5AF441-76C1-4F92-9E80-07C56AF3B0FA}" src="https://github.com/user-attachments/assets/7f3fc9b5-95fe-41e0-b8f7-21e20198bac2" />

Result: 
<img width="1490" height="325" alt="{0F0BC00F-D4E4-46E9-8133-816A4611A8C3}" src="https://github.com/user-attachments/assets/90507989-1984-4791-bdf7-e0e4d8d32777" />


This would count as Broken Access Control since I bypassed access control by using a specific username.

This would allow anyone who can create an account to make an Admin account.

I would fix this by encoding the username before it goes into the cookie.


***

































