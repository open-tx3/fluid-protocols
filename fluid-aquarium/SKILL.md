---
name: fluid-aquarium
description: Prepares unsigned FluidTokens Aquarium transactions that create and withdraw babel-fee and scheduled-payment tanks or let a tank owner's own bot pay a fee in tokens from that tank, and explains the node transactions it cannot prepare; use when the user wants to open or reclaim an Aquarium tank, schedule a time-locked ADA payment, pay a fee in tokens from their own tank, or asks about executing scheduled payments or staking FLDT to run a node.
license: Apache-2.0
revision: 1
dependencies:
  - id: wallet-address
    description: The user's own bech32 base address (payment and stake key) on the deployment's network, copied from their wallet. It becomes the User party, or the Batcher party for an Aquarium node operator.
    required_for: [create_babel_tank, create_scheduled_tank, withdraw_tank, consume_oracle, execute_scheduled, stake_fldt]
  - id: owner-key-hashes
    description: The 28-byte payment key hash and stake key hash inside the owner's address (the tank owner's, or for stake_fldt the node owner's), as hex, decoded from that address or given by the user.
    required_for: [create_babel_tank, create_scheduled_tank, stake_fldt]
  - id: tank-address
    description: The tank validator's address that carries the tank owner's stake key, as bech32, built from the deployment's tank script and the owner's stake key hash or given by the user.
    required_for: [create_babel_tank, create_scheduled_tank, consume_oracle]
  - id: tank-utxo
    description: The output reference (transaction hash and index) of an existing tank, with its ADA amount and inline datum, read from the chain.
    required_for: [withdraw_tank, consume_oracle, execute_scheduled]
  - id: oracle-feed
    description: The current Charli3 price feed for the paying token, read from the chain, and the reference of the provider output it was read from.
    required_for: [consume_oracle]
  - id: node-registration
    description: The Aquarium node's staker registration output reference, its staking key hash and its address as Plutus Address CBOR, read from the chain or given by the node operator.
    required_for: [execute_scheduled]
  - id: staker-address
    description: The staker contract address that receives an FLDT stake, as bech32, built from the deployment's staker_policy script hash and the node owner's stake key hash or given by the node operator.
    required_for: [stake_fldt]
  - id: bot-stake-key-hash
    description: The 28-byte stake key hash of the node's bot, as hex, which names the staker NFT, decoded from the bot's address or given by the node operator.
    required_for: [stake_fldt]
  - id: staker-redeemer
    description: The StakerRedeemer for the staker NFT mint, encoded as CBOR hex by the node operator's tooling.
    required_for: [stake_fldt]
---
# Fluid Aquarium

## Purpose

The FluidTokens Aquarium keeps "tanks": outputs at the tank validator that
hold ADA and an inline datum saying what may be done with it. A babel-fee
tank lends its ADA to pay someone's transaction fee and is paid back in a
native token at an oracle price. A scheduled tank pays its owner a set
amount after an execution time, when an Aquarium node executes it, and pays
a reward to the protocol's rewards address. Nodes register by staking FLDT,
FluidTokens' token.

The protocol has six transactions:

- `create_babel_tank`: lock ADA in a new babel-fee tank owned by the user.
- `create_scheduled_tank`: lock ADA in a new tank that pays its owner a
  scheduled amount after an execution time.
- `withdraw_tank`: the owner takes a tank's whole balance back.
- `consume_oracle`: spend part of a babel-fee tank, paying in a token at the
  oracle price; a bot's transaction that works only on the bot's own tank.
- `execute_scheduled`: an Aquarium node executes a scheduled tank whose time
  has passed; you cannot prepare it.
- `stake_fldt`: lock FLDT and mint the staker NFT that registers an Aquarium
  node; you cannot prepare it.

Each transaction is prepared unsigned. You never sign or submit it.

`execute_scheduled` and `stake_fldt` cannot currently be prepared so that
the validators accept them; their subsections say why. Explain them when
asked, and never prepare them.

## Before you start

1. Match the request to a transaction:
   - "Open" or "create" a babel-fee tank: `create_babel_tank`. Before
     preparing, tell the user that no bot can use the tank (see its
     subsection).
   - "Schedule", "pay later" or "time-lock a payment": `create_scheduled_tank`.
   - "Get my ADA back", "close" or "withdraw" a tank: `withdraw_tank`.
   - "Pay the fee in tokens" from the user's own tank, as its bot:
     `consume_oracle`.
   - "Execute" or "run" a scheduled tank, as a node: `execute_scheduled`.
     Explain it and stop.
   - "Stake FLDT", "become a node" or "register a node": `stake_fldt`.
     Explain it and stop.
   If none fits, say which operations this protocol offers and stop.
2. `consume_oracle` is an operator transaction. Prepare it only when the
   user says they run a babel-fee bot from the tank owner's own address and
   can supply the values its subsection names. Otherwise explain what the
   transaction is for and stop.
