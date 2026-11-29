```bash
cd /root/projects/inventory && claude -p "List every file in this folder, then print the full contents of every .py file and the first 5 lines of every CSV. Use only read-only tools. Output raw text, no commentary."
```

```bash
cd /root/projects/logstats/ && { echo "=== TREE ==="; find . -type f -not -path './.git/*' -not -name '*.pyc' | sort; find . -type f -not -path './.git/*' -not -name '*.pyc' | sort | while IFS= read -r f; do echo; echo "=== $f ==="; if grep -Iq . "$f"; then head -n 200 "$f"; else echo "[binary file skipped]"; fi; done; }
```