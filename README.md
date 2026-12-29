![GreenPoker: the players shuffle, nobody else holds the deck](images/banner.png)

# GreenPoker

No-Limit Texas Hold'em for two to six players on Terra Classic (LUNC).
**The players shuffle. Nobody else holds the deck.**

**Play:** https://poker.greenfriendlylabs.com/

> **21+ only. Play responsibly.** GreenPoker is not available to residents of the United States, the United
> Kingdom, Germany, France, Australia, Singapore or any other place where it is restricted.

This repository holds information about GreenPoker. The source code is not published.

![A hand at the table, at showdown](images/showdown.png)

## Getting started

1. **Try it first.** Open **Practice**: play money, no wallet.
2. **Install [Keplr](https://www.keplr.app/)** and have some LUNC in your wallet.
3. Click **Connect Keplr**. Terra Classic is added to Keplr for you.
4. Choose **Play to Earn** or a stake room. Looking is free.
5. **Sit down.** The first time, you accept the terms and pay the access fee.
6. In a stake room you can switch on **one-click play**, so that moves no longer need a wallet popup.

## Play to Earn

![The home page with the Play to Earn table](images/home.png)

One table, you against three bots, with play chips. Play 10 hands and claim a reward once a day, as long
as the reward pot is filled: 30 LUNC on the first day of your access pass, 1 LUNC less with each day after.
A new pass starts at 30 again. You pay the transaction fee of the claim.

At this table the game server deals, so it can see the cards. It is not the trustless dealing of the
stake rooms.

## Stake rooms

![The six stake rooms](images/rooms.png)

| Room | Blinds (LUNC) | Buy-in (LUNC) | Refundable bond (LUNC) |
|---|---|---|---|
| Mini | 100 / 250 | 5,000 to 50,000 | 5,000 |
| Micro | 1,000 / 2,000 | 40,000 to 400,000 | 40,000 |
| Low | 10,000 / 20,000 | 400,000 to 4,000,000 | 400,000 |
| Medium | 100,000 / 200,000 | 4,000,000 to 40,000,000 | 4,000,000 |
| High | 1,000,000 / 2,000,000 | 40,000,000 to 400,000,000 | 40,000,000 |
| Whale | 5,000,000 / 10,000,000 | 200,000,000 to 2,000,000,000 | 200,000,000 |

## Practice

![The practice table](images/table.png)

A free table with play money against three bots. No wallet needed.

## How dealing works

1. Every player adds a key, so that no card opens without all of them.
2. Each player shuffles in turn and proves that no card was added, removed or swapped.
3. The contract checks every proof. Your two cards can only be read by you.

## Costs

| Item | Amount |
|---|---|
| Access fee | 1,000 LUNC for 30 days, due when you first sit down. Not refunded |
| Rake | 2.5% of the pot, at most 3 big blinds, only in hands that see a flop |
| Bond | Equal to the minimum buy-in, returned when you leave |
| Transaction fees | Every move is a transaction, roughly 110 LUNC per hand |
| Chain tax | Terra Classic takes 1.5% of every payout from the contract |

## Time limits

| Step | Time | If you miss it |
|---|---|---|
| Your turn | about 3 minutes | Check or fold. Twice in a row: sat out |
| Shuffle or deal | about 3 minutes | Hand cancelled, you pay 10 big blinds from your bond |
| Board card | about 5 minutes | Hand cancelled, you lose your bet and your bond |
| Showdown | about 3 minutes | Your hand is given up |

## Know the risks

- **Collusion** cannot be prevented. With three or more players, a partner can cancel a hand on
  purpose: bets go back and you do not win the pot.
- **Losing your browser data** during a hand means you cannot finish it and lose bet and bond.
- **The administrator** can pause the game, change the rake of new tables and replace the contract
  code. A replacement could move any money held by the contract.

## Contracts (columbus-5)

| Contract | Address |
|---|---|
| Poker | `terra1jv6e2jdcrlwl89ga9487rzn88l8ep3qn8cq6jl2yzuu3daqvq0sscgjluc` |
| Reward pot | `terra177zcsugyxrtjzttdg37439azj2f73nk9044my5flu36zrtjv78lsl28fru` |

**The earlier version of GreenPoker is retired. Do not send money to any other address,** including
contract addresses you may find in older versions of this page.

## Questions

**What if my connection drops?**
Come back in the same browser within the time limit. Do not clear your browser data during a hand.

**What is one-click play?**
A temporary key in your browser signs your game moves. It cannot move your chips. It is funded with
5,000 LUNC for fees (about 40 hands); **End one-click play** sends back what is left.

**Why does my reward get smaller?**
It starts at 30 LUNC with a new access pass and drops by 1 LUNC each day. Near the end of a pass it can be
less than the transaction fee of claiming it.

**Something is broken.**
[Open an issue](https://github.com/greenfriendlylabs/green-poker/issues) and say what you did and what
happened. **Never post your recovery phrase or private key, and give it to nobody who asks for it.**

## Links

- [Website](https://www.greenfriendlylabs.com/)
- [Twitter](https://twitter.com/GreenFrndLabs)
