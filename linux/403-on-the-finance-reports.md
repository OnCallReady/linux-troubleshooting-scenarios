# 403 on the finance reports

Linux · 6 decisions · about 5 min

> **ticket** · Finance, 20:00
>
> **403 Forbidden on every reports link**
>
> Need the Q3 numbers tonight, for the board. nginx serves /var/www/reports as www-data. A colleague says "the files are 644, so permissions are fine".

Decision 1 of 6. Choose, then open your choice.

**403 from nginx. First command?**

<details>
<summary><b>A.</b> <code>sudo tail -5 /var/log/nginx/reports.error.log</code></summary>

**Best move.**

```console
$ sudo tail -5 /var/log/nginx/reports.error.log
2026/09/22 19:10:03 [error] 905#905: *5120 open() "/var/www/reports/q3.html" failed (13: Permission denied), client: 10.0.4.17, server: reports.lab, …
2026/09/22 19:16:53 [error] 905#905: *5127 open() "/var/www/reports/index.html" failed (13: Permission denied), client: 10.0.2.33, server: reports.la…
2026/09/22 19:23:43 [error] 905#905: *5134 open() "/var/www/reports/latest.html" failed (13: Permission denied), client: 10.0.4.17, server: reports.l…
2026/09/22 19:30:33 [error] 905#905: *5141 open() "/var/www/reports/q3.html" failed (13: Permission denied), client: 172.16.0.9, server: reports.lab,…
2026/09/22 19:37:23 [error] 905#905: *5148 open() "/var/www/reports/q3.html" failed (13: Permission denied), client: 10.0.4.17, server: reports.lab, …
```

The error log has the errno: (13: Permission denied) on open() of the files.

</details>

<details>
<summary><b>B.</b> <code>sudo systemctl restart nginx</code></summary>

**Not this one.**

```console
$ sudo systemctl restart nginx
(no output)
```

The config is fine; errno 13 is about files. A restart changes nothing.

</details>

<details>
<summary><b>C.</b> <code>sudo grep -c "Permission denied" /var/log/nginx/reports.error.log</code></summary>

**Works, but there is a quicker move.**

```console
$ sudo grep -c "Permission denied" /var/log/nginx/reports.error.log
5
```

Confirms it is a permission error, without the file names.

</details>

<details>
<summary><b>Decision 2 of 6</b>: open it when you have found the best move</summary>

**errno 13 on open(), and the file is 644. What else can deny it?**

<details>
<summary><b>A.</b> <code>ls -ld /var/www /var/www/reports</code></summary>

**Works, but there is a quicker move.**

```console
$ ls -ld /var/www /var/www/reports
drwxr-xr-x 4 root root 4096 Sep 22 17:43 /var/www
drwxr-x--- 2 root root 4096 Sep 22 20:00 /var/www/reports
```

Finds it if you guess the right levels; namei shows all of them at once.

</details>

<details>
<summary><b>B.</b> <code>ls -l /var/www/reports/q3.html</code><br><code>namei -l /var/www/reports/q3.html</code></summary>

**Best move.**

```console
$ ls -l /var/www/reports/q3.html
ls: cannot access '/var/www/reports/q3.html': Permission denied

$ namei -l /var/www/reports/q3.html
f: /var/www/reports/q3.html
drwxr-xr-x root root /
drwxr-xr-x root root var
drwxr-xr-x root root www
drwxr-x--- root root reports
                      q3.html - Permission denied
```

`namei -l` walks every level: /var/www/reports is drwxr-x--- - no x for other, so nobody else can reach the files inside.

</details>

<details>
<summary><b>C.</b> <code>sudo chmod 644 /var/www/reports/q3.html</code></summary>

**Not this one.**

```console
$ sudo chmod 644 /var/www/reports/q3.html
(no output)
```

It already was 644. The file is not the problem; the directory above it is.

</details>

</details>

<details>
<summary><b>Decision 3 of 6</b>: open it when you have found the best move</summary>

**reports is drwxr-x--- root root. Prove it is what blocks www-data.**

<details>
<summary><b>A.</b> <code>sudo -u www-data ls /var/www/reports</code></summary>

**Works, but there is a quicker move.**

```console
$ sudo -u www-data ls /var/www/reports
ls: cannot open directory '/var/www/reports': Permission denied
```

Also fails, but listing needs r and reading a file needs x - test the thing nginx does.

</details>

<details>
<summary><b>B.</b> <code>cat /var/www/reports/q3.html</code></summary>

**Not this one.**

```console
$ cat /var/www/reports/q3.html
cat: /var/www/reports/q3.html: Permission denied
```

That tests you, not www-data.

</details>

