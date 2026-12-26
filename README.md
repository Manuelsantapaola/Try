grep 'Failed handshake with' smps.log |
sed -nE 's/.*::ffff:([0-9.]+):[0-9]+.*/\1/p' |
sort | uniq -c | sort -nr
