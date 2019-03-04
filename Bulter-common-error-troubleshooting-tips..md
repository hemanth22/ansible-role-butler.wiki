Hello user,

When you have below kind of errors, perform below troubleshooting tip.
```
[root@12d21c4bf969 /]# butler plugins import --server http://localhost:8080/ --username admin --password admin
Installing jdk-tool@1.2
Not found 404
```
```
[root@12d21c4bf969 /]# butler plugins import --server localhost:8080
Installing jdk-tool@1.2
Unauthorized 401
```

__Troubleshooting Steps.__

1. Go to jenkins homepage and go to Configure Global Security as below.  
2. From jenkins homepage > __Manage Jenkins__ > __Configure Global Security__.  
3. Under Configure Global Security, search keyword : __CSRF Protection__.  and make configuration as shown in below screenshot and save it, this will resolve the issue.

![alt text](http://i1311.photobucket.com/albums/s673/hemanth22hemu/Personal%20Profile/OracleDeveloper_zpslgd4v7bk.jpg "Troubleshooting.")  
