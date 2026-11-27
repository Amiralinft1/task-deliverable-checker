# Task Deliverable Checker

A GenLayer Intelligent Contract that compares written task criteria with a written delivery summary and returns a simple status.

## How It Works

Call `evaluate_delivery(criteria, delivery_summary)` with two text inputs. The contract compares the description of the delivery with the supplied criteria using GenLayer validator consensus.

The contract does not inspect files, code, or URLs. It evaluates only the submitted text.

Each input must be between 10 and 1,500 characters.

## Results

- `MEETS_CRITERIA`: the summary clearly indicates that all criteria are met.
- `NEEDS_REVISION`: at least one criterion clearly appears unmet.
- `UNCLEAR`: the descriptions are ambiguous or there is not enough information to decide.

The contract stores the latest result, which can be read with `get_result()`.

## Deployment

- Network: GenLayer StudioNet
- Contract address: [`0x62f68adFFdD465950e1f414F3B5c8759467Aa346`](https://explorer-studio.genlayer.com/address/0x62f68adFFdD465950e1f414F3B5c8759467Aa346)
- Deployment transaction: [View on GenLayer Explorer](https://explorer-studio.genlayer.com/tx/0x81fa087d252a2345270e417de1730c38c4236f0bf7173a1be45e3baad9f11256)

## Verified Tests

Both listed test transactions were finalized and accepted. Their results were also confirmed through the contract read method.

| Case | Result | Transaction |
| --- | --- | --- |
| Written summary clearly meets the supplied criteria | `MEETS_CRITERIA` | [View transaction](https://explorer-studio.genlayer.com/tx/0x481859a8929fa75c8dcadce09b352b87d74d414f5fcefa6ffebc0beab70b11d7) |
| Written summary explicitly lacks a timeline and measurable success goal | `NEEDS_REVISION` | [View transaction](https://explorer-studio.genlayer.com/tx/0x5a0300a226b23f394d82cc06a079d4d58cecfdb97ea75c5218618b2bc09f876f) |

## Unverified Outcome

An attempt to test `UNCLEAR` ended with an `Undetermined` consensus result. Although the leader proposed `NEEDS_REVISION`, consensus was not reached and the contract state did not change. Therefore, `UNCLEAR` has not been verified.

[View the undetermined transaction](https://explorer-studio.genlayer.com/tx/0xada8f8ecca1c1f8edaf8cc9231291b2c5632af0cf0689db1a03a93547ced5553)

## Limitations

- This is a text comparison prototype, not an inspection of the actual deliverable.
- It does not make payment, legal, or official acceptance decisions.
- Input text is included in public on-chain transaction data. Do not submit confidential information.
- Testing currently verifies two outcomes. The `UNCLEAR` outcome remains unverified.
