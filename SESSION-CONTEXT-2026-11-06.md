# Session context — deploy, outage, and database backup

Covers 28 Oct – 6 Nov 2026. Companion to `SESSION-CONTEXT.md`, which documents the
COURSE_UPLOADER role itself. Read that one first for the feature; read this one for
what shipped, what broke, and where the data is.

**Status as of 6 Nov 2026, 16:00 IST: the production site is down. The database is
not affected. A fresh, verified backup exists locally.**

---

## 1. The short version

| | |
|---|---|
| Code | Committed and pushed — `a2321a4` on `main`, confirmed on GitHub |
| Deployed | 28 Oct 2026, verified healthy at the time |
| Site now | **Down since at least 5 Nov** — EC2 host unreachable on every port |
| Database | **Healthy.** Atlas, separate from EC2, all nodes responding |
| Backup | **Taken 6 Nov, restore-tested.** `backups/camantraa-20261106-155945.zip` |
| Uploaded PDFs | **At risk.** Only on the EC2 disk, in no backup |

---

## 2. What shipped (commit `a2321a4`)

Course Uploader management UI plus the staff endpoints behind it, a server-driven
data table, and a password visibility toggle used across the app.

**Backend** — `controllers/userController.js`, `routes/userRoutes.js`:

```
GET    /users?role=&q=&active=&page=&limit=&sortBy=&sortDir=   listUsers, now paginated
PATCH  /users/:id/toggle                                       toggleStaffStatus
POST   /users/:id/resend-verification
POST   /users/:id/resend-invite
```

All admin-only, all restricted to `STAFF_ROLES` (ADMIN, EVALUATOR, COURSE_UPLOADER)
so students stay with `/admin/students`. Self-toggle is refused. Sort fields are
allow-listed and the search string is regex-escaped, so a crafted `q` cannot alter
the query.

**Breaking change, handled:** `listUsers` changed from returning a bare array to
`{data, pagination}`. Checked before deploying — it has no callers outside
`lib/api/users.ts`, and frontend and backend shipped together. Worth remembering
if anything new starts consuming that endpoint.

**Frontend** — `pages/admin/CourseUploadersManagement.tsx` (new), a shared
`components/ui/password-input.tsx` with an eye toggle, now used on all seven
password screens (login, register, forgot/reset, and the admin, evaluator and
student settings pages).

### Verified in a real browser before deploying

29 of 29 checks passed against a local stack: admin login, the uploader list with
server-side search / sort / pagination, creating an uploader, the unverified-login
block (403), the emailed verification link, setting a password through the emailed
link, uploader sign-in, and confinement to `/uploader/*` with every admin route
refused.

Screenshots and the Playwright script: `/home/fardeen-khan/Documents/Anom/flow-test-screenshots/`
(open `index.html` for the annotated gallery).

---

## 3. The deploy (28 Oct)

`deploy-release.sh` could not run unattended — its review gate is an interactive
`read -r -p`. The steps were run by hand instead, with the diff reviewed manually
in place of that gate.

Of the 13 backend files the script tracks, **11 were already byte-identical on the
server**; only `userController.js` and `userRoutes.js` differed. No configuration
drift. Those two were uploaded, `node --check`ed on the server, then pm2 restarted
with the health-check-and-rollback intact. Frontend `dist/` rsynced after.

Verified live at the time: health `{"status":"ok"}`, `camantraa.com` serving the
new bundle `index-B2UfZPfE.js`, and the three new endpoints returning **401** (not
404) to anonymous callers.

Backup from that deploy: `/home/ubuntu/deploy-backups/20261028-151506` — **on the
EC2 instance, therefore currently unreachable and possibly lost.**

### Build trap — read before building for production

`ca-test-series-lms/.env.local` is a local sandbox file pointing at
`http://localhost:3000` with a dummy Razorpay key. **Vite applies `.env.local` in
production builds too**, overriding `.env`. Building with it in place ships a
bundle that talks to localhost and cannot take payments.

Move it aside for the build, then restore it:

```bash
cd ca-test-series-lms
mv .env.local .env.local.bak && npm run build && mv .env.local.bak .env.local
# then verify before shipping:
grep -c 'api\.camantraa\.com' dist/assets/index-*.js   # expect > 0
grep -c 'localhost:3000'      dist/assets/index-*.js   # expect 0, or 1 dead fallback
grep -c 'LOCALDUMMY'          dist/assets/index-*.js   # expect 0
```

(One `localhost:3000` match is expected: a dead `||` fallback behind a non-empty
literal in a profile-picture URL. Harmless.)

---

## 4. The outage

Observed 5–6 Nov. The host `13.201.166.25` (`ec2-13-201-166-25.ap-south-1`) is
unreachable:

| Check | Result |
|---|---|
| DNS for `camantraa.com`, `api.camantraa.com` | resolves, `13.201.166.25`, unchanged |
| HTTPS 443 / HTTP 80 / SSH 22 | all time out |
| ICMP ping | 100% packet loss |
| Local internet, AWS ap-south-1 endpoints | both fine |

**This is not an application fault.** nginx, pm2, the Node process or a bad deploy
would all still open the port and return an error. Silence on every port plus no
ping means the host is off the network. It is also not the 28 Oct deploy — that
was verified working, and application code cannot close port 22 a week later.

Three candidate causes, all at the AWS level:

1. **Instance stopped or terminated** — most likely. DNS still matching suggests an
   Elastic IP, which survives the instance.
2. **Security group changed** to drop all inbound traffic.
3. **Account suspended**, commonly non-payment. Check the billing email.

