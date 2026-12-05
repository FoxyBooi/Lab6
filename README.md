# Lab6

### 1. Download

```
git clone https://github.com/FoxyBooi/Lab6
```
### 2. Run

```
sudo clab deploy -t lab.clab.yml
```

### 3. Test


- Test 1, Expected Output: Displays interface:wg0 on listening port:51820 with two separate peer blocks
```
docker exec -it clab-wg-hub-spoke-hq-gw wg show
```

- Test 2, Expected Output: HTTP/1.0 200 OK
```
docker exec -it clab-wg-hub-spoke-host-east curl -i -s http://10.10.0.100:8080/status.json
 ```

- Test 3, Expected Output: 4 packets transmitted, 4 packets received, 0% packet loss
```
docker exec -it clab-wg-hub-spoke-host-east ping -c 4 10.30.0.10
```

- Test 4, Expected Output: Shows 3 hops
```
docker exec -it clab-wg-hub-spoke-host-west traceroute -n -w 1 10.10.0.100
```

- Test 5, Expected Output: 2 packets transmitted, 0 packets received, 100% packet loss
```
docker exec -it clab-wg-hub-spoke-host-west sh -c "ip addr add 10.99.0.10/24 dev eth1 && ping -c 2 -W 1 -I 10.99.0.10 10.10.0.100"
```

### 4. Destroy

```
sudo clab destroy lab.clab.yml
```
