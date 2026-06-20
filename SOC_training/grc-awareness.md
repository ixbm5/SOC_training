# GRC for SOC Interns: What Actually Changes Day One

Skip the framework definitions. Here is the one habit and the three specific triggers that matter.

## The One Habit

Before you write close, monitor, or escalate on any alert, ask one extra question:

> Does this touch personal data, a privileged account, or a repeat exception?

If yes, write it down explicitly in the note. That single line is the entire skill. You don't need to know GRC theory to do this from day one.

## The Three Triggers That Actually Change What Happens Next

### 1. Personal data exposure or exfiltration

If a data exfil or unauthorized access alert involves personal data (names, IDs, contact info, anything tied to a real person), say so explicitly in your escalation. Under Saudi PDPL, if the breach could harm a data subject, the organization must notify SDAIA within 72 hours of becoming aware. That clock starts when your SOC confirms it, not when leadership decides to act on it. Naming the data type in your note is the difference between a routine ticket and a regulatory clock starting.

### 2. Privileged account created or used outside approval

Record creator, approver, and ticket reference every time, not just "looks fine, IT was doing maintenance." CST is the regulator itself, so a weak privileged-access trail internally is a credibility problem if it ever surfaces in an audit. Don't skip the paper trail because the action looked routine.

### 3. A recurring alert always closed the same way

Don't just close it silently. Ask whether there's a documented risk acceptance for it. If there isn't, that's useful information to surface, not noise you're filtering out.

## The CST-Specific Thing Worth Knowing Before Day One

CST doesn't only have to follow NCA's ECC internally as a government entity. CST also publishes its own CST Cybersecurity Framework (CCF), which telecom and ICT-licensed companies in Saudi Arabia must comply with. Ask early which side your role actually sits on:

- Are you protecting CST's own internal network and systems (ECC-aligned, internal SOC work)?
- Or does your queue touch how regulated telecom/ICT operators report their own compliance (CCF-facing)?

That answer changes what "escalate" means and who reads your case notes later. Most interns won't think to ask this. You should.

## One Concrete Edit, Already Made

`incident-note-templates.md` now has a `Compliance flag` line under Initial Assessment: none / personal data / privileged access / recurring exception. Fill it in on every note. Five seconds per alert, and it's the one thing that signals you're thinking past the technical call.
