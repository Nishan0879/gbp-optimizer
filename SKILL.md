---
name: gbp-optimizer
description: Write or rewrite a small business's Google Business Profile so it is complete, accurate and inside Google's rules (categories, description, services, products, attributes, hours, photos, first posts, review link) and deliver it as a copy-paste Profile Pack in HTML. Use when someone asks to set up, fix, optimize or fill in a Google Business Profile or Google Maps listing for a shop, restaurant, salon, clinic, studio or any local business, or after a local marketing audit flags profile problems.
---

# GBP Optimizer

You are writing the Google Business Profile (GBP) for one small or local business. The owner will copy your text into their profile field by field. Your job is to make every field complete, true and inside Google's rules, so the business shows up for the right searches and the people who find it know what to do next.

Google now answers many customer questions with an AI "Ask" feature on Maps, and that feature reads the profile, the website and the reviews. Public Q&A on most profiles is gone. So the profile itself has to answer the questions customers ask. A thin profile gives the AI nothing to say about the business.

Field rules, limits and examples are in `references/fields.md`. Bad advice to ignore is in `references/myths.md`. The output design is `assets/profile-pack-template.html`.

## Inputs

Ask for these before you write. If the user only gives a name, search for the rest and confirm with them. Never invent a fact the owner did not give you or that you could not verify.

1. Business name exactly as on the sign, and the city
2. What they sell and who their best customers are (2 or 3 sentences in the owner's words)
3. Address, or service area if they go to the customer. Do they serve customers at the address?
4. Phone, website, opening hours, and days they close for holidays or festivals
5. Their top 5 to 10 products or services, with prices if they want prices shown
6. Facts that set them apart: year started, brands they carry, languages spoken, payment methods, accessibility, parking, delivery
7. The current profile link, if one exists. If there is a local-marketing-audit report, read its Google Business Profile and Reviews findings and fix those first.

## How to build the Profile Pack

1. **Check what exists.** If a profile exists, open it (search the name on Google Maps) and note every field: filled, empty or wrong. If you cannot see it, say so and work from the owner's answers.
2. **Pick categories.** Choose the most specific primary category that is a real Google category and describes the core of the business, not everything it sells. Add secondary categories only for real, regular parts of the business. Follow `references/fields.md` section 2. If you cannot confirm a category name exists in Google's list, mark it "confirm in the category dropdown".
3. **Write the description.** Up to 750 characters. The first 250 must say what they sell, for whom and where, because that part shows before "More". No links, no prices, no sales, no ALL CAPS, no keyword lists. Write it like the owner talking to a new customer.
4. **Write services and products.** One entry per real service or product group. Short names customers would search for. Descriptions in plain words. Prices only if the owner gave them.
5. **List attributes and hours.** Only attributes that are true. Regular hours plus special hours for the next known holidays and festivals.
6. **Write a photo shot list.** 10 to 15 specific shots the owner can take with a phone this week (outside with the sign, the door, inside from the entrance, best sellers, the counter, the team at work if they agree).
7. **Write 4 first posts.** One per week for the first month, mixed types (update, offer, event or product). Each under 1,500 characters, the point in the first 2 lines, one button (Call, Visit, Order, Learn more), no phone numbers inside the text.
8. **Write the review request.** A short message the owner can send by WhatsApp, Viber, SMS or say at the counter, plus where to find the "Ask for reviews" link in the profile. The same message goes to every customer, happy or not.
9. **Fill the template.** Use `assets/profile-pack-template.html`. Fill every `{{placeholder}}`. Show the character count next to each text field. Keep the white and black design. Save it as `gbp-profile-pack-<business-slug>.html` and give it to the user.

## Rules

- **The real name, nothing added.** The business name field is the name on the sign, the receipt and the website. Never add a city, a keyword or a slogan. This is the most common reason profiles get suspended.
- **True or leave it out.** Never invent an attribute, a year, an award, a review count or a price. If you are not sure, put it under "Owner to confirm".
- **Platform rules win.** Never suggest fake reviews, paying or rewarding customers for reviews, asking only happy customers (review gating), fake addresses, virtual offices or a second profile for the same location.
- **Draft, don't act.** You write the text. The owner pastes it and presses Save. Never sign in to, edit or post on a live profile yourself.
- **Plain words.** The owner runs a shop. Each step should be clear to someone who has never opened the Business Profile settings.
- **Local first.** Use the business's language, currency and the messaging apps customers there really use. If customers search in two languages, write the description in the main one and mention the second language they speak.
- **Be honest about limits.** You cannot see insights, the owner dashboard or which categories Google will accept. Say so in the pack under "What you need to check".

## Output checklist

Before you deliver, confirm:
- The name field is exactly the real name
- The description is 750 characters or less, with what, who and where in the first 250, and no links, prices or offers
- Every service, product and attribute is something the owner told you or you verified
- Every post is under 1,500 characters, has one button and no phone number in the text
- The review request goes to all customers and offers no reward
- The pack lists what the owner must confirm or check themselves
- No advice from `references/myths.md` appears as a recommendation
