# Osysharp.Qualifications

**What a person holds that lets them do something** — a licence, a certificate, an induction, a background check, a
signed waiver. For boat and equipment hire, workshops, clinics, venues, contractors on site, volunteers. (Not sign-in:
that is Osysharp.UserAccounts.)

- **Kinds** you recognise, each valid for a number of months — or not lapsing at all — with its own notice period.
- **Recorded by staff**, **signed by the person** (or a parent for a child who never signs in), or **submitted with
  evidence** — a scan or a photo — and counted once staff **verify** it, or turned down with the reason.
- **A waiver signed on the exact text shown**: each wording is a version, nobody signs one they were not shown, and the
  signature keeps the version, the name typed and who signed.
- **One call that answers** whether somebody holds it on a day — and when not, why not: *Hire waiver has not been
  signed.* · *Skipper's licence expired on 30 September 2026.* · *First aid certificate was revoked: the number did not
  check out.* `QualificationRecords.Gap(person, ["induction", "waiver"])` blocks anything that needs them.
- **A notice before each lapses** and word when it does — silent for one renewed in time.
- **Revocation** with the reason; nothing is edited away or deleted.

| Signing a waiver | What a person holds |
|---|---|
| ![the waiver's full text, an agree tick and a typed signature](docs/qualifications-sign.png) | ![a person's qualifications, the waiver they signed and on which version](docs/qualifications-mine.png) |

| The desk | The kinds |
|---|---|
| ![what lapses soon, what lapsed, and a person's record](docs/qualifications-desk.png) | ![the kinds and the waiver's text version](docs/qualifications-kinds.png) |

