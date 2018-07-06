## Self Signed Certificate
Connect TLS FTP, `AUTH TLS success`, but the response `self signed certificate` and no connect to server.  

**What can be the solution?**  
Set the `secureOptions` oprtions in ftpconfig to `{"rejectUnauthorized":false}`


***
