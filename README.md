# elevate_labs_task4
# Setup and Use a Firewall on Linux Using UFW

## Objective

Configure and test firewall rules to allow and block network traffic using UFW (Uncomplicated Firewall).

## Tools Used

- Ubuntu Linux
- UFW (Uncomplicated Firewall)
- Netcat (nc)

## Procedure

### 1. Check Firewall Status

```bash
sudo ufw status
```
![](ufw_enable.jpeg)

### 2. Enable Firewall

```bash
sudo ufw enable
```
![](ufw_enable.jpeg)

### 3. View Existing Rules

```bash
sudo ufw status numbered
```
![](statusafterenable.jpeg)

### 4. Block Telnet Port and allow SSH Port (23)

```bash
sudo ufw deny 23/tcp
```
```bash
sudo ufw allow 22/tcp
```
![](update_23_22.png)

### 6. Verify Rules

```bash
sudo ufw status numbered
```

### 7. Test Blocked Port

```bash
nc -zv localhost 23
```
![](test_connection.jpeg)

### 8. Remove Test Rule

```bash
sudo ufw delete <rule_number>
```
![](status_after_rule_del.jpeg)