<details>
<summary><b>C.</b> <code>sudo -u www-data cat /var/www/reports/q3.html</code></summary>

**Best move.**

```console
$ sudo -u www-data cat /var/www/reports/q3.html
cat: /var/www/reports/q3.html: Permission denied
```

Reproduce as the worker user: Permission denied.

</details>

</details>

<details>
<summary><b>Decision 4 of 6</b>: open it when you have found the best move</summary>

**Fix the directory.**

<details>
<summary><b>A.</b> <code>sudo chmod -R 777 /var/www/reports</code></summary>

**Not this one.**

A world-writable web root. Anyone on the box could replace the reports.

</details>

<details>
<summary><b>B.</b> <code>sudo chmod 755 /var/www/reports</code><br><code>sudo -u www-data cat /var/www/reports/q3.html</code><br><code>sudo -u www-data cat /var/www/reports/latest.html</code></summary>

**Best move.**

```console
$ sudo chmod 755 /var/www/reports

$ sudo -u www-data cat /var/www/reports/q3.html
<html><body><h1>Q3 2026</h1><p>Revenue 4.21M, costs 3.07M</p></body></html>

$ sudo -u www-data cat /var/www/reports/latest.html
cat: /var/www/reports/latest.html: Permission denied
```

Give other its traverse (and list) bit back: q3 works. latest.html still fails.

</details>

<details>
<summary><b>C.</b> <code>sudo chown -R www-data /var/www/reports</code></summary>

**Not this one.**

The worker should read the files, not own them (it could then rewrite them).

</details>

</details>

<details>
<summary><b>Decision 5 of 6</b>: open it when you have found the best move</summary>

**q3.html works now, latest.html is still denied. Why?**

<details>
<summary><b>A.</b> <code>ls -l /var/www/reports/latest.html</code></summary>

**Works, but there is a quicker move.**

```console
$ ls -l /var/www/reports/latest.html
lrwxrwxrwx 1 root root 33 Sep 22 20:00 /var/www/reports/latest.html -> /home/learner/reports/latest.html
```

Shows it is a link, not which level of the target blocks it.

</details>

<details>
<summary><b>B.</b> <code>sudo chmod 755 /home/learner</code></summary>

**Not this one.**

Opens your home to every user, only to serve one file.

</details>

<details>
<summary><b>C.</b> <code>namei -l /var/www/reports/latest.html</code></summary>

**Best move.**

```console
$ namei -l /var/www/reports/latest.html
f: /var/www/reports/latest.html
drwxr-xr-x root    root    /
drwxr-xr-x root    root    var
drwxr-xr-x root    root    www
drwxr-xr-x root    root    reports
lrwxrwxrwx root    root    latest.html -> /home/learner/reports/latest.html
drwxr-xr-x root    root      /
drwxr-xr-x root    root      home
drwxr-x--- learner learner   learner
drwxr-xr-x learner learner   reports
-rw-r--r-- learner learner   latest.html
```

latest.html is a symlink into /home/learner, which is drwxr-x---: the web server cannot traverse your home.

</details>

</details>

<details>
<summary><b>Decision 6 of 6</b>: open it when you have found the best move</summary>

**Serve latest.html without opening your home.**

<details>
<summary><b>A.</b> <code>sudo rm /var/www/reports/latest.html</code><br><code>sudo cp /home/learner/reports/latest.html /var/www/reports/latest.html</code><br><code>sudo chmod 644 /var/www/reports/latest.html</code><br><code>sudo -u www-data cat /var/www/reports/latest.html</code></summary>

**Best move.**

```console
$ sudo rm /var/www/reports/latest.html

$ sudo cp /home/learner/reports/latest.html /var/www/reports/latest.html

$ sudo chmod 644 /var/www/reports/latest.html

$ sudo -u www-data cat /var/www/reports/latest.html
<html><body><h1>Week 38</h1><p>Orders 18,204</p></body></html>
```

Replace the link with a real copy under the web root, 644, and test as www-data.

</details>

<details>
<summary><b>B.</b> <code>sudo setfacl -m u:www-data:x /home/learner</code></summary>

**Works, but there is a quicker move.**

An ACL limits it to www-data - but the web root still depends on your home directory.

</details>

<details>
<summary><b>C.</b> <code>sudo chmod o+x /home/learner</code></summary>

**Not this one.**

Everyone can traverse your home, and the web root still depends on it.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** /var/www/reports lost its x bit for other (a chmod o-rwx), and latest.html was a symlink into a 750 home directory.

**The fix.** `chmod 755` the directory; replace the symlink with a real 644 copy under the web root.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/403-on-the-finance-reports/?utm_source=github&utm_campaign=repo)
