# No space left on device, but df shows free space

Linux · 5 decisions · about 4 min

> **P1** · pager, 19:52
>
> **shop: open /srv/cache/pages/page\_new: No space left on device**
>
> "df -h says 42%. Restarted the shop twice, no change. Bigger disk?" - the previous on-call.

Decision 1 of 5. Choose, then open your choice.

**`df -h` shows free space, yet no file can be written. What do you run?**

<details>
<summary><b>A.</b> <code>sudo chmod 777 /srv/cache/pages</code></summary>

**Not this one.**

A missing right gives "Permission denied". This is another error.

</details>

<details>
<summary><b>B.</b> <code>df -i /srv/cache</code></summary>

**Best move.**

```console
$ df -i /srv/cache
Filesystem     Inodes IUsed IFree IUse% Mounted on
/dev/vdc1       12288 12288     0  100% /srv/cache
```

Inodes: 100% used, IFree 0. Every file needs one, however small, and ext4 has a fixed number of them. The kernel uses the same message when they run out.

</details>

<details>
<summary><b>C.</b> <code>df -h</code></summary>

**Works, but there is a quicker move.**

```console
$ df -h
Filesystem                         Size  Used Avail Use% Mounted on
tmpfs                              593M  1.4M  592M   1% /run
/dev/mapper/ubuntu--vg-ubuntu--lv   19G  7.7G  9.5G  45% /
tmpfs                              2.9G     0  2.9G   0% /dev/shm
tmpfs                              5.0M     0  5.0M   0% /run/lock
/dev/vda2                          2.0G  186M  1.7G  11% /boot
/dev/vdb1                           50G   42G  6.2G  87% /data
/dev/vdc1                          2.0G  802M  1.2G  42% /srv/cache
/dev/vda1                          1.1G  6.3M  1.1G   1% /boot/efi
tmpfs                              593M   12K  593M   1% /run/user/1000
```

All filesystems, blocks only. You have that answer already: 42%.

</details>

<details>
<summary><b>D.</b> <code>sudo systemctl reboot</code></summary>

**Not this one.**

The files are still there after a reboot, and so is the error.

</details>

<details>
<summary><b>Decision 2 of 5</b>: open it when you have found the best move</summary>

**All 12288 inodes are used. Which directory has them?**

<details>
<summary><b>A.</b> <code>sudo du --inodes -x /srv/cache | sort -n | tail -3</code></summary>

**Best move.**

```console
$ sudo du --inodes -x /srv/cache | sort -n | tail -3
1	/srv/cache/sessions
12274	/srv/cache/pages
12277	/srv/cache
```

`du --inodes` counts files, not bytes. `-x` stays on this filesystem. /srv/cache/pages has nearly all of them.

</details>

<details>
<summary><b>B.</b> <code>sudo du -xh /srv/cache | sort -h | tail -3</code></summary>

**Not this one.**

```console
$ sudo du -xh /srv/cache | sort -h | tail -3
4.0K	/srv/cache/sessions
48M	/srv/cache
48M	/srv/cache/pages
```

Bytes again: 48M, nothing to worry about. The problem is the number of files.

</details>

<details>
<summary><b>C.</b> <code>ls /srv/cache/pages | wc -l</code></summary>

**Works, but there is a quicker move.**

```console
$ ls /srv/cache/pages | wc -l
12273
```

Right if you guess the directory. `du --inodes` finds it for you.

</details>

</details>

<details>
<summary><b>Decision 3 of 5</b>: open it when you have found the best move</summary>

**The shop uses a page for one day. Delete the old files only.**

