# Raffle Smart Contract

A decentralized lottery/raffle contract in Solidity (`0.8.19`) powered by **Chainlink VRF v2.5** (`VRFConsumerBaseV2Plus` and `VRFV2PlusClient`) for verifiable randomness and **Chainlink Automation** (`AutomationCompatibleInterface`) for automated winner selection.

## Overview

Players enter the raffle by sending at least `i_entranceFee` in ETH (`enterRaffle`). Once the configured time interval (`i_interval`) has passed, the raffle is `OPEN`, and there is at least one player and ETH balance in the contract, `checkUpkeep` signals that upkeep is needed. Calling `performUpkeep` transitions the raffle state to `CALCULATING` and requests a random number from Chainlink VRF. When Chainlink VRF calls `fulfillRandomWords`, the contract selects a winner using `randomWords[0] % s_players.length`, resets the player list and state to `OPEN`, updates `s_lastTimeStamp`, emits `WinnerPicked`, and transfers the contract's ETH balance to the winner.

## Key Components

- **States (`RaffleState`):**
  - `OPEN`: Players can enter the raffle.
  - `CALCULATING`: A randomness request is pending; new entries revert with `Raffle__RaffleNotOpen`.
- **Core Functions:**
  - `constructor(...)`: Initializes VRF/raffle parameters, sets initial state to `OPEN`, and records `s_lastTimeStamp`.
  - `enterRaffle()`: Payable function requiring `msg.value >= i_entranceFee` while `s_raffleState == RaffleState.OPEN`; adds `msg.sender` to `s_players` and emits `RaffleEnter`.
  - `checkUpkeep(bytes memory)`: Returns `upkeepNeeded = true` when `OPEN`, `(block.timestamp - s_lastTimeStamp) > i_interval`, `s_players.length > 0`, and `address(this).balance > 0`.
  - `performUpkeep(bytes calldata)`: Verifies `upkeepNeeded`, sets state to `CALCULATING`, calls `s_vrfCoordinator.requestRandomWords(...)` with `nativePayment: false` (LINK payment), and emits `RequestedRaffleWinner`.
  - `fulfillRandomWords(uint256, uint256[] calldata)`: Picks the winner via modulo, updates state/timestamp/players, emits `WinnerPicked`, and sends ETH via low-level `.call`.
- **Getter Functions:** `getRaffleState`, `getNumWords`, `getRequestConfirmations`, `getRecentWinner`, `getPlayer`, `getLastTimeStamp`, `getInterval`, `getEntranceFee`, and `getNumberOfPlayers`.
- **Custom Errors & Events:** `Raffle__UpkeepNotNeeded`, `Raffle__TransferFailed`, `Raffle__SendMoreToEnterRaffle`, `Raffle__RaffleNotOpen`; `RequestedRaffleWinner`, `RaffleEnter`, `WinnerPicked`.

## Configuration & Dependencies

- **Solidity Version:** `0.8.19` (`MIT` license)
- **Dependencies:** `@chainlink/contracts` (`VRFConsumerBaseV2Plus`, `VRFV2PlusClient`, `AutomationCompatibleInterface`)
