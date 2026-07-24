# MFA-Conditional-Access
# MFA & Conditional Access — Houtech Lab

## Overview
A hands-on lab where I registered a synced Houtech user for MFA using Microsoft Authenticator, then built and tested a Conditional Access policy to enforce MFA at the tenant level. This is the access-security half of my Unified Identity & Device Lifecycle Management capstone (the hybrid identity sync half is documented separately).

## Objectives
- Register a user for MFA using Microsoft Authenticator
- Confirm the authenticator registration works end-to-end (browser + phone)
- Build a Conditional Access policy requiring MFA for a scoped set of users/groups
- Roll the policy out safely using Report-only mode before enforcing it

## Process

**1. Starting MFA registration**
Signed in as Adrian Ross and got prompted to install Microsoft Authenticator as part of setting up MFA.

![Install Microsoft Authenticator](https://github.com/Hamedadams01/MFA-Conditional-Access/blob/main/Screenshot%202026-04-17%20103043%20(1).png?raw=true)

**2. Signing in to test it**
Went through the sign-in flow with `aross@Houtech272.onmicrosoft.com` to trigger the registration process.

![Signing in to test MFA](https://github.com/Hamedadams01/MFA-Conditional-Access/blob/main/Screenshot%202026-07-23%20123724.png?raw=true)

**3. Authenticator successfully linked**
Got the "Authenticator Added" confirmation — the app was now Adrian's default sign-in method.

![Authenticator added confirmation](https://github.com/Hamedadams01/MFA-Conditional-Access/blob/main/Screenshot%202026-07-23%20123651.png?raw=true)

**4. Confirming from the phone side**
Checked the Authenticator app itself and saw it pulling a live one-time passcode for the Houtech account, along with options to create a passkey and set up passwordless sign-in — confirmation the pairing worked end-to-end, not just on the browser side.

![Phone OTP confirmation](https://github.com/Hamedadams01/MFA-Conditional-Access/blob/main/Screenshot%202026-07-23%20123911.png?raw=true)

**5. Building the Conditional Access policy**
Created a new policy named "Require MFA for all users" as the first step toward enforcing MFA tenant-wide instead of relying on users opting in. Left it in Report-only mode from the start and got flagged that security defaults would need to be disabled before a policy like this could be enabled live.

![Creating Conditional Access policy](https://github.com/Hamedadams01/MFA-Conditional-Access/blob/main/9510DE4F-873C-487C-B176-86A00BA6F3C9.png?raw=true
)

**6. Scoping who the policy applies to**
Set it to "Select users and groups" and added the Admin account, the Marketing Department group, and a MarketingShare group — a controlled test group before rolling it out wider.

![Scoping users and groups](https://github.com/Hamedadams01/MFA-Conditional-Access/blob/main/Screenshot%202026-04-17%20105349%20(1).png?raw=true)

**7. Setting the grant control**
Under Grant access, I picked "Require multifactor authentication" as the control. Also noticed you can't combine that with "Require authentication strength" — good to know for anyone building these policies for real.

![Setting grant control](https://github.com/Hamedadams01/MFA-Conditional-Access/blob/main/Screenshot%202026-04-17%20154948%20(1).png?raw=true)

**8. Turning it on in Report-only mode**
Enabled the policy in Report-only first instead of going live immediately — lets me see who *would* be blocked or challenged before actually enforcing it, which is the safer way to roll out a policy like this in production too.

![Report-only rollout](https://github.com/Hamedadams01/MFA-Conditional-Access/blob/main/Screenshot%202026-04-17%20154931%20(1).png?raw=true)

**9. Policy created successfully**
Got the confirmation toast that "Require MFA for all users" saved and would be active within a few minutes.

![Policy created successfully](https://github.com/Hamedadams01/MFA-Conditional-Access/blob/main/Screenshot%202026-04-17%20110652%20(1).png?raw=true)

## Lessons Learned
- Confirming MFA registration from both the browser and the phone catches pairing issues a single-sided check would miss.
- Security defaults have to be disabled before a custom Conditional Access policy can go live — worth checking for that dependency early.
- Report-only mode on Conditional Access policies is the right first move for any real environment — it lets you validate impact before you risk locking anyone out.
- Scoping to a small test group (rather than "all users") first is a safer way to validate a new policy before wider rollout.
