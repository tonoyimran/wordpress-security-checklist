# WordPress Security Checklist

A practical hardening checklist for WordPress sites — the same steps I use when cleaning a hacked site and hardening it afterwards. Work through it top to bottom; most items take a few minutes each.

> No site can be promised 100% hack-proof. Hardening makes a repeat attack much harder — that is the honest goal.

## 1. Updates — do these first

- [ ] Update WordPress core to the latest version
- [ ] Update all themes and plugins
- [ ] Delete themes and plugins you do not use (inactive code is still attackable)
- [ ] Update PHP to a supported version (ask your host if unsure)
- [ ] Turn on auto-updates for minor core releases

## 2. Logins — close the front door

- [ ] Every admin user has a long, unique password (use a password manager)
- [ ] Two-factor authentication (2FA) on every admin account
- [ ] Limit login attempts (a plugin, or your host's firewall)
- [ ] Change the default `admin` username if it still exists
- [ ] Remove old admin accounts you no longer need

## 3. Backups — before anything else

- [ ] Automatic backups running (daily for an active site)
- [ ] Backups stored off-site, not only on the same server
- [ ] At least one restore tested — a backup you never tested is a guess
- [ ] Back up before any cleanup, update or big change

## 4. Files & database

- [ ] Disable file editing from the WordPress dashboard (`DISALLOW_FILE_EDIT`)
- [ ] Check file permissions: folders `755`, files `644`, `wp-config.php` `600` or `640`
- [ ] Move `wp-config.php` one level above the public folder if your host allows it
- [ ] Use a unique database table prefix (not the default `wp_`)
- [ ] No nulled/cracked themes or plugins — they are the most common malware source

## 5. Protection on the site

- [ ] SSL certificate active — the whole site loads over `https://`
- [ ] A security plugin installed and configured (e.g. Wordfence or Sucuri)
- [ ] A firewall in front of the site (plugin or host/CDN level)
- [ ] XML-RPC disabled if you do not need it
- [ ] Comment spam and fake registrations blocked (reCAPTCHA on forms)

## 6. Monitoring

- [ ] File-change alerts switched on, so new or changed files are reported
- [ ] Uptime monitoring, so you know when the site goes down
- [ ] A monthly scan scheduled — and the results actually checked
- [ ] Google Search Console connected, so a Google flag is seen early

## If the site is already hacked

1. **Back up first** — even the infected site, so nothing is lost.
2. **Take it offline or put it in maintenance mode** while you work.
3. **Scan files and the database** — find the malware, backdoors and spam pages.
4. **Clean, don't just delete** — remove the malicious code without deleting your posts, pages or content. If anything looks risky, stop and ask before touching it.
5. **Find how they got in** — outdated plugin, weak password, nulled theme — and fix that hole, or it will happen again.
6. **Change every password** — WordPress admins, hosting, FTP, database.
7. **Harden** — work through sections 1–6 above.
8. **Google flag?** — once the site is fully clean, submit a review request in Search Console. Google decides when to remove the warning; a fully cleaned site is what it asks for.

## Who this is for

Small-business WordPress sites — cleaning, trades, real estate, clinics, small e-commerce. Written by Tonoy Imran, a Sydney-based freelancer (Fiverr 5.0, 34 five-star reviews) with a Master's in IT (Cybersecurity). I clean hacked WordPress sites and harden them on Fiverr: [fiverr.com/tonoyimran](https://www.fiverr.com/tonoyimran).
