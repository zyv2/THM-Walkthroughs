

## **Stand for**

Insecure direct object reference


## **what is  it**

Taking advantage of  a field that have too much trust for the user, that leads to users accessing unaunthorized info.

## **where to find this vuln**


 URL
 
![](pics/Pasted%20image%2020250921103802.png)


Hidden form field

```HTML
<form method="POST" action="/update-password">  
    <input type="hidden" name"user_id" value="123">  
    <div>New Password:</div>  
    <div><input type="password" name="new_password"></div>  
    <div><input type="submit" value="Change Password">  
</form>
```

Cookies

`GET /user-information HTTP/1.1   Host: website.thm   Cookie: user_id=9   User-Agent: Mozilla/5.0 (Ubuntu;Linux) Firefox/94.0      Hello Jon!   `  

`GET /user-information HTTP/1.1   Host: website.thm   Cookie: user_id=5   User-Agent: Mozilla/5.0 (Ubuntu;Linux) Firefox/94.0      Hello Martin!`


