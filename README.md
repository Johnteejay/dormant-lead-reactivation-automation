# Dormant Lead Reactivation Automation

A CRM automation design for bringing quiet leads back into conversation:
find contacts who went silent, send a short and honest sequence, and route
every reply to a person while the interest is warm.

## Overview

Most businesses already paid to generate leads that never bought. They sit
in the CRM with old notes and no next step. This repository documents a
reactivation system that works that list with care:

- Segment dormant contacts by last activity, source and interest shown
- Exclude anyone who opted out, complained, or already bought
- Send a short sequence across email and text with one clear offer
- Stop the sequence the moment someone replies, books or opts out
- Route positive replies to a named owner with the full history attached
- Report replies, bookings and opt outs so the list gets cleaner each run

All names, addresses and identifiers in this repository are example
placeholders (for example `crm.example-business.com`). No real contact
data is included.

## Structure

```text
dormant-lead-reactivation-automation/
  README.md
  docs/
    architecture.md        Segmentation, triggers and routing
    security.md            Consent, data protection and access control
  workflows/
    reactivation-flow.md   Step by step campaign workflow
```

## Workflow / Architecture

```text
CRM contacts with no activity for a defined window
    |
    v
Segment and clean: remove opt outs, customers, bad addresses
    |
    v
Short sequence: value first message, story or proof, direct offer
    |
    +--> Reply: stop sequence, assign owner, open conversation
    +--> Booking: stop sequence, confirm, add to onboarding
    +--> Opt out: suppress everywhere, record the date and source
    +--> No response: rest the contact, revisit next quarter
    |
    v
Report: replies, bookings, opt outs, list health
```

Key design decisions:

- **Permission first.** Only contacts with a lawful basis to hear from the
  business enter the sequence, and every message carries a working opt out.
- **One offer, plainly stated.** Dormant leads do not need a newsletter.
  They need a reason to reply and an easy next step.
- **Replies beat automation.** Any human reply pauses the sequence and
  hands the conversation to a person the same day.
- **Clean as you go.** Bounces, opt outs and wrong numbers are suppressed
  at source so each run starts from a healthier list.

## Implementation Notes

- Define dormant in writing, for example no open, click, reply or booking
  in 90 days, and keep customers and active conversations out entirely.
- Warm up volume gradually. A cold list mailed all at once hurts sender
  reputation and deliverability for every other campaign.
- Write messages that sound like a person checking in, with the original
  interest referenced where the CRM record supports it.
- Cap the sequence at three or four touches. Silence after that is an
  answer, and resting the contact protects the brand.
- Review replies weekly and tag the reasons people went quiet. Those tags
  improve the main follow up system, not just this campaign.

## Security Considerations

- Restrict list exports and campaign sending to named accounts with multi
  factor authentication. A contact list is a business asset.
- Honour opt outs across email, text and phone channels from one
  suppression record, and check it before every send.
- Never publish API keys, real email addresses, phone numbers or contact
  exports in configuration examples or screenshots.
- Keep campaign data inside the CRM and email platform. Avoid spreadsheets
  of personal data moving between personal devices.
- Use example placeholders in documentation. Real contact records never
  belong in this repository.

## About

**John Adetoye**: Marketing & CRM Automation | Business Growth Systems.
I help coaches, consultants and business owners turn attention into clients
and clients into growth through digital marketing, CRM automation and
connected business systems.

- Behance: https://www.behance.net/arieldigital2024
- GitHub: https://github.com/Johnteejay
