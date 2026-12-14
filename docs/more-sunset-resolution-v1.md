# MORE Markets — Sunset Resolution of the 5/9 Multisig

Adopted by Safe 0x02362e5221b1d6045781975e5e9b3a9507a46447 on Flow EVM (chain ID 747). Effective when the Safe transaction that carries the SHA-256 hash of this file executes.

## 1\. Purpose

The 5/9 multisig keeps MORE Markets frozen permanently, treats parameters executed in the transaction that carries the SHA-256 hash of this file as final, and renounces every admin key on 28 February 2027: the day the largest liquidity provider’s commitment to run liquidations and hold the ankrFLOW DEX band ends. The criterion behind every choice is the option that discharges the multisig of its obligations.

The annex is the notice to users that the multisig approves for publication.

## 2\. State at adoption

Facts below verified on-chain at Flow EVM block 88313897\.

All nine reserves are frozen and unpaused since one transaction on 20 Nov 2026, 19:00 UTC (0x6812564bcbfc6e63eda9abdb7d56e53bf0cf9d23956c171efe545295b0f15892). That transaction froze and unpaused all nine reserves, restored the WFLOW rate strategy from 0x41eaC768c89d03f3E87880261d3a8EE01048C695 to 0x255599fDea195B4fD01E74326DB293F85a028e13 (the pre-16 Nov model), and cut the reserve liquidation bonus on WFLOW from 105% to 100.01% and on ankrFLOW from 106% to 100.01%. LTV and liquidation thresholds were left unchanged.

The transaction immediately prior to the one that attested this resolution (0xc391ec48f92ab42990e33e05e19ecee381b3058f995d5a2b0a19f9a0f529f195) updated the reserve liquidation bonus on WFLOW and ankrFLOW to 101%, the same as e-mode category 1, with LTV and liquidation thresholds unchanged.

The code is unmodified Aave v3.0.2 (PoolConfigurator revision 1, solc 0.8.10).

### Who holds what

| Address | Type | Roles at adoption |
| :---- | :---- | :---- |
| 0x02362e5221b1d6045781975e5e9b3a9507a46447 | Safe (5/9), DAO multisig | POOL\_ADMIN, DEFAULT\_ADMIN, owner of PoolAddressesProvider (upgrades) |
| 0x2c262723e9ea848251502f143a592fc75bfc0c37 | Safe (2/3), Security council | EMERGENCY\_ADMIN (since May 2025), RISK\_ADMIN (since 2 Jan 2026\) |
| 0x667f84b59a83842feead631a84205418d0140f65 | ReservesSetupHelper | RISK\_ADMIN, never revoked; its owner was renounced in May 2025 |
| 0x1a638eda3f63f7a311e2c83f51201ebb42b43499 | Deployer EOA | none |

### Liquidation incentives in force

| Collateral | Liquidation bonus | Protocol fee (share of bonus) | Liquidator keeps |
| :---- | :---- | :---- | :---- |
| WFLOW or ankrFLOW, borrower in e-mode 1 (LTV 97%, LT 97.5%) or outside it | 101% | 10% | 0.9% |
| Other collateral reserves | 105% to 107.5% | 10% | 4.5% to 6.75% |

### Prices

AaveOracle 0x7287f12c268d7Dff22AAa5c2AA242D7640041cB1 has no fallback oracle and no staleness check. At least four of the nine reserves are priced through Pyth's PythAggregatorV3 wrapper, which reads getPriceUnsafe and does not check the age of the price. No PriceOracleSentinel is set.

## 3\. Resolutions

The 5/9 adopts the following, effective when the anchoring Safe transaction executes.

