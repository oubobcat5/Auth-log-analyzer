from collections import Counter

# Simulated sample authentication log entries
sample_logs = [
    "Failed password for admin from 192.168.1.45",
    "Accepted password for user1 from 10.0.0.12",
    "Failed password for root from 192.168.1.45",
    "Failed password for admin from 192.168.1.45",
    "Failed password for guest from 203.0.113.8",
]

failed_ips = []

for line in sample_logs:
    if "Failed password" in line:
        # Extract the IP address at the end of the line
        ip_address = line.split("from ")[1]
        failed_ips.append(ip_address)

print("--- Failed Login Summary ---")
for ip, count in Counter(failed_ips).items():
    print(f"IP: {ip} | Failed Attempts: {count}")
