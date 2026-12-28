<h1>The Recruit CTF </h1>

Now this one fot me fked up real quick. You will see why.<br>

<h3> Enumerating the target</h3>

Now first as always a `nmap` scan to see what we have.<br><br>
<img src='nmap-scan.png'><br>


Then i went for a FFuF fuzz meanwhile i was looking at webpage.<br>

```
root@ip-10-112-127-51:~# ffuf -u http://10.112.148.62/FUZZ -w /usr/share/wordlists/SecLists/Discovery/Web-Content/big.txt -e .php,.html,.js,.config,.conf,old,.bak -t 200

        /'___\  /'___\           /'___\       
       /\ \__/ /\ \__/  __  __  /\ \__/       
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\      
        \ \ \_/ \ \ \_/\ \ \_\ \ \ \ \_/      
         \ \_\   \ \_\  \ \____/  \ \_\       
          \/_/    \/_/   \/___/    \/_/       

       v2.3.0
________________________________________________

 :: Method           : GET
 :: URL              : http://10.112.148.62/FUZZ
 :: Wordlist         : FUZZ: /usr/share/wordlists/SecLists/Discovery/Web-Content/big.txt
 :: Extensions       : .php .html .js .config .conf old .bak 
 :: Follow redirects : false
 :: Calibration      : false
 :: Timeout          : 10
 :: Threads          : 200
 :: Matcher          : Response status: 200-299,301,302,307,401,403,405,500
________________________________________________

.htpasswd.bak           [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 14ms]
.htpasswd.js            [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 16ms]
.htpasswdold            [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 17ms]
.htpasswd.conf          [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 17ms]
.htpasswd.config        [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 20ms]
.htaccess               [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 1556ms]
.htaccess.php           [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 1562ms]
.htaccess.html          [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 1647ms]
.htaccess.js            [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 1685ms]
.htaccess.config        [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 1707ms]
.htaccess.conf          [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 1713ms]
.htaccessold            [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 1721ms]
.htaccess.bak           [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 1723ms]
.htpasswd               [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 1725ms]
.htpasswd.php           [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 1725ms]
.htpasswd.html          [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 1725ms]
api.php                 [Status: 200, Size: 4151, Words: 1413, Lines: 108, Duration: 4ms]
assets                  [Status: 301, Size: 315, Words: 20, Lines: 10, Duration: 1ms]
config.php              [Status: 200, Size: 0, Words: 1, Lines: 1, Duration: 58ms]
dashboard.php           [Status: 302, Size: 457, Words: 58, Lines: 19, Duration: 37ms]
file.php                [Status: 200, Size: 20, Words: 3, Lines: 1, Duration: 32ms]
footer.php              [Status: 200, Size: 289, Words: 28, Lines: 13, Duration: 83ms]
header.php              [Status: 200, Size: 457, Words: 58, Lines: 19, Duration: 25ms]
index.php               [Status: 200, Size: 1417, Words: 283, Lines: 49, Duration: 72ms]
javascript              [Status: 301, Size: 319, Words: 20, Lines: 10, Duration: 17ms]
logout.php              [Status: 302, Size: 0, Words: 1, Lines: 1, Duration: 47ms]
mail                    [Status: 301, Size: 313, Words: 20, Lines: 10, Duration: 25ms]
phpmyadmin              [Status: 301, Size: 319, Words: 20, Lines: 10, Duration: 8ms]
server-status           [Status: 403, Size: 278, Words: 20, Lines: 10, Duration: 9ms]
sitemap.xml             [Status: 200, Size: 1710, Words: 365, Lines: 66, Duration: 16ms]
:: Progress: [163784/163784] :: Job [1/1] :: 193 req/sec :: Duration: [0:00:32] :: Errors: 0 ::

```

The page has a login and a `access to API`<br>

The access to API gives us :  <br>


<img src='api-access.png'><br>


Whatever i tried with this endpoint , it gave me the same error.<br>
And i thought maybe i would try some `XSS` or `SQLi`. <br>

AAnndd nothing, the same error. Wasting big time!! <br>

So i switched a bit to other endpoints i discovered.: <br>

* /config.php --> returned nothing. Content-length : 0. Something was blocking it obv.<br>
* /sitemap.xml --> gave the whole map of the site , basically giving what i had on the FFuF.<br>
* /mail --> Now this had a `.log` file there. When i opened it it showed a email with some info in it. 
* /phpmyadmin --> Now here i thought the gold was hiding so i waste A LOT of time here. Trying SQLi ( default payloads and the In-Band SQLi ), basic credentials , XSS ,etc **NOTHIGN WORKED**.

<h3> THe /file.php?cv </h3>

Here is where i got really stuck. Since nothing was working this was all i was left with.<br>
I event tried subdomains as a last resort XD <br>

Here i tried :

* http://localhost/config.php
* http://10.112.148.62/config.php
* http://10.112.148.62/mail/mail.log --> maybe config.php still had a filter blocking it , had to make sure.
* http://10.112.127.51:8000/shell.php --> which was stupid bec error says **`Local files only`**

Took a hint real-quick and i found the mistake.<br>

<h2>Payload</h2>

So all the time i was doing the **`HTTP`** while i had to do **`FILE`**.<br>

<h3>/file.php?cv=/config.php</h3>

The config.php opened really really fast.<br>

<img src='config-file.png'><br>

With the credentials now we login.<br>


Now here we have a search-bar and a table with 4 persons.<br>
Tried some SQLi again didnt work.<br>
So i switched to XSS even tho i dont see an attack vector now than i think bout it.<br>
Anyway i gave me **this error which helps A LOT**<br>

<img src='sql-error.png'><br>


Now i know for sure its SQli.<br>

Going back and fourth with Error-Based In-Bound SQli i got the database name. Slowly and steady<br>

<img src='sqli.png'><br>

<br><br><br>

<img src='admin.png'><br>


<h3>Now u login as admin and get the flag</h3>


<h1>ET VOILAA!! </h1>
