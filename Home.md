**Force Update:**

```
cd /path/wphandbook/
git fetch --all
git reset --hard origin/main
```

**Normal update:**

```
cd /path/wphandbook/
git fetch --all
git pull origin main
echo '' > wphandbook-hash.txt
php wphandbook.php
```