3. Check every address the user gives against the deployment's network,
   which the consumer states. When an address belongs to a different
   network, say so, ask for an address on the deployment's network, and
   stop until you have one.
4. The User and Batcher parties must be base addresses with a payment key
   and a stake key. A stake (reward) address cannot pay; an address without
   a stake key cannot own a tank. Ask for the base address instead.
5. Read the tank, oracle and registration values each subsection names
   from the chain before preparing, and show the user what you read.

## Units

- Every amount whose name ends in `_ada` is in **lovelace**: 1 ADA =
  1,000,000 lovelace, a whole number. Convert what the user says ("6 ADA"
  is `6000000`, "2.5 ADA" is `2500000`); ADA has at most six decimal
  places, so ask which amount they mean when they give more. Repeat each
  amount back in both units before preparing.
- `payment_token_qty` and `stake_amount` are in the token's **base units**,
  the integer the ledger stores. A token's decimals come from its token
  registry metadata; multiply the display amount by 10 to the power of the
  decimals. Never assume the decimals: read them or ask the user, then
  repeat the amount back in both forms.
- `execution_time`, `oracle_valid_from` and `oracle_valid_to` are POSIX
  times in **milliseconds**. Convert a date the user gives with its time
  zone, and repeat it back as a date and time.
- `oracle_price` and `oracle_denominator` are integers copied from the feed;
  the price is their quotient. Never round or rescale them.
- Indices (`paying_token_idx`, `input_tank_idx`, `oracle_idx`,
  `ref_params_idx`, `ref_staking_idx`, `oracle_provider_idx`) are
  zero-based positions.
- Fees are in lovelace. You do not choose them; the resolver computes them.

## Argument preparation

The deployment supplies these values; never ask for or override them:
`tank_ref` (the tank reference script), `params_ref` (the parameters NFT
output), `oracle_script_hash`, `oracle_feed_ref`, `oracle_contract_ref`,
`fldt_policy` and `fldt_name` (the FLDT token), `staker_policy`,
`params_policy`, `params_nft_name`, and the parties `TankScript`,
`OracleScript` and `RewardsAddr`. The parties `User`, `Batcher` and
`TankUserAddr` come from the user, even when the deployment shows a default
for one of them.

### `create_babel_tank`

- `User` (party): the user's own address, which pays and receives change
  (dependency `wallet-address`). It must hold `tank_ada` plus the fee.
- `tank_ada` (lovelace): how much ADA to lock in the tank. Ask the user.
- `owner_payment_hash` and `owner_stake_hash` (28 bytes, hex): the payment
  and stake key hashes of the tank owner's address (dependency
  `owner-key-hashes`). They become the datum's owner and destination.
  Recommend the user's own. The owner alone can withdraw the tank, at any
  time: when the user names someone else, tell them that person can take
  the whole tank and they cannot get it back.
- `empty_bytes`: always the empty byte string. Never ask for it.
- `TankUserAddr` (party): the tank validator address carrying the owner's
  stake key (dependency `tank-address`). Its stake key must be
  `owner_stake_hash`.

The datum this transaction writes accepts no tokens, and this transaction
cannot add one. Every way of using a babel-fee tank needs a token the tank
accepts, so no bot can ever use this tank to pay a fee; it can only be
withdrawn, which costs another fee. Tell the user so plainly, ask whether
they still want to lock ADA in it, and prepare only if they say yes.

### `create_scheduled_tank`

- `User`, `tank_ada`, `owner_payment_hash`, `owner_stake_hash`,
  `empty_bytes` and `TankUserAddr`: as for `create_babel_tank`, including
  the warning about naming someone else as owner.
- `execution_time` (milliseconds): the earliest time a node may execute the
  tank. Ask the user for a date and time.
- `scheduled_ada` (lovelace): the amount paid to the owner's address when
  executed. Ask the user.
- `reward_ada` (lovelace): the execution reward, paid to the protocol's
  rewards address, not to the owner. Ask the user.
- Require each of `scheduled_ada` and `reward_ada` to be at least 1 ADA
  (`1000000`). The validator needs each payout output to equal its amount
  exactly, so it cannot be topped up to the ledger's minimum output; a
  smaller amount makes a tank no node can execute until the owner
  withdraws it. Tell the user why when they ask for less.
- Executing the tank pays out exactly `scheduled_ada` and `reward_ada` from
  the whole tank, so set `tank_ada` to their sum, and tell the user when
  they ask for a different amount.

The scheduled payment goes to the owner's own address, the datum's
destination; this transaction cannot pay anyone else. Tell the user so.

### `withdraw_tank`

