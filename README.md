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

### 2. Enable Firewall

```bash
sudo ufw enable
```

### 3. View Existing Rules

```bash
sudo ufw status numbered
```

### 4. Block Telnet Port and allow SSH Port (23)

```bash
sudo ufw deny 23/tcp
```
```bash
sudo ufw allow 22/tcp
```


### 6. Verify Rules

```bash
sudo ufw status numbered
```

### 7. Test Blocked Port

```bash
nc -zv localhost 23
```

### 8. Remove Test Rule

```bash
sudo ufw delete <rule_number>
```

