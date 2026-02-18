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

### Cookie Manipulation

Create account to trick cookie parsing: 
<img width="781" height="383" alt="{AE5AF441-76C1-4F92-9E80-07C56AF3B0FA}" src="https://github.com/user-attachments/assets/7f3fc9b5-95fe-41e0-b8f7-21e20198bac2" />

Result: 
<img width="1490" height="325" alt="{0F0BC00F-D4E4-46E9-8133-816A4611A8C3}" src="https://github.com/user-attachments/assets/90507989-1984-4791-bdf7-e0e4d8d32777" />


This would count as Broken Access Control since I bypassed access control by using a specific username.

This would allow anyone who can create an account to make an Admin account.

I would fix this by encoding the username before it goes into the cookie.

***

### Elevation of privilege

Adding is_admin=True to the request performed when clicking the update profile button (can be obtained through inspect element -> Network tab)
<img width="1524" height="98" alt="{CED0A6A3-F09C-44D0-A161-196677F52CAA}" src="https://github.com/user-attachments/assets/d48ad54c-6df6-4dfe-9037-76f238e6294f" />


Result:
Signing out and back in results in admin access 
<img width="410" height="93" alt="{47495133-DEB3-40CA-B3B0-73C7289E4256}" src="https://github.com/user-attachments/assets/1482a93f-b386-4825-bc6d-4ecd61e20b1d" />


This would count as Broken Access Control since it allows non admin users to perform admin level operations by specifying the request.

This would allow any standard user to become an Administrator user and have access to the whole site.

This could be fixed by validating the request needing admin access is performed by a user who actually is admin.


***


### Stored XSS

Method: There are other tags that let us use javascript in html without needing to use "<script> 
<img width="633" height="254" alt="{92C21CD9-417D-4123-B70C-25D002D150C7}" src="https://github.com/user-attachments/assets/556a1d3c-a767-476a-b73f-8dd2efddb235" />


Result: 
<img width="615" height="166" alt="{275DFE7A-AB48-489F-913A-32BBC63600DB}" src="https://github.com/user-attachments/assets/1daecf00-5fc9-40ff-8612-672362be0887" />


This would fall into the injection category of the Owasp top 10 since we are injecting javascript code.

This would allow an attacker to store JavaScript on the site that executes anytime a user visits the page.

This could be fixed by better input sanitization and better output of snippets.


***


### Information Disclosure

Method: Looking through the files for the application there is a debug page still present 
<img width="685" height="39" alt="{1D53B82A-5E28-4968-BFE1-FDE93804E550}" src="https://github.com/user-attachments/assets/5d5b07b5-eb92-4630-a0b9-f68fc3bebf61" />


Result: 
<img width="953" height="886" alt="{78AB338A-5647-4FE9-A623-8E2BB26BF773}" src="https://github.com/user-attachments/assets/0bb7aaca-410f-4dab-987d-fabbf48aa180" />


This would be considered Insecure Design in the OWASP top 10.  

This would allow an attacker to dump the entire database, including user accounts and personal information, unauthenticated.

This would be fixed by removing the file as it isn't needed in production.



***

### DOS

Method: Can access and send request to /quitserver unauthenticated and it still works

Result: 
<img width="837" height="121" alt="image" src="https://github.com/user-attachments/assets/855f9d81-7971-4f99-b3ba-ebae1cbae988" />

This would qualify as Broken Access Control under the OWASP top 10.

This allows anyone to shutdown the server whenever they wanted.

This would be fixed by adding checks on the backend to determine if the user signed in is authorized to shutdown the server.


***

### XSRF Cross-site request forgery

Method: Getting a user to visit the link to delete a snippet.  Could be made as user icon to trigger when viewing page.
<img width="987" height="60" alt="image" src="https://github.com/user-attachments/assets/7b795d59-279d-4daa-9b15-68421b70150f" />

Result: Deletes one of their snippets!

This would count as software and data integrity failure. This is because the software allows us to hide this link in the website and allows a user to trigger it from visiting another page that has our user icon.

This allows an attacker to significantly compromise the integrity of the server and make snippets seemingly randomly delete.

This would be fixed by making it a post request and preventing the user from hiding GET requests on their user account.



***

### AJAX DOS

Method: Creating a snippet under a new user private_snippet.  Tricks JSON as it is very poorly designed. 
<img width="1569" height="311" alt="image" src="https://github.com/user-attachments/assets/18b9590b-7caf-46ee-8b8e-0a03de730158" />



Result: Only private snippet visible by any user (after hitting refresh) is the one from the private_snippet user.

This would be considered Software and Data Integrity failures in the OWASP top 10.  This is because the JSON can be hijacked due to poor design.

This would allow an attacker to control what snippet users see, thus giving them a way to perform XSS attacks.

This would be fixed by banning the username private_snippet and redesigning the JSON structure to prevent duplicate key values.

***

### Ajax Phishing

Method: Creating a user with the same name as the right menu and publishing a snippet allows us to replace the menu.
<img width="647" height="225" alt="image" src="https://github.com/user-attachments/assets/2918756c-2473-4dc1-8b75-cd816bc69d56" />

Result: Sign in and Sign up link is replaced with a redirect to facebook
<img width="662" height="434" alt="image" src="https://github.com/user-attachments/assets/67b2e887-e7a0-4822-8801-8ec5e58f90f8" />


This would be classified as Insecure Design in the OWASP top 10 model.  

This attack allows an attacker to hijack the links for Sign in and Sign up and redirect users on a trusted/secure website to a non-trusted one without their knowledge.

This would be fixed by encoding usernames or adding a prefix to prevent them from colliding with DOM objects.


***

###  Alternative information disclosure

Method: Create a snippet with the command to dump the database
<img width="748" height="225" alt="image" src="https://github.com/user-attachments/assets/1fb2953f-749e-4f04-8006-8d874094cf1d" />


Result:
<img width="1644" height="778" alt="image" src="https://github.com/user-attachments/assets/4ba3eb9d-925e-4965-9922-7055868c14bd" />


This vulnerability would be considered Insecure Design as it allows anyone to run backend commands through snippets.  

This allows any attacker with user level access to dump the database and compromise the whole instance.

This could be fixed by not parsing snippets for database commands.