- `User` (party): the tank owner's own address (dependency
  `wallet-address`). It signs, so it must be the address whose key hashes
  are in the tank datum's owner. It also needs at least 5 ADA plus the fee
  to spend, and a separate output of at least 5 ADA holding no tokens, for
  collateral.
- `tank_utxo`: the tank's output reference (dependency `tank-utxo`). Read
  the tank from the chain and confirm with the user that its datum names
  them as owner. The whole tank balance and the spent input go back to
  `User`.

### `consume_oracle`

This transaction sends the owner's token payment to `User`, while the tank
validator requires that payment to go to the tank owner. So it works only
when the bot's own address is the tank owner. Read the tank datum before
preparing: `User` must carry exactly the owner's payment key hash and stake
key hash. When it does not, tell the user this transaction can only serve
a tank their own address owns, and stop. The tank's accepted-token list
must also hold the paying token; a tank made by `create_babel_tank` holds
none and cannot be consumed.

- `User` (party): the bot's own address, which is the tank owner's address
  (dependency `wallet-address`). It provides `payment_token_qty` of the
  paying token, `dest_ada` and the fee, receives the owner payment, the
  destination output and change, and signs. It needs a token-free output
  of at least 5 ADA for collateral.
- `TankUserAddr` (party): the address of the tank being consumed
  (dependency `tank-address`); `tank_return_ada` goes back to it with the
  same datum.
- `tank_utxo`: the babel-fee tank (dependency `tank-utxo`).
- `paying_token_idx`: the paying token's position in the tank datum's
  accepted-token list.
- `payment_token_policy`, `payment_token_name` (hex): the paying token; it
  must be the token at `paying_token_idx` and the token the oracle feed
  prices.
- `oracle_provider_ref`: the Charli3 provider output the feed was read from
  (dependency `oracle-feed`).
- `oracle_price`, `oracle_denominator`, `oracle_valid_from`,
  `oracle_valid_to`: copied from that feed; the current time must fall
  inside its validity window.
- `oracle_provider_idx`, `oracle_idx`, `ref_params_idx`: positions among the
  transaction's five reference inputs sorted by transaction hash, then
  output index. Those inputs are the deployment's `tank_ref`, `params_ref`,
  `oracle_feed_ref` and `oracle_contract_ref`, and `oracle_provider_ref`;
  `oracle_provider_idx` is the position of `oracle_provider_ref`,
  `oracle_idx` of `oracle_feed_ref` and `ref_params_idx` of `params_ref`.
- `input_tank_idx`: always `0`. The validator counts only the tank inputs,
  and this transaction spends one tank whose return and payment outputs
  come first. Never set another value.
- `tank_return_ada`, `payment_ada`, `payment_token_qty`, `dest_ada`
  (lovelace, then base units): the bot computes these from the tank and the
  oracle price. Ask the user for them; the tank validator rejects amounts
  that do not match the oracle rate, and you cannot check that rate
  yourself. `tank_return_ada` plus `payment_ada` must equal the tank's ADA,
  since the transaction spends the whole tank.

### `execute_scheduled`

Do not prepare this transaction. The redeemer's batcher field must be a
Plutus Address, but `batcher_addr_cbor` is a byte-string parameter, which
the transaction encodes as plain bytes, so the tank validator rejects it
whatever bytes are passed. It also balances only when the tank's ADA equals
`dest_ada` plus `reward_ada` exactly, and many tanks hold more. Tell the
user that this interface cannot yet prepare a valid execution, and stop.

Its parameters, for when the user asks what it would need:

- `Batcher` (party): the node operator's own address (dependency
  `wallet-address`). It pays the fee, takes the change and needs at least
  5 ADA plus the fee, with a token-free output of at least 5 ADA for
  collateral.
- `User` (party): the scheduled tank's destination address, from its datum;
  it receives `dest_ada`.
- `tank_utxo`: the scheduled tank (dependency `tank-utxo`). Its datum's
  execution time must have passed.
- `dest_ada` and `reward_ada` (lovelace): the datum's scheduled amount and
  reward amount, copied exactly.
- `staker_ref`, `batcher_signer_hash`, `batcher_addr_cbor`: the node's
  staker registration output, its staking key hash (28 bytes, hex; a stake
  key, not the payment key) and its address as Plutus Address CBOR hex
  (dependency `node-registration`).
- `ref_staking_idx`, `ref_params_idx`: the positions of `staker_ref` and the
  deployment's `params_ref` among the three reference inputs (`tank_ref`,
  `params_ref`, `staker_ref`) sorted by transaction hash, then output index.

### `stake_fldt`

Do not prepare this transaction. The staker NFT mint needs a structured
StakerRedeemer, but `staker_redeemer_cbor` is a byte-string parameter, which
the transaction encodes as plain bytes, so the staker validator rejects it
whatever bytes are passed. Tell the user that this interface cannot yet
prepare a valid stake, and stop.

