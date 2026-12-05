# Lab6

### 1. Download

```
git clone https://github.com/FoxyBooi/Campus-Design-Assignment
```

### 2. Build The Images (from downloaded directory)

```
docker build -t custom-juiceshop:latest ./images/juiceshop
```

```
docker build -t custom-waf:latest ./images/modsec
```

### 3. Run

```
sudo clab deploy -t lab.clab.yml
```

### 4. Test


- Test 1, Expected Result: 200
```
docker exec -it clab-campus-network-security-student-client curl -s -o /dev/null -w "%{http_code}" http://10.10.40.80:8080/
```

- Test 2, Expected Result: 403
```
docker exec -it clab-campus-network-security-student-client curl -s -o /dev/null -w "%{http_code}" "http://10.10.40.80:8080/rest/user/login?email='OR'1'='1"
 ```

- Test 3, Expected Result: open / connection succeeded
```
docker exec -it clab-campus-network-security-faculty-client nc -zv -w 3 10.10.40.100 5432 
```

- Test 4, Expected Result: Connection timeout / failure
```
docker exec -it clab-campus-network-security-student-client nc -zv -w 3 10.10.40.100 5432
```

- Test 5, Expected Result: Connection refused
```
docker exec -it clab-campus-network-security-admin-client nc -zv -w 3 10.10.40.100 22
```

- Test 6, Expected Result: Connection timeout / failure
```
docker exec -it clab-campus-network-security-student-client nc -zv -w 3 10.10.40.100 5432
```

### 4. Destroy

```
sudo clab destroy lab.clab.yml
```
