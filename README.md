# Give workshop participants AI Credits with Ace Gift Cards

<!-- adc-guide-date=2026-12-26 -->

You’re running an internal developer workshop and want participants to try an AI tool without choosing a subscription for each person. Pilot the handoff with one teammate: check an eligible balance, send one claim link privately, and ask the recipient to verify their Credits before opening the pilot to the group. This guide covers **platform Credits**, not Coding Plan trial cards, cash, or crypto.

## Prerequisites

- An Ace Data Cloud account for the organizer and a separate account for the recipient.
- An application balance that the console currently marks as eligible for gifting, and approval to use those Credits.
- A private channel for sending the claim link. Python 3 is optional for the offline budget example. No API key is needed for this console walkthrough.

## 1. Plan the pilot budget offline

For a fictional pilot, start with 40 eligible Credits, set aside 10, and plan one card of 5 Credits. Change `participants` to 6 to model a wider rollout before checking the console’s current rules.

```python
from decimal import Decimal

eligible = Decimal("40")
reserve = Decimal("10")
credits_per_card = Decimal("5")
participants = 1

total = credits_per_card * participants
if eligible - total < reserve:
    raise SystemExit("Reduce the number of cards or the Credits per card.")
print(f"Allocate {total} Credits; {eligible - total} Credits remain.")
```

Expected output: `Allocate 5 Credits; 35 Credits remain.` This only checks the budget; it does not contact Ace Data Cloud, test card eligibility, or allocate Credits. The live console determines supported amounts and conditions.

## 2. Create and send one card

1. Open [Application Management](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=ai_credit_gift_cards_readme_product) and check which balance is eligible. Review the conditions shown for the selected balance before planning a batch or promising a validity period.
2. Select the Credits to gift. Choose a card style and add a short task, such as “Try one AI-generated illustration for the workshop’s demo README.” Check the amount and message in the preview if one is offered.
3. Confirm only when ready to deduct the selected Credits from the eligible balance. Send the generated claim link in a private message after checking the recipient. Keep the link out of repositories, screenshots, chat transcripts, and shared workshop notes.

## 3. Verify the handoff before scaling up

Ask the recipient to open the link, sign in to **their own** account, and follow the claim instructions. Have them confirm that the Credits appeared before attempting a generation. In a real workshop they can then choose a service that fits the exercise; generating content is not needed to verify the handoff. Record only the expected amount and whether receipt was confirmed, never the claim URL.

**Expected result:** The sender sees the deduction from the selected eligible balance, and the recipient sees the gifted Credits after claiming. Confirm both sides before planning more cards.

## Common failures

| Symptom | What to do |
| --- | --- |
| There’s a balance but no eligible amount | Check the selected application and the current eligibility conditions in the console. A positive balance alone does not establish eligibility. |
| Claim doesn’t complete or the Credits don’t appear | Check which account is signed in and read the claim-page message. Verify any validity or usage restrictions shown there before issuing another card. |
| The link was sent to the wrong place | Treat the link like a redemption code. Remove it from public view if possible, check the card’s status and available actions in the console, and don’t reuse the exposed link. |

## Sources

- Ace Data Cloud: [Ace Gift Cards: Give Someone AI Credits to Explore](https://platform.acedata.cloud/blog/ace-gift-card-ai-credits-gifting-guide?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=ai_credit_gift_cards_readme_source_blog).
- Ace Data Cloud: [Application Management](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=ai_credit_gift_cards_readme_product), where you can check current eligibility and card conditions.