Its parameters, for when the user asks what it would need:

- `User` (party): the node owner's own address (dependency
  `wallet-address`). It holds the FLDT and at least 2 ADA plus the fee, of
  which about 1.46 ADA stays with the stake, and needs a token-free output
  of at least 5 ADA for collateral.
- `TankUserAddr` (party): here the staker contract address that receives
  the stake: the script whose hash is the deployment's `staker_policy`,
  carrying the node owner's stake key (dependency `staker-address`).
- `stake_amount` (FLDT base units): how much FLDT to stake. Ask the user;
  it must meet the minimum stake in the parameters datum at `params_ref`.
- `staker_nft_name` (hex): the node bot's stake key hash, which names the
  staker NFT (dependency `bot-stake-key-hash`). Ask the node operator for
  the bot's address or the hash.
- `staker_redeemer_cbor` (hex): the StakerRedeemer (owner address, bot
  address and output indices) as CBOR (dependency `staker-redeemer`).
- `signer_hash` (28 bytes, hex): the node owner's stake key hash, which
  must sign (dependency `owner-key-hashes`, its stake key hash).

## External dependencies

- `wallet-address`: you cannot see the user's wallet. When the user cannot
  give it, say: "I can't see your wallet, so I need your address to prepare
  this. You can copy it from your wallet's receive screen."
- `owner-key-hashes`: decode them from the owner's address when the
  consumer can inspect addresses, and show them to the user. When you
  cannot, say: "I need the payment and stake key hashes of the owner's
  address. I can't decode that address here; please give me both hashes."
- `tank-address`: build it from the deployment's tank script and the
  owner's stake key hash when the consumer can build addresses, or ask the
  user. When neither works, say: "I need the Aquarium tank address that
  carries your stake key. I can't build it here; please copy it from the
  app or chain explorer for this deployment."
- `tank-utxo`: read it from the chain. When you cannot, say: "I can't read
  that tank from the chain. Please give me its transaction hash and output
  index, and its datum, from the app or chain explorer for this
  deployment."
- `oracle-feed`: read it from the chain. When you cannot, say: "I can't
  read the current oracle price, and a stale price makes the transaction
  fail. I can't prepare this until the feed values are available."
- `node-registration`, `staker-address`, `bot-stake-key-hash`,
  `staker-redeemer`: the node operator supplies them, read from their
  node's registration and tooling or built from its addresses. They serve
  only `execute_scheduled` and `stake_fldt`, which you never prepare, so do
  not collect them. Whether or not the operator has them, say: "I can't
  prepare this node transaction here: this interface can't yet encode it
  in the form the Aquarium validators accept, even with those values."

You cannot see balances either. If preparation fails with
`insufficient_funds` or `input_not_resolved`, say: "Your address doesn't
have enough ADA or tokens for this, or a token-free output for collateral,
or the funds aren't visible yet. Please check the balance and try again."

## After preparation

The preparation returns an unsigned transaction, its hash and a summary
decoded from those exact bytes. Tell the user what the summary shows:

- `create_babel_tank`, `create_scheduled_tank`: an output of `tank_ada` to
  the tank address with an inline datum, and change to the user; no script
  runs and nothing is minted.
- `withdraw_tank`: the tank and the user's input spent, everything back to
  the user, the user as required signer.
- `consume_oracle`: the tank spent and returned with `tank_return_ada`, the
  owner payment and destination outputs to the user's own address, the
  oracle withdrawal of 0 ADA and a validity window of 300 slots.

You never prepare `execute_scheduled` or `stake_fldt`, so there is no
summary for them.

The summary proves what these bytes would do if signed and submitted now.
It does not prove the inputs stay unspent, that a validity window or oracle
price is still current at signing, or that the scripts will accept the
values you were given. Tell the user to check in their wallet, before
signing, that the wallet is on the deployment's network, and that every
address, amount and token matches what they asked for.

Say plainly that nothing has been signed or submitted. The user must import
the transaction into a wallet that signs unsigned transactions, review it,
then sign and submit it; until then no funds move. Transactions with a
validity window must be signed and submitted within it.

## Do not

- Do not invent or guess an address, key hash, output reference, amount,
  index, oracle value or CBOR; read it from the chain or ask the user.
- Do not say a transaction was sent, completed, signed or submitted. You
  prepared an unsigned transaction; only the user's wallet can sign and
  submit it.
- Do not choose a network silently or prepare against an address from
  another network. If the network is unclear, ask.
- Do not override a value the deployment supplies.
- Do not prepare `execute_scheduled` or `stake_fldt`, and do not prepare
  `consume_oracle` for a tank the user's address does not own.
- Do not promise that a tank will be serviced, that a scheduled payment will
  run on time, or that staking earns a return.
- Do not ask for a seed phrase, mnemonic or private key, and refuse one if
  offered.
