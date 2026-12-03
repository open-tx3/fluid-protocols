---
name: fluid-aquarium
description: Prepares unsigned FluidTokens Aquarium transactions that create, withdraw and service babel-fee and scheduled-payment tanks or stake FLDT for an Aquarium node; use when the user wants to open or reclaim an Aquarium tank, have a babel-fee tank pay fees in tokens, execute a due scheduled payment, or stake FLDT to run a node.
license: Apache-2.0
revision: 1
dependencies:
  - id: wallet-address
    description: The user's own bech32 base address (payment and stake key) on the deployment's network, copied from their wallet. It becomes the User party, or the Batcher party for an Aquarium node operator.
    required_for: [create_babel_tank, create_scheduled_tank, withdraw_tank, consume_oracle, execute_scheduled, stake_fldt]
  - id: owner-key-hashes
    description: The 28-byte payment key hash and stake key hash inside the tank owner's address, as hex, decoded from that address or given by the user.
    required_for: [create_babel_tank, create_scheduled_tank]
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
  - id: staker-redeemer
    description: The StakerRedeemer for the staker NFT mint, encoded as CBOR hex by the node operator's tooling.
    required_for: [stake_fldt]
---
# Fluid Aquarium

## Purpose

The FluidTokens Aquarium keeps "tanks": outputs at the tank validator that
hold ADA and an inline datum saying what may be done with it. A babel-fee
tank lends its ADA to pay someone's transaction fee and is paid back in a
native token at an oracle price. A scheduled tank pays a set amount at a
future time, when an Aquarium node executes it for a reward. Nodes register
by staking FLDT, FluidTokens' token.

The protocol has six transactions:

- `create_babel_tank`: lock ADA in a new babel-fee tank owned by the user.
- `create_scheduled_tank`: lock ADA in a new tank that pays its owner a
  scheduled amount after an execution time.
- `withdraw_tank`: the owner takes a tank's whole balance back.
- `consume_oracle`: spend part of a babel-fee tank, paying in a token at the
  oracle price; a babel-fee bot's transaction.
- `execute_scheduled`: an Aquarium node executes a scheduled tank whose time
  has passed and pays its reward.
- `stake_fldt`: lock FLDT and mint the staker NFT that registers an Aquarium
  node.

Each transaction is prepared unsigned. You never sign or submit it.

## Before you start

1. Match the request to a transaction:
   - "Open", "create" or "fund" a tank for fee payments:
     `create_babel_tank`.
   - "Schedule", "pay later" or "time-lock a payment": `create_scheduled_tank`.
   - "Get my ADA back", "close" or "withdraw" a tank: `withdraw_tank`.
   - "Pay the fee in tokens" from a tank, as a bot: `consume_oracle`.
   - "Execute" or "run" a scheduled tank, as a node: `execute_scheduled`.
   - "Stake FLDT", "become a node" or "register a node": `stake_fldt`.
   If none fits, say which operations this protocol offers and stop.
2. `consume_oracle`, `execute_scheduled` and `stake_fldt` are operator
   transactions. Prepare them only when the user says they run a babel-fee
   bot or an Aquarium node and can supply the operator values each
   subsection names. Otherwise explain what the transaction is for and stop.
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

- Every amount whose name ends in `_ada`, and `tank_ada`, is in
  **lovelace**: 1 ADA = 1,000,000 lovelace, a whole number. Convert what
  the user says ("6 ADA" is `6000000`, "2.5 ADA" is `2500000`); ADA has at
  most six decimal places, so ask which amount they mean when they give
  more. Repeat each amount back in both units before preparing.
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
  and stake key hashes of the tank owner's address, normally the user's own
  (dependency `owner-key-hashes`). They become the datum's owner and
  destination.
- `empty_bytes`: always the empty byte string. Never ask for it.
- `TankUserAddr` (party): the tank validator address carrying the owner's
  stake key (dependency `tank-address`). Its stake key must be
  `owner_stake_hash`.

The datum this transaction writes has an empty accepted-token list, no
whitelist and no scheduled amount; it cannot set which tokens the tank
accepts. Tell the user so before preparing.

### `create_scheduled_tank`

- `User`, `tank_ada`, `owner_payment_hash`, `owner_stake_hash`,
  `empty_bytes` and `TankUserAddr`: as for `create_babel_tank`.
- `execution_time` (milliseconds): the earliest time a node may execute the
  tank. Ask the user for a date and time.
- `scheduled_ada` (lovelace): the amount paid out when executed. Ask the
  user.
