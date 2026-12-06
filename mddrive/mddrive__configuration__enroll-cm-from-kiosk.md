<!-- source: https://www.opswat.com/docs/mddrive/configuration/enroll-cm-from-kiosk -->

# Enroll MetaDefender Drive to Central Management Server from KIOSK

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

A MetaDefender Kiosk enrolls a plugged-in MetaDefender Drive with the Kiosk's own My OPSWAT Central Management.

Before you begin

- MetaDefender Drive 4.4.11 or later.
- MetaDefender Kiosk 4.8.7 or later, enrolled with My OPSWAT Central Management.
- A Kiosk not enrolled with Central Management shows no enrollment screen and works as before.
### End-user workflow at the Kiosk

Plug in the drive. The Kiosk checks its current enrollment:

| Drive state | What the Kiosk does |
| --- | --- |
| Not enrolled | Enrolls it with the Kiosk's Central Management, then runs the normal tasks.   Enrolling a drive that is not enrolled |
| Enrolled with the Kiosk's Central Management (same URL and registration code) | Runs the normal tasks, no question. |
| Enrolled with another Central Management (different URL or registration code) | Asks **Skip** or **Enroll** (see below).   Drive enrolled with another Central Management: Skip or Enroll |

#### Drive already enrolled with another Central Management

The Kiosk never moves a drive without asking. The **Skip** / **Enroll** screen shows:

- the current and the Kiosk's Central Management URL;
- each registration code, last 4 characters only (`****ABCD`).

The Skip / Enroll screen

**Enroll:**

1. The Kiosk shows **Checking Kiosk configuration**.
2. **Unenrolling existing MetaDefender Drive credentials**: removed from the current Central Management.
3. **Enrolling with Kiosk configuration**: enrolled with the Kiosk's.
4. Select **Continue** for the normal tasks.

**Skip:**

- **Enrollment skipped** shows; nothing changes on the drive or in either Central Management.
- Select **Continue**; the drive keeps its current Central Management.
- To enroll later, plug it in again and choose **Enroll**.

Info

No answer within 5 minutes = **Skip**.

### Troubleshooting

| Issue | Result |
| --- | --- |
| Kiosk's Central Management is unreachable, or its registration code is wrong | Fails with "nothing was changed"; the drive keeps its Central Management. Only **Cancel**. |
| The Kiosk has no network connection | Fails with **No network connection to My OPSWAT Central Management**: "MetaDefender Kiosk has no network route to My OPSWAT Central Management. Please check the network connection of MetaDefender Kiosk." Nothing changes. Only **Cancel**. |
| Current Central Management is unreachable when enrolling | Enrolled with the Kiosk's Central Management, with an amber **Could not unenroll** and the reason. The old Central Management may still list the drive.   Could not unenroll from the previous Central Management |
| Enrollment fails after the drive was removed from its previous Central Management | The screen says the drive is no longer managed. Only **Cancel**. |
