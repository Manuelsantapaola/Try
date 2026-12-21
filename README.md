grep -F '/login/v1/auth/user-id' application.log | grep -o '"true-client-ip":"[^"]*"' | sort | uniq -c | sort -nr | head -10
