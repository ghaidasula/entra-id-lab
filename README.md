# Entra ID User Management Lab

I set up a small made-up company, Brightleaf Tutoring, in Microsoft Entra ID and handled the account requests an IT help desk gets: new hires, a team change, a password reset and an employee leaving.

The requests were role-played. The account changes were done hands-on in my own Entra ID directory.

## 1. Onboarding

**Request:** Set up four new employees.

**What I did:** Created three security groups (Sales, Finance and Support), then added each person with a job title, department and group.

**Why:** Access goes to the group, not the person. When someone joins or leaves a team, only their group changes.

**What went wrong:** My first new user was missing. I had left the page before the final Create step, so the account was never saved. Now I check the user list after creating an account.

![User list](screenshots/1-users.png)

## 2. Team change

**Request:** Greg is moving from Finance to Sales today.

**What I did:** Removed him from Finance, added him to Sales, and updated his job title and department.

**How I confirmed it:** His Groups page lists only Sales.

**What I'd do differently:** I updated his profile first. Next time I would remove the old access first, because an outdated job title is harmless but leftover access to Finance files is not.

![Greg's groups](screenshots/2-greg-groups.png)

## 3. Password reset

**Request:** A caller says he is Devon, is locked out, and wants the new password read to him.

**What I did:** Asked to send a code to the phone number on file. The caller said he had a new number, so I had his manager confirm who he was before I reset the password.

**Why:** A name, job title and work email are easy to look up, so they don't prove who is calling.

**What I'd do differently:** I almost used a personal email the caller gave me. That would only prove he could open his own inbox. I should only use contact details the company already had.

![Password reset, temporary password hidden](screenshots/3-devon-reset.png)

## 4. Offboarding

**Request:** Priya's last day is today, and her manager needs her files.

**What I did:** Blocked her account, revoked her sessions and removed her from her group. I did not delete the account.

**Why:** Blocking stops new sign-ins and is easy to undo. Revoking sessions signs her out of devices she is already using. Keeping the account means her work and activity can still be reviewed.

**If there were a risk of copied files:** I would get HR's approval to cut access right away, keep the laptop as it is for security, and escalate to my supervisor.

![Priya's account disabled with no groups](screenshots/4-priya-disabled.png)

## 5. Security defaults

**What I checked:** Security defaults are on, which requires two-step verification.

**Why it matters:** If an attacker steals a password through phishing, two-step verification would likely stop the sign-in, because they don't have the user's phone. Users still need to deny any prompt they didn't start.

![Security defaults on](screenshots/5-security-defaults.png)

## Checklists

**Onboarding**
- [ ] Create the account with the correct job title and department
- [ ] Add the right group, with no admin role unless approved
- [ ] Check that the account and group membership were saved
- [ ] Share the temporary password safely

**Offboarding**
- [ ] Confirm the cut-off time with HR and the manager
- [ ] Block the account
- [ ] Revoke all sessions
- [ ] Remove group memberships
- [ ] Collect the laptop
- [ ] Give the manager access to work files
- [ ] Delete the account only after the company's waiting period

## How I made this

I worked through the scenarios with Claude Opus 5.6 (Anthropic), which played the users, gave me feedback and helped draft this write-up from my answers. I made the account changes myself. All employees and the company are made up.