1. **Freeze is permanent.** The 20 Nov 2026 transaction is ratified. All nine reserves stay frozen: no unfreeze, no new reserve, no supply or borrowing re-enabled.  
2. **Parameters are final.** Rate strategies, LTV, liquidation thresholds, liquidation bonuses, protocol fees and e-mode stay as they are. No contract upgrades.  
3. **The only exception before the renounce is an exploit pause.** The security council may pause reserves only to stop an active exploit. A pause also blocks withdrawals, repayments and liquidations, so it is announced publicly within hours.  
4. **The WFLOW and ankrFLOW liquidation bonus is final at 101%.** Borrowers with WFLOW or ankrFLOW collateral, in e-mode or not, face the same 101% bonus. This bonus stays in force after the renounce.  
5. **Renounce on a fixed date.** All admin roles and the PoolAddressesProvider ownership are renounced on 28 February 2027, the end date of the largest liquidity provider’s commitment to hold the ankrFLOW DEX band, by the procedure in section 4\. The renounce happens on that date whatever debt remains. A final public notice goes out at least 30 days before.  
6. **Revoke the stale role now.** RISK\_ADMIN is removed from the ReservesSetupHelper 0x667f84b59a83842feead631a84205418d0140f65 without waiting for the renouncement.  
7. **Other admin surfaces settled.** Periphery contracts like the treasury (Collector), the rewards emission manager and the WrappedTokenGateway are renounced.  
8. **Communications follow the annex.** MORE does not recommend or endorse any other protocol. There is no token, claim or migration contract, and nobody from MORE sends DMs.

Under resolution 5, debt still open on the renounce date stays open until the borrower repays or someone liquidates it. That consequence is accepted and disclosed (section 5).

## 4\. Renounce procedure (resolution 5\)

One Safe MultiSend from 0x02362e5221b1d6045781975e5e9b3a9507a46447 on the renounce date, in this order. DEFAULT\_ADMIN is renounced last because it is the role that can revoke the others. Provider ownership goes in the same transaction because it can replace the ACLManager.

| \# | Contract | Call | Effect |
| :---- | :---- | :---- | :---- |
| 1 | ACLManager 0x5729Bd11b09fA80487221C32F47d22fC255B1A5D | removeRiskAdmin(0x667f84b59a83842feead631a84205418d0140f65) | Skipped if already done under resolution 6 |
| 2 | ACLManager | removeRiskAdmin(0x2c262723e9ea848251502f143a592fc75bfc0c37) | Council can no longer change risk parameters or unfreeze |
| 3 | ACLManager | removeEmergencyAdmin(0x2c262723e9ea848251502f143a592fc75bfc0c37) | Nobody can pause, so withdrawals can never be blocked again |
| 4 | ACLManager | removePoolAdmin(0x02362e5221b1d6045781975e5e9b3a9507a46447) | Nobody can drop reserves or replace token implementations |
| 5 | ACLManager | renounceRole(0x0000000000000000000000000000000000000000000000000000000000000000, 0x02362e5221b1d6045781975e5e9b3a9507a46447) | Nobody can grant roles |
| 6 | PoolAddressesProvider 0x1830a96466d1d108935865c75B0a9548681Cfd9A | renounceOwnership() | Nobody can upgrade the Pool or Configurator or swap the oracle or ACLManager |

After execution:

- PoolAddressesProvider.owner() returns 0x0000000000000000000000000000000000000000  
- isPoolAdmin, isRiskAdmin and isEmergencyAdmin are false for all four addresses in section 2  
- hasRole(0x0000000000000000000000000000000000000000000000000000000000000000, 0x02362e5221b1d6045781975e5e9b3a9507a46447) is false  
- Every reserve still shows frozen \= true and paused \= false

## 5\. Residual risks after the renounce

After the renounce nobody can change a parameter, an oracle, a pause or the code.

| Who | What still works | What can go wrong |
| :---- | :---- | :---- |
| Lenders with no debt | Withdraw at any time; no oracle or admin is involved | Limited to the liquidity not lent out in that reserve |
| WFLOW lenders | Withdraw what is not lent out | Lent WFLOW comes back only when borrowers repay or are liquidated; WFLOW debt still open on the renounce date may never come back |
| Borrowers with WFLOW or ankrFLOW collateral, in e-mode or not | Repay, unwind, withdraw | Liquidator keeps 0.9%, which pays only while the collateral sells within about 0.9% of its oracle price; once the largest liquidity provider’s ankrFLOW band ends, liquidation is unlikely. |
| Any borrower | Repay always works, with no oracle needed | If Pyth stops serving a feed on Flow EVM, a borrower holding that asset can neither withdraw collateral nor be liquidated |

Interest keeps accruing at the final rate models. Anyone can push a fresh Pyth price, so stale prices are a problem only if nobody does or Pyth drops the feed.