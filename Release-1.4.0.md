# PHP Ledger 1.4.0: cash choices, linked parties and guided practice

PHP Ledger 1.4.0 is available as a [versioned application ZIP with checksum and signed update metadata](https://github.com/phpledger/phpledger/releases/tag/v1.4.0). Verify the exact archive before installing. The hosted demo identifies its deployed version on its landing page and may be updated separately from the download.

An administrator can choose a cash and bank shortfall policy for each book. Existing and new books start with warnings: a posting can proceed after a shortfall warning. Strict mode rejects postings that create or worsen a physical-cash shortfall or exceed an explicitly configured bank overdraft limit. The choice is audited and checked when posting; a preview does not reserve funds. A separate borrowing facility is a liability, not extra cash.

Receipts and expenses can link to a named customer, supplier or other party without turning them into invoices or bills. Help and workspace guidance explain the distinct cash account, bank account and party relationships. Fictional sample structures and stories provide guided practice; they do not change real company records or provide industry or statutory certification.

The upgrade follows the published 1.3.0 migration chain through 056 with new forward-only migrations 057–060. Back up matching files, private configuration and database, then rehearse the exact upgrade on a restored copy. Existing books retain warning-only behavior until an authorized administrator explicitly selects strict mode. See [UPGRADE.md](https://github.com/phpledger/phpledger/blob/master/resources/release/UPGRADE.md) for the final package procedure.

The owner waived this delivery's versioned media kit; none accompanies 1.4.0. This release does not send announcements. Independent accounting and security review, real-business pilots and provider acceptance remain separate gates. Use the [published release](https://github.com/phpledger/phpledger/releases/tag/v1.4.0) and its publication receipt for exact artifacts and validation.

[[Getting started|Getting-Started]] · [[Accounting and reports|Accounting-and-Reports]] · [[Contributing and support|Contributing-and-Support]]
