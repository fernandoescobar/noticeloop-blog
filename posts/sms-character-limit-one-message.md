---
title: "Writing a Text Alert That Fits in One Message"
description: "How long can a text message be? A plain guide to the 160-character limit, segments, emoji and links, so your alerts stay short and clear."
date: 2026-11-25
image: sms-character-limit-one-message.jpg
imageAlt: "A person at a kitchen table writing a short note on an index card with a pen, a mug beside them."
---

How long can a text message be? The short answer is 160 characters for a plain message. The longer answer matters if you send alerts for a club, church or chamber, because the length of a message affects how it appears on a phone and, with many services, how it is counted against your plan.

This guide explains the SMS character limit in plain terms and gives you a few habits for writing alerts that do their job in one message.

## The 160-character rule

SMS, the basic text message, was designed around a small unit of data. According to Twilio's documentation, a single SMS message using standard characters holds up to 160 characters. That includes letters, numbers, spaces and punctuation. A space counts the same as a letter.

That is roughly two short sentences, so there is not much room for greetings.

## What happens past 160

A longer message is not cut off. Phones split it into parts, called segments, and put it back together on the receiving end. Twilio explains that each part of a split message carries 153 characters of your text, because a few characters in each part are used as instructions for reassembly.

So the numbers look like this for standard text:

- One message: up to 160 characters
- Two segments: up to 306 characters
- Three segments: up to 459 characters

The recipient usually sees one continuous message. But on the sending side, each segment can count as a separate text. Many services, including NoticeLoop, count your allowance in segments, so a long alert can use more of your monthly texts than you expect.

## Emoji and special characters shrink the limit

This is the surprise that catches most people. Twilio's documentation says that when a message contains an emoji or certain other characters, it switches to a different encoding, and the limit drops to 70 characters for a single message, or 67 per part when split.

One smiley face can cut the room in your message by more than half.

Curly quotation marks are another culprit. Twilio notes that text editors often change straight quotation marks into curly ones, and that curly quotes are among the characters that trigger the smaller limit. If you write your notice in a word processor and paste it in, check what came along with it.

Some systems replace curly quotes with straight ones automatically. Do not count on that. Preview the message before you send it.

## Your organization name and opt-out line count

With NoticeLoop, each alert starts with the organization's name and ends with "Reply STOP to opt out." Both count toward the message length. A long organization name can use a good part of your 160 characters before you have said anything.

That is a good reason to think about the name you register. "Riverbend Chamber" (a fictional example) leaves much more room than a full formal name.

## Writing for one message

A few habits keep alerts short without making them cryptic:

1. **Lead with the news.** Put the change, the time and the place first. "Meeting moved to Thursday 7 PM, Room B" says it all.
2. **Cut the greetings.** "Hello friends, we hope you are well" has no place in a text. Save it for the newsletter.
3. **Use numbers and short dates.** "Thu 7 PM" beats "this coming Thursday evening at seven o'clock."
4. **Skip the emoji.** Unless you are happy for the limit to drop to 70, leave them out.
5. **Use straight quotes.** Or avoid quotation marks entirely.
6. **One idea per message.** If you have two things to say, consider two messages sent at sensible times, rather than one crowded one.

## A before-and-after example

A fictional garden club secretary writes:

"Hello garden club members! We wanted to let everyone know that, due to the weather forecast, this month's meeting that was planned for Tuesday has now been moved to Thursday evening at 7 o'clock in the community room."

That is over 200 characters, so it is two segments before the organization name and opt-out line are added.

A tighter version:

"Cedar Hollow Garden Club: Tuesday's meeting moves to Thursday, 7 PM, community room. Reply STOP to opt out."

That is about 105 characters and fits in one message, with the name and the opt-out line included.

## What about links?

A link can be useful in a notice, for example to a sign-up page or a schedule. Remember that the full address counts toward your characters, so a long link eats into your space. NoticeLoop does not shorten or track links, so use the address as it is and keep it short where you can.

## Test before you send

The easiest safeguard is a preview. Twilio offers a Message Segment Calculator that shows the encoding and segment count for a message you paste in, and it flags characters that force the smaller limit. NoticeLoop also shows a live phone preview with character and segment count as you write, so you can see exactly what members will see.

## The bottom line

Aim for one message. If a notice cannot fit, ask whether a text is the right place for it. Often the answer is a short text that points to the full details elsewhere.

## Where NoticeLoop fits

NoticeLoop sends opt-in text alerts for community organizations, and only to people who said yes. You write a notice once, see a live phone preview with character and segment count, and send it now or schedule it. Plans are based on the number of texts included each month, counted in message segments, and every plan includes every feature. More at [noticeloop.app](https://noticeloop.app).

## Sources

- Twilio, [What is the SMS character limit?](https://www.twilio.com/docs/glossary/what-sms-character-limit)