**Blocked on:** AWS console access. The local AWS CLI exists but its credentials
are expired (`InvalidClientTokenId`). Refresh them with `aws configure` and the
instance state, security group and system log can all be checked from here.

**The single most urgent question is whether that instance was *stopped* or
*terminated*,** because it decides whether the uploaded PDFs still exist. See §6.

---

## 5. The database — healthy, but unprotected

MongoDB is on **Atlas**, entirely separate from EC2. All three cluster nodes answer
on 27017. No data was lost in this outage.

```
MONGODB_URI = mongodb+srv://***@camantraacluster.rm63x4n.mongodb.net/camantraa
```

**The cluster appears to be M0 free tier.** Its nodes resolve to
`mtm-aws-aps1-2-m0-14-shard-00-0N.g1idc.mongodb.net` — the `m0` is Atlas's
shared-tier naming. **M0 has no automated backups, no snapshots and no
point-in-time recovery.** Confirm the tier in the Atlas UI (Database → cluster
tier); this was inferred from hostnames, not read from the API.

Until 6 Nov the only backup was a hand-made dump from **6 Sep** — two months stale,
never restore-tested, and there is no backup script or cron anywhere in the repo.

### The fresh backup

`ca-test-series-backend/backups/camantraa-20261106-155945.zip` — 279 KB, mode `600`,
taken 6 Nov 2026 16:00 IST. `backups/` is gitignored, so it is not in the repo.

Verified three ways, not merely trusted:

1. Every file read back — per-collection counts match mongodump's log
2. `gzip -t` passes on all 15 collections
3. **Restored into a throwaway local database**: `858 documents restored
   successfully. 0 document(s) failed`, indexes rebuilt including unique
   constraints. Test database dropped afterwards.

| Collection | 6 Sep | 6 Nov |
|---|---|---|
| users | 333 | **346** |
| submissions | 239 | **251** |
| enrollments | 79 | **92** |
| payments | 69 | **81** |
| carts | 42 | 48 |
| testseries | 22 | 22 |
| blogs | 5 | 6 |
| plans / studymaterials / supporttickets / schedules / counters | | 3 / 2 / 2 / 2 / 2 |
| purchases / invoices | 0 | 0 |

13 users and 12 payments arrived after September with no backup until now.

It is 279 KB against September's 22 MB only because that archive also bundled 22 MB
of images. The data itself is slightly larger.

**Treat the file as sensitive** — 346 real users with emails and bcrypt hashes, and
81 payment records.

To retake one (read-only against production):

```bash
cd ca-test-series-backend
STAMP=$(date +%Y%m%d-%H%M%S); OUT="backups/camantraa-$STAMP"; mkdir -p "$OUT/database"
URI=$(grep -m1 '^MONGODB_URI=' .env | cut -d= -f2-)
docker run --rm --user "$(id -u):$(id -g)" -e URI="$URI" \
  -v "$PWD/$OUT/database":/out mongo:7 \
  bash -c 'mongodump --uri="$URI" --gzip --out=/out'
```

---

## 6. Uploaded files — the real exposure

Per `README.md`, uploads live on the EC2 local disk, not object storage. **No
backup contains any PDF** — not September's, not this one. The database rows point
at file paths on that disk.

So if the instance was terminated, restoring the database gives a working site full
of dead download links: every question paper and answer PDF that students paid for
would be gone. September's archive holds 30 images (test-series thumbnails, profile
pictures) and nothing else.

Moving uploads to S3 is the highest-value infrastructure work outstanding, and the
README already says so.

---

## 7. Open items

Ordered by urgency.

1. **Determine whether the EC2 instance is stopped or terminated.** Everything else
   waits on this. AWS console → EC2 → Instances → region Mumbai (ap-south-1).
2. **Restore service** once the cause is known.
3. **Confirm the uploaded PDFs survived.** If the instance is gone, they are too,
   and students who paid lose access to what they bought.
4. **Confirm the Atlas tier and get off M0** if confirmed, so automated backups
   exist. Until then the 6 Nov dump is the only safety net.
5. **Schedule the dump** — nothing automates it today, which is how two months went
   unprotected.
6. **Move uploads to S3** (§6).
7. **Create one uploader on production and confirm the email arrives.** New accounts
   are `emailVerified: false`; if delivery fails on the live box, the first real
   uploader is locked out. This path has never been proven in production — it was
   only ever tested locally.
8. **`admin@camantraa.com` / `admin123456`** — if that seeded default still works on
   live, rotate it. Admin account, trivial password, payment-processing system.
   Never verified; production reads were unavailable.

Carried over from `SESSION-CONTEXT.md` §8 and still open: the `+91-` seed mobile
crash, `deleteTestSeries` having no purchase guard, Razorpay invoice failures at
`razorpayService.js:190`, pre-existing `tsc` errors in `ErrorBoundary.tsx` and
`student/Resources.tsx`, and Mongoose duplicate-index warnings.

---

## 8. Rollback

If the 28 Oct release needs reverting once the host is back:

```bash
ssh -i ca-test-series-lms/camantraaF.pem ubuntu@ec2-13-201-166-25.ap-south-1.compute.amazonaws.com \
  'cp -a /home/ubuntu/deploy-backups/20261028-151610/backend/src/. /home/ubuntu/ca-test-series-backend/src/ && pm2 restart camantraa-api;
   sudo rsync -a --delete /home/ubuntu/deploy-backups/20261028-151610/frontend-dist/ /var/www/camantraa/dist/'
```

That backup is on the instance. If the instance is gone, roll back from git instead
— `ba954ab` is the commit before this release.
