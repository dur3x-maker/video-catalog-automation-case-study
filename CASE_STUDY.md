# ВидеоКаталог (VideoCatalog) in production

VideoCatalog is used by a second-hand retail business. Its Telegram channel had more than **4,200 subscribers** at the time of the reported feedback. That figure describes the retailer’s channel audience. The client initially reported that automation reduced card preparation from about **60 minutes to 5–7 minutes**. This is a client-reported estimate for their workflow.

The client publicly announced automatically generated cards in its channel and successfully tested interactive moderation on a real review video. Feedback highlighted alternative frame selection, the visual layout and timestamps. The team used subsequent feedback to refine numerical editing, remove completed prompts and replies from the review chat, and improve Studio White typography. One footwear review was processed successfully without category-specific training. That observation covers a single review.

## Operator workflow

1. Submit a review video in Telegram and open the first generated product card.
2. Approve with one click, navigate between cards, or edit the current card. Brand and size have independent controls. Measurement values can be entered individually or in order as a batch, with the original labels and units preserved.
3. Keep the selected frame, request alternative frames from the relevant video segment via FFmpeg, or upload a replacement photo.
4. Resume saved work after a restart. The session isolates concurrent reviews and rejects callbacks from obsolete card states. Once the interface reflects a saved edit, the bot removes the associated temporary prompts and replies.
5. Receive individual approved JPEGs after every card has been approved.

Studio White renders 1080 × 1440 JPEGs. The final template uses **30 px timestamps** and a shared **36 px category and size line**, with a common baseline and the existing separator. Long text wraps when required. Typography and manual moderation reuse the recognition pipeline as deployed before the update and require no model retraining.

## Validation and release

| Check | Result |
|---|---|
| Moderation regression with the final renderer | 13 tests passed |
| Existing field extraction suite | 60 tests passed |
| Saved-input regression before the typography change | 9 JPEGs matched the previous output byte for byte |
| Final typography | Layout checked on 9 saved cards and 2 long-text cases. Staging rendered 9 saved records at 1080 × 1440. |
| Manual moderation | Zero additional LLM calls |
| Development and deployment validation for this update | $0 in API expenditure |

The byte-for-byte result applies to the release before the intentional typography change. Production rollout used a processing-queue check, a staged render, a backup and a prepared rollback. Post-restart checks confirmed Telegram polling and preservation of saved review state. Historical model benchmarks in the README describe separate evaluations.
