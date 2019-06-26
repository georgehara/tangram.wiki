# ADDRESS FORMAT PROPOSAL

Address format proposal to greatly reduce typing / copying mistakes.

Current address generation is in "`WalletService.NetworkAddress([public key])`" and uses the encoding of the Bitcoin address standard, which is a simple bytes to text conversion.


Proposed format:
* Prefix (like "tgm_"). Used for quick detection, but not required for transactions.
* Version (also used for network type: testnet, mainnet). Used for quick detection, but not required for transactions. Each version should have different seeds (see below).
* Body = Sha256(Address seed || Public key).
* Checksum = First 4 bytes of SHA256(Address checksum seed || Public key).

The checksum exists to virtually eliminate typing / copying mistakes, which will greatly decrease the chances of users sending coins to addresses that are not owned by anyone.

The unique seeds exist to ensure that the address body and checksum are specific to Tangram. This eliminates the need to have a Tangram specific address prefix, like "tgm_1234567890". This way, even if a different cryptocurrency uses the same address format and algorithms, by using different seeds the body and checksum would not match in Tangram wallets and would therefore be (cryptographically) rejected.

An address prefix and version should still be present for users to see, and for software that works with multiple currencies to make quick decisions, but they are not required for transactions (so long as each version would have different seeds for body and checksum).

For user friendly addresses, the encoding should be base 32 because on mobile keyboards both letters and digits can be typed with a single tap, while having lower and upper case letters can require 2 taps. Maybe not that important since addresses will most likely be copy-pasted on mobile.
