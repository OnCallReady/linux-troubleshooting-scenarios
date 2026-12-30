# Who is hammering us

Linux · 3 decisions · about 2 min

> **P2** · pager
>
> **API 5xx rate up**
>
> The alert says that it fails, not why. Access log: \$1 client, \$7 path, \$9 status. Which client and which endpoint?

Decision 1 of 3. Choose, then open your choice.

**Count the errors first.**

<details>
<summary><b>A.</b> <code>awk '$9 ~ /^5/' /var/log/nginx/access.log | wc -l</code><br><code>awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn</code></summary>

**Best move.**

```console
$ awk '$9 ~ /^5/' /var/log/nginx/access.log | wc -l
33

$ awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn
    325 200
     29 504
     20 404
      6 499
      4 502
      2 301
```

33 5xx in the log, 29 of them 504 (awk tests field 9 exactly).

</details>

<details>
<summary><b>B.</b> <code>grep -c ' 50[0-9] ' /var/log/nginx/access.log</code></summary>

**Works, but there is a quicker move.**

```console
$ grep -c ' 50[0-9] ' /var/log/nginx/access.log
33
```

Close, but grep matches anywhere in the line - a size or path can match too. awk tests the status field.

</details>

<details>
<summary><b>C.</b> <code>tail -f /var/log/nginx/access.log</code></summary>

**Not this one.**

Watching lines scroll never gives you a number. Count.

</details>

<details>
<summary><b>Decision 2 of 3</b>: open it when you have found the best move</summary>

**33 errors, mostly 504. Who and what?**

<details>
<summary><b>A.</b> <code>awk '$9 ~ /^5/ {print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -3</code></summary>

**Works, but there is a quicker move.**

```console
$ awk '$9 ~ /^5/ {print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -3
     29 10.0.9.41
      1 172.16.0.9
      1 10.0.7.88
```

Finds the client; you need a second pass for the path.

</details>

<details>
<summary><b>B.</b> <code>awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -3</code></summary>

**Not this one.**

```console
$ awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -3
     88 10.0.4.17
     61 10.0.2.33
     47 172.16.0.9
```

The busiest clients overall - not the failing ones. Filter on the status first.

</details>

<details>
<summary><b>C.</b> <code>awk '$9 ~ /^5/ {c[$1" "$7]++} END {for (k in c) print c[k], k}' /var/log/nginx/access.log | sort -rn | head -5</code></summary>

**Best move.**

```console
$ awk '$9 ~ /^5/ {c[$1" "$7]++} END {for (k in c) print c[k], k}' /var/log/nginx/access.log | sort -rn | head -5
29 10.0.9.41 /api/payments/refund
1 172.16.0.9 /login
1 10.0.7.88 /api/orders
1 10.0.4.17 /api/customers/218
1 10.0.1.5 /api/payments
```

Group 5xx by client AND path in one awk array: 29 of 33 are 10.0.9.41 on /api/payments/refund.

</details>

</details>

<details>
<summary><b>Decision 3 of 3</b>: open it when you have found the best move</summary>

**Confirm from nginx's side.**

<details>
<summary><b>A.</b> <code>grep 10.0.9.41 /var/log/nginx/access.log | tail -3</code></summary>

**Not this one.**

```console
$ grep 10.0.9.41 /var/log/nginx/access.log | tail -3
10.0.9.41 - - [22/Sep/2026:19:44:17 +0000] "POST /api/payments/refund HTTP/1.1" 504 176 "-" "kube-probe/1.37" 60.001
10.0.9.41 - - [22/Sep/2026:19:44:36 +0000] "POST /api/payments/refund HTTP/1.1" 504 176 "-" "python-requests/2.32.3" 60.001
10.0.9.41 - - [22/Sep/2026:19:52:04 +0000] "POST /api/payments/refund HTTP/1.1" 504 176 "-" "Mozilla/5.0 (Macintosh; Intel Mac OS X 14_6) AppleWebKit…
```

The access log again: it only says 504. The error log says what nginx was waiting for.

</details>

<details>
<summary><b>B.</b> <code>sudo grep -c 10.0.9.41 /var/log/nginx/error.log</code></summary>

**Works, but there is a quicker move.**

```console
$ sudo grep -c 10.0.9.41 /var/log/nginx/error.log
3
```

That client is in the error log - but not why.

</details>

<details>
<summary><b>C.</b> <code>sudo grep 'upstream timed out' /var/log/nginx/error.log | grep -oE 'upstream timed out|client: .*'</code></summary>

**Best move.**

```console
$ sudo grep 'upstream timed out' /var/log/nginx/error.log | grep -oE 'upstream timed out|client: .*'
upstream timed out
client: 10.0.9.41, server: api.lab, request: "POST /api/payments/refund HTTP/1.1", upstream: "http://127.0.0.1:8081/api/payments/refund", host: "api.…
upstream timed out
client: 10.0.9.41, server: api.lab, request: "POST /api/payments/refund HTTP/1.1", upstream: "http://127.0.0.1:8081/api/payments/refund", host: "api.…
```

The error log: upstream timed out, the same client, the same request. nginx waited for the payments upstream on 127.0.0.1:8081.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** 10.0.9.41 hammering POST /api/payments/refund; the payments upstream did not answer within 60 seconds, so nginx returned 504s.

**The fix.** Report the client and endpoint; rate-limit the client and look at the refund upstream.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/who-is-hammering-us/?utm_source=github&utm_campaign=repo)
