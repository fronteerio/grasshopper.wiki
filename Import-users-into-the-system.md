Importing users into the system.

1. Using Apache Directory Studio, generate an export of all the users:
    a/ Connect to the Cambridge VPN
    b/ Right-click ou=people, o=University of Cambridge ... in the left hand nav
       1) Export > CSV:
       2) One-level, 0 count, paged search:
       3) Attributes: displayName, mail, uid
    c/ This should result in a CSV file of around 66k lines
    ```
    dn,displayName,mail,uid
    "uid=aa103,ou=people,o=University of Cambridge,dc=cam,dc=ac,dc=uk","A. Adams","aa103@cam.ac.uk","aa103"
    "uid=aa106,ou=people,o=University of Cambridge,dc=cam,dc=ac,dc=uk","Dr A Aitta","A.Aitta@damtp.cam.ac.uk","aa106"
    "uid=aa144,ou=people,o=University of Cambridge,dc=cam,dc=ac,dc=uk","Dr Albertina Albors Llorens","aa144@cam.ac.uk","aa144"
    "uid=aa22,ou=people,o=University of Cambridge,dc=cam,dc=ac,dc=uk","A. Al Tabbaa","aa22@cam.ac.uk","aa22"
    "uid=aa233,ou=people,o=University of Cambridge,dc=cam,dc=ac,dc=uk","Andrew Alexander","aa233@cam.ac.uk","aa233"
    "uid=aa267,ou=people,o=University of Cambridge,dc=cam,dc=ac,dc=uk","Atif Aziz","aa267@cam.ac.uk","aa267"
    "uid=aa275,ou=people,o=University of Cambridge,dc=cam,dc=ac,dc=uk","Abbi  Abbioui","aa275@cam.ac.uk","aa275"
    "uid=aa320,ou=people,o=University of Cambridge,dc=cam,dc=ac,dc=uk","A. Ahmed","aa320@cam.ac.uk","aa320"
    "uid=aa373,ou=people,o=University of Cambridge,dc=cam,dc=ac,dc=uk","A. Arthur","aa373@cam.ac.uk","aa373"
    ...
    ```

2. Run the CSV through `etc/scripts/timetable/clean_ldap_users.js`. This will filter out any useless entries (~11k) and generate a CSV that can be uploaded in the API.

```
A. Adams,aa103@cam.ac.uk,aa103@cam.ac.uk
Dr A Aitta,A.Aitta@damtp.cam.ac.uk,aa106@cam.ac.uk
Dr Albertina Albors Llorens,aa144@cam.ac.uk,aa144@cam.ac.uk
A. Al Tabbaa,aa22@cam.ac.uk,aa22@cam.ac.uk
Andrew Alexander,aa233@cam.ac.uk,aa233@cam.ac.uk
...
```


3. Curl the CSV file
    1. Sign in as an admin and create a cookie jar
    ```
    curl -v --cookie-jar jar.txt https://admin.grasshopper.fronteer.io/api/auth/login -d "username=administrator" -d "password=...." -e "/"
    ```

    2. Upload the CSV file
    ```
    curl --cookie jar.txt --cookie-jar jar.txt -Ffile=@clean_users.csv -Fapp=5 -FauthenticationStrategy=shibboleth -e / https://admin.grasshopper.fronteer.io/api/users/import
    ```