<details>
<summary><b>A.</b> <code>sudo rm /srv/cache/pages/*</code></summary>

**Not this one.**

```console
$ sudo rm /srv/cache/pages/*
bash: /usr/bin/sudo: Argument list too long
```

The shell turns `*` into thousands of names, too many for one command. It would also take the new pages.

</details>

<details>
<summary><b>B.</b> <code>sudo rm -rf /srv/cache/pages</code></summary>

**Not this one.**

That deletes the pages the shop needs now, and the directory with its owner. The next write fails again, with another error.

</details>

<details>
<summary><b>C.</b> <code>sudo find /srv/cache/pages -type f -mtime +2 | wc -l</code><br><code>sudo find /srv/cache/pages -type f -mtime +2 -delete</code><br><code>df -i /srv/cache</code></summary>

**Best move.**

```console
$ sudo find /srv/cache/pages -type f -mtime +2 | wc -l
10520

$ sudo find /srv/cache/pages -type f -mtime +2 -delete

$ df -i /srv/cache
Filesystem     Inodes IUsed IFree IUse% Mounted on
/dev/vdc1       12288  1768 10520   15% /srv/cache
```

Count first, then delete. `-mtime +2` means three days and older. find removes them one by one and keeps the new pages.

</details>

</details>

<details>
<summary><b>Decision 4 of 5</b>: open it when you have found the best move</summary>

**It writes again. Why did 10,000 old files pile up?**

<details>
<summary><b>A.</b> <code>systemctl list-timers --no-pager</code></summary>

**Works, but there is a quicker move.**

```console
$ systemctl list-timers --no-pager
NEXT                             LEFT LAST                              PASSED UNIT                         ACTIVATES
Tue 2026-09-22 20:15:00 UTC 14min 54s Tue 2026-09-22 19:15:00 UTC 45min 5s ago page-cache-clean.timer       page-cache-clean.service
Wed 2026-09-23 00:00:00 UTC  3h 59min -                                      - logrotate.timer              logrotate.service
Wed 2026-09-23 00:00:00 UTC  3h 59min -                                      - dpkg-db-backup.timer         dpkg-db-backup.service
Wed 2026-09-23 06:48:43 UTC 10h 48min -                                      - apt-daily-upgrade.timer      apt-daily-upgrade.service
Wed 2026-09-23 08:34:04 UTC 12h 33min Tue 2026-09-22 17:44:00 UTC 2h 16min ago motd-news.timer              motd-news.service
Wed 2026-09-23 09:45:21 UTC 13h 45min -                                      - man-db.timer                 man-db.service
Wed 2026-09-23 16:14:09 UTC 20h 14min Tue 2026-09-22 18:00:00 UTC    2h 5s ago apt-daily.timer              apt-daily.service
Wed 2026-09-23 17:58:00 UTC 21h 57min Tue 2026-09-22 17:58:00 UTC  2h 2min ago systemd-tmpfiles-clean.timer systemd-tmpfiles-clean.service
Sun 2026-09-27 03:22:28 UTC     4d 7h -                                      - e2scrub_all.timer            e2scrub_all.service
Mon 2026-09-28 01:19:30 UTC     5d 5h -                                      - fstrim.timer                 fstrim.service

10 timers listed.
Pass --all to see loaded but inactive timers, too.
```

Shows that a cleanup timer exists and runs every hour. Not that its job fails each time.

</details>

<details>
<summary><b>B.</b> <code>sudo tune2fs -l /dev/vdc1 | grep -i "inode count"</code></summary>

**Not this one.**

```console
$ sudo tune2fs -l /dev/vdc1 | grep -i "inode count"
Inode count:              12288
```

The number of inodes, fixed when the filesystem was made. It says nothing about who fills it.

</details>

<details>
<summary><b>C.</b> <code>systemctl --failed --no-pager</code><br><code>systemctl status page-cache-clean --no-pager</code><br><code>ls /srv/cache</code></summary>

**Best move.**

```console
$ systemctl --failed --no-pager
  UNIT                     LOAD   ACTIVE SUB    DESCRIPTION
● page-cache-clean.service loaded failed failed Delete old pages from the page cache
...

$ systemctl status page-cache-clean --no-pager
...
     Active: failed (Result: exit-code) since Tue 2026-09-22 19:15:00 UTC; 45min 5s ago
...
    Process: 17385 ExecStart=/usr/bin/find /srv/cache/page -type f -mtime +2 -delete (code=exited, status=1/FAILURE)
...
Sep 22 19:15:00 oncall-lab find[17385]: find: '/srv/cache/page': No such file or directory
...

$ ls /srv/cache
lost+found  pages  sessions
```

A cleanup job has been failing: it looks in `/srv/cache/page`. The directory is called `pages`.

</details>

</details>

<details>
<summary><b>Decision 5 of 5</b>: open it when you have found the best move</summary>

**Repair the cause.**

<details>
<summary><b>A.</b> <code>sudo sed -i 's|/srv/cache/page |/srv/cache/pages |' /etc/systemd/system/page-cache-clean.service</code><br><code>sudo systemctl daemon-reload</code><br><code>sudo systemctl start page-cache-clean.service &amp;&amp; systemctl is-failed page-cache-clean</code><br><code>sudo -u www-data touch /srv/cache/pages/test &amp;&amp; echo "write works"</code></summary>

**Best move.**

```console
$ sudo sed -i 's|/srv/cache/page |/srv/cache/pages |' /etc/systemd/system/page-cache-clean.service

$ sudo systemctl daemon-reload

$ sudo systemctl start page-cache-clean.service && systemctl is-failed page-cache-clean
inactive

$ sudo -u www-data touch /srv/cache/pages/test && echo "write works"
write works
```

The right directory, `daemon-reload`, one run by hand. It ends without an error (inactive, not failed), and the shop can write.

</details>

<details>
<summary><b>B.</b> <code>echo '0 3 * * * find /srv/cache/pages -type f -mtime +2 -delete' | sudo crontab -u www-data -</code></summary>

**Works, but there is a quicker move.**

Works, but now there are two cleanup jobs, and one of them still fails every hour.

</details>

<details>
<summary><b>C.</b> <code>sudo systemctl disable --now page-cache-clean.timer</code></summary>

**Not this one.**

No more failed job, and no cleanup either. In three weeks the pager rings again.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** All inodes of `/srv/cache` were used by small cache files. The cleanup job still looked in `/srv/cache/page` after a release had renamed the directory to `pages`.

**The fix.** Delete the old files with `find -mtime +2 -delete`, correct the path in the cleanup unit, run it once. Then set an alert on free inodes and on failed units.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/no-space-left-on-device-but-df-shows-free-space/?utm_source=github&utm_campaign=repo)
