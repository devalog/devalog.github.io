---
layout: post
title: "Editing a verbose form email"
date: 2026-12-02
tags: ai tech
---

I applied for a passport renewal online, and I got an email notifying me when my new passport shipped. Here's the verbatim email I received: 

{% capture original %}
**Application Status: Shipped**

The U.S. Department of State has shipped your passport book on 11-30-2026.

We sent your passport book to you using Priority Mail.

Your tracking number is 0000000000000000000000000000000000. Click the tracking number to check delivery status. You should receive your passport on or around 12-06-2026. \*\* Save or write down this tracking number now. Future status updates will not display your tracking number.

Your new passport and supporting documents are mailed in separate packages at different times. You should expect two separate mailings: one with your new passport and one with your supporting documents. We will provide another status update on the date we mail your supporting documents. This update will not include the tracking number for your passport.

Your application locator number is 000000000.

Please allow two weeks for your U.S. passport to arrive at the mailing address you provided on your application. If you have not received your passport after two weeks, contact the National Passport Information Center at 1-877-487-2778 (or TDD/TTY 1-888-874-7793) with your application locator number. We will return your supporting documents (such as your birth certificate, previous passport, or naturalization certificate) in a separate mailing that may not arrive for four weeks. You have 120 days from the date the passport was issued to report that you never received your passport. If you do not tell us within 120 days, you will have to reapply and pay the full passport fee.

\*\*If you submitted your passport at a U.S. embassy or consulate, the mailing date in this status update is the date we mailed your passport to the embassy or consulate not the date we mailed the passport to you. Your passport may take two weeks to arrive at the embassy or consulate. Mailing times are different for each country. Once the embassy or consulate receives the passport, they will deliver it to you based on local procedures.
{% endcapture %}
{% include email.html label="Original (315 words)" from="DoNotReply@state.gov" subject="Passport Application Status" body=original %}

That email was 315 words and extremely annoying to read. It was just plain text, no extra formatting or styling to help out. Verbosity is a hallmark of AI slop. This email is verbose and difficult to read, but felt like I had to read and take time to fully parse the whole thing. It’s about my passport, it’s important! I’m not saying this was necessarily written by AI and it doesn’t even matter if it was or not. The conclusion and lesson is the same for this and for many kinds of AI slop documentation/informational text: verbosity impedes clarity. Nobody has time for that shit. I think we’re all tired of reading overlong AI notices. 

I decided to rewrite it. I assumed that no filtering capability exists to determine ahead of time whether the applicant in question will also receive supporting documents. (In my case, I applied online so didn’t mail anything in; this email could have been much shorter for my common use case.) Same with the home mailing address vs. embassy/consulate, I'd think this information is readily abailable. But for the sake of this self-imposed exercise I’m assuming not. I also preserved all formatting (i.e. no formatting lol) and stylistic conventions like no contractions, even though some bullet points would have helped!

All in all, I cut down the original from 315 to 197 words, almost entirely by removing repetitive information, though also by removing information that was not needed. For example, I removed the expected delivery date. This date was already different than the tracking link’s more presumably more accurate expected delivery date when I received it. (I opened the email within minutes…) I also condensed repeated explanations of supporting documents. Previously, this information was split across different paragraphs. 

I made a lot of other small, tightening edits, like merging sentences that repeated more or less the same thing. (Example: "This update will not include the tracking number for your passport." and "Future status updates will not display your tracking number.") I think the resulting email is a lot clearer and easier to process.

{% capture my_edit %}
**Application Status: Shipped**

The U.S. Department of State has shipped your passport book on 11-30-2026 via Priority Mail to the mailing address you provided on your application.\*\* Your tracking number is 0000000000000000000000000000000000.

We will return your supporting documents (such as your birth certificate, previous passport, or naturalization certificate) in a separate mailing. We will notify you when we mail your supporting documents.

If you have not received your passport after two weeks, contact the National Passport Information Center at 1-877-487-2778 (or TDD/TTY 1-888-874-7793) with your application locator number. Your application locator number is 000000000. You have 120 days from the date the passport was issued to report that you never received your passport. If you do not report a missing passport within 120 days, you must reapply and pay the full passport fee.

\*\*If you submitted your passport at a U.S. embassy or consulate, the mailing date in this status update is the date we mailed your passport to the embassy or consulate. Your passport may take two weeks to arrive, but mailing times are different for each country. Once the embassy or consulate receives the passport, they will deliver it to you based on local procedures.
{% endcapture %}
{% include email.html label="My edit (197 words)" from="DoNotReply@state.gov" subject="Passport Application Status" body=my_edit %}

I did not use AI to edit this because I honestly felt like the edits were so straightforward that AI was completely unnecessary… but then I was curious and had Claude take a stab at it, subject to the same limitations as I imposed on myself. Mine was still more concise. Claude's edit included the information split issue (namely with the supporting documents description), and including the unncessary expected delivery date. 

{% capture ai_edit %}
**Application Status: Shipped**

The U.S. Department of State has shipped your passport book on 11-30-2026 using Priority Mail.

Your tracking number is 0000000000000000000000000000000000. You should receive your passport on or around 12-06-2026. \*\* Save or write down this tracking number now. Future status updates will not display your tracking number.

Your supporting documents will be mailed separately. We will provide another status update on the date we mail them.

Your application locator number is 000000000.

If you have not received your passport after two weeks, contact the National Passport Information Center at 1-877-487-2778 (or TDD/TTY 1-888-874-7793) with your application locator number. Your supporting documents (such as your birth certificate, previous passport, or naturalization certificate) may not arrive for four weeks. You have 120 days from the date the passport was issued to report that you never received it. If you do not tell us within 120 days, you will have to reapply and pay the full passport fee.

\*\*If you submitted your application at a U.S. embassy or consulate, the mailing date in this status update is the date we mailed your passport to the embassy or consulate, not to you. It may take two weeks to arrive there. Once the embassy or consulate receives it, they will deliver it to you based on local procedures.
{% endcapture %}
{% include email.html label="Claude's edit (218 words)" from="DoNotReply@state.gov" subject="Passport Application Status" body=ai_edit %}

<script data-goatcounter="https://dlog.goatcounter.com/count"
        async src="//gc.zgo.at/count.js"></script>
