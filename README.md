grep -F '/login/v1/auth/user-id' application.log | grep -F '"true-client-ip":"101.56.89.81"' | grep -o '"codiceFiscale":"[^"]*"' | sort | uniq -c | sort -nr | head -10