| On a phone · in the dark |
|---|
| ![a person's qualifications on a phone](docs/qualifications-mine-phone.png) ![the desk in the dark theme](docs/qualifications-desk-dark.png) |

## Use it

```osy
// app.osy
use Osysharp.Identity@0;
use Osysharp.Qualifications@1;
use Osysharp.Storage;
```

```osy
using Osysharp.Identity;
using Osysharp.Qualifications;

policy IssuesQualifications => IsStaff;          // record, verify, revoke; read everybody's
policy ManagesQualificationKinds => IsAdmin;     // the kinds, and what a waiver says
policy ActsForHolder(Principal holder) => holder == user || IsParentOf(holder);   // sign for a child

app.Qualifications = new QualificationsSetup { RenewalNoticeDays = 30 };

// Wherever a qualification matters:
var why = QualificationRecords.Gap(person, ["site-induction", "activity-waiver"]);
if (why != "") { throw new ValidationException(why); }

[On] void AskToRenew(QualificationExpiringSoon e) { /* tell e.Qualification.Holder */ }
```

From code: `Qualification.Record`, `Qualification.Sign(holder, text, name)`, `Qualification.Submit`, `QualificationRecords.KeepEvidence(upload)`,
`QualificationEvidence.Attach`, `c.Verify()`, `c.Reject(reason)`, `c.Revoke(reason)`, `QualificationText.Publish`, `QualificationRecords.Check`,
`QualificationRecords.HasValid`, `QualificationRecords.Missing`, `QualificationRecords.Gap`, `QualificationRecords.QualificationsOf`, `QualificationDeskView.LapsingWithin(days)`, `QualificationDeskView.LapsedWithin(days)`,
`QualificationDeskView.AwaitingVerification`, `QualificationWallet.StillToSign(holder)`. Events: `QualificationRecorded`, `QualificationSubmitted`, `QualificationRejected`,
`QualificationRevoked`, `QualificationExpiringSoon`, `QualificationExpired`. With Osysharp.ShiftScheduling, a rota position's
requirements are answered by these qualifications (`Osysharp.ShiftScheduling.Qualifications` arrives by itself).

## Pages

`/qualifications` (the signed-in person), `/staff/qualifications` (the desk) and `/staff/qualifications/kinds` are served in the
app's working shell, in its theme. Take one over by declaring a component of the same name, or place
`QualificationsOfPerson(person)` — a parent's page signing for a child — `QualificationsDesk` or `QualificationKinds` on a page of
your own.

## Personal data

The number on a qualification, the typed signature and why one was revoked are classified personal content. In an app with
Osysharp.Privacy, Osysharp.Privacy.Qualifications arrives by itself: a person's qualifications — with the exact text they
signed — and their files are in their copy of their data and are erased when they ask.

## What informed it

- **Waiver platforms (Smeetz, Argenta, VolunteerHub)** — a waiver valid for a number of months, each signature stamped
  with its own expiry; an adult signing for a minor; a changed setting touching only what is signed from then on.
- **Deputy** — training a person must hold before a shift is offered or swapped to them.
- **Qualification tracking in healthcare and contracting** — evidence submitted and verified by a reviewer, reminders
  before a licence lapses, and a list of what lapses soon.

## Source

[github.com/osysharp/qualifications](https://github.com/osysharp/qualifications). Its tests (`tests/`) are a boat hire's: every
behaviour above, each seam shown, and the pages under `osy test --pixels`.

## Examples

Taken from this package's own tests, which compile and run on every release.

```osy
using Osysharp.Identity;
using Osysharp.UserAccounts;
using Osysharp.Qualifications;

[Test(Lake)]
[runas(Dan)]
void a_check_says_valid_expired_missing_or_revoked_in_a_sentence() {
  var ada = QualificationRecords.Check(Ada, "safety-briefing");
  Assert.True(ada.IsValid);
  Assert.Equal("Safety briefing is valid until 28 February 2027.", ada.Reason);
  var bo = QualificationRecords.Check(Bo, "safety-briefing");
  Assert.Equal(QualificationState.Expired, bo.State);
  Assert.Equal("Safety briefing expired on 30 September 2026.", bo.Reason);
  Assert.Equal("No Skipper's licence on record.", QualificationRecords.Check(Eve, "skipper-licence").Reason);
  Assert.Equal("Hire waiver has not been signed.", QualificationRecords.Check(Eve, "hire-waiver").Reason);
  ada.Qualification!.Revoke("Briefed the wrong person");
  Assert.Equal("Safety briefing was revoked: Briefed the wrong person.", QualificationRecords.Check(Ada, "safety-briefing").Reason);
  Assert.Equal("There is no qualification kind 'sailing'.", Assert.Throws<ValidationException>(() => QualificationRecords.Check(Ada, "sailing")).Message);
}
```

From [`tests/checking.test.osy`](tests/checking.test.osy).

```osy
using Osysharp.Identity;
using Osysharp.UserAccounts;
using Osysharp.Qualifications;
using Osysharp.Workflow;

[Test(Lake)]
[runas(Dan)]
void a_holder_is_told_thirty_days_before_a_lapse_and_again_when_it_lapses() {
  var c = QualificationRecords.Check(Ada, "safety-briefing").Qualification!;
  Workflow.Settle(c);
  TestClock.Set(new DateTime(2027, 1, 28, 12, 0, 0));
  Workflow.Settle(c);
  Background.Settle();
  Assert.Equal(0, HeardCount("expiringsoon"));
  TestClock.Set(new DateTime(2027, 1, 30, 12, 0, 0));
  Workflow.Settle(c);
  Background.Settle();
  Assert.Equal(1, Heard.Count(h => h.Event == "expiringsoon" && h.Detail == "safety-briefing:Ada Moreno"));
  Assert.True(QualificationRecords.Check(Ada, "safety-briefing").ExpiresSoon);
  Assert.Equal(1, QualificationDeskView.LapsingWithin(30).Count);
  TestClock.Set(new DateTime(2027, 3, 1, 0, 1, 0));
  Workflow.Settle(c);
  Background.Settle();
  Assert.Equal(1, Heard.Count(h => h.Event == "expired" && h.Detail == "safety-briefing:Ada Moreno"));
  Assert.Equal(1, HeardCount("expiringsoon"));
  Assert.Equal(1, QualificationDeskView.LapsedWithin(30).Count);
}
```

From [`tests/life.test.osy`](tests/life.test.osy).

```osy
using Osysharp.Identity;
using Osysharp.UserAccounts;
using Osysharp.Qualifications;

[Test(Lake)]
[runas(Ada)]
void a_customer_reads_their_own_qualifications_and_nobody_elses() {
  Assert.Equal(1, Qualification.Count());
  Assert.Equal(0, QualificationRecords.QualificationsOf(Bo).Count);
  runas(Dan) { Assert.Equal(2, Qualification.Count()); }
}
```

From [`tests/security.test.osy`](tests/security.test.osy).

## Learn more

- [The Osysharp.Qualifications reference](https://osysharp.com/reference/ui/qualifications-kit/)
- [Osysharp.Qualifications in the package catalogue](https://osysharp.com/packages/#osysharp-qualifications)
- [The Osy# reference](https://osysharp.com/reference/) — the language, the runtime and every kit
- [`llms-full.txt`](https://osysharp.com/llms-full.txt) — the whole reference and specification as one Markdown file, for a coding agent

## Licence

MIT — see [`LICENSE`](LICENSE).