- `reward_ada` (lovelace): the reward the executing node takes. Ask the user.
- `execute_scheduled` pays out exactly `scheduled_ada` and `reward_ada`
  from the whole tank, so set `tank_ada` to their sum, and tell the user
  when they ask for a different amount.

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

- `User` (party): the bot's own address (dependency `wallet-address`). It
  provides `payment_token_qty` of the paying token, `dest_ada` and the fee,
  receives the payment and destination outputs and change, and signs. It
  needs a token-free output of at least 5 ADA for collateral.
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
- `input_tank_idx`: the tank's position among the spent inputs sorted the
  same way. The bot's own input is chosen during preparation, so start with
  the position you expect and check it afterwards.
- `tank_return_ada`, `payment_ada`, `payment_token_qty`, `dest_ada`
  (lovelace, then base units): the bot computes these from the tank and the
  oracle price. Ask the user for them; the tank validator rejects amounts
  that do not match the oracle rate, and you cannot check that rate
  yourself. `tank_return_ada` plus `payment_ada` must equal the tank's ADA,
  since the transaction spends the whole tank.

### `execute_scheduled`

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
  key, not the payment key) and its address encoded as Plutus Address CBOR
  hex (dependency `node-registration`).
- `ref_staking_idx`, `ref_params_idx`: the positions of `staker_ref` and the
  deployment's `params_ref` among the three reference inputs (`tank_ref`,
  `params_ref`, `staker_ref`) sorted by transaction hash, then output index.

### `stake_fldt`

- `User` (party): the node owner's own address (dependency
  `wallet-address`). It holds the FLDT and at least 2 ADA plus the fee, of
  which about 1.46 ADA stays with the stake, and needs a token-free output
  of at least 5 ADA for collateral.
- `TankUserAddr` (party): here the staker contract address that receives
  the stake: the script whose hash is the deployment's `staker_policy`,
  carrying the owner's stake key. Ask the user for it, or build it from
  those two hashes.
- `stake_amount` (FLDT base units): how much FLDT to stake. Ask the user;
  it must meet the minimum stake in the parameters datum at `params_ref`.
- `staker_nft_name` (hex): the node bot's stake key hash, which names the
  staker NFT.
- `staker_redeemer_cbor` (hex): the StakerRedeemer (owner address, bot
  address and output indices) as CBOR (dependency `staker-redeemer`).
- `signer_hash` (28 bytes, hex): the owner's stake key hash, which must
  sign.

## External dependencies

- `wallet-address`: you cannot see the user's wallet. When the user cannot
  give it, say: "I can't see your wallet, so I need your address to prepare
  this. You can copy it from your wallet's receive screen."
- `owner-key-hashes`: decode them from the owner's address when the
  consumer can inspect addresses, and show them to the user. When you
  cannot, say: "I need the payment and stake key hashes of the tank owner's
  address. I can't decode that address here; please give me both hashes."
- `tank-address`: when you cannot build it or the user cannot give it,
  say: "I need the Aquarium tank address that carries your stake key. I
  can't build it here; please copy it from the FluidTokens app or give it
  to me."
- `tank-utxo`: when you cannot read the tank, say: "I can't read that tank
  from the chain. Please give me its transaction hash and output index, and
  its datum, from the FluidTokens app or a chain explorer."
- `oracle-feed`: when you cannot read the feed, say: "I can't read the
  current oracle price, and a stale price makes the transaction fail. I
  can't prepare this until the feed values are available."
- `node-registration`: when the operator cannot give it, say: "I need your
  node's staker registration output, its staking key hash and its address
  as Plutus Address CBOR. I can't prepare the execution without them."
- `staker-redeemer`: when the operator cannot give it, say: "I need the
  staker redeemer encoded as CBOR by your node tooling. I can't build it
  here."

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
  payment and destination outputs, the oracle withdrawal of 0 ADA and a
  validity window of 300 slots. Check that the tank sits at
  `input_tank_idx` among the inputs; if not, prepare again with its actual
  position.
- `execute_scheduled`: the tank spent, `dest_ada` to the destination,
  `reward_ada` to the rewards address, the node's stake key as required
  signer and a validity window of 300 slots.
- `stake_fldt`: the FLDT and the newly minted staker NFT sent to the staker
  contract, and the signer.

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
- Do not promise that a tank will be serviced, that a scheduled payment will
  run on time, or that staking earns a return.
- Do not ask for a seed phrase, mnemonic or private key, and refuse one if
  offered.
