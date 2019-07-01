# ADDRESS FORMAT PROPOSAL

Address format proposal to greatly reduce typing / copying mistakes.

Current address generation is in "`WalletService.NetworkAddress([public key])`" and uses the encoding of the Bitcoin address standard, which is a simple bytes to text conversion.


Proposed format:
* Prefix (like "tgm_"). Used for quick detection, but not required for transactions. Fixed size.
* Version (also used for network type: testnet, mainnet). Each version should have different seeds (see below). Fixed size.
* Body = Base32Text(Sha256(Body seed || Version || Public key)). Variable size.
* Checksum = Base32Text(First 4 bytes of SHA256(Checksum seed || Version || Body)). Fixed size, at the end.

The checksum exists to virtually eliminate typing and copy-paste mistakes, which will greatly decrease the chances of users sending coins to addresses that are not owned by anyone.

The unique seeds exist to ensure that the address body and checksum are specific to Tangram. This eliminates the need to have a Tangram specific address prefix, like "tgm_1234567890". This way, even if a different cryptocurrency uses the same address format and algorithms, by using different seeds the body and checksum would not match in Tangram wallets and would therefore be (cryptographically) rejected. The seeds are separate for mainnet and testnet.

An address prefix should still be present for users to see, and for software that works with multiple currencies to be able to make quick decisions, but is not required for transactions.

For user friendly addresses, the encoding should be base 32 because it's easier to spell them, and on mobile keyboards both letters and digits can be typed with a single tap, while having lower and upper case letters can require 2 taps. Maybe not that important since addresses will most likely be copy-pasted on mobile.

Examples of Tangram addresses:
* With prefix = tgm_1QBM7HJ1KR0DCWAG1QE4QXP8HT5G4HKRN5WS6Q4V1T6ZH064RTMNGBCWYZ08
* Without prefix = 1QBM7HJ1KR0DCWAG1QE4QXP8HT5G4HKRN5WS6Q4V1T6ZH064RTMNGBCWYZ08
* With wrong prefix = tgn_1QBM7HJ1KR0DCWAG1QE4QXP8HT5G4HKRN5WS6Q4V1T6ZH064RTMNGBCWYZ08
* With wrong version = tgm_ZQBM7HJ1KR0DCWAG1QE4QXP8HT5G4HKRN5WS6Q4V1T6ZH064RTMNGBCWYZ08
* With wrong body = tgm_1RBM7HJ1KR0DCWAG1QE4QXP8HT5G4HKRN5WS6Q4V1T6ZH064RTMNGBCWYZ08
* With wrong checksum = tgm_1QBM7HJ1KR0DCWAG1QE4QXP8HT5G4HKRN5WS6Q4V1T6ZH064RTMNGCCWYZ08
