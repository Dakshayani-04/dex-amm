# DEX AMM Project

## Overview
This project implements a simplified Decentralized Exchange (DEX) using an
Automated Market Maker (AMM) model similar to Uniswap V2. Users can add liquidity,
remove liquidity, and swap between two ERC-20 tokens without relying on an order book.

## Features
- Initial and subsequent liquidity provision
- Liquidity removal with proportional share calculation
- Token swaps using constant product formula (x * y = k)
- 0.3% trading fee distributed to liquidity providers
- LP token accounting via internal liquidity tracking
- Event emission for all major actions

## Architecture
- `DEX.sol`: Core AMM logic (liquidity, swaps, pricing)
- `MockERC20.sol`: ERC-20 token used for testing
- Integrated LP accounting using mappings instead of a separate LP token contract
- Uses OpenZeppelin libraries for security and safe transfers

## Mathematical Implementation

### Constant Product Formula
x * y = k  
Where:
- x = reserve of token A
- y = reserve of token B
- k = constant liquidity invariant

### Fee Calculation
A 0.3% fee is applied on swaps:
