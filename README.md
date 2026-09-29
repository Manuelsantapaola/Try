find ./ \
  -type f \
  \( -name "*.yaml" \
     -o -name "*.yml" \
     -o -name "*.tpl" \
     -o -name "*.properties" \
     -o -name "*.template" \
     -o -name "*.xml" \
     -o -name "*.conf" \
     -o -name "*.sh" \
     -o -name "*.txt" \) \
  -print0 |
while IFS= read -r -d '' f; do
  iconv -f UTF-8 -t UTF-8 "$f" >/dev/null 2>&1 ||
  echo "NON UTF8 -> $f"
done
